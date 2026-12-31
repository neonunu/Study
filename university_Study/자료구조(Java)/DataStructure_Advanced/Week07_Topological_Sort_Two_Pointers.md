# Week07 위상 정렬과 투 포인터

- **이어지는 수업 노트**: Week06 이진 탐색, Week09 DFS, Week11 우선순위 큐, 자료구조 심화 Week02 큐·Week04 그래프 표현
- **예제 언어**: Java
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 코딩테스트 문제는 표준 입력을 읽는 `Main` 클래스 형식

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 위상 정렬 | 순서 조건(선수 과목)이 있는 일들을 조건을 지키며 일렬로 나열 |
| 투 포인터 | 배열 위의 두 위치를 조건에 맞춰 움직여 `O(n²)` → `O(n)` |
| 슬라이딩 윈도우 | 길이가 고정된 구간을 한 칸씩 밀며 합 갱신 |
| 코딩테스트 | 문제집 순서, 부분합 최소 길이, 두 수의 합 |

---

## 2. 위상 정렬 — Decrease and Conquer · Network

**왜 필요한가**: 선후 관계가 있는 작업의 실행 순서 결정

### 2.1 개념

> **쉬운 정의:** 선수 과목이 있는 과목들을 "먼저 들어야 하는 것부터" 한 줄로 세우는 방법

- **위상 정렬(Topological Sort)**: 방향 그래프에서 모든 간선 `u → v`에 대해 `u`가 `v`보다 앞에 오도록 정점을 나열하는 것
- **진입 차수(in-degree)**: 한 정점으로 들어오는 간선 수 = 아직 듣지 않은 선수 과목 수
- **DAG(Directed Acyclic Graph)**: 사이클이 없는 방향 그래프, 위상 정렬은 DAG에서만 가능

**작동 원리 (Kahn 알고리즘)**

1. 진입 차수가 0인 정점(선수 과목 없음)을 모두 큐에 넣음
2. 큐에서 하나 꺼내 결과에 추가
3. 꺼낸 정점에서 나가는 간선을 지움 → 도착 정점의 진입 차수 1 감소, 0이 되면 큐에 넣음
4. 큐가 빌 때까지 2~3 반복

**예제 그래프**: 과목 선수 관계

```mermaid
flowchart LR
    C0["0 C언어"] --> C1["1 자료구조"]
    C0 --> C3["3 데이터베이스"]
    C1 --> C2["2 알고리즘"]
    C1 --> C4["4 백엔드실무"]
    C3 --> C4
```

### 2.2 구현

```java
// Topological Sort
public class Main {
    static final int V = 5;

    // 진입 차수와 큐로 위상 정렬 수행
    public static void main(String[] args) {
        String[] name = {"C언어", "자료구조", "알고리즘", "데이터베이스", "백엔드실무"};
        // adj[u][v] = 1: u를 먼저 들어야 v를 들을 수 있음
        int[][] adj = new int[V][V];
        adj[0][1] = 1; adj[1][2] = 1; adj[0][3] = 1; adj[3][4] = 1; adj[1][4] = 1;

        int[] indeg = new int[V];
        // 진입 차수 계산
        for (int u = 0; u < V; u++)
            for (int v = 0; v < V; v++)
                if (adj[u][v] != 0) indeg[v]++;

        int[] queue = new int[V];
        int front = 0, rear = 0, count = 0;
        // 선수 과목이 없는 과목부터 큐에 넣음
        for (int v = 0; v < V; v++)
            if (indeg[v] == 0) queue[rear++] = v;

        // 선수 조건이 끝난 과목을 순서대로 처리
        while (front < rear) {
            int u = queue[front++];
            System.out.print(name[u] + " ");
            count++;
            // u에서 나가는 간선 제거, 진입 차수가 0이 된 과목을 큐에 추가
            for (int v = 0; v < V; v++) {
                if (adj[u][v] != 0 && --indeg[v] == 0) queue[rear++] = v;
            }
        }
        System.out.println();
        // 모든 정점을 꺼내지 못했으면 사이클 존재
        if (count < V) System.out.println("사이클 있음");
    }
}
```

**예상 결과 (실행 전)**

```text
C언어 자료구조 데이터베이스 알고리즘 백엔드실무 
```

| 단계 | 꺼낸 과목 | 진입 차수 변화 | 큐 (front → rear) |
|---|---|---|---|
| 시작 | - | 0:0, 1:1, 2:1, 3:1, 4:2 | `0` |
| 1 | 0 C언어 | 1: 1→0, 3: 1→0 | `1 3` |
| 2 | 1 자료구조 | 2: 1→0, 4: 2→1 | `3 2` |
| 3 | 3 데이터베이스 | 4: 1→0 | `2 4` |
| 4 | 2 알고리즘 | 없음 | `4` |
| 5 | 4 백엔드실무 | 없음 | (비어 있음) |

**그 결과가 나온 이유**

- 백엔드실무는 선수 과목이 2개(자료구조, 데이터베이스) → 둘 다 꺼낸 뒤에야 진입 차수 0
- 정답이 하나가 아님: `C언어 데이터베이스 자료구조 …`도 조건을 만족, 큐에 넣는 순서에 따라 결과가 달라짐

**주의점**

- 사이클이 있으면 사이클 안의 정점은 진입 차수가 0이 되지 않음 → `count < V`로 사이클 판별
- 결과 중 "번호가 작은 것 먼저" 같은 조건이 붙으면 큐 대신 우선순위 큐 사용 (4.1 문제)
- 시간 복잡도: 인접 리스트 `O(V + E)`, 위 인접 행렬 코드는 `O(V²)`

---

## 3. 투 포인터 — Linear

> **쉬운 정의:** 배열 위에 손가락 두 개를 올려 두고, 조건에 따라 한쪽씩만 움직여서 이중 반복문 없이 답을 찾는 방법

**왜 필요한가**: 이중 반복문 `O(n²)`을 `O(n)`으로 감소

- **투 포인터(Two Pointers)**: 두 인덱스를 한 방향으로만 움직여 모든 후보를 `O(n)`에 확인하는 기법
- 두 손가락이 각각 최대 `n`번만 움직임 → 이중 반복문 `O(n²)`보다 빠름

| 형태 | 시작 위치 | 쓰는 곳 | 조건 |
|---|---|---|---|
| 양 끝에서 좁히기 | 왼쪽 끝, 오른쪽 끝 | 두 수의 합 | 배열이 정렬돼 있어야 함 |
| 같은 방향으로 밀기 | 둘 다 왼쪽 끝 | 연속 구간의 합 | 값이 모두 양수 |

### 3.1 양 끝에서 좁히기: 합이 X인 두 수

```java
// Two Sum (Two Pointers)
public class Main {
    // 합이 x인 두 수의 쌍 개수 출력
    public static void main(String[] args) {
        int[] a = {1, 2, 4, 5, 7, 9};   // 정렬된 배열
        int n = 6, x = 9, l = 0, r = n - 1, count = 0;
        // 두 손가락이 만날 때까지 안쪽으로 이동
        while (l < r) {
            int sum = a[l] + a[r];
            // 같으면 개수 증가 후 양쪽 이동, 작으면 왼쪽을, 크면 오른쪽을 이동
            if (sum == x) { count++; l++; r--; }
            // 합이 작으면 왼쪽 포인터 이동
            else if (sum < x) l++;
            else r--;
        }
        System.out.println(count);
    }
}
```

**예상 결과 (실행 전)**: `2`

| `a[l]` | `a[r]` | 합 | 동작 |
|---|---|---|---|
| 1 | 9 | 10 | 9보다 큼 → `r--` |
| 1 | 7 | 8 | 9보다 작음 → `l++` |
| 2 | 7 | 9 | 찾음 (1개) → `l++`, `r--` |
| 4 | 5 | 9 | 찾음 (2개) → `l++`, `r--` |

**그 결과가 나온 이유**: 정렬돼 있으므로 합이 크면 큰 쪽(`r`)을 줄이고, 작으면 작은 쪽(`l`)을 키우는 것만으로 후보를 빠짐없이 확인

### 3.2 같은 방향으로 밀기: 합이 M인 연속 구간 개수

```java
// Subarray Sum Count (Two Pointers)
public class Main {
    // 합이 m인 연속 구간의 개수 출력
    public static void main(String[] args) {
        int[] a = {1, 2, 3, 4, 2, 5, 3, 1, 1, 2};   // 모두 양수
        int n = 10, m = 5, l = 0, sum = 0, count = 0;
        // 오른쪽 끝 r을 한 칸씩 늘림
        for (int r = 0; r < n; r++) {
            sum += a[r];
            // 합이 m보다 크면 왼쪽 끝을 당겨서 줄임
            while (sum > m) sum -= a[l++];
            // 구간 합이 m이면 개수 증가
            if (sum == m) count++;
        }
        System.out.println(count);
    }
}
```

**예상 결과 (실행 전)**: `3`

**그 결과가 나온 이유**: 합이 5인 구간은 `[2, 3]`, `[5]`, `[3, 1, 1]` → 오른쪽을 늘리면 합이 커지고 왼쪽을 당기면 작아지는 성질(모두 양수)로 구간을 한 번씩만 훑음

### 3.3 슬라이딩 윈도우: 길이 k 구간의 최대 합

> **쉬운 정의:** 길이가 정해진 창문을 한 칸씩 밀면서, 새로 들어온 값은 더하고 빠진 값은 빼는 방법

```java
// Maximum Window Sum (Sliding Window)
public class Main {
    // 길이 k인 구간의 최대 합 출력
    public static void main(String[] args) {
        int[] a = {2, 1, 5, 1, 3, 2};
        int n = 6, k = 3, sum = 0;
        // 첫 창문 [0, k-1]의 합
        for (int i = 0; i < k; i++) sum += a[i];
        int best = sum;
        // 창문을 오른쪽으로 한 칸씩: a[i] 추가, a[i-k] 제거
        for (int i = k; i < n; i++) {
            sum += a[i] - a[i - k];
            // 더 큰 합을 찾으면 갱신
            if (sum > best) best = sum;
        }
        System.out.println(best);
    }
}
```

**예상 결과 (실행 전)**: `9`

**그 결과가 나온 이유**: 창문 합이 `8 (2+1+5)` → `7 (1+5+1)` → `9 (5+1+3)` → `6 (1+3+2)`, 매번 다시 더하지 않아 `O(n)`

---

## 4. 코딩테스트 문제

### 4.1 문제집 (위상 정렬 + 우선순위 큐) — Decrease and Conquer + Greedy Method · Network

**문제**: 문제 1~`N`번을 모두 풀 때 순서 조건

- `A B`가 주어지면 A번을 B번보다 먼저 풀어야 함
- 풀 수 있는 문제가 여러 개면 번호가 작은(쉬운) 문제부터

**입력 예시** (`N M` 다음에 조건 `M`줄)

```text
4 2
4 2
3 1
```

**예상 결과 (실행 전)**

```text
3 1 4 2
```

**풀이 아이디어**

- Kahn 알고리즘 그대로, 큐만 `PriorityQueue`(작은 번호 먼저)로 교체
- 인접 리스트로 저장해 `O((V + E) log V)`

```java
// Topological Sort (Priority Queue)
import java.io.*;
import java.util.*;

public class Main {
    // 선수 조건을 지키며 작은 번호부터 문제 순서 출력
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        int n = Integer.parseInt(st.nextToken());
        int m = Integer.parseInt(st.nextToken());
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i <= n; i++) graph.add(new ArrayList<>());
        int[] indeg = new int[n + 1];
        // a를 b보다 먼저: 간선 a → b
        for (int i = 0; i < m; i++) {
            st = new StringTokenizer(br.readLine());
            int a = Integer.parseInt(st.nextToken());
            int b = Integer.parseInt(st.nextToken());
            graph.get(a).add(b);
            indeg[b]++;
        }

        PriorityQueue<Integer> pq = new PriorityQueue<>();   // 작은 번호 먼저
        for (int i = 1; i <= n; i++) if (indeg[i] == 0) pq.offer(i);

        StringBuilder sb = new StringBuilder();
        // 풀 수 있는 문제 중 가장 쉬운 것부터 풀고, 다음 문제의 조건 해제
        while (!pq.isEmpty()) {
            int u = pq.poll();
            sb.append(u).append(' ');
            for (int next : graph.get(u)) {
                // 남은 선수 문제가 없으면 큐에 추가
                if (--indeg[next] == 0) pq.offer(next);
            }
        }
        System.out.println(sb.toString().trim());
    }
}
```

**그 결과가 나온 이유**

- 처음 풀 수 있는 문제: 3, 4 (1은 3 이후, 2는 4 이후) → 작은 번호 3
- 3을 풀면 1이 풀림 → 후보 `1, 4` 중 1 → 다음 4 → 4를 풀면 2

### 4.2 부분합 최소 길이 (투 포인터) — Linear

**문제**: 자연수 수열에서 연속된 수들의 합이 `S` 이상이 되는 가장 짧은 구간의 길이, 없으면 `0`

**입력 예시**

```text
10 15
5 1 3 5 10 7 4 9 2 8
```

**예상 결과 (실행 전)**

```text
2
```

**풀이 아이디어**

- 오른쪽 끝을 늘려 합이 `S` 이상이 되면, 왼쪽 끝을 당기며 길이를 최소로 줄여 봄
- 모든 값이 자연수 → 3.2와 같은 이유로 투 포인터 가능

```java
// Minimum Subarray Length (Two Pointers)
import java.io.*;
import java.util.*;

public class Main {
    // 합이 s 이상인 가장 짧은 구간 길이 출력
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        int n = Integer.parseInt(st.nextToken());
        int s = Integer.parseInt(st.nextToken());
        int[] a = new int[n];
        st = new StringTokenizer(br.readLine());
        for (int i = 0; i < n; i++) a[i] = Integer.parseInt(st.nextToken());

        int l = 0, sum = 0, best = Integer.MAX_VALUE;
        // 오른쪽 끝을 늘리고, 합이 s 이상인 동안 왼쪽 끝을 당기며 길이 갱신
        for (int r = 0; r < n; r++) {
            sum += a[r];
            // 조건을 만족하는 동안 구간을 줄임
            while (sum >= s) {
                best = Math.min(best, r - l + 1);
                sum -= a[l++];
            }
        }
        System.out.println(best == Integer.MAX_VALUE ? 0 : best);
    }
}
```

**그 결과가 나온 이유**: `10 + 7 = 17 ≥ 15`인 구간 `[10, 7]`이 길이 2, 길이 1로는 15 이상인 값이 없음

### 4.3 두 수의 합 (정렬 + 양 끝 투 포인터) — Linear

**문제**: 서로 다른 자연수 `n`개 중 두 수의 합이 `x`가 되는 쌍의 수

**입력 예시** (`n`, 수열, `x` 순서)

```text
9
5 12 7 10 9 1 2 3 11
13
```

**예상 결과 (실행 전)**

```text
3
```

**풀이 아이디어**: 정렬 `O(n log n)` 후 3.1 양 끝 투 포인터 `O(n)`

```java
// Two Sum (Sort and Two Pointers)
import java.io.*;
import java.util.*;

public class Main {
    // 정렬 후 합이 x인 두 수의 쌍 개수 출력
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(br.readLine().trim());
        int[] a = new int[n];
        StringTokenizer st = new StringTokenizer(br.readLine());
        for (int i = 0; i < n; i++) a[i] = Integer.parseInt(st.nextToken());
        int x = Integer.parseInt(br.readLine().trim());

        Arrays.sort(a);
        int l = 0, r = n - 1, count = 0;
        // 합이 크면 r을, 작으면 l을, 같으면 둘 다 안쪽으로
        while (l < r) {
            int sum = a[l] + a[r];
            if (sum == x) { count++; l++; r--; }
            else if (sum < x) l++;
            else r--;
        }
        System.out.println(count);
    }
}
```

**그 결과가 나온 이유**: 정렬 결과 `1 2 3 5 7 9 10 11 12`에서 `1 + 12`, `2 + 11`, `3 + 10` → 3쌍

**주의점**: 같은 값이 여러 번 나올 수 있는 문제라면 `sum == x`일 때 양쪽을 한 칸씩만 옮기면 개수가 빠짐 → 같은 값의 개수를 세어 곱하거나 `HashMap`으로 셈

---

## 5. 기법 고르기

| 상황 | 기법 | 시간 복잡도 |
|---|---|---|
| 일의 선후 관계, 빌드·수강 순서 | 위상 정렬 | `O(V + E)` |
| 정렬된 배열에서 두 수 조합 | 양 끝 투 포인터 | `O(n)` (정렬 포함 `O(n log n)`) |
| 양수 배열의 연속 구간 합 조건 | 같은 방향 투 포인터 | `O(n)` |
| 길이가 고정된 구간 | 슬라이딩 윈도우 | `O(n)` |
| 음수가 섞인 연속 구간 합 | 누적 합 + `HashMap` | `O(n)` |

---

## 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 위상 정렬 | 진입 차수 0부터 큐에 넣고, 꺼낼 때 간선 제거 |
| 사이클 | 꺼낸 정점 수 < 전체 정점 수 |
| 번호 순 조건 | 큐 → 우선순위 큐 |
| 양 끝 투 포인터 | 정렬 필수, 합이 크면 오른쪽, 작으면 왼쪽 이동 |
| 같은 방향 투 포인터 | 값이 모두 양수일 때만 |
| 슬라이딩 윈도우 | 들어온 값 더하고 나간 값 빼기 |

---

## 확인 질문

3.2 코드를 `a = {3, 4, -2}`, `m = 5`로 실행하면 출력은? 실제로 합이 5인 연속 구간은 몇 개인지?

<details>
<summary>정답 보기</summary>

- 출력 `0`: `r = 1`에서 합 7 > 5 → 3을 빼서 `l = 1`, 그 뒤 `-2`가 들어와도 `[3, 4, -2]`는 이미 지나감
- 실제로는 `[3, 4, -2]` 1개
- 음수가 있으면 "오른쪽을 늘리면 합이 커진다"는 성질이 깨져 투 포인터를 쓸 수 없음 → 누적 합 + `HashMap` 사용

</details>

---

- **이전**: [Week06 · 다익스트라와 유니온 파인드](Week06_Dijkstra_Union_Find.md)
- **다음**: [Week08 · 계수 정렬과 기수 정렬](Week08_Counting_Radix_Sort.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](../Week01~14.md)
