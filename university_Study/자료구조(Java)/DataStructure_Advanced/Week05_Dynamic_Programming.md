# Week05 동적 계획법 (DP)

- **이어지는 수업 노트**: Week03 분할정복·그리디 거스름돈, Week04 피보나치 메모이제이션, Week06 이진 탐색
- **예제 언어**: Java
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 코딩테스트 문제는 표준 입력을 읽는 `Main` 클래스 형식

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 개념 | 작은 문제의 답을 표에 저장해 다시 계산하지 않음 |
| 조건 | 겹치는 부분 문제, 최적 부분 구조 |
| 방식 | 메모이제이션(위 → 아래), 타뷸레이션(아래 → 위) |
| 예제 | 계단 오르기, 0/1 배낭 |
| 코딩테스트 | 1로 만들기, 가장 긴 증가하는 부분 수열, 동전 최소 개수 |

---

## 2. 동적 계획법이란

> **쉬운 정의:** 큰 문제를 작은 문제로 나눠 풀되, 한 번 구한 작은 문제의 답은 표에 적어 두고 다시 필요하면 표에서 꺼내 쓰는 방법

**왜 필요한가**: 겹치는 부분 문제를 한 번만 계산해 중복 제거

- **동적 계획법(Dynamic Programming)**: 부분 문제의 답을 저장해 같은 계산을 반복하지 않는 문제 해결 기법
- **겹치는 부분 문제**: 같은 작은 문제가 여러 번 등장 (예: 피보나치 `f(5)`를 구할 때 `f(3)`이 2번 필요)
- **최적 부분 구조**: 큰 문제의 최적해가 작은 문제의 최적해로 만들어짐

| 방식 | 진행 방향 | 구현 | 장점 | 주의 |
|---|---|---|---|---|
| **메모이제이션** (top-down) | 큰 문제 → 작은 문제 | 재귀 + 저장 배열 | 점화식을 그대로 코드로 옮김 | 재귀가 깊으면 스택 넘침 |
| **타뷸레이션** (bottom-up) | 작은 문제 → 큰 문제 | 반복문 + 표 | 재귀 없음, 보통 더 빠름 | 계산 순서를 직접 정해야 함 |

- 피보나치 메모이제이션 코드와 호출 횟수 비교: [Week04 5장](../Week04_Recursion.md#5-피보나치-수열--divide-and-conquer)

### 2.1 다른 설계 기법과 비교

| 기법 | 부분 문제 | 선택 방식 | 예 |
|---|---|---|---|
| 분할정복 | 서로 겹치지 않음 | - | 합병 정렬, 이진 탐색 |
| 그리디 | 하나만 남김 | 지금 가장 좋아 보이는 것 하나 | 거스름돈(500·100·50·10원), Kruskal |
| 동적 계획법 | 겹침 → 저장 | 가능한 경우를 모두 비교 | 배낭, LIS, 임의의 동전 체계 |

---

## 3. DP 문제 푸는 순서

1. **상태 정의**: `dp[i]`가 무엇을 뜻하는지 한 문장으로 정함
2. **점화식**: `dp[i]`를 더 작은 `dp` 값으로 표현
3. **초기값**: 점화식으로 구할 수 없는 가장 작은 경우
4. **계산 순서**: 필요한 값이 먼저 채워지도록 반복 방향 결정
5. **답의 위치**: `dp[n]`인지, `dp` 전체의 최댓값인지 확인

- 1번이 가장 어려움 → "i번째까지 봤을 때", "i로 끝나는", "합이 i일 때"처럼 문제의 질문을 그대로 상태로 옮기면 출발이 쉬움

---

## 4. 예제 1: 계단 오르기 — Dynamic Programming · Linear

> **쉬운 정의:** 한 번에 1칸 또는 2칸 오를 수 있을 때, `n`칸 계단 꼭대기까지 오르는 방법의 수

- **상태**: `dp[i]` = `i`번째 칸에 도착하는 방법의 수
- **점화식**: `dp[i] = dp[i-1] + dp[i-2]` (마지막 걸음이 1칸이거나 2칸)
- **초기값**: `dp[1] = 1`, `dp[2] = 2` (`1+1`, `2`)

```java
// Climbing Stairs (DP)
public class Main {
    // 계단 n칸을 오르는 방법의 수 출력
    public static void main(String[] args) {
        int n = 5;
        int[] dp = new int[50];
        dp[1] = 1;
        dp[2] = 2;
        // 작은 칸부터 차례로 채움
        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }
        System.out.println(dp[n]);
    }
}
```

**예상 결과 (실행 전)**: `8`

| `i` | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| `dp[i]` | 1 | 2 | 3 | 5 | 8 |

**그 결과가 나온 이유**: 5번째 칸 = 4번째 칸에서 1칸 오르기(5가지) + 3번째 칸에서 2칸 오르기(3가지)

**주의점**

- 값이 피보나치처럼 빠르게 커짐 → `n`이 크면 `long long` 또는 문제가 요구하는 나머지 연산(`% 1000000007` 등) 사용
- 같은 점화식을 재귀로만 쓰면 `O(2ⁿ)`, 표를 채우면 `O(n)`

---

## 5. 예제 2: 0/1 배낭 — Dynamic Programming · Linear

> **쉬운 정의:** 무게 제한이 있는 가방에 물건마다 "넣는다 / 안 넣는다"(쪼갤 수 없음)를 골라 가치 합을 최대로 만드는 문제

| 물건 | A | B | C | D |
|---|---|---|---|---|
| 무게 | 2 | 3 | 4 | 5 |
| 가치 | 3 | 4 | 5 | 6 |

- 가방 무게 한도 `W = 5`
- **상태**: `dp[w]` = 무게 한도가 `w`일 때 얻을 수 있는 최대 가치
- **점화식**: 물건 `(wt, val)`마다 `dp[w] = max(dp[w], dp[w - wt] + val)` (안 넣기 vs 넣기)
- **계산 순서**: `w`를 **큰 쪽에서 작은 쪽으로** → 같은 물건을 두 번 넣지 않음

```java
// 0/1 Knapsack (DP)
public class Main {
    // 0/1 배낭의 최대 가치 출력
    public static void main(String[] args) {
        int[] wt = {2, 3, 4, 5};
        int[] val = {3, 4, 5, 6};
        int n = 4, W = 5;
        int[] dp = new int[6];
        // 물건을 하나씩 추가하며 표 갱신
        for (int i = 0; i < n; i++) {
            // 큰 무게부터 거꾸로: 이번 물건은 한 번만 사용
            for (int w = W; w >= wt[i]; w--) {
                // 이번 물건을 넣는 쪽이 더 크면 갱신
                if (dp[w - wt[i]] + val[i] > dp[w]) dp[w] = dp[w - wt[i]] + val[i];
            }
        }
        System.out.println(dp[W]);
    }
}
```

**예상 결과 (실행 전)**: `7`

| 추가한 물건 | `dp[0]` | `dp[1]` | `dp[2]` | `dp[3]` | `dp[4]` | `dp[5]` |
|---|---|---|---|---|---|---|
| 시작 | 0 | 0 | 0 | 0 | 0 | 0 |
| A (2, 3) | 0 | 0 | 3 | 3 | 3 | 3 |
| B (3, 4) | 0 | 0 | 3 | 4 | 4 | **7** |
| C (4, 5) | 0 | 0 | 3 | 4 | 5 | 7 |
| D (5, 6) | 0 | 0 | 3 | 4 | 5 | 7 |

**그 결과가 나온 이유**

- B를 넣을 때 `dp[5] = dp[5 - 3] + 4 = 3 + 4 = 7` → A + B (무게 5, 가치 7)
- C(5)나 D(6) 하나만 넣는 것보다 A + B가 더 큼

**주의점**

- 그리디(가치 ÷ 무게가 큰 순서)는 0/1 배낭에서 최적을 보장하지 않음 → 물건을 쪼갤 수 있는 "분할 배낭"에서만 그리디가 정답
- `dp[n][W]` 2차원 표로도 같은 답, 위 코드는 한 줄만 재사용해 공간 `O(W)`

---

## 6. 코딩테스트 문제

### 6.1 1로 만들기 — Dynamic Programming · Linear

**문제**: 정수 `N`(1 ≤ N ≤ 1,000,000)에 아래 연산을 써서 1을 만들 때 최소 연산 횟수

- 3으로 나누어떨어지면 3으로 나누기
- 2로 나누어떨어지면 2로 나누기
- 1 빼기

**입력 예시**

```text
10
```

**예상 결과 (실행 전)**

```text
3
```

**풀이 아이디어**

- **상태**: `dp[i]` = `i`를 1로 만드는 최소 연산 횟수, `dp[1] = 0`
- **점화식**: `dp[i] = min(dp[i-1], dp[i/2], dp[i/3]) + 1` (나누어떨어질 때만 `i/2`, `i/3` 후보)
- "3으로 먼저 나누기" 그리디는 `10 → 5 → 4 → 2 → 1`(4번)으로 오답

```java
// Make One (DP)
import java.io.*;

public class Main {
    // n을 1로 만드는 최소 연산 횟수 출력
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(br.readLine().trim());
        int[] dp = new int[n + 1];   // dp[1] = 0
        // 1 빼기를 기본값으로 두고 나누기 결과와 비교
        for (int i = 2; i <= n; i++) {
            dp[i] = dp[i - 1] + 1;
            // 2로 나누는 경로가 더 짧으면 선택
            if (i % 2 == 0) dp[i] = Math.min(dp[i], dp[i / 2] + 1);
            // 3으로 나누는 경로가 더 짧으면 선택
            if (i % 3 == 0) dp[i] = Math.min(dp[i], dp[i / 3] + 1);
        }
        System.out.println(dp[n]);
    }
}
```

**그 결과가 나온 이유**: `dp[9] = 2` (`9 → 3 → 1`), `dp[10] = dp[9] + 1 = 3` (`10 → 9 → 3 → 1`)

### 6.2 가장 긴 증가하는 부분 수열 (LIS) — Dynamic Programming · Linear

**문제**: 수열에서 순서를 유지한 채 몇 개를 골라, 값이 계속 커지는 부분 수열 중 가장 긴 것의 길이

**입력 예시**

```text
6
10 20 10 30 20 50
```

**예상 결과 (실행 전)**

```text
4
```

**풀이 아이디어**

- **상태**: `dp[i]` = `a[i]`로 **끝나는** 가장 긴 증가 부분 수열의 길이
- **점화식**: `j < i`이고 `a[j] < a[i]`인 모든 `j`에 대해 `dp[i] = max(dp[j]) + 1`
- **답의 위치**: `dp[n]`이 아니라 `dp` 전체의 최댓값

```java
// Longest Increasing Subsequence (DP)
import java.io.*;
import java.util.*;

public class Main {
    // 가장 긴 증가하는 부분 수열의 길이 출력
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(br.readLine().trim());
        StringTokenizer st = new StringTokenizer(br.readLine());
        int[] a = new int[n];
        for (int i = 0; i < n; i++) a[i] = Integer.parseInt(st.nextToken());

        int[] dp = new int[n];
        int best = 0;
        // a[i]로 끝나는 수열: 앞쪽의 더 작은 값 뒤에 이어 붙임
        for (int i = 0; i < n; i++) {
            dp[i] = 1;
            // i 앞의 원소를 모두 확인
            for (int j = 0; j < i; j++) {
                if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
            }
            best = Math.max(best, dp[i]);
        }
        System.out.println(best);
    }
}
```

| `i` | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| `a[i]` | 10 | 20 | 10 | 30 | 20 | 50 |
| `dp[i]` | 1 | 2 | 1 | 3 | 2 | **4** |

**그 결과가 나온 이유**: 50은 30(`dp = 3`, `10 20 30`) 뒤에 붙어 `10 20 30 50` → 길이 4

**주의점**: 이 방법은 `O(n²)` → `n`이 10만 이상이면 이진 탐색(`lower_bound`, [Week06](../Week06_Binary_Search_Complexity.md))을 쓰는 `O(n log n)` 방법 필요

### 6.3 동전 최소 개수 — Dynamic Programming · Linear

**문제**: 동전 종류 `n`개(각각 무제한 사용)로 금액 `K`를 만드는 최소 동전 수, 만들 수 없으면 `-1`

**입력 예시**

```text
3 6
1 3 4
```

**예상 결과 (실행 전)**

```text
2
```

**풀이 아이디어**

- **상태**: `dp[a]` = 금액 `a`를 만드는 최소 동전 수, `dp[0] = 0`, 나머지는 "아직 못 만듦"(큰 값)
- **점화식**: 동전 `c`마다 `dp[a] = min(dp[a], dp[a - c] + 1)`
- 0/1 배낭과 달리 같은 동전을 여러 번 써도 됨 → 금액을 **작은 쪽부터** 채움

```java
// Coin Change (DP)
import java.io.*;
import java.util.*;

public class Main {
    // 금액 k를 만드는 최소 동전 수 출력
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        int n = Integer.parseInt(st.nextToken());
        int k = Integer.parseInt(st.nextToken());
        st = new StringTokenizer(br.readLine());
        int[] coins = new int[n];
        for (int i = 0; i < n; i++) coins[i] = Integer.parseInt(st.nextToken());

        final int INF = 1_000_000_000;
        int[] dp = new int[k + 1];
        Arrays.fill(dp, INF);
        dp[0] = 0;
        // 작은 금액부터: 마지막에 쓴 동전 c를 하나씩 시도
        for (int a = 1; a <= k; a++) {
            // 동전 종류를 하나씩 시도
            for (int c : coins) {
                if (c <= a && dp[a - c] != INF) dp[a] = Math.min(dp[a], dp[a - c] + 1);
            }
        }
        System.out.println(dp[k] == INF ? -1 : dp[k]);
    }
}
```

| 금액 `a` | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| `dp[a]` | 0 | 1 | 2 | 1 | 1 | 2 | **2** |

**그 결과가 나온 이유**: `dp[6] = dp[6 - 3] + 1 = 2` (3 + 3), 그리디는 `4 + 1 + 1` = 3개 ([Week03 6장](../Week03_Greedy_Backtracking.md#6-그리디-거스름돈--greedy-method--linear)의 반례)

---

## 7. 코딩테스트 DP 체크리스트

- Java `int[]`는 0으로 초기화 → "아직 못 만듦"이 필요하면 `Arrays.fill(dp, INF)`
- `INF`를 `Integer.MAX_VALUE`로 두고 `+ 1`하면 음수로 넘침 → `1_000_000_000` 같은 충분히 큰 값 사용
- 경우의 수 문제는 값이 금방 커짐 → `long` 또는 `% 1_000_000_007`
- 재귀 메모이제이션은 깊이가 수만 이상이면 `StackOverflowError` → 반복문(타뷸레이션)으로 변경
- 배열 크기는 `n + 1`로 잡아 `dp[n]`까지 인덱스 사용

---

## 8. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 개념 | 겹치는 부분 문제의 답을 저장, 지수 시간 → 다항 시간 |
| 푸는 순서 | 상태 → 점화식 → 초기값 → 계산 순서 → 답의 위치 |
| 0/1 배낭 | 한 번만 사용 → 무게를 큰 쪽부터 |
| 동전(무제한) | 여러 번 사용 → 금액을 작은 쪽부터 |
| LIS | "i로 끝나는" 상태, 답은 `dp` 최댓값 |
| 그리디와 차이 | 그리디는 한 가지만 선택, DP는 모든 후보 비교 |

---

## 확인 질문

5장 배낭 코드에서 무게 한도를 `W = 4`로 바꾸고, 안쪽 반복을 `for (int w = wt[i]; w <= W; w++)`(작은 쪽부터)로 고치면 출력과 문제점은?

<details>
<summary>정답 보기</summary>

- 출력 `6` → A(무게 2, 가치 3)를 두 번 넣은 결과
- A를 처리할 때 `dp[2] = 3`이 먼저 채워지고, 같은 반복 안에서 `dp[4] = dp[2] + 3 = 6`으로 A가 다시 쓰임
- 물건마다 한 번만 쓸 수 있으므로 올바른 답은 `5`(C 하나), 그래서 0/1 배낭은 무게를 큰 쪽부터 돌림

</details>

---

- **이전**: [Week04 · 그래프 표현과 BFS](Week04_Graph_BFS.md)
- **다음**: [Week06 · 다익스트라와 유니온 파인드](Week06_Dijkstra_Union_Find.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](../Week01~14.md)
