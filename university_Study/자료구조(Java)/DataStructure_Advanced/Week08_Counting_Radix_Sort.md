# Week08 계수 정렬과 기수 정렬

- **이어지는 수업 노트**: Week12·13 비교 정렬, Week14 시간 복잡도 정리, 자료구조 심화 Week03 해시 테이블
- **예제 언어**: Java
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 코딩테스트 문제는 표준 입력을 읽는 `Main` 클래스 형식

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 배경 | 비교만으로 정렬하면 `O(n log n)`보다 빨라질 수 없음 |
| 계수 정렬 | 값마다 개수를 세어 다시 써 내려감, `O(n + k)` |
| 기수 정렬 | 일의 자리 → 십의 자리 … 자리마다 안정 정렬 반복 |
| 코딩테스트 | 대량의 작은 수 정렬, 애너그램 판별, 최빈값 |

---

## 2. 비교 정렬의 한계

> **쉬운 정의:** 지금까지 배운 정렬은 모두 "두 값 중 누가 큰가"를 물어보며 정렬, 이 방법으로는 아무리 잘해도 `n log n`번 정도는 물어봐야 함

- **비교 정렬**: 두 원소의 비교 결과만으로 순서를 정하는 정렬 (선택·버블·삽입·퀵·합병·힙)
- 비교 정렬의 최악 시간 복잡도 하한: `Ω(n log n)` → 합병·힙 정렬이 이미 최선
- **비교 없는 정렬**: 값 자체를 배열 인덱스로 사용 → 값의 범위가 작거나 자릿수가 적으면 `O(n)`

---

## 3. 계수 정렬 — Space-Time Trade-off · Linear

**왜 필요한가**: 값의 범위가 작을 때 비교 정렬의 `O(n log n)` 한계 극복

### 3.1 개념과 구현

> **쉬운 정의:** 값마다 몇 번 나왔는지 표에 세어 두고, 작은 값부터 센 개수만큼 다시 써 내려가는 정렬

- **계수 정렬(Counting Sort)**: 값의 범위가 `0` ~ `k`일 때 크기 `k + 1`인 개수 배열로 정렬하는 방법

```java
// Counting Sort
public class Main {
    // 계수 정렬로 오름차순 출력
    public static void main(String[] args) {
        int[] a = {4, 2, 2, 8, 3, 3, 1};
        int n = 7, k = 8;
        int[] cnt = new int[9];   // 값 0~8의 개수
        // 값마다 개수 세기
        for (int i = 0; i < n; i++) cnt[a[i]]++;
        // 작은 값부터 개수만큼 출력
        for (int v = 0; v <= k; v++) {
            for (int c = 0; c < cnt[v]; c++) System.out.print(v + " ");
        }
        System.out.println();
    }
}
```

**예상 결과 (실행 전)**

```text
1 2 2 3 3 4 8 
```

| 값 `v` | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| `cnt[v]` | 0 | 1 | 2 | 2 | 1 | 0 | 0 | 0 | 1 |

**그 결과가 나온 이유**: 비교 없이 개수 배열을 한 번 훑음 → 세기 `O(n)` + 출력 `O(k)` = `O(n + k)`

**주의점**

- 값 범위 `k`가 크면(예: 0 ~ 10억) 개수 배열을 만들 수 없음 → `n`에 비해 `k`가 작을 때만 사용
- 음수는 인덱스가 될 수 없음 → 최솟값만큼 더해(offset) 0부터 시작하게 바꿈 (6.3 문제)

### 3.2 누적 합으로 만드는 안정 버전

> **쉬운 정의:** 개수를 앞에서부터 더해 두면 "값 v는 결과 배열의 몇 번째 칸까지 차지하는지"를 알 수 있음

- **안정 정렬(stable sort)**: 같은 값끼리 원래 순서가 유지되는 정렬
- 값만 출력하면 안정성이 필요 없지만, 레코드(학생의 점수·이름 등)를 정렬하거나 기수 정렬에 쓸 때는 필요

| 값 `v` | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| `cnt[v]` | 1 | 2 | 2 | 1 | 0 | 0 | 0 | 1 |
| 누적 합 | 1 | 3 | 5 | 6 | 6 | 6 | 6 | 7 |

- 누적 합 3 → 값 2는 결과의 `[1]`, `[2]` 칸 (`3 - 2` ~ `3 - 1`)
- 원래 배열을 **뒤에서부터** 보며 `--cnt[v]` 위치에 놓으면 같은 값의 순서가 유지됨 → 4장 코드의 `count_by_digit`

---

## 4. 기수 정렬 — Space-Time Trade-off · Linear

> **쉬운 정의:** 일의 자리 기준으로 한 번, 십의 자리 기준으로 한 번, 백의 자리 기준으로 한 번… 자리마다 안정 정렬을 반복하면 전체가 정렬되는 방법

**왜 필요한가**: 값의 범위가 커도 자릿수별 안정 정렬로 처리

- **기수 정렬(Radix Sort, LSD 방식)**: 가장 낮은 자리부터 높은 자리 순서로, 각 자리 숫자(0~9)를 키로 안정 계수 정렬을 반복하는 정렬

```java
// Radix Sort
public class Main {
    // exp 자리(1, 10, 100 …)의 숫자를 기준으로 안정 계수 정렬
    static void count_by_digit(int[] a, int n, int exp) {
        int[] out = new int[100];
        int[] cnt = new int[10];
        // 자리 숫자별 개수 세기
        // 각 자리 기준으로 안정 정렬 반복
        for (int i = 0; i < n; i++) cnt[(a[i] / exp) % 10]++;
        // 누적 합: 숫자 d가 끝나는 위치
        for (int d = 1; d < 10; d++) cnt[d] += cnt[d - 1];
        // 뒤에서부터 배치해야 같은 숫자끼리 원래 순서 유지 (안정)
        for (int i = n - 1; i >= 0; i--) out[--cnt[(a[i] / exp) % 10]] = a[i];
        for (int i = 0; i < n; i++) a[i] = out[i];
    }

    // 기수 정렬 과정을 자릿수별로 출력
    public static void main(String[] args) {
        int[] a = {170, 45, 75, 90, 802, 24, 2, 66};
        int n = 8, max = 802;
        // 가장 큰 수의 자릿수만큼 반복
        for (int exp = 1; max / exp > 0; exp *= 10) {
            count_by_digit(a, n, exp);
            for (int i = 0; i < n; i++) System.out.print(a[i] + " ");
            System.out.println();
        }
    }
}
```

**예상 결과 (실행 전)**

```text
170 90 802 2 24 45 75 66 
802 2 24 45 66 170 75 90 
2 24 45 66 75 90 170 802 
```

| 기준 자리 | 결과 | 보는 숫자 |
|---|---|---|
| 일의 자리 | `170 90 802 2 24 45 75 66` | 0 0 2 2 4 5 5 6 |
| 십의 자리 | `802 2 24 45 66 170 75 90` | 0 0 2 4 6 7 7 9 |
| 백의 자리 | `2 24 45 66 75 90 170 802` | 0 0 0 0 0 0 1 8 |

**그 결과가 나온 이유**

- 십의 자리에서 802와 2는 모두 0 → 안정 정렬이라 일의 자리 결과의 순서(802가 2보다 앞)를 그대로 유지
- 마지막 백의 자리에서 0인 수들(2 ~ 90)은 앞 단계에서 이미 아래 두 자리 순으로 정렬돼 있음

**주의점**

- 시간 복잡도 `O(d · (n + 10))`, `d` = 자릿수 → 자릿수가 고정이면 `O(n)`
- 자리별 정렬이 안정이 아니면 앞 단계의 결과가 깨짐 (확인 질문)
- 음수·실수는 그대로 쓸 수 없음, 보조 배열 `O(n)` 필요

---

## 5. 정렬 전체 비교

| 정렬 | 방식 | 평균 | 최악 | 추가 공간 | 안정 |
|---|---|---|---|---|---|
| 선택·버블·삽입 | 비교 | `O(n²)` | `O(n²)` | `O(1)` | 선택만 불안정 |
| 퀵 | 비교 | `O(n log n)` | `O(n²)` | 재귀 스택 | 불안정 |
| 합병 | 비교 | `O(n log n)` | `O(n log n)` | `O(n)` | 안정 |
| 힙 | 비교 | `O(n log n)` | `O(n log n)` | `O(1)` | 불안정 |
| **계수** | 개수 세기 | `O(n + k)` | `O(n + k)` | `O(k)` (안정 버전 `O(n + k)`) | 안정 버전 사용 시 안정 |
| **기수** | 자리별 계수 정렬 | `O(d·(n + 10))` | `O(d·(n + 10))` | `O(n + 10)` | 안정 |

- 비교 정렬 시간 복잡도 표: [Week14 4.3](../Week14_Search_Hashing_Complexity.md#43-탐색과-정렬의-시간-복잡도-정리)

---

## 6. 코딩테스트 문제

### 6.1 수 정렬하기 (많은 수, 작은 범위) — Space-Time Trade-off · Linear

**문제**: `N`개(최대 1,000만 개)의 자연수(10,000 이하)를 오름차순으로 한 줄에 하나씩 출력, 메모리 제한이 작음

**입력 예시** (`N` 다음에 한 줄에 하나씩)

```text
10
5
2
3
1
4
2
3
5
1
7
```

**예상 결과 (실행 전)**

```text
1
1
2
2
3
3
4
5
5
7
```

**풀이 아이디어**

- 1,000만 개를 `int[]`에 모두 저장하면 40MB → 값 범위가 10,000뿐이라 개수 배열(`int[10001]`)만 사용
- 입력·출력이 매우 많음 → `BufferedReader`, `StringBuilder`(또는 `BufferedWriter`) 필수

```java
// Counting Sort
import java.io.*;

public class Main {
    // 개수 배열로 많은 수를 정렬해 출력
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(br.readLine().trim());
        int[] cnt = new int[10001];
        // 값을 저장하지 않고 개수만 셈
        for (int i = 0; i < n; i++) cnt[Integer.parseInt(br.readLine().trim())]++;

        StringBuilder sb = new StringBuilder();
        // 작은 값부터 개수만큼 출력
        for (int v = 1; v <= 10000; v++) {
            for (int c = 0; c < cnt[v]; c++) sb.append(v).append('\n');
        }
        System.out.print(sb);
    }
}
```

**그 결과가 나온 이유**: `cnt[1] = 2`, `cnt[2] = 2`, `cnt[3] = 2`, `cnt[4] = 1`, `cnt[5] = 2`, `cnt[7] = 1` → 작은 값부터 개수만큼 출력

### 6.2 애너그램 판별 — Space-Time Trade-off · Linear

**문제**: 영어 소문자로 된 두 단어가 글자 구성이 같은지(순서만 바꾼 단어인지) 판별해 `YES`/`NO` 출력

**입력 예시**

```text
listen
silent
```

**예상 결과 (실행 전)**

```text
YES
```

**풀이 아이디어**

- 알파벳 26칸 개수 배열: 첫 단어는 `+1`, 둘째 단어는 `-1` → 모든 칸이 0이면 애너그램
- 두 단어를 정렬해 비교하는 `O(n log n)`보다 빠른 `O(n)`

```java
// Anagram Check
import java.io.*;

public class Main {
    // 글자별 개수로 애너그램 판별
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String a = br.readLine().trim();
        String b = br.readLine().trim();
        int[] cnt = new int[26];
        // 첫 단어 글자는 더하고, 둘째 단어 글자는 뺌
        for (char ch : a.toCharArray()) cnt[ch - 'a']++;
        for (char ch : b.toCharArray()) cnt[ch - 'a']--;

        boolean same = true;
        // 하나라도 0이 아니면 글자 구성이 다름
        for (int c : cnt) {
            if (c != 0) { same = false; break; }
        }
        System.out.println(same ? "YES" : "NO");
    }
}
```

**그 결과가 나온 이유**: `listen`과 `silent` 모두 `e i l n s t`가 1개씩 → 더하고 뺀 결과가 모두 0

### 6.3 최빈값 (음수 포함) — Space-Time Trade-off · Linear

**문제**: 정수 `N`개(-4,000 ~ 4,000) 중 가장 많이 나온 값, 여러 개면 가장 작은 값

**입력 예시**

```text
6
3 -1 2 -1 3 5
```

**예상 결과 (실행 전)**

```text
-1
```

**풀이 아이디어**

- 음수를 인덱스로 쓰기 위해 `값 + 4000`을 인덱스로 사용 (offset) → `int[8001]`
- 인덱스를 작은 쪽부터 보며 개수가 **더 클 때만** 갱신 → 같은 개수면 먼저 본 작은 값이 남음

```java
// Mode (Counting)
import java.io.*;
import java.util.*;

public class Main {
    // 개수 배열로 최빈값 계산
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(br.readLine().trim());
        StringTokenizer st = new StringTokenizer(br.readLine());
        int[] cnt = new int[8001];
        // -4000 ~ 4000 → 인덱스 0 ~ 8000
        for (int i = 0; i < n; i++) cnt[Integer.parseInt(st.nextToken()) + 4000]++;

        int best = 0;
        // 작은 값부터: 개수가 더 많을 때만 갱신 (같으면 작은 값 유지)
        for (int i = 1; i <= 8000; i++) {
            // 개수가 더 많은 값으로 교체
            if (cnt[i] > cnt[best]) best = i;
        }
        System.out.println(best - 4000);
    }
}
```

**그 결과가 나온 이유**: -1과 3이 2번씩으로 가장 많음 → 인덱스가 작은 -1(인덱스 3999)을 먼저 만나고, 3(인덱스 4003)은 개수가 같아 갱신하지 않음

**주의점**: 값 범위가 넓으면(예: ±10억) 배열 대신 `HashMap<Integer, Integer>`로 개수 세기 ([심화 Week03](Week03_Hash_Table.md))

---

## 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 비교 정렬 하한 | `Ω(n log n)`, 더 빠르려면 값 자체를 인덱스로 |
| 계수 정렬 | 개수 배열, `O(n + k)`, `k`가 작을 때만 |
| 안정 버전 | 누적 합 + 뒤에서부터 배치 |
| 기수 정렬 | 낮은 자리부터 자리별 안정 정렬, `O(d·n)` |
| 음수 | offset을 더해 인덱스로 변환 |
| 코딩테스트 | 값 범위 작음 + 개수 많음 → 개수 배열 먼저 떠올리기 |

---

## 확인 질문

`{12, 11}`을 기수 정렬할 때, 자리별 정렬이 안정 정렬이 **아니면** 어떤 잘못된 결과가 나올 수 있는지?

<details>
<summary>정답 보기</summary>

- 일의 자리 정렬 후 `11 12` (1 < 2)
- 십의 자리는 둘 다 1 → 안정 정렬이면 `11 12` 순서 유지, 불안정 정렬이면 `12 11`로 뒤바뀔 수 있음
- 낮은 자리에서 맞춰 둔 순서를 다음 자리 정렬이 보존해야 하므로 기수 정렬은 반드시 안정 정렬을 사용

</details>

---

- **이전**: [Week07 · 위상 정렬과 투 포인터](Week07_Topological_Sort_Two_Pointers.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](../Week01~14.md)
