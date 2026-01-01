# Git Merge 내부 동작 분석

Git 소스코드를 기반으로 `git merge` 명령어가 어떻게 동작하는지 상세히 분석한 문서입니다.

---

## 목차

1. [개요](#1-개요)
2. [핵심 파일 구조](#2-핵심-파일-구조)
3. [Merge 전략 (Strategy)](#3-merge-전략-strategy)
4. [3-Way Merge 알고리즘](#4-3-way-merge-알고리즘)
5. [Merge-Base 계산](#5-merge-base-계산)
6. [파일 레벨 병합](#6-파일-레벨-병합)
7. [충돌 처리](#7-충돌-처리)
8. [Rerere (Reuse Recorded Resolution)](#8-rerere-reuse-recorded-resolution)
9. [전체 흐름도](#9-전체-흐름도)

---

## 1. 개요

Git merge는 두 개 이상의 개발 히스토리를 하나로 합치는 작업입니다. 내부적으로 다음과 같은 핵심 컴포넌트로 구성됩니다:

| 컴포넌트 | 역할 |
|----------|------|
| `builtin/merge.c` | merge 명령어 진입점, 전략 선택 |
| `merge-ort.c` | ORT (Ostensibly Recursive's Twin) 병합 엔진 |
| `commit-reach.c` | Merge-base 계산 알고리즘 |
| `merge-ll.c` | Low-level 파일 병합 인터페이스 |
| `xdiff/xmerge.c` | 3-way diff/merge 알고리즘 구현 |
| `rerere.c` | 충돌 해결책 재사용 |

---

## 2. 핵심 파일 구조

### 2.1 주요 소스 파일

```
git/
├── builtin/
│   ├── merge.c              # git merge 명령어 진입점 (1,893줄)
│   ├── merge-base.c         # git merge-base 명령어 (209줄)
│   └── merge-recursive.c    # merge-recursive wrapper (102줄)
├── merge-ort.c              # ORT 병합 엔진 (5,560줄)
├── merge-ort.h              # ORT 헤더 (182줄)
├── merge-ort-wrappers.c     # ORT 래퍼 함수들 (134줄)
├── merge-ll.c               # Low-level merge (470줄)
├── merge-ll.h               # LL merge 헤더 (115줄)
├── commit-reach.c           # Merge-base 알고리즘
├── rerere.c                 # Recorded resolution (810줄)
├── xdiff/
│   ├── xdiff.h              # XDiff 공개 API
│   ├── xdiffi.c             # Diff 알고리즘 (1,080줄)
│   ├── xmerge.c             # 3-way merge (739줄)
│   ├── xhistogram.c         # Histogram diff (370줄)
│   ├── xpatience.c          # Patience diff (377줄)
│   ├── xprepare.c           # Diff 준비 (430줄)
│   ├── xemit.c              # 출력 포매팅 (324줄)
│   └── xutils.c             # 유틸리티 (499줄)
└── git-merge-*.sh           # Shell 기반 전략 스크립트
```

### 2.2 핵심 데이터 구조

#### merge_options (merge-ort.h:49-92)

```c
struct merge_options {
    struct repository *repo;
    const char *ancestor;      // 공통 조상 라벨
    const char *branch1;       // Side 1 (HEAD) 라벨
    const char *branch2;       // Side 2 (MERGE_HEAD) 라벨

    /* Rename 관련 옵션 */
    int detect_renames;        // -1/0/1 (기본, 비활성, 활성)
    enum {
        MERGE_DIRECTORY_RENAMES_NONE = 0,
        MERGE_DIRECTORY_RENAMES_CONFLICT = 1,
        MERGE_DIRECTORY_RENAMES_TRUE = 2
    } detect_directory_renames;
    int rename_limit;          // Rename 감지 제한
    int rename_score;          // 유사도 임계값

    /* Diff 옵션 */
    long xdl_opts;             // xdiff 플래그 (histogram, patience 등)
    int conflict_style;        // -1/0/1/2 (기본, merge, diff3, zdiff3)

    /* 충돌 해결 방식 */
    enum {
        MERGE_VARIANT_NORMAL = 0,
        MERGE_VARIANT_OURS,
        MERGE_VARIANT_THEIRS
    } recursive_variant;

    unsigned renormalize : 1;  // EOL 정규화 여부
};
```

#### merge_result (merge-ort.h:12-46)

```c
struct merge_result {
    int clean;                 // 1: 성공, 0: 충돌, <0: 오류
    struct tree *tree;         // 결과 tree object
    struct strmap *path_messages;  // 경로별 메시지 맵
    void *priv;                // 내부 메타데이터
};
```

---

## 3. Merge 전략 (Strategy)

### 3.1 전략 정의 (builtin/merge.c:60-108)

```c
struct strategy {
    const char *name;
    unsigned attr;
};

#define DEFAULT_TWOHEAD (1<<0)  // 2-head merge 기본값
#define DEFAULT_OCTOPUS (1<<1)  // 다중 head merge 기본값
#define NO_FAST_FORWARD (1<<2)  // Fast-forward 불허
#define NO_TRIVIAL      (1<<3)  // Trivial merge 불허

static struct strategy all_strategy[] = {
    { "recursive",  NO_TRIVIAL },
    { "octopus",    DEFAULT_OCTOPUS },
    { "ort",        DEFAULT_TWOHEAD | NO_TRIVIAL },
    { "resolve",    0 },
    { "ours",       NO_FAST_FORWARD | NO_TRIVIAL },
    { "subtree",    NO_FAST_FORWARD | NO_TRIVIAL },
};
```

### 3.2 ORT 전략 (기본값)

**파일**: `merge-ort.c`

ORT (Ostensibly Recursive's Twin)는 Git 2.33+의 기본 merge 전략입니다.

**특징**:
- In-memory 트리 병합 (디스크 I/O 최소화)
- 정교한 rename 감지
- 디렉토리 rename 지원
- 재귀적 ancestor 통합

**주요 함수**:

| 함수 | 라인 | 역할 |
|------|------|------|
| `merge_incore_nonrecursive()` | 5355 | 단일 merge-base 3-way merge |
| `merge_incore_recursive()` | 5381 | 여러 merge-base 재귀 처리 |
| `merge_switch_to_result()` | 4880 | 결과를 working tree에 적용 |
| `collect_merge_info()` | 1686 | 트리 탐색하며 병합 정보 수집 |
| `detect_and_process_renames()` | 3506 | Rename 감지 및 처리 |
| `process_entries()` | 4450 | 각 파일 항목 처리 |
| `handle_content_merge()` | 2128 | 파일 내용 병합 |

### 3.3 Recursive 전략 (deprecated)

**참고**: Git v2.50.0부터 `recursive`는 `ort`의 별칭입니다.

```c
// builtin/merge.c:181-184
if (default_strategy && !strcmp(default_strategy, "ort") &&
    !strcmp(name, "recursive")) {
    name = "ort";  // recursive를 ort로 리다이렉트
}
```

### 3.4 Resolve 전략

**파일**: `git-merge-resolve.sh`

```bash
#!/bin/sh
# 2개 head만 지원, rename 미지원

# Octopus 감지 및 거부
case "$remotes" in
?*' '?*)
    exit 2 ;;  # 2개 이상은 거부
esac

# Simple merge 시도
git read-tree -u -m --aggressive $bases $head $remotes || exit 2

if result_tree=$(git write-tree 2>/dev/null); then
    exit 0
else
    git merge-index -o git-merge-one-file -a
fi
```

### 3.5 Octopus 전략

**파일**: `git-merge-octopus.sh`

3개 이상의 브랜치를 동시에 병합할 때 사용됩니다.

```bash
#!/bin/sh
# 여러 head를 순차적으로 병합

MRC=$(git rev-parse --verify -q $head)
MRT=$(git write-tree)

for SHA1 in $remotes; do
    common=$(git merge-base --all $SHA1 $MRC)

    # Fast-forward 확인
    if test "$common" = "$MRC"; then
        git read-tree -u -m $head $SHA1 || exit
        MRC=$SHA1
        MRT=$(git write-tree)
        continue
    fi

    # Simple merge 시도
    git read-tree -u -m --aggressive $common $MRT $SHA1 || exit 2

    next=$(git write-tree 2>/dev/null)
    if test $? -ne 0; then
        # 복잡한 충돌은 거부
        gettextln "Automated merge did not work."
        gettextln "Should not be doing an octopus."
        exit 2
    fi

    MRT=$next
done
```

### 3.6 전략 선택 로직 (builtin/merge.c:1599-1608)

```c
if (!use_strategies) {
    if (!remoteheads)
        ; /* already up-to-date */
    else if (!remoteheads->next)
        add_strategies(pull_twohead, DEFAULT_TWOHEAD);  // ort
    else
        add_strategies(pull_octopus, DEFAULT_OCTOPUS);  // octopus
}
```

| 상황 | 선택되는 전략 |
|------|--------------|
| 1개 브랜치 병합 | ort (기본) |
| 2개+ 브랜치 병합 | octopus |
| 명시적 지정 | `-s <strategy>` |

---

## 4. 3-Way Merge 알고리즘

### 4.1 기본 개념

3-way merge는 세 가지 버전을 비교합니다:

```
     Base (공통 조상)
        /    \
       /      \
    Ours     Theirs
   (HEAD)   (MERGE_HEAD)
        \    /
         \  /
        Result
```

### 4.2 Merge 단계 (merge-ort.c)

#### 단계 1: 정보 수집 (collect_merge_info)

```c
// merge-ort.c:1686
static int collect_merge_info(struct merge_options *opt,
                              struct tree *merge_base,
                              struct tree *side1,
                              struct tree *side2)
{
    // 세 트리를 동시에 탐색하며 변경 사항 수집
    traverse_trees(opt->repo, 3, t, &info);
}
```

#### 단계 2: Rename 감지 (detect_and_process_renames)

```c
// merge-ort.c:3506
static int detect_and_process_renames(struct merge_options *opt)
{
    // diff를 사용하여 rename된 파일 탐지
    // 디렉토리 rename도 감지
    detect_regular_renames(opt);
    process_renames(opt);
}
```

#### 단계 3: 항목 처리 (process_entries)

```c
// merge-ort.c:4450
static int process_entries(struct merge_options *opt,
                           struct object_id *result_oid)
{
    // 모든 파일에 대해 3-way merge 수행
    strmap_for_each_entry(&opt->priv->paths, &iter, e) {
        process_entry(opt, path, ci);
    }

    // 결과 트리 생성
    write_tree(result_oid, &plist, opt->priv->paths.nr);
}
```

#### 단계 4: 내용 병합 (handle_content_merge)

```c
// merge-ort.c:2128
static int handle_content_merge(struct merge_options *opt,
                                const char *path,
                                ...)
{
    // ll_merge를 호출하여 실제 파일 내용 병합
    merge_status = merge_3way(opt, path, o, a, b,
                              pathnames, extra_marker_size,
                              &result_buf);
}
```

### 4.3 XDiff 라이브러리

실제 텍스트 병합은 xdiff 라이브러리가 담당합니다.

#### xdl_merge 함수 (xdiff/xmerge.c:684-739)

```c
int xdl_merge(mmfile_t *orig, mmfile_t *mf1, mmfile_t *mf2,
              xmparam_t const *xmp, mmbuffer_t *result)
{
    xdchange_t *xscr1 = NULL, *xscr2 = NULL;
    xdfenv_t xe1, xe2;

    // 1. orig vs mf1 diff 계산
    xdl_do_diff(orig, mf1, xpp, &xe1);

    // 2. orig vs mf2 diff 계산
    xdl_do_diff(orig, mf2, xpp, &xe2);

    // 3. 변경 스크립트 빌드
    xdl_build_script(&xe1, &xscr1);
    xdl_build_script(&xe2, &xscr2);

    // 4. 한쪽만 변경된 경우 간단히 처리
    if (!xscr1) {
        memcpy(result->ptr, mf2->ptr, mf2->size);
        return 0;
    }
    if (!xscr2) {
        memcpy(result->ptr, mf1->ptr, mf1->size);
        return 0;
    }

    // 5. 실제 3-way merge 수행
    status = xdl_do_merge(&xe1, xscr1, &xe2, xscr2, xmp, result);

    return status;  // 0: 성공, >0: 충돌 수
}
```

### 4.4 Diff 알고리즘 선택

xdl_opts 플래그로 diff 알고리즘을 선택합니다:

| 알고리즘 | 플래그 | 특징 |
|----------|--------|------|
| Histogram | `XDF_HISTOGRAM_DIFF` | 기본값, 균형 잡힌 성능 |
| Patience | `XDF_PATIENCE_DIFF` | Unique line 중심, 특수 상황에 유리 |
| Myers | 기본 | 클래식 O(ND) 알고리즘 |

```c
// 옵션 설정 예시 (merge-ort.c:5503)
if (!strcmp(s, "patience"))
    opt->xdl_opts = DIFF_WITH_ALG(opt, PATIENCE_DIFF);
else if (!strcmp(s, "histogram"))
    opt->xdl_opts = DIFF_WITH_ALG(opt, HISTOGRAM_DIFF);
```

---

## 5. Merge-Base 계산

### 5.1 개념

Merge-base는 두 커밋의 가장 가까운 공통 조상입니다.

```
      A---B---C  (feature)
     /
D---E---F---G  (main)
    ^
    |
  merge-base(C, G) = E
```

### 5.2 핵심 알고리즘: paint_down_to_common

**파일**: `commit-reach.c:53-134`

```c
static int paint_down_to_common(struct repository *r,
                                struct commit *one, int n,
                                struct commit **twos,
                                timestamp_t min_generation,
                                struct commit_list **result)
{
    struct prio_queue queue = { compare_commits_by_gen_then_commit_date };

    // 1. 시작점 표시
    one->object.flags |= PARENT1;
    for (i = 0; i < n; i++) {
        twos[i]->object.flags |= PARENT2;
        prio_queue_put(&queue, twos[i]);
    }
    prio_queue_put(&queue, one);

    // 2. 역순 탐색 (우선순위 큐 사용)
    while (queue_has_nonstale(&queue)) {
        struct commit *commit = prio_queue_get(&queue);
        int flags = commit->object.flags & (PARENT1 | PARENT2 | STALE);

        // 3. 공통 조상 발견 (양쪽에서 도달 가능)
        if (flags == (PARENT1 | PARENT2)) {
            if (!(commit->object.flags & RESULT)) {
                commit->object.flags |= RESULT;
                commit_list_append(commit, tail);
            }
            flags |= STALE;  // 이 아래는 더 탐색 불필요
        }

        // 4. 부모 커밋 큐에 추가
        for (parents = commit->parents; parents; parents = parents->next) {
            struct commit *p = parents->item;
            if ((p->object.flags & flags) != flags) {
                p->object.flags |= flags;
                prio_queue_put(&queue, p);
            }
        }
    }

    commit_list_sort_by_date(result);
    return 0;
}
```

### 5.3 알고리즘 시각화

```
Step 1: 초기화
   C[PARENT1]
   G[PARENT2]

Step 2: 역순 탐색
   C -> B[PARENT1] -> A[PARENT1]
   G -> F[PARENT2] -> E[PARENT2]

Step 3: 공통 조상 발견
   A -> E 도달 시 E에 PARENT1 추가
   E[PARENT1|PARENT2] = 공통 조상!

Step 4: 결과
   result = [E]
```

### 5.4 다중 Merge-Base 처리

여러 공통 조상이 있을 수 있습니다 (criss-cross merge):

```
    A---B---C
   / \ / \
  E   X   F
   \ / \ /
    D---G---H
```

이 경우 ORT는 재귀적으로 merge-base들을 먼저 병합합니다:

```c
// merge-ort.c:5265
static void merge_ort_internal(...)
{
    // 여러 merge-base가 있으면 먼저 병합
    if (merge_bases) {
        // 가장 오래된 것부터 순차 병합
        merged = pop_commit(&merge_bases);
        while (merge_bases) {
            next = pop_commit(&merge_bases);
            merge_incore_nonrecursive(opt, merged, next, ...);
            merged = result_to_commit(result);
        }
    }

    // 최종 3-way merge
    merge_ort_nonrecursive_internal(opt, merged, side1, side2, result);
}
```

---

## 6. 파일 레벨 병합

### 6.1 Low-Level Merge API

**파일**: `merge-ll.c`

```c
enum ll_merge_result ll_merge(
    mmbuffer_t *result_buf,      // 출력 버퍼
    const char *path,            // 파일 경로
    mmfile_t *ancestor,          // Base 버전
    const char *ancestor_label,  // "base" 등
    mmfile_t *ours,              // Ours 버전
    const char *our_label,       // "HEAD" 등
    mmfile_t *theirs,            // Theirs 버전
    const char *their_label,     // "feature" 등
    struct index_state *istate,
    const struct ll_merge_options *opts
);
```

### 6.2 ll_merge_options

```c
struct ll_merge_options {
    unsigned virtual_ancestor : 1;  // 재귀 merge의 가상 조상
    unsigned variant : 2;           // 충돌 해결 방식
    unsigned renormalize : 1;       // EOL 정규화
    unsigned extra_marker_size;     // 중첩 충돌 마커 크기

    int conflict_style;             // merge, diff3, zdiff3
    long xdl_opts;                  // xdiff 옵션
};

// variant 값:
// 0: 기본 (충돌 유지)
// XDL_MERGE_FAVOR_OURS: -Xours
// XDL_MERGE_FAVOR_THEIRS: -Xtheirs
// XDL_MERGE_FAVOR_UNION: 둘 다 포함
```

### 6.3 Merge Driver

Git은 파일 유형별로 다른 merge driver를 사용할 수 있습니다.

```c
// merge-ll.c:103-147
static enum ll_merge_result ll_xdl_merge(...)
{
    // 바이너리 파일 감지
    if (buffer_is_binary(orig->ptr, orig->size) ||
        buffer_is_binary(src1->ptr, src1->size) ||
        buffer_is_binary(src2->ptr, src2->size)) {
        return ll_binary_merge(...);
    }

    // XDiff 파라미터 설정
    xmp.level = XDL_MERGE_ZEALOUS;
    xmp.favor = opts->variant;
    xmp.xpp.flags = opts->xdl_opts;

    // 3-way merge 수행
    status = xdl_merge(orig, src1, src2, &xmp, result);

    return (status > 0) ? LL_MERGE_CONFLICT : status;
}
```

**.gitattributes로 커스텀 driver 설정:**

```
*.json merge=json-merge
*.lock merge=binary

[merge "json-merge"]
    name = JSON merger
    driver = json-merge-tool %O %A %B %P
```

---

## 7. 충돌 처리

### 7.1 충돌 감지

#### Index Stage를 통한 감지

```c
// read-cache-ll.h:34-37
#define CE_STAGEMASK (0x3000)
#define CE_STAGESHIFT 12
#define ce_stage(ce) ((CE_STAGEMASK & (ce)->ce_flags) >> CE_STAGESHIFT)

// Stage 값:
// 0: 병합 완료 (정상)
// 1: Base (공통 조상)
// 2: Ours (현재 브랜치)
// 3: Theirs (병합 대상)
```

#### XDiff에서의 충돌 감지

```c
// xdiff/xmerge.c - xdmerge_t 구조
typedef struct s_xdmerge {
    int mode;        // 0=conflict, 1=ours, 2=theirs, 3=union
    long i1, i2;     // Side 1, 2의 위치
    long chg1, chg2; // Side 1, 2의 변경량
    long i0, chg0;   // Base의 위치와 변경량
} xdmerge_t;
```

### 7.2 충돌 마커 생성

**파일**: `xdiff/xmerge.c:196-281`

```c
static int fill_conflict_hunk(...)
{
    // 기본 마커 크기: 7
    if (marker_size <= 0)
        marker_size = DEFAULT_CONFLICT_MARKER_SIZE;

    // <<<<<<< ours
    memset(dest + size, '<', marker_size);
    size += marker_size;
    dest[size++] = ' ';
    memcpy(dest + size, name1, marker1_size);
    dest[size++] = '\n';

    // Ours 내용
    size += xdl_recs_copy(xe1, m->i1, m->chg1, ...);

    // ||||||| base (diff3 스타일만)
    if (style == XDL_MERGE_DIFF3) {
        memset(dest + size, '|', marker_size);
        size += xdl_orig_copy(xe1, m->i0, m->chg0, ...);
    }

    // =======
    memset(dest + size, '=', marker_size);
    dest[size++] = '\n';

    // Theirs 내용
    size += xdl_recs_copy(xe2, m->i2, m->chg2, ...);

    // >>>>>>> theirs
    memset(dest + size, '>', marker_size);
    memcpy(dest + size + 1, name2, marker2_size);

    return size;
}
```

### 7.3 충돌 마커 예시

**기본 스타일 (merge)**:
```
<<<<<<< HEAD
현재 브랜치의 내용
=======
병합 대상의 내용
>>>>>>> feature
```

**diff3 스타일** (`-Xdiff3`):
```
<<<<<<< HEAD
현재 브랜치의 내용
||||||| merged common ancestors
공통 조상의 내용
=======
병합 대상의 내용
>>>>>>> feature
```

**zdiff3 스타일** (`-Xzdiff3`):
```
<<<<<<< HEAD
현재 브랜치의 고유 변경
||||||| merged common ancestors
공통 부분
=======
병합 대상의 고유 변경
>>>>>>> feature
```

### 7.4 충돌 해결 옵션

| 옵션 | 동작 |
|------|------|
| `-Xours` | 충돌 시 현재 브랜치 내용 선택 |
| `-Xtheirs` | 충돌 시 병합 대상 내용 선택 |
| `-Xunion` | 양쪽 내용 모두 포함 |
| `-Xignore-space-change` | 공백 변경 무시 |
| `-Xpatience` | Patience diff 알고리즘 사용 |
| `-Xhistogram` | Histogram diff 알고리즘 사용 |

### 7.5 남은 충돌 마커 감지

```c
// diff.c:3273-3294
static int is_conflict_marker(const char *line, int marker_size, unsigned long len)
{
    char firstchar = line[0];

    switch (firstchar) {
    case '=': case '>': case '<': case '|':
        break;
    default:
        return 0;
    }

    for (cnt = 1; cnt < marker_size; cnt++)
        if (line[cnt] != firstchar)
            return 0;

    return isspace(line[marker_size]);
}
```

---

## 8. Rerere (Reuse Recorded Resolution)

### 8.1 개념

Rerere는 이전에 해결한 충돌 패턴을 기록하고 재사용합니다.

```bash
# 활성화
git config rerere.enabled true

# 저장 위치
.git/rr-cache/
  <conflict-id>/
    preimage    # 충돌 마커가 있는 원본
    postimage   # 충돌 해결 버전
```

### 8.2 Conflict ID 계산

**파일**: `rerere.c:339-426`

```c
static int handle_conflict(struct strbuf *out, struct rerere_io *io,
                           int marker_size, struct git_hash_ctx *ctx)
{
    struct strbuf one = STRBUF_INIT, two = STRBUF_INIT;

    while (!io->getline(&buf, io)) {
        if (is_cmarker(buf.buf, '<', marker_size)) {
            // 중첩 충돌 재귀 처리
            handle_conflict(&conflict, io, marker_size, NULL);
        } else if (is_cmarker(buf.buf, '=', marker_size)) {
            hunk = RR_SIDE_2;
        } else if (is_cmarker(buf.buf, '>', marker_size)) {
            // 정규화: 알파벳 순서로 정렬
            if (strbuf_cmp(&one, &two) > 0)
                strbuf_swap(&one, &two);

            // Conflict ID = SHA-1(one + two)
            git_hash_update(ctx, one.buf, one.len + 1);
            git_hash_update(ctx, two.buf, two.len + 1);
            break;
        } else if (hunk == RR_SIDE_1)
            strbuf_addbuf(&one, &buf);
        else if (hunk == RR_SIDE_2)
            strbuf_addbuf(&two, &buf);
    }
}
```

### 8.3 Resolution 재생

```c
// rerere.c:628-653
static int try_merge(struct index_state *istate,
                     const struct rerere_id *id, const char *path,
                     mmfile_t *cur, mmbuffer_t *result)
{
    // preimage와 postimage 로드
    read_mmfile(&base, rerere_path(id, "preimage"));
    read_mmfile(&other, rerere_path(id, "postimage"));

    // 3-way merge: preimage를 base로, postimage를 적용
    ret = ll_merge(result, path, &base, NULL, cur, "", &other, "", ...);

    return ret;
}
```

### 8.4 Rerere 워크플로우

```
1. 충돌 발생
   └─ preimage 저장 (.git/rr-cache/<id>/preimage)

2. 사용자가 충돌 해결

3. git add <file>
   └─ postimage 저장 (.git/rr-cache/<id>/postimage)
   └─ "Recorded resolution for '<path>'." 출력

4. 같은 충돌 재발생
   └─ Conflict ID 매칭
   └─ postimage 자동 적용
   └─ "Resolved '<path>' using previous resolution." 출력
```

---

## 9. 전체 흐름도

```
git merge <branch>
    │
    ▼
cmd_merge() [builtin/merge.c:1362]
    │
    ├─ 현재 HEAD 확인
    ├─ merge 대상 커밋 수집 (collect_parents)
    │
    ▼
Merge-base 계산
    │
    ├─ repo_get_merge_bases() [commit-reach.c]
    │   └─ paint_down_to_common()
    │       ├─ PARENT1/PARENT2 플래그 설정
    │       ├─ 우선순위 큐로 역순 탐색
    │       └─ 공통 조상 수집
    │
    ▼
Fast-Forward 확인
    │
    ├─ FF 가능 → checkout_fast_forward() → 완료
    │
    └─ FF 불가 → 실제 Merge 필요
           │
           ▼
    try_merge_strategy() [builtin/merge.c:788]
           │
           ├─ ort/recursive/subtree → C 구현 사용
           │   │
           │   ▼
           │ merge_ort_recursive() [merge-ort.c]
           │   │
           │   ├─ merge_start()
           │   │
           │   ├─ merge_ort_internal()
           │   │   │
           │   │   ├─ 여러 merge-base 재귀 처리
           │   │   │
           │   │   └─ merge_ort_nonrecursive_internal()
           │   │       │
           │   │       ├─ collect_merge_info()
           │   │       │   └─ 트리 탐색, 변경 수집
           │   │       │
           │   │       ├─ detect_and_process_renames()
           │   │       │   └─ 파일/디렉토리 rename 감지
           │   │       │
           │   │       └─ process_entries()
           │   │           │
           │   │           └─ process_entry() × N files
           │   │               │
           │   │               └─ handle_content_merge()
           │   │                   │
           │   │                   └─ merge_3way()
           │   │                       │
           │   │                       └─ ll_merge()
           │   │                           │
           │   │                           └─ xdl_merge()
           │   │                               │
           │   │                               ├─ xdl_do_diff() × 2
           │   │                               ├─ xdl_build_script()
           │   │                               └─ xdl_do_merge()
           │   │                                   │
           │   │                                   ├─ 충돌 감지
           │   │                                   └─ fill_conflict_hunk()
           │   │                                       └─ <<<<<<< 마커 생성
           │   │
           │   └─ merge_switch_to_result()
           │       └─ Working tree/Index 업데이트
           │
           └─ resolve/octopus → Shell 스크립트 사용
               └─ try_merge_command()
                   └─ git-merge-resolve.sh 또는
                      git-merge-octopus.sh
                   │
                   └─ git read-tree -m
                       └─ git merge-index -o git-merge-one-file -a
    │
    ▼
결과 처리
    │
    ├─ 충돌 있음
    │   ├─ suggest_conflicts()
    │   ├─ rerere 기록 (활성화된 경우)
    │   └─ 수동 해결 필요 → exit 1
    │
    └─ 충돌 없음
        ├─ prepare_to_commit()
        ├─ finish() → diffstat 출력
        └─ commit 생성 → exit 0
```

---

## 부록: 주요 함수 위치 참조

| 함수 | 파일:라인 | 역할 |
|------|-----------|------|
| `cmd_merge` | builtin/merge.c:1362 | Merge 명령어 진입점 |
| `try_merge_strategy` | builtin/merge.c:788 | 전략별 merge 실행 |
| `merge_incore_recursive` | merge-ort.c:5381 | 재귀적 in-core merge |
| `merge_ort_nonrecursive_internal` | merge-ort.c:5198 | Non-recursive merge |
| `collect_merge_info` | merge-ort.c:1686 | 트리 정보 수집 |
| `detect_and_process_renames` | merge-ort.c:3506 | Rename 처리 |
| `process_entries` | merge-ort.c:4450 | 항목별 처리 |
| `handle_content_merge` | merge-ort.c:2128 | 파일 내용 병합 |
| `merge_3way` | merge-ort.c:2056 | 3-way merge 호출 |
| `ll_merge` | merge-ll.c:389 | Low-level merge API |
| `ll_xdl_merge` | merge-ll.c:103 | XDiff 기반 merge |
| `paint_down_to_common` | commit-reach.c:53 | Merge-base 알고리즘 |
| `xdl_merge` | xdiff/xmerge.c:684 | XDiff merge 엔트리 |
| `xdl_do_merge` | xdiff/xmerge.c:505 | 실제 3-way merge |
| `fill_conflict_hunk` | xdiff/xmerge.c:196 | 충돌 마커 생성 |
| `handle_conflict` | rerere.c:339 | Rerere 충돌 파싱 |
| `try_merge` | rerere.c:628 | Rerere resolution 재생 |

---

*이 문서는 Git 소스코드 (commit e85ae279b0 기준)를 분석하여 작성되었습니다.*
