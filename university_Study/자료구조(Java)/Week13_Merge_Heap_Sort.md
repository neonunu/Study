# 13주차: 정렬 알고리즘 (버블·삽입·퀵·합병·힙)

- **이전**: [Week12 · 정렬 1: 버블·삽입·퀵](Week12_Bubble_Insertion_Quick_Sort.md)
- **다음**: [Week14 · 탐색과 해싱, 성능 분석](Week14_Search_Hashing_Complexity.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](Week01~14.md)

## 1. 개요 (p.1)

> **쉬운 정의:** 데이터를 기준 값(key) 순서대로 줄 세우는 일

- 오름차순: key가 커지는 순서, 내림차순: key가 작아지는 순서
- 이번 주 중심: 합병 정렬, 힙 정렬 (PDF 목차의 파란색 강조 항목)
- 버블·삽입·퀵은 앞선 내용의 복습 성격

---

## 2. 버블 정렬 (p.2~3) — Brute Force · Linear

> **쉬운 정의:** 이웃한 두 값을 비교해 순서가 틀리면 맞바꾸고, 한 바퀴마다 가장 큰 값을 맨 뒤로 보내는 정렬

- 코드·`flag` 개선·추적 표: [Week12 3장 버블 정렬](Week12_Bubble_Insertion_Quick_Sort.md#3-버블-정렬-bubble-sort--brute-force--linear)
- 13주차 추가 확인: `{1,2,3,4,5,7,6}`은 flag 버전에서 2 pass 만에 종료 (실행 확인)

---

## 3. 삽입 정렬 (p.4) — Decrease and Conquer · Linear

> **쉬운 정의:** 앞쪽은 이미 정렬돼 있다고 보고, 다음 값을 알맞은 자리에 끼워 넣는 정렬

- 코드·추적 표·문자열 버전: [Week12 4장 삽입 정렬](Week12_Bubble_Insertion_Quick_Sort.md#4-삽입-정렬-insertion-sort--decrease-and-conquer--linear)
- **주의 (PDF 코드)**: 슬라이드는 `a[j] > idata && j >= 0` 순서, `j`가 -1일 때 `a[-1]`을 먼저 읽는 문제 → `j >= 0 && a[j] > idata` 순서 권장 (Week12 코드가 수정본)

---

## 4. 퀵 정렬 (p.5~7) — Divide and Conquer · Linear

> **쉬운 정의:** 기준값(pivot)보다 작은 쪽과 큰 쪽으로 나눈 뒤, 각 쪽에 같은 방법을 반복(재귀)하는 정렬

- pivot = `a[left]`, `i`는 오른쪽으로 가며 pivot보다 큰 값, `j`는 왼쪽으로 가며 pivot보다 작은 값 탐색
- 탐색이 엇갈리면 `a[j]`와 `a[left]` 교환 → **`j`가 pivot의 최종 위치**
- 코드·첫 분할 추적(`11 16 5 10 25 7 30 17`)·재귀 호출 구조·최악의 경우: [Week12 5장 퀵 정렬](Week12_Bubble_Insertion_Quick_Sort.md#5-퀵-정렬-quick-sort--divide-and-conquer--linear)
- PDF 코드는 `j` 쪽 탐색에 `j > left` 조건이 없음 → `a[left]`가 pivot 자신이라 `j`는 `left`에서 멈추므로 결과는 같음

---

## 5. 합병 정렬 (p.8~14) — Divide and Conquer · Linear

> **쉬운 정의:** 반으로 쪼개 각각 정렬한 뒤, 정렬된 두 묶음을 앞에서부터 비교하며 하나로 합치는 정렬

**왜 필요한가**: 최악에도 `O(n log n)` 보장

- **분할정복(divide and conquer)**: 문제를 2개로 나눠 각각 해결한 뒤 결과를 합쳐 원래 문제를 해결, 재귀로 구현 (PDF: John von Neumann이 제안)
- 흐름: 분할 → 정복(부분 문제 해결) → 합병

```mermaid
flowchart TD
  A["38 30 12 20 25 63 15 52"] -->|분할| B["38 30 12 20"]
  A -->|분할| C["25 63 15 52"]
  B -->|분할| B1["38 30"]
  B -->|분할| B2["12 20"]
  C -->|분할| C1["25 63"]
  C -->|분할| C2["15 52"]
  B1 -->|합병| B3["30 38"]
  B2 -->|합병| B4["12 20"]
  C1 -->|합병| C3["25 63"]
  C2 -->|합병| C4["15 52"]
  B3 --> B5["12 20 30 38"]
  B4 --> B5
  C3 --> C5["15 25 52 63"]
  C4 --> C5
  B5 --> D["12 15 20 25 30 38 52 63"]
  C5 --> D
```

- 1개 단위까지의 분할 단계는 생략

### 5-1. merge: 정렬된 두 구간 합치기 (p.10~11)

- 구간 `[left..mid]`(g1), `[mid+1..right]`(g2)가 각각 정렬된 상태
- 인덱스: g1 현재 위치 `i`, g2 현재 위치 `j`, 결과 위치 `k` (초기값 `i=left`, `j=mid+1`, `k=left`)
- `a[i] < a[j]`이면 `tlist[k]=a[i]`, 아니면 `tlist[k]=a[j]`, 해당 인덱스와 `k` 증가
- 한 구간을 다 처리하면 나머지 구간을 그대로 복사
- 마지막에 `tlist`를 `a[left..right]`로 복사

```java
// Merge Sort
// 정렬된 두 구간을 하나로 합병
static void merge(int[] a, int left, int mid, int right) {
    int i = left, j = mid + 1, k = left, h;
    int[] tlist = new int[MAX_SIZE];                            // 합병 결과를 담는 보조 배열
    // 두 구간에 값이 남아 있는 동안 작은 값부터 저장
    while (i <= mid && j <= right) {
        if (a[i] < a[j]) tlist[k++] = a[i++];
        else             tlist[k++] = a[j++];
    }
    if (i == mid + 1) while (j <= right) tlist[k++] = a[j++];   // 왼쪽 소진 → 오른쪽 나머지 복사
    else              while (i <= mid)   tlist[k++] = a[i++];   // 오른쪽 소진 → 왼쪽 나머지 복사
    for (h = left; h <= right; h++) a[h] = tlist[h];            // 결과를 원래 배열로 복사
}

// 반으로 나눠 각각 정렬한 뒤 합병
static void merge_sort(int[] a, int left, int right) {
    int mid;
    // 값이 2개 이상일 때만 분할
    if (left < right) {
        mid = (left + right) / 2;
        merge_sort(a, left, mid);
        merge_sort(a, mid + 1, right);
        merge(a, left, mid, right);
    }
}
```

**합병 과정** `merge(a, 0, 4, 9)`, 입력 `a = 10 20 30 40 50 | 15 17 33 35 37`

| k | i | j | 비교 | tlist[k] | 선택 후 |
|---|---|---|---|---|---|
| 0 | 0 | 5 | 10 < 15 | 10 | i=1 |
| 1 | 1 | 5 | 20 > 15 | 15 | j=6 |
| 2 | 1 | 6 | 20 > 17 | 17 | j=7 |
| 3 | 1 | 7 | 20 < 33 | 20 | i=2 |
| 4 | 2 | 7 | 30 < 33 | 30 | i=3 |
| 5 | 3 | 7 | 40 > 33 | 33 | j=8 |
| 6 | 3 | 8 | 40 > 35 | 35 | j=9 |
| 7 | 3 | 9 | 40 > 37 | 37 | j=10 (오른쪽 소진) |
| 8 | 3 | 10 | 나머지 복사 | 40 | i=4 |
| 9 | 4 | 10 | 나머지 복사 | 50 | i=5 |

- **결과**: `10 15 17 20 30 33 35 37 40 50`

### 5-2. two_one: 합병의 활용 (p.13~16)

> **쉬운 정의:** 이미 정렬된 두 리스트를 하나의 정렬된 리스트로 합치는 함수

- 두 리스트 `a1`, `a2`와 결과 `a`, 인덱스 `i`, `j`, `k` (초기값 모두 0)
- `a1[i] < a2[j]`이면 `a[k] = a1[i]`, 아니면 `a[k] = a2[j]`
- 한 리스트가 소진되면 나머지를 복사, 반환값 `k` = 합쳐진 데이터 수
- merge와의 차이: 별도 배열 `a`에 바로 합침 (구간 인덱스 대신 배열 두 개와 개수 `n1`, `n2` 사용)

```java
// Merge Two Sorted Arrays
// 정렬된 a1, a2를 하나의 정렬된 a로 합치고 개수를 반환
static int two_one(int[] a1, int[] a2, int[] a, int n1, int n2) {
    int i = 0, j = 0, k = 0;
    // 두 배열에 값이 남아 있는 동안 작은 값부터 저장
    while (i < n1 && j < n2) {
        if (a1[i] < a2[j]) a[k++] = a1[i++];
        else               a[k++] = a2[j++];
    }
    // 남은 쪽 값을 그대로 복사
    if (i == n1) while (j < n2) a[k++] = a2[j++];
    else         while (i < n1) a[k++] = a1[i++];
    return k;
}
```

**확인 문제 (p.15)**: `a1 = {10,15,22,25,33}`, `a2 = {20,30,40,50,60,70,80}`, `two_one(a1, a2, a, 5, 7)`의 while 종료 후 `i, j, k`는?

| k | i | j | 비교 | a[k] | 선택 후 |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 10 < 20 | 10 | i=1 |
| 1 | 1 | 0 | 15 < 20 | 15 | i=2 |
| 2 | 2 | 0 | 22 > 20 | 20 | j=1 |
| 3 | 2 | 1 | 22 < 30 | 22 | i=3 |
| 4 | 3 | 1 | 25 < 30 | 25 | i=4 |
| 5 | 4 | 1 | 33 > 30 | 30 | j=2 |
| 6 | 4 | 2 | 33 < 40 | 33 | i=5 (`i == n1`, while 종료) |

- **답**: `i = 5, j = 2, k = 7` (실행 확인)
- while 밖에서 `a2`의 나머지 40~80을 복사해 최종 `k = 12`

**실습 (p.16)**: `two_one`을 3번 호출해 정렬된 4개 리스트 합병

| 호출 | 입력 | 결과 |
|---|---|---|
| 1 | `list1` + `list2` | `tlist1` |
| 2 | `list3` + `list4` | `tlist2` |
| 3 | `tlist1` + `tlist2` | `list` (최종) |

**주의점**: 보조 배열 `O(n)` 필요

---

## 6. 힙 정렬 (p.17~27) — Transform and Conquer · Hierarchical

> **쉬운 정의:** 가장 큰 값이 항상 맨 위(루트)에 오는 트리(최대 힙)에서 가장 큰 값을 하나씩 꺼내 뒤쪽부터 채우는 정렬

**왜 필요한가**: 최악 `O(n log n)`을 추가 배열 없이 처리

- 힙에서는 루트가 가장 큰 원소이고, 삭제하면 항상 루트를 반환
- **최대 힙** + 원소 수만큼 삭제 → 오름차순, **최소 힙** + 원소 수만큼 삭제 → 내림차순
- 배열 표현 (인덱스 0부터): 왼쪽 자식 `2i+1`, 오른쪽 자식 `2i+2`, 부모 `(i-1)/2`

예시 `{69,10,30,2,16,8,31,22}`를 buildHeap으로 구성한 최대 힙 (괄호는 배열 인덱스)

```mermaid
flowchart TD
  N0["69 (0)"] --> N1["22 (1)"]
  N0 --> N2["31 (2)"]
  N1 --> N3["16 (3)"]
  N1 --> N4["10 (4)"]
  N2 --> N5["8 (5)"]
  N2 --> N6["30 (6)"]
  N3 --> N7["2 (7)"]
```

### 6-1. 구성 요소

- **buildHeap (insert, up-heap)**: 새 값을 배열 끝에 넣고 부모와 비교해 큰 값이면 위로 교환 반복 (`parent = (current-1)/2`)
- **maxHeapify (down-heap)**: 현재 노드, 왼쪽 자식, 오른쪽 자식 중 가장 큰 값을 찾아 현재 노드가 아니면 교환하고, 내려간 자리에서 재귀
- **deleteMax**: 루트(최댓값) 저장 → 마지막 노드를 루트로 이동 → `heap_size` 1 감소 → `maxHeapify(a, 0)` → 최댓값 반환

### 6-2. 정렬 절차 (heapSorta)

1. `k = 0 ~ n-1`에서 `buildHeap(a, k)` 반복: 데이터를 하나씩 insert해 최대 힙 구성
2. `k = n-1 ~ 1`에서 `cmax = deleteMax(a)`, `a[k] = cmax` 반복: 삭제로 비워진 힙 바로 뒤 자리에 최댓값 저장

```java
// Heap Sort
// i를 루트로 하는 서브트리를 최대 힙으로 복구 (down-heap)
static void maxHeapify(int[] a, int i) {
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;
    // 두 자식 중 더 큰 값의 위치 선택
    if (left < heap_size && a[left] > a[largest]) largest = left;
    if (right < heap_size && a[right] > a[largest]) largest = right;
    // 자식이 더 크면 교환 후 아래로 계속
    if (largest != i) {
        swap(a, i, largest);
        maxHeapify(a, largest);    // 내려간 자리에서 다시 힙 조건 복구
    }
}

// 힙을 구성한 뒤 최댓값을 꺼내 뒤쪽부터 채우는 정렬
static void heapSorta(int[] a, int n) {
    int k, cmax;
    // 앞에서부터 원소를 추가하며 힙 구성
    for (k = 0; k < n; k++) buildHeap(a, k);
    // 최댓값을 꺼내 뒤에서부터 배치
    for (k = n - 1; k > 0; k--) {
        cmax = deleteMax(a);
        a[k] = cmax;
    }
}
```

### 6-3. 단계별 결과 (p.19~27, **굵은 글씨**: 정렬이 확정된 구간)

| 단계 | 꺼낸 값 | [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] |
|---|---|---|---|---|---|---|---|---|---|
| 최대 힙 구성 | - | 69 | 22 | 31 | 16 | 10 | 8 | 30 | 2 |
| 삭제 1회 | 69 | 31 | 22 | 30 | 16 | 10 | 8 | 2 | **69** |
| 삭제 2회 | 31 | 30 | 22 | 8 | 16 | 10 | 2 | **31** | **69** |
| 삭제 3회 | 30 | 22 | 16 | 8 | 2 | 10 | **30** | **31** | **69** |
| 삭제 4회 | 22 | 16 | 10 | 8 | 2 | **22** | **30** | **31** | **69** |
| 삭제 5회 | 16 | 10 | 2 | 8 | **16** | **22** | **30** | **31** | **69** |
| 삭제 6회 | 10 | 8 | 2 | **10** | **16** | **22** | **30** | **31** | **69** |
| 삭제 7회 | 8 | 2 | **8** | **10** | **16** | **22** | **30** | **31** | **69** |
| 최종 | - | 2 | 8 | 10 | 16 | 22 | 30 | 31 | 69 |

- 위 결과는 실습 파일을 채워 실행한 출력과 PDF 마지막 장의 콘솔 출력이 일치

---

## 7. 정렬 비교

| 정렬 | 핵심 방식 | 평균 시간 | 최악 시간 | 추가 메모리 | 안정성 |
|---|---|---|---|---|---|
| 버블 | 이웃 교환 | O(n²) | O(n²) (flag 사용 시 최선 O(n)) | O(1) | 안정 |
| 삽입 | 정렬 구간에 삽입 | O(n²) | O(n²) (최선 O(n)) | O(1) | 안정 |
| 퀵 | pivot 분할 + 재귀 | O(n log n) | O(n²) | 재귀 스택 | 불안정 |
| 합병 | 분할정복 + 합병 | O(n log n) | O(n log n) | O(n) (보조 배열) | 안정 |
| 힙 | 최대 힙 + 삭제 반복 | O(n log n) | O(n log n) | O(1) | 불안정 |

### Java 표준 라이브러리 `Arrays.sort`

> **쉬운 정의:** 정렬 함수를 직접 만들지 않고, "두 값 중 누가 앞인지"를 알려 주는 `Comparator`만 작성해 넘기는 Java 기본 정렬 메서드

```java
import java.util.Arrays;
import java.util.Comparator;

public class Main {
    // Comparator로 배열을 오름차순 정렬
    public static void main(String[] args) {
        // 오름차순 비교: 음수면 x가 앞, 양수면 y가 앞, 0이면 같음
        Comparator<Integer> cmp_asc = (x, y) -> Integer.compare(x, y);

        Integer[] a = {38, 30, 12, 20, 25, 63, 15, 52};  // Comparator는 객체 배열에 사용
        Arrays.sort(a, cmp_asc);
        // 정렬 결과 출력
        for (int x : a) System.out.print(x + " ");
    }
}
```

**예상 결과 (실행 전)**: `12 15 20 25 30 38 52 63`

**그 결과가 나온 이유**: `Arrays.sort`가 정렬 과정에서 두 원소를 `cmp_asc`에 넘기고, 반환값의 부호로 순서를 결정

**주의점**

- `return x - y;`는 간단하지만 값이 매우 크거나 작으면 정수 오버플로로 부호가 뒤집힐 수 있음 → 위처럼 `Integer.compare` 사용
- 객체 배열의 `Arrays.sort`는 안정 정렬(TimSort), `int[]` 같은 기본형 배열의 `Arrays.sort`는 안정성을 따지지 않는 퀵 정렬 계열
- 내림차순: 비교 순서를 반대로 (`Integer.compare(y, x)`) 또는 `Comparator.reverseOrder()`

---

- **이전**: [Week12 · 정렬 1: 버블·삽입·퀵](Week12_Bubble_Insertion_Quick_Sort.md)
- **다음**: [Week14 · 탐색과 해싱, 성능 분석](Week14_Search_Hashing_Complexity.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](Week01~14.md)
