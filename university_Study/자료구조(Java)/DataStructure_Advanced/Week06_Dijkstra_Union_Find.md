# Week06 다익스트라와 유니온 파인드

- **이어지는 수업 노트**: Week03 Kruskal·Union-Find 기초, Week11 힙·우선순위 큐, 자료구조 심화 Week04 BFS
- **예제 언어**: Java
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 코딩테스트 문제는 표준 입력을 읽는 `Main` 클래스 형식

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 다익스트라 | 가중치가 있는 그래프에서 한 정점 → 모든 정점 최단 거리 |
| 유니온 파인드 | 원소들을 그룹으로 합치고, 같은 그룹인지 빠르게 확인 |
| 코딩테스트 | 최단 경로(우선순위 큐), 연결 요소 개수, Kruskal 최소 비용 |

---

## 2. 다익스트라 알고리즘 — Greedy Method · Network

**왜 필요한가**: 간선마다 비용이 다를 때 최소 비용 경로 계산

### 2.1 개념

> **쉬운 정의:** 출발점에서 가장 가까운 곳부터 하나씩 "거리 확정" 도장을 찍고, 방금 확정한 곳을 거쳐 가면 더 가까워지는 곳이 있는지 고쳐 나가는 방법

- **다익스트라(Dijkstra)**: 음수 가중치가 없는 그래프에서 시작 정점부터 모든 정점까지의 최단 거리를 구하는 그리디 알고리즘
- **완화(relaxation)**: `dist[u] + w(u, v) < dist[v]`이면 `dist[v]`를 더 작은 값으로 바꾸는 것

**작동 원리**

1. `dist[시작] = 0`, 나머지는 무한대(∞)
2. 아직 확정하지 않은 정점 중 `dist`가 가장 작은 정점 `u`를 확정
3. `u`의 이웃 `v`마다 완화
4. 모든 정점이 확정될 때까지 2~3 반복

- 가중치가 모두 같으면 BFS로 충분 ([심화 Week04](Week04_Graph_BFS.md)), 가중치가 다르면 다익스트라

### 2.2 구현 (인접 행렬, `O(V²)`)

**예제 그래프**: Week03 Kruskal 강의 예제 그래프 (무방향), 시작 정점 1

```mermaid
graph LR
    V1((1)) ---|16| V2((2))
    V1 ---|21| V6((6))
    V1 ---|19| V5((5))
    V2 ---|11| V6
    V2 ---|5| V3((3))
    V2 ---|6| V4((4))
    V3 ---|10| V4
    V4 ---|14| V6
    V4 ---|18| V5
    V5 ---|33| V6
```

```java
// Dijkstra
public class Main {
    static final int V = 6;
    static final int INF = 1000000000;

    // 시작 정점에서 모든 정점까지의 최단 거리 계산
    public static void main(String[] args) {
        // 정점 1~6 → 인덱스 0~5, 0은 간선 없음
        int[][] g = {
            {0, 16, 0, 0, 19, 21},
            {16, 0, 5, 6, 0, 11},
            {0, 5, 0, 10, 0, 0},
            {0, 6, 10, 0, 18, 14},
            {19, 0, 0, 18, 0, 33},
            {21, 11, 0, 14, 33, 0},
        };
        int[] dist = new int[V];
        boolean[] done = new boolean[V];
        // 모든 거리를 무한대로 초기화
        for (int i = 0; i < V; i++) dist[i] = INF;
        dist[0] = 0;

        // 정점을 하나씩 확정 (V번)
        for (int k = 0; k < V; k++) {
            int u = -1;
            // 확정 안 된 정점 중 거리가 가장 짧은 정점 선택
            for (int i = 0; i < V; i++) {
                if (!done[i] && (u == -1 || dist[i] < dist[u])) u = i;
            }
            done[u] = true;
            System.out.printf("확정 %d (거리 %d)%n", u + 1, dist[u]);
            // u를 거쳐 가는 길이 더 짧으면 갱신 (완화)
            for (int v = 0; v < V; v++) {
                if (g[u][v] != 0 && !done[v] && dist[u] + g[u][v] < dist[v]) {
                    dist[v] = dist[u] + g[u][v];
                }
            }
        }
    }
}
```

**예상 결과 (실행 전)**

```text
확정 1 (거리 0)
확정 2 (거리 16)
확정 5 (거리 19)
확정 3 (거리 21)
확정 6 (거리 21)
확정 4 (거리 22)
```

| 단계 | 확정 정점 | `d[1]` | `d[2]` | `d[3]` | `d[4]` | `d[5]` | `d[6]` |
|---|---|---|---|---|---|---|---|
| 시작 | - | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | 1 | 0 | 16 | ∞ | ∞ | 19 | 21 |
| 2 | 2 | 0 | 16 | **21** | **22** | 19 | 21 |
| 3~6 | 5, 3, 6, 4 | 0 | 16 | 21 | 22 | 19 | 21 |

**그 결과가 나온 이유**

- 2를 확정하면 3(16 + 5 = 21), 4(16 + 6 = 22)가 갱신, 6은 `16 + 11 = 27`이 기존 21보다 커서 그대로
- 3과 6이 모두 21 → 반복문이 먼저 만난 3을 먼저 확정
- 최단 경로: 4는 `1 → 2 → 4`(22), 6은 직접 간선 `1 → 6`(21)

**주의점**

- **음수 간선이 있으면 틀림**: 이미 확정한 거리가 나중에 더 짧아질 수 있음 → 벨만-포드 알고리즘 사용
- 정점마다 전체를 훑어 최솟값을 찾으므로 `O(V²)` → 정점이 많으면 최소 힙(우선순위 큐)으로 `O(E log V)` (4.1 문제)

### 2.3 최단 경로 알고리즘 고르기

| 그래프 조건 | 알고리즘 | 시간 복잡도 |
|---|---|---|
| 가중치 없음 (모두 같음) | BFS | `O(V + E)` |
| 가중치가 모두 0 이상 | 다익스트라 + 우선순위 큐 | `O(E log V)` |
| 음수 가중치 있음 | 벨만-포드 | `O(V·E)` |
| 모든 정점 쌍의 최단 거리, 정점 수백 개 이하 | 플로이드-워셜 | `O(V³)` |

---

## 3. 유니온 파인드 — Hierarchical

**왜 필요한가**: 두 원소가 같은 그룹인지 빠르게 확인

### 3.1 개념

> **쉬운 정의:** 원소마다 "우리 팀 대표"를 적어 두고, 두 원소의 대표가 같으면 같은 팀, 다르면 두 팀을 하나로 합치는 자료구조

- **유니온 파인드(Union-Find)**: 서로소 집합(겹치지 않는 그룹들)을 관리하는 자료구조, 서로소 집합(Disjoint Set)이라고도 함
- **find(x)**: `x`가 속한 그룹의 대표 찾기
- **union(a, b)**: `a`와 `b`의 그룹 합치기
- `parent[]`, 경로 압축 `find_set`, 사이클 판별 기본 코드: [Week03 5장 Union-Find 구현](../Week03_Greedy_Backtracking.md#union-find-구현--hierarchical)

### 3.2 빠르게 만드는 두 가지 기법

| 기법 | 방법 | 효과 |
|---|---|---|
| **경로 압축** | `find` 중에 지나온 원소를 대표에 바로 연결 | 다음 `find`가 한 번에 끝남 |
| **크기 기준 합치기** | 작은 그룹의 대표를 큰 그룹의 대표 밑에 붙임 | 트리 높이가 낮게 유지 |

```text
경로 압축 전 (4 → 3 → 2 → 1)      find(4) 후
1                                   1
└─ 2                              / | \
   └─ 3                          2  3  4
      └─ 4
```

- 두 기법을 함께 쓰면 연산 한 번이 사실상 `O(1)`

```java
// Union-Find
public class Main {
    static final int N = 6;
    static int[] parent = new int[N];
    static int[] size_ = new int[N];

    // 대표 찾기 + 경로 압축
    static int find_set(int x) {
        // 대표가 아니면 위로 올라가며 대표를 바로 연결
        if (parent[x] != x) parent[x] = find_set(parent[x]);
        return parent[x];
    }

    // 합치기: 이미 같은 그룹이면 0, 합쳤으면 1
    static int union_set(int a, int b) {
        int ra = find_set(a), rb = find_set(b);
        // 이미 같은 그룹이면 합치지 않음
        if (ra == rb) return 0;
        // 작은 그룹을 큰 그룹 밑에 붙임
        if (size_[ra] < size_[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        size_[ra] += size_[rb];
        return 1;
    }

    // 원소를 합친 뒤 그룹 정보 출력
    public static void main(String[] args) {
        // 처음에는 모두 자기 자신이 대표, 크기 1
        for (int i = 0; i < N; i++) { parent[i] = i; size_[i] = 1; }
        union_set(0, 1);
        union_set(1, 2);
        union_set(3, 4);

        int groups = 0;
        // 자기 자신이 대표인 원소 수 = 그룹 수
        for (int i = 0; i < N; i++) {
            if (find_set(i) == i) groups++;
        }
        System.out.println("그룹 수 " + groups);
        System.out.println("0의 그룹 크기 " + size_[find_set(0)]);
        System.out.println("0-2 같은 그룹 " + (find_set(0) == find_set(2) ? 1 : 0));
        System.out.println("0-3 같은 그룹 " + (find_set(0) == find_set(3) ? 1 : 0));
    }
}
```

**예상 결과 (실행 전)**

```text
그룹 수 3
0의 그룹 크기 3
0-2 같은 그룹 1
0-3 같은 그룹 0
```

**그 결과가 나온 이유**

- 그룹: `{0, 1, 2}`, `{3, 4}`, `{5}` → 대표가 3개
- `size_`는 대표 원소의 값만 의미 있음 → 반드시 `size_[find_set(x)]`로 읽기

**주의점**: 재귀 `find_set`은 경로 압축이 없으면 한 줄로 길게 이어진 경우 재귀가 깊어짐 → 경로 압축이나 크기 기준 합치기 중 하나는 꼭 사용

---

## 4. 코딩테스트 문제

### 4.1 최단 경로 (다익스트라 + 우선순위 큐) — Greedy Method · Network

**문제**: 방향 그래프(정점 `V`개, 간선 `E`개, 가중치는 10 이하 자연수)에서 시작 정점부터 각 정점까지의 최단 거리, 갈 수 없으면 `INF`

- 입력: 첫 줄 `V E`, 둘째 줄 시작 정점, 이후 `E`줄에 `u v w` (`u → v`, 가중치 `w`)

**입력 예시**

```text
5 6
1
5 1 1
1 2 2
1 3 3
2 3 4
2 4 5
3 4 6
```

**예상 결과 (실행 전)**

```text
0
2
3
7
INF
```

**풀이 아이디어**

- "가장 가까운 미확정 정점 고르기"를 최소 힙에서 꺼내기로 대체 → `O(E log V)`
- 힙에 같은 정점이 여러 번 들어갈 수 있음 → 꺼낸 거리가 `dist`보다 크면 오래된 항목이라 건너뜀

```java
// Dijkstra (Priority Queue)
import java.io.*;
import java.util.*;

public class Main {
    // 우선순위 큐로 다익스트라 실행
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        int v = Integer.parseInt(st.nextToken());
        int e = Integer.parseInt(st.nextToken());
        int start = Integer.parseInt(br.readLine().trim());

        List<List<int[]>> graph = new ArrayList<>();
        for (int i = 0; i <= v; i++) graph.add(new ArrayList<>());
        // 간선 저장: {도착 정점, 가중치}
        for (int i = 0; i < e; i++) {
            st = new StringTokenizer(br.readLine());
            int a = Integer.parseInt(st.nextToken());
            int b = Integer.parseInt(st.nextToken());
            int w = Integer.parseInt(st.nextToken());
            graph.get(a).add(new int[]{b, w});
        }

        int[] dist = new int[v + 1];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[start] = 0;
        // {정점, 거리}를 거리가 짧은 순서로 꺼내는 최소 힙
        PriorityQueue<int[]> pq = new PriorityQueue<>((x, y) -> Integer.compare(x[1], y[1]));
        pq.offer(new int[]{start, 0});

        // 거리가 가장 짧은 정점부터 처리
        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            int u = cur[0];
            // 이미 더 짧은 거리로 처리된 정점이면 건너뜀
            if (cur[1] > dist[u]) continue;
            // 이웃 정점 완화
            for (int[] next : graph.get(u)) {
                int nd = dist[u] + next[1];
                // 더 짧은 길을 찾으면 거리 갱신 후 큐에 추가
                if (nd < dist[next[0]]) {
                    dist[next[0]] = nd;
                    pq.offer(new int[]{next[0], nd});
                }
            }
        }

        StringBuilder sb = new StringBuilder();
        // 도달하지 못한 정점은 INF 출력
        for (int i = 1; i <= v; i++) {
            sb.append(dist[i] == Integer.MAX_VALUE ? "INF" : String.valueOf(dist[i])).append('\n');
        }
        System.out.print(sb);
    }
}
```

**그 결과가 나온 이유**

- 4: `1 → 2 → 4` = 2 + 5 = 7이 `1 → 3 → 4` = 3 + 6 = 9보다 짧음
- 5: `5 → 1` 간선만 있고 5로 들어오는 간선이 없어 `INF`

**주의점**: 출력 줄이 많으면 `System.out.println`을 반복하지 말고 `StringBuilder`로 모아서 한 번에 출력

### 4.2 연결 요소 개수 (유니온 파인드) — Network

**문제**: 사람 `N`명과 친구 관계 `M`개가 주어질 때, 서로 친구로 이어진 그룹의 수

**입력 예시**

```text
6 5
1 2
2 5
5 1
3 4
4 6
```

**예상 결과 (실행 전)**

```text
2
```

**풀이 아이디어**

- 처음 그룹 수 = `N`, 합치기에 **성공할 때마다** 그룹이 1개 줄어듦
- 이미 같은 그룹인 두 사람의 관계(사이클)는 그룹 수를 바꾸지 않음

```java
// Connected Components (Union-Find)
import java.io.*;
import java.util.*;

public class Main {
    static int[] parent;

    // 대표 찾기 + 경로 압축
    static int find(int x) {
        // 부모를 따라가며 경로 압축
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }

    // 간선을 합쳐 연결 요소 개수 출력
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        int n = Integer.parseInt(st.nextToken());
        int m = Integer.parseInt(st.nextToken());
        parent = new int[n + 1];
        for (int i = 1; i <= n; i++) parent[i] = i;

        int groups = n;
        // 대표가 다를 때만 합치고 그룹 수 감소
        for (int i = 0; i < m; i++) {
            st = new StringTokenizer(br.readLine());
            int ra = find(Integer.parseInt(st.nextToken()));
            int rb = find(Integer.parseInt(st.nextToken()));
            // 서로 다른 그룹일 때만 합침
            if (ra != rb) {
                parent[rb] = ra;
                groups--;
            }
        }
        System.out.println(groups);
    }
}
```

**그 결과가 나온 이유**: 6명에서 `1-2`, `2-5`, `3-4`, `4-6` 4번 합치기 성공 → `6 - 4 = 2`, `5-1`은 이미 같은 그룹이라 무시

### 4.3 모든 도시를 최소 비용으로 연결 (Kruskal) — Greedy Method · Network

**문제**: 도시 `N`개와 도로 후보 `M`개(`a b 비용`)가 주어질 때, 모든 도시를 연결하는 최소 비용

**입력 예시** (Week03 강의 예제 그래프)

```text
6 10
1 2 16
1 6 21
1 5 19
2 6 11
2 3 5
2 4 6
3 4 10
4 6 14
4 5 18
5 6 33
```

**예상 결과 (실행 전)**

```text
56
```

**풀이 아이디어**

- 간선을 비용 오름차순 정렬 → 앞에서부터 두 도시의 대표가 다르면 선택(유니온 파인드로 사이클 검사)
- 선택한 간선이 `N - 1`개가 되면 종료

```java
// Kruskal MST
import java.io.*;
import java.util.*;

public class Main {
    static int[] parent;

    // 대표 찾기 + 경로 압축
    static int find(int x) {
        // 부모를 따라가며 경로 압축
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }

    // Kruskal로 최소 연결 비용 계산
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        int n = Integer.parseInt(st.nextToken());
        int m = Integer.parseInt(st.nextToken());
        int[][] edges = new int[m][3];
        for (int i = 0; i < m; i++) {
            st = new StringTokenizer(br.readLine());
            for (int j = 0; j < 3; j++) edges[i][j] = Integer.parseInt(st.nextToken());
        }
        // 비용 오름차순 정렬
        Arrays.sort(edges, (x, y) -> Integer.compare(x[2], y[2]));

        parent = new int[n + 1];
        for (int i = 1; i <= n; i++) parent[i] = i;
        long total = 0;
        int picked = 0;
        // 가벼운 간선부터: 사이클이 생기지 않으면 선택
        for (int[] ed : edges) {
            int ra = find(ed[0]), rb = find(ed[1]);
            // 같은 그룹이면 사이클이므로 제외
            if (ra == rb) continue;
            parent[rb] = ra;
            total += ed[2];
            // 간선 n-1개를 골랐으면 종료
            if (++picked == n - 1) break;
        }
        System.out.println(total);
    }
}
```

**그 결과가 나온 이유**: 선택 간선 `2-3(5)`, `2-4(6)`, `2-6(11)`, `1-2(16)`, `4-5(18)` → 합 56, Week03 5장 표와 같음

---

## 5. Java 컬렉션 대응

| 직접 구현 | Java 표준 |
|---|---|
| 인접 행렬 `g[V][V]` | 정점이 많으면 `List<List<int[]>>` 인접 리스트 |
| 최솟값 찾기 반복문 | `PriorityQueue<int[]>` + 비교자 `(x, y) -> Integer.compare(x[1], y[1])` |
| `INF` 상수 | `Integer.MAX_VALUE` (더하기 전에 비교해 넘침 방지) 또는 `Long.MAX_VALUE` |
| 간선 정렬 | `Arrays.sort(edges, 비교자)` |

---

## 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 다익스트라 | 가장 가까운 미확정 정점 확정 → 이웃 완화, 음수 간선 불가 |
| 성능 | 배열 `O(V²)`, 우선순위 큐 `O(E log V)` |
| 오래된 힙 항목 | 꺼낸 거리 > `dist[u]`이면 건너뜀 |
| 유니온 파인드 | `find`로 대표 확인, `union`으로 합치기 |
| 빠르게 | 경로 압축 + 크기 기준 합치기 |
| 활용 | 사이클 판별, 연결 요소 개수, Kruskal |

---

## 확인 질문

방향 그래프 `A → B (2)`, `A → C (5)`, `C → B (-4)`에서 A부터 다익스트라를 실행하면 B의 거리는 얼마로 나오고, 실제 최단 거리는?

<details>
<summary>정답 보기</summary>

- 다익스트라 결과: B = 2 → A(0) 다음으로 가장 가까운 B(2)를 먼저 확정하고, 나중에 C(5)를 확정할 때 `5 + (-4) = 1`을 찾아도 B는 이미 확정이라 갱신하지 않음
- 실제 최단 거리: `A → C → B` = 1
- 음수 간선이 있으면 "확정한 거리는 더 줄지 않는다"는 전제가 깨짐 → 벨만-포드 사용

</details>

---

- **이전**: [Week05 · 동적 계획법](Week05_Dynamic_Programming.md)
- **다음**: [Week07 · 위상 정렬과 투 포인터](Week07_Topological_Sort_Two_Pointers.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](../Week01~14.md)
