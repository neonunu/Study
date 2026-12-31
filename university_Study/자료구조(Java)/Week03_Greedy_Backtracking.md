# 컴퓨팅 알고리즘 3주차 - 개념과 실습 코드

- **이전**: [Week02 · 알고리즘 기초와 Java 메서드](Week02_Algorithm_Basics_Java_Method.md)
- **다음**: [Week04 · 재귀 알고리즘](Week04_Recursion.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](Week01~14.md)

## 전체 구조

```mermaid
flowchart TD
    A[문제 해결 알고리즘] --> B[분할정복]
    A --> C[그리디]
    A --> D[백트래킹]

    B --> B1[문제를 작은 문제로 분할]
    B1 --> B2[부분 문제 해결]
    B2 --> B3[결과 결합]

    C --> C1[현재 상태의 최선 선택]
    C1 --> C2[선택을 반복]
    C2 --> C3[해 구성]
    C3 --> C4[Kruskal 알고리즘]
    C3 --> C5[거스름돈]

    D --> D1[가능한 선택 시도]
    D1 --> D2{더 진행할 수 있는가?}
    D2 -- 예 --> D1
    D2 -- 아니요 --> D3[직전 선택 취소]
    D3 --> D1
    D3 --> D4[미로 찾기]
```

| 방법 | 핵심 생각 | 진행 방향 | 대표 예제 |
|---|---|---|---|
| 분할정복 | 큰 문제를 작은 문제로 나눈다 | 분할은 하향식, 해결·결합은 상향식 | 병합 정렬, 이진 탐색 |
| 그리디 | 현재 상태에서 가장 좋은 선택을 한다 | 앞에서부터 선택을 확정 | Kruskal, 거스름돈 |
| 백트래킹 | 선택을 시도하고 막히면 되돌린다 | 깊이 탐색 후 이전 상태로 복귀 | 미로 찾기, N-Queen |

---

## 1. 분할정복(Divide and Conquer)

> **쉬운 정의:** 큰 문제를 작게 쪼개 각각 풀고 합치는 방법

**왜 필요한가**: 문제 크기를 줄여 같은 방식으로 반복 처리 가능

**분할정복**: 큰 문제를 한 번에 해결하지 않고, 해결 가능한 크기의 부분 문제로 나누어 처리하는 방법

### 처리 구조

```mermaid
flowchart LR
    A[원래 문제] -->|Divide| B[부분 문제 1]
    A -->|Divide| C[부분 문제 2]
    B -->|Conquer| D[부분 해 1]
    C -->|Conquer| E[부분 해 2]
    D -->|Combine| F[최종 해]
    E -->|Combine| F
```

1. **분할(Divide)**: 문제를 더 작은 부분 문제로 분리
2. **정복(Conquer)**: 각 부분 문제 해결
3. **결합(Combine)**: 부분 문제의 결과를 합쳐 원래 문제의 답 구성

- 분할은 큰 문제에서 작은 문제로 내려가는 하향식(top-down), 결합은 작은 문제에서 큰 문제로 올라가는 상향식(bottom-up)
- 같은 구조가 반복되므로 재귀 함수와 함께 자주 사용

### 일반 형태

```text
solve(problem):
    if problem이 바로 해결 가능한 크기라면
        return 직접 계산한 답

    subproblems = problem을 작은 문제들로 분할
    answers = 각 subproblem을 solve로 해결
    return answers를 결합한 결과
```

### 핵심 확인 사항

- 부분 문제의 크기가 원래 문제보다 작아야 함
- 재귀가 끝나는 종료 조건 필수
- 부분 문제의 결과를 최종 답으로 결합하는 방법 정의 필요

---

## 2. 함수로 문제 분해하기

> **쉬운 정의:** 하는 일마다 함수를 따로 만드는 것

**왜 필요한가**: 기능별로 따로 작성·확인·수정 가능

학생 성적 문제: 기능별 함수 분리로 해결

```mermaid
flowchart TD
    A[main: 학생 자료 입력] --> B[find_avg]
    A --> C[find_max]
    A --> D[find_rank]
    B --> E[평균 출력]
    C --> F[최고점 출력]
    D --> G[학번에 해당하는 등수 출력]
```

| 함수 | 입력 | 처리 | 반환값 |
|---|---|---|---|
| `find_avg` | 학생 자료, 학생 수 | 모든 점수의 합을 학생 수로 나눔 | 평균 |
| `find_max` | 학생 자료, 학생 수 | 현재 최댓값보다 큰 점수를 찾아 갱신 | 최고점 |
| `find_rank` | 학생 자료, 학생 수, 학번 | 대상보다 점수가 높은 학생 수를 계산 | 등수 |

등수 계산식:

```text
등수 = 대상 학생보다 점수가 높은 학생 수 + 1
```

같은 점수를 받은 학생은 같은 등수

### 실습 코드: 학생 성적 함수 구현 — Brute Force · Linear

#### Java

```java
// Student Scores
/*
문제
----
n명 학생의 학번과 0-100점 사이의 성적을 2차원 배열에 입력받는다.

1. 성적 평균을 구하는 find_avg 메서드를 작성한다.
2. 최고점을 구하는 find_max 메서드를 작성한다.
3. 학번으로 학생을 찾아 등수를 구하는 find_rank 메서드를 작성한다.
4. main 메서드에서는 자료를 입력하고 각 메서드를 호출해 결과를 출력한다.

등수 규칙
---------
대상 학생보다 점수가 높은 학생 수 + 1을 등수로 사용한다.
따라서 같은 점수의 학생은 같은 등수를 갖는다.

입력 예
-------
10
717 88
625 92
810 80
707 75
530 98
424 70
877 65
701 85
628 70
505 78
530

출력 예
-------
평균: 80.10
최고점: 98
학번 530의 등수: 1등
*/

import java.util.Scanner;

public class Main {
    static final int MAX_STUDENTS = 100;

    // 학생 성적의 평균 계산
    static double find_avg(int[][] scores, int n) {
        int sum = 0;

        for (int i = 0; i < n; i++) {
            sum += scores[i][1];
        }

        return (double) sum / n;
    }

    // 학생 성적 중 최고점 탐색
    static int find_max(int[][] scores, int n) {
        int max_score = scores[0][1];

        for (int i = 1; i < n; i++) {
            if (scores[i][1] > max_score) {
                max_score = scores[i][1];
            }
        }

        return max_score;
    }

    // 해당 학번의 등수 계산 (없으면 -1)
    static int find_rank(int[][] scores, int n, int student_id) {
        int target_score = -1;

        // 조회할 학번의 점수 탐색
        for (int i = 0; i < n; i++) {
            if (scores[i][0] == student_id) {
                target_score = scores[i][1];
                break;
            }
        }

        // 학번이 없으면 -1 반환
        if (target_score < 0) {
            return -1;
        }

        int rank = 1;
        // 점수가 더 높은 학생 수만큼 등수 증가
        for (int i = 0; i < n; i++) {
            if (scores[i][1] > target_score) {
                rank++;
            }
        }

        return rank;
    }

    // 정수를 읽고, 정수가 아니면 메시지를 출력한 뒤 종료
    static int read_int(Scanner sc, String error) {
        if (!sc.hasNextInt()) {
            System.err.println(error);
            System.exit(1);
        }
        return sc.nextInt();
    }

    // 성적을 입력받아 평균·최고점·등수 출력
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[][] scores = new int[MAX_STUDENTS][2];

        System.out.print("학생 수: ");
        String count_error = "학생 수는 1-" + MAX_STUDENTS + " 사이여야 합니다.";
        int n = read_int(sc, count_error);
        if (n <= 0 || n > MAX_STUDENTS) {
            System.err.println(count_error);
            System.exit(1);
        }

        System.out.println("학번과 성적을 입력하세요.");
        String score_error = "학번과 0-100 사이의 성적을 입력하세요.";
        // 학번과 성적을 한 명씩 입력
        for (int i = 0; i < n; i++) {
            scores[i][0] = read_int(sc, score_error);
            scores[i][1] = read_int(sc, score_error);
            if (scores[i][1] < 0 || scores[i][1] > 100) {
                System.err.println(score_error);
                System.exit(1);
            }
        }

        System.out.printf("평균: %.2f%n", find_avg(scores, n));
        System.out.printf("최고점: %d%n", find_max(scores, n));

        System.out.print("조회할 학번: ");
        int student_id = read_int(sc, "올바른 학번을 입력하세요.");

        int rank = find_rank(scores, n, student_id);
        if (rank < 0) {
            System.out.printf("학번 %d을(를) 찾을 수 없습니다.%n", student_id);
        } else {
            System.out.printf("학번 %d의 등수: %d등%n", student_id, rank);
        }
    }
}
```

---

## 3. 그리디(Greedy) 알고리즘

> **쉬운 정의:** 지금 가장 좋아 보이는 것을 고르는 방법

**왜 필요한가**: 매 단계의 선택만으로 빠르게 답 구성

**그리디 알고리즘**: 목표에 가까워지도록 현재 상태에서 가장 좋아 보이는 선택을 반복하는 방법

```mermaid
flowchart TD
    A[현재 상태 확인] --> B[선택 가능한 후보 수집]
    B --> C[현재 기준에서 최선의 후보 선택]
    C --> D{목표를 달성했는가?}
    D -- 아니요 --> A
    D -- 예 --> E[결과 반환]
```

- 한 번 한 선택은 일반적으로 취소하지 않음
- 현재의 최선 선택이 전체 문제의 최적해로 이어지는 성질이 있는 문제에서만 사용

### 확인해야 할 성질

- **그리디 선택 속성**: 현재의 최선 선택을 포함하는 최적해가 존재해야 함
- **최적 부분 구조**: 전체 문제의 최적해가 부분 문제의 최적해로 구성되어야 함

**주의점**: 그리디 선택 속성이 없는 문제에서는 오답 가능

---

## 4. 신장 트리와 최소 비용 신장 트리

> **쉬운 정의:** 모든 정점을 최소한의 선으로 이은 것, 그중 비용 합이 가장 작은 것

**왜 필요한가**: 도로·통신망처럼 모든 지점을 최소 비용으로 연결해야 하는 문제 해결

### 4.1 기본 용어

- **그래프(Graph)**: 정점과 정점을 연결하는 간선으로 구성된 구조
- **가중치(Weight)**: 거리나 비용처럼 간선에 부여된 값
- **경로(Path)**: 간선을 따라 정점을 이동하는 순서
- **사이클(Cycle)**: 출발한 정점으로 다시 돌아오는 경로
- **연결 그래프(Connected Graph)**: 모든 정점 사이에 경로가 존재하는 그래프

### 4.2 신장 트리(Spanning Tree)

**신장 트리**: 연결 그래프의 모든 정점을 포함하면서 사이클이 없는 부분 그래프

정점이 `n`개인 신장 트리의 특징:

- 모든 정점 연결
- 사이클 없음
- 간선의 수는 정확히 `n - 1`개
- 간선 하나를 제거하면 그래프가 끊어짐
- 새 간선 하나를 추가하면 사이클 발생

```mermaid
flowchart LR
    A[가중치가 있는 연결 그래프] --> B[모든 정점 포함]
    B --> C[사이클 제거]
    C --> D[간선 n-1개]
    D --> E[신장 트리]
    E --> F[가중치 합이 최소]
    F --> G[최소 비용 신장 트리]
```

### 4.3 최소 비용 신장 트리(Minimum Spanning Tree, MST)

**최소 비용 신장 트리**: 한 그래프의 여러 신장 트리 가운데 선택한 간선의 가중치 합이 가장 작은 신장 트리

최소 비용 신장 트리의 활용 문제:

- 여러 도시를 최소 도로 비용으로 연결하기
- 컴퓨터나 기지국을 최소 케이블 길이로 연결하기
- 전력망·통신망의 최소 설치 비용 구하기

**주의점**: 연결 그래프가 아니면 신장 트리가 없음

---

## 5. Kruskal 알고리즘 — Greedy Method · Network

**왜 필요한가**: 모든 신장 트리를 비교하지 않고 최소 비용 연결 구성

**Kruskal 알고리즘**: 간선을 가중치 오름차순으로 확인하면서 사이클을 만들지 않는 간선만 선택하는 그리디 알고리즘

### 알고리즘 구조

```mermaid
flowchart TD
    A[모든 간선을 가중치 오름차순 정렬] --> B[가장 작은 미확인 간선 선택]
    B --> C{추가하면 사이클이 생기는가?}
    C -- 예 --> D[간선 제외]
    C -- 아니요 --> E[간선 선택]
    D --> F{선택한 간선이 n-1개인가?}
    E --> F
    F -- 아니요 --> B
    F -- 예 --> G[최소 비용 신장 트리 완성]
```

사이클 여부는 서로소 집합(Disjoint Set 또는 Union-Find) 자료구조로 효율적으로 확인 가능

- `find(x)`: 정점 `x`가 속한 집합의 대표 정점 탐색
- `union(a, b)`: 서로 다른 두 집합을 하나로 병합
- 두 정점의 대표가 같으면 이미 연결된 상태 → 그 사이의 간선을 추가하면 사이클 발생

### 강의 예제 그래프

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

간선을 오름차순으로 검사하는 처리 과정:

| 검사 순서 | 간선 | 가중치 | 처리 | 이유 |
|---:|---|---:|---|---|
| 1 | 2-3 | 5 | 선택 | 사이클 없음 |
| 2 | 2-4 | 6 | 선택 | 사이클 없음 |
| 3 | 3-4 | 10 | 제외 | 2-3-4 사이클 발생 |
| 4 | 2-6 | 11 | 선택 | 사이클 없음 |
| 5 | 4-6 | 14 | 제외 | 2-4-6 사이클 발생 |
| 6 | 1-2 | 16 | 선택 | 사이클 없음 |
| 7 | 4-5 | 18 | 선택 | 모든 정점 연결 |

### 완성된 최소 비용 신장 트리

```mermaid
graph LR
    V1((1)) ---|16| V2((2))
    V2 ---|5| V3((3))
    V2 ---|6| V4((4))
    V2 ---|11| V6((6))
    V4 ---|18| V5((5))
```

```text
총비용 = 5 + 6 + 11 + 16 + 18 = 56
```

정점 6개, 선택된 간선 `6 - 1 = 5`개 → 신장 트리 조건 만족

### Union-Find 구현 — Hierarchical

> **쉬운 정의:** 정점마다 "우리 팀 대표"를 기록해 두고, 두 정점의 대표가 같으면 이미 같은 팀(연결됨)으로 판단하는 방법

**작동 원리**

- `parent[x]`: `x`의 부모 정점, 대표 정점은 `parent[x] == x`
- `find(x)`: 부모를 따라 올라가 대표를 찾음
- `union(a, b)`: 한쪽 대표를 다른 쪽 대표 아래에 붙임

```java
// Union-Find
static int[] parent = new int[MAX_V];

// 처음에는 모든 정점이 자기 자신이 대표
static void init_set(int n) {
    for (int i = 0; i < n; i++) parent[i] = i;
}

// 대표 찾기 + 경로 압축(지나온 정점을 대표에 바로 연결)
static int find_set(int x) {
    // 대표가 아니면 재귀로 대표를 찾아 바로 연결
    if (parent[x] != x) parent[x] = find_set(parent[x]);
    return parent[x];
}

// 두 집합 합치기: 이미 같은 집합이면 0(사이클), 합쳤으면 1
static int union_set(int a, int b) {
    int ra = find_set(a), rb = find_set(b);
    // 대표가 같으면 사이클이므로 합치지 않음
    if (ra == rb) return 0;
    parent[rb] = ra;
    return 1;
}
```

**아주 간단한 핵심 예시**: 정점 0~3, 간선을 `(0,1)` → `(1,2)` → `(0,2)` 순서로 검사

**예상 결과 (실행 전)**: `(0,1)` 선택, `(1,2)` 선택, `(0,2)`는 `union_set`이 0 반환 → 사이클이라 제외

**그 결과가 나온 이유**: 앞의 두 간선으로 0·1·2가 한 집합이 되어 `find_set(0) == find_set(2)`

### Kruskal과 Prim 비교

| 구분 | Kruskal | Prim |
|---|---|---|
| 선택 기준 | 전체 간선 중 가장 가벼운 것 | 지금까지 만든 트리에 붙은 간선 중 가장 가벼운 것 |
| 진행 모양 | 여러 조각이 합쳐짐 | 한 정점에서 트리가 자라남 |
| 필요한 도구 | 간선 정렬 + Union-Find | 우선순위 큐(Week11 힙) |
| 시간 복잡도 | `O(E log E)` | `O(E log V)` (힙 사용) |
| 유리한 그래프 | 간선이 적은 그래프 | 간선이 많은 그래프 |

- 두 방법 모두 그리디이며, 같은 그래프에서 최소 비용 합은 같음

### 실습 코드: Kruskal 최소 비용 신장 트리 — Greedy Method · Network

#### Java

```java
// Kruskal MST
/*
문제
----
정점 1-6과 다음 가중치 간선으로 이루어진 무방향 그래프가 있다.

(1,2,16), (1,6,21), (1,5,19), (2,6,11), (2,3,5),
(2,4,6), (3,4,10), (4,6,14), (4,5,18), (5,6,33)

Kruskal 알고리즘을 이용해 최소 비용 신장 트리를 구한다.

조건
----
1. 간선을 가중치 오름차순으로 정렬한다.
2. 사이클을 만들지 않는 간선만 선택한다.
3. 정점 수가 n일 때 간선 n-1개를 선택하면 종료한다.
4. 사이클 판별에는 Union-Find를 사용한다.

기대 결과
---------
선택 가중치: 5, 6, 11, 16, 18
총비용: 56
*/

import java.util.Arrays;
import java.util.Comparator;

public class Main {
    static final int VERTEX_COUNT = 6;

    record Edge(int from, int to, int weight) {}

    static int[] parent = new int[VERTEX_COUNT + 1];
    static int[] tree_rank = new int[VERTEX_COUNT + 1];

    // 정점이 속한 집합의 대표 탐색 (경로 압축)
    static int find_root(int vertex) {
        if (parent[vertex] != vertex) {
            parent[vertex] = find_root(parent[vertex]);
        }
        return parent[vertex];
    }

    // rank를 기준으로 두 집합 병합
    static void union_sets(int a, int b) {
        a = find_root(a);
        b = find_root(b);

        if (a == b) {
            return;
        }

        if (tree_rank[a] < tree_rank[b]) {
            parent[a] = b;
        } else if (tree_rank[a] > tree_rank[b]) {
            parent[b] = a;
        } else {
            parent[b] = a;
            tree_rank[a]++;
        }
    }

    // Kruskal로 최소 비용 신장 트리 구성
    public static void main(String[] args) {
        Edge[] edges = {
            new Edge(1, 2, 16), new Edge(1, 6, 21), new Edge(1, 5, 19),
            new Edge(2, 6, 11), new Edge(2, 3, 5),  new Edge(2, 4, 6),
            new Edge(3, 4, 10), new Edge(4, 6, 14), new Edge(4, 5, 18),
            new Edge(5, 6, 33)
        };

        for (int vertex = 1; vertex <= VERTEX_COUNT; vertex++) {
            parent[vertex] = vertex;
            tree_rank[vertex] = 0;
        }

        Arrays.sort(edges, Comparator.comparingInt(Edge::weight));

        int selected_count = 0;
        int total_cost = 0;

        System.out.println("선택된 간선:");

        // 가벼운 간선부터 n-1개를 고를 때까지 반복
        for (int i = 0;
             i < edges.length && selected_count < VERTEX_COUNT - 1;
             i++) {
            Edge edge = edges[i];

            // 두 정점이 이미 연결되어 있으면 제외
            if (find_root(edge.from()) == find_root(edge.to())) {
                System.out.printf("제외: %d - %d (가중치 %d, 사이클 발생)%n",
                        edge.from(), edge.to(), edge.weight());
                continue;
            }

            union_sets(edge.from(), edge.to());
            selected_count++;
            total_cost += edge.weight();
            System.out.printf("선택: %d - %d (가중치 %d)%n",
                    edge.from(), edge.to(), edge.weight());
        }

        // 간선이 부족하면 신장 트리를 만들 수 없음
        if (selected_count != VERTEX_COUNT - 1) {
            System.err.println("모든 정점을 연결할 수 없습니다.");
            System.exit(1);
        }

        System.out.printf("총비용: %d%n", total_cost);
    }
}
```

**주의점**: 간선을 정렬하지 않거나 사이클 검사를 빠뜨리면 결과가 틀림

---

## 6. 그리디 거스름돈 — Greedy Method · Linear

> **쉬운 정의:** 큰 동전부터 최대한 많이 쓰는 방법

**왜 필요한가**: 동전 조합을 전부 시도하지 않고 개수를 계산

500원, 100원, 50원, 10원 동전 거스름돈: 남은 금액을 넘지 않는 가장 큰 동전을 반복 선택

```mermaid
flowchart TD
    A[거스름돈 입력] --> B[남은 금액 이하의 가장 큰 동전 선택]
    B --> C[동전 개수 증가]
    C --> D[선택한 동전만큼 금액 감소]
    D --> E{남은 금액이 0인가?}
    E -- 아니요 --> B
    E -- 예 --> F[전체 동전 수 출력]
```

860원의 선택 과정:

```text
860 - 500 = 360
360 - 100 - 100 - 100 = 60
60 - 50 = 10
10 - 10 = 0
```

| 동전 | 개수 |
|---:|---:|
| 500원 | 1개 |
| 100원 | 3개 |
| 50원 | 1개 |
| 10원 | 1개 |
| **합계** | **6개** |

- 이 동전 체계에서는 그리디 방식으로 최소 동전 수 계산 가능
- 임의의 동전 체계에서는 최적해 보장 없음: 동전 1원·3원·4원, 금액 6원 → 그리디 `4 + 1 + 1`, 최적해 `3 + 3`

### 실습 코드: 그리디 거스름돈 — Greedy Method · Linear

#### Java

```java
// Coin Change
/*
문제
----
500원, 100원, 50원, 10원 동전이 있다.
거스름돈을 입력받아 필요한 동전의 최소 개수를 출력한다.

해결 방법
---------
남은 금액을 넘지 않는 가장 큰 동전을 먼저 선택한다.

입력 예
-------
860

출력 예
-------
500원 동전: 1개
100원 동전: 3개
50원 동전: 1개
10원 동전: 1개
전체 동전 수: 6개
*/

import java.util.Scanner;

public class Main {
    // 큰 동전부터 사용해 동전 개수 계산
    static int how_many(int change) {
        final int[] coins = {500, 100, 50, 10};
        int total_count = 0;

        // 동전 종류를 큰 금액부터 처리
        for (int i = 0; i < coins.length; i++) {
            int quantity = change / coins[i];
            change %= coins[i];
            total_count += quantity;
            System.out.printf("%d원 동전: %d개%n", coins[i], quantity);
        }

        if (change != 0) {
            System.out.printf("주어진 동전으로 거슬러 줄 수 없는 금액: %d원%n", change);
        }

        return total_count;
    }

    // 거스름돈을 입력받아 동전 수 출력
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("거스름돈: ");
        int change = sc.hasNextInt() ? sc.nextInt() : -1;
        if (change < 0) {
            System.err.println("0 이상의 금액을 입력하세요.");
            System.exit(1);
        }

        // how_many가 동전별 개수를 먼저 출력하므로 호출 결과를 먼저 받음
        int total = how_many(change);
        System.out.printf("전체 동전 수: %d개%n", total);
    }
}
```

---

## 7. 백트래킹(Backtracking)

**왜 필요한가**: 답이 될 수 없는 길을 일찍 버려 탐색량 감소

**백트래킹**: 가능한 선택을 하나씩 시도하다가 더 진행할 수 없으면 직전 선택을 취소하고 이전 상태로 돌아가 다른 선택을 탐색하는 방법

> 가 보고, 막히면 되돌아온다.

### 알고리즘 구조

```mermaid
flowchart TD
    A[현재 상태] --> B{목표 상태인가?}
    B -- 예 --> C[해 반환]
    B -- 아니요 --> D[가능한 후보 선택]
    D --> E[선택 적용: push]
    E --> F{계속 진행 가능한가?}
    F -- 예 --> A
    F -- 아니요 --> G[선택 취소: pop]
    G --> H{다른 후보가 있는가?}
    H -- 예 --> D
    H -- 아니요 --> I[이전 단계로 복귀]
    I --> G
```

### 스택과 백트래킹

```mermaid
flowchart LR
    A[새 위치 선택] -->|push| B[스택 위에 위치 저장]
    B --> C{막다른 길인가?}
    C -- 아니요 --> A
    C -- 예 -->|pop| D[직전 위치 제거]
    D --> E[이전 위치에서 다른 방향 탐색]
    E --> A
```

- `push`: 새 선택 또는 이동 위치를 스택 위에 저장
- `pop`: 가장 최근 선택을 스택에서 제거하고 취소
- LIFO: 가장 나중에 저장한 선택을 가장 먼저 되돌림

### 미로 예제 — Backtracking · Network

```text
S . # .
. # . .
. # . #
. . . G
```

- `.`: 이동 가능한 길
- `#`: 벽
- `S`: 시작점 `(0, 0)`
- `G`: 도착점 `(3, 3)`
- 탐색 순서: 오른쪽 → 아래 → 왼쪽 → 위

처음 `(0, 0)`에서 오른쪽 `(0, 1)`로 이동 → 막다른 길 → `(0, 1)`을 스택에서 꺼내 `(0, 0)`으로 복귀한 뒤 아래쪽 탐색

```mermaid
flowchart LR
    A[시작 0,0] -->|push| B[0,1]
    B -->|막다른 길: pop| A
    A -->|push| C[1,0]
    C --> D[2,0]
    D --> E[3,0]
    E --> F[3,1]
    F --> G[3,2]
    G --> H[도착 3,3]
```

최종 경로:

```text
(0,0) → (1,0) → (2,0) → (3,0) → (3,1) → (3,2) → (3,3)
```

백트래킹 활용: 미로 찾기 외에 N-Queen, 스도쿠, 일정 조합 탐색처럼 여러 후보 중 조건을 만족하는 해를 찾는 문제

### 가지치기 (Pruning)

> **쉬운 정의:** 이 길로 가면 답이 나올 수 없다는 것이 보이는 순간, 더 깊이 들어가지 않고 되돌아가는 것

- **완전 탐색**: 가능한 모든 경우를 끝까지 만들어 본 뒤 조건 검사
- **백트래킹**: 경우를 하나씩 만들어 가다가 조건을 어기면 그 아래 경우를 전부 건너뜀

**아주 간단한 핵심 예시**: 4×4 체스판에 서로 공격하지 않는 퀸 4개 놓기 (N-Queen)

| 방식 | 검사하는 배치 수 |
|---|---|
| 행마다 4칸 중 하나를 고르는 완전 탐색 | `4⁴ = 256`가지 |
| 같은 열·대각선이면 즉시 되돌아가는 백트래킹 | 훨씬 적은 수만 끝까지 진행 |

**예상 결과 (실행 전)**: 해는 2개 (`[1, 3, 0, 2]`, `[2, 0, 3, 1]`, 행 순서대로 퀸이 놓인 열 번호)

**그 결과가 나온 이유**: 첫 행에서 0열에 놓으면 이후 어떤 배치도 조건을 만족하지 못해 그 가지 전체가 잘려 나감

**주의점**: 최악의 경우 시간 복잡도는 완전 탐색과 같음 → 가지치기 조건을 얼마나 일찍 검사하느냐가 실제 속도를 결정

### 실습 코드: 스택을 이용한 미로 찾기 — Backtracking · Network

#### Java

```java
// Maze
/*
문제
----
다음 4×4 미로에서 시작점 (0, 0)부터 도착점 (3, 3)까지의 경로를 찾는다.

0 0 1 0
0 1 0 0
0 1 0 1
0 0 0 0

0은 이동 가능한 길이고 1은 벽이다.
이동 방향은 오른쪽, 아래, 왼쪽, 위 순서로 확인한다.

조건
----
1. 이동할 때 현재 경로를 스택에 push한다.
2. 막다른 길을 만나면 스택에서 pop하여 이전 위치로 돌아간다.
3. 이미 방문한 칸은 다시 방문하지 않는다.
4. push와 pop 과정을 단계별로 출력한다.

기대 경로
---------
(0,0) -> (1,0) -> (2,0) -> (3,0) -> (3,1) -> (3,2) -> (3,3)
*/
import java.util.ArrayList;
import java.util.List;

public class Main {
    static final int[][] MAZE = {
        {0, 0, 1, 0},
        {0, 1, 0, 0},
        {0, 1, 0, 1},
        {0, 0, 0, 0}
    };

    static final int[][] DIRECTIONS = {{0, 1}, {1, 0}, {0, -1}, {-1, 0}};
    static final String[] DIRECTION_NAMES = {"오른쪽", "아래", "왼쪽", "위"};

    // 좌표를 "(행, 열)" 문자열로 변환
    static String position(int row, int col) {
        return "(" + row + ", " + col + ")";
    }

    // 경로가 있으면 좌표 목록, 없으면 null 반환
    static List<String> findPath(int[][] maze) {
        int size = maze.length;
        boolean[][] visited = new boolean[size][size];

        // 스택 원소: {행, 열, 다음에 확인할 방향 번호}
        List<int[]> stack = new ArrayList<>();
        stack.add(new int[] {0, 0, 0});
        visited[0][0] = true;
        System.out.println("push " + position(0, 0) + ": 탐색 시작");

        // 스택이 빌 때까지 현재 위치에서 탐색
        while (!stack.isEmpty()) {
            int[] top = stack.get(stack.size() - 1);
            int row = top[0];
            int col = top[1];
            int next = top[2];

            // 도착점이면 스택의 경로 반환
            if (row == size - 1 && col == size - 1) {
                List<String> path = new ArrayList<>();
                for (int[] cell : stack) {
                    path.add(position(cell[0], cell[1]));
                }
                return path;
            }

            // 모든 방향을 확인했으면 되돌아감
            if (next >= DIRECTIONS.length) {
                stack.remove(stack.size() - 1);
                System.out.println("pop  " + position(row, col) + ": 막다른 길");
                continue;
            }

            // 이 위치를 다시 확인할 때는 다음 방향부터 검사한다.
            top[2] = next + 1;

            int nextRow = row + DIRECTIONS[next][0];
            int nextCol = col + DIRECTIONS[next][1];
            boolean isInside = 0 <= nextRow && nextRow < size
                    && 0 <= nextCol && nextCol < size;

            // 갈 수 있는 새 칸이면 push
            if (isInside && maze[nextRow][nextCol] == 0 && !visited[nextRow][nextCol]) {
                visited[nextRow][nextCol] = true;
                stack.add(new int[] {nextRow, nextCol, 0});
                System.out.println("push " + position(nextRow, nextCol) + ": "
                        + DIRECTION_NAMES[next] + " 방향으로 이동");
            }
        }

        return null;
    }

    // 미로를 탐색해 최종 경로 출력
    public static void main(String[] args) {
        List<String> path = findPath(MAZE);

        if (path != null) {
            System.out.println("\n[성공] 최종 이동 경로: " + String.join(" -> ", path));
        } else {
            System.out.println("\n[실패] 도착점으로 가는 경로가 없습니다.");
        }
    }
}
```

---

## 8. 가장 가까운 배수 찾기

> **쉬운 정의:** 나머지를 보고 아래 배수와 위 배수 중 가까운 쪽을 고르는 방법

**왜 필요한가**: 배수를 하나씩 세지 않고 나머지 한 번으로 계산

숫자 `number`를 `m`으로 나눈 나머지가 `r`일 때 가까운 두 배수:

```text
아래쪽 배수 = number - r
위쪽 배수 = number + (m - r)
```

```mermaid
flowchart TD
    A[number와 m 입력] --> B[r = number mod m]
    B --> C{r이 0인가?}
    C -- 예 --> D[number가 정답]
    C -- 아니요 --> E{r이 m-r보다 작은가?}
    E -- 예 --> F[number-r 선택]
    E -- 아니요 --> G[number + m-r 선택]
```

두 배수까지의 거리가 같으면 강의 예제와 같이 위쪽 배수 선택

### 실습 코드: 가장 가까운 배수 찾기

#### Java

```java
// Nearest Multiple
/*
문제
----
양의 정수 m을 입력받는다.
그다음 숫자 5개를 입력받아 각 숫자에서 가장 가까운 m의 배수를 출력한다.

사용 변수
---------
call_number: 입력받은 숫자
m: 나눗수
r: call_number를 m으로 나눈 나머지
k: 반복 횟수
ans: 가장 가까운 m의 배수

계산 방법
---------
아래쪽 배수 = call_number - r
위쪽 배수 = call_number + (m - r)

두 배수까지의 거리가 같으면 위쪽 배수를 선택한다.
call_number가 이미 m의 배수이면 입력값을 그대로 출력한다.
*/

import java.util.Scanner;

public class Main {
    // 가장 가까운 m의 배수 계산
    static int nearest_multiple(int call_number, int m) {
        int r = call_number % m;

        if (r == 0) {
            return call_number;
        }

        // 아래쪽 배수가 더 가까운 경우
        if (r < m - r) {
            return call_number - r;
        }

        return call_number + (m - r);
    }

    // 숫자를 5번 입력받아 가까운 배수 출력
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int call_number;
        int m;
        int k;
        int ans;

        System.out.print("몇으로 나누어떨어지는 놀이를 할까요? ");
        m = sc.hasNextInt() ? sc.nextInt() : 0;
        if (m <= 0) {
            System.err.println("0보다 큰 기준값을 입력하세요.");
            System.exit(1);
        }

        System.out.printf("%d로 나누어떨어지는 가장 가까운 수로 답합니다.%n", m);

        for (k = 0; k < 5; k++) {
            System.out.print("숫자 입력: ");
            call_number = sc.hasNextInt() ? sc.nextInt() : -1;
            if (call_number < 0) {
                System.err.println("0 이상의 정수를 입력하세요.");
                System.exit(1);
            }

            ans = nearest_multiple(call_number, m);
            System.out.printf("가장 가까운 수: %d%n", ans);
        }
    }
}
```

**주의점**: 거리가 같을 때의 선택 기준을 정해 둘 것

---

## 실행 방법

Java: 원하는 코드 블록을 `Main.java` 파일로 저장한 뒤 실행

```bash
javac -encoding utf8 Main.java
java Main
```

---

## 핵심 정리

```mermaid
flowchart LR
    A[문제의 구조 확인] --> B{작은 문제로 나눌 수 있는가?}
    B -- 예 --> C[분할정복 검토]
    B -- 아니요 --> D{현재 최선 선택이 최적해로 이어지는가?}
    D -- 예 --> E[그리디 검토]
    D -- 아니요 --> F{선택을 취소하며 후보를 탐색해야 하는가?}
    F -- 예 --> G[백트래킹 검토]
    F -- 아니요 --> H[다른 알고리즘 검토]
```

- 분할정복은 문제를 **나누고, 해결하고, 합칩니다**.
- 그리디는 현재의 선택을 **확정하며 전진합니다**.
- Kruskal은 가장 가벼운 간선을 선택하되 **사이클을 제외합니다**.
- 최소 비용 신장 트리는 모든 정점을 `n - 1`개의 간선으로 연결하고 **전체 가중치 합을 최소화합니다**.
- 백트래킹은 선택을 **시도하고, 막히면 취소합니다**.

---

- **이전**: [Week02 · 알고리즘 기초와 Java 메서드](Week02_Algorithm_Basics_Java_Method.md)
- **다음**: [Week04 · 재귀 알고리즘](Week04_Recursion.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](Week01~14.md)
