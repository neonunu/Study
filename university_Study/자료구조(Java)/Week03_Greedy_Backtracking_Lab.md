# 컴퓨팅 알고리즘 3주차 - 문제와 코드

- **이전**: [Week03 · 분할정복·그리디·MST·백트래킹](Week03_Greedy_Backtracking_Concept.md)
- **다음**: [Week04 · 재귀 알고리즘](Week04_Recursion.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](Week01~14.md)

## 1. 학생 성적 함수 구현 — Brute Force

### Java

```java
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

    static double find_avg(int[][] scores, int n) {
        int sum = 0;

        for (int i = 0; i < n; i++) {
            sum += scores[i][1];
        }

        return (double) sum / n;
    }

    static int find_max(int[][] scores, int n) {
        int max_score = scores[0][1];

        for (int i = 1; i < n; i++) {
            if (scores[i][1] > max_score) {
                max_score = scores[i][1];
            }
        }

        return max_score;
    }

    static int find_rank(int[][] scores, int n, int student_id) {
        int target_score = -1;

        for (int i = 0; i < n; i++) {
            if (scores[i][0] == student_id) {
                target_score = scores[i][1];
                break;
            }
        }

        if (target_score < 0) {
            return -1;
        }

        int rank = 1;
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

### Python

```python
"""
문제
----
n명 학생의 학번과 0-100점 사이의 성적을 입력받는다.

1. 성적 평균을 구하는 find_avg 함수를 작성한다.
2. 최고점을 구하는 find_max 함수를 작성한다.
3. 학번으로 학생을 찾아 등수를 구하는 find_rank 함수를 작성한다.
4. 각 함수를 호출해 결과를 출력한다.

등수 규칙
---------
대상 학생보다 점수가 높은 학생 수 + 1을 등수로 사용한다.
따라서 같은 점수의 학생은 같은 등수를 갖는다.
"""


def find_avg(scores):
    return sum(score for _, score in scores) / len(scores)


def find_max(scores):
    return max(score for _, score in scores)


def find_rank(scores, student_id):
    target_score = None

    for current_id, score in scores:
        if current_id == student_id:
            target_score = score
            break

    if target_score is None:
        return None

    return 1 + sum(score > target_score for _, score in scores)


def main():
    try:
        student_count = int(input("학생 수: "))
    except ValueError:
        print("학생 수는 정수로 입력하세요.")
        return

    if not 1 <= student_count <= 100:
        print("학생 수는 1-100 사이여야 합니다.")
        return

    scores = []
    print("학번과 성적을 입력하세요.")

    for _ in range(student_count):
        try:
            student_id, score = map(int, input().split())
        except ValueError:
            print("학번과 성적을 정수로 입력하세요.")
            return

        if not 0 <= score <= 100:
            print("성적은 0-100 사이여야 합니다.")
            return

        scores.append((student_id, score))

    print(f"평균: {find_avg(scores):.2f}")
    print(f"최고점: {find_max(scores)}")

    try:
        student_id = int(input("조회할 학번: "))
    except ValueError:
        print("학번은 정수로 입력하세요.")
        return

    rank = find_rank(scores, student_id)
    if rank is None:
        print(f"학번 {student_id}을(를) 찾을 수 없습니다.")
    else:
        print(f"학번 {student_id}의 등수: {rank}등")


if __name__ == "__main__":
    main()
```

---

## 2. Kruskal 최소 비용 신장 트리 — Greedy Method

### Java

```java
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

    static int find_root(int vertex) {
        if (parent[vertex] != vertex) {
            parent[vertex] = find_root(parent[vertex]);
        }
        return parent[vertex];
    }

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

        for (int i = 0;
             i < edges.length && selected_count < VERTEX_COUNT - 1;
             i++) {
            Edge edge = edges[i];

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

        if (selected_count != VERTEX_COUNT - 1) {
            System.err.println("모든 정점을 연결할 수 없습니다.");
            System.exit(1);
        }

        System.out.printf("총비용: %d%n", total_cost);
    }
}
```

### Python

```python
"""
문제
----
정점 1-6과 다음 가중치 간선으로 이루어진 무방향 그래프가 있다.

(1,2,16), (1,6,21), (1,5,19), (2,6,11), (2,3,5),
(2,4,6), (3,4,10), (4,6,14), (4,5,18), (5,6,33)

Kruskal 알고리즘으로 최소 비용 신장 트리를 구한다.
간선을 가중치 오름차순으로 확인하고 사이클이 생기지 않는 간선만 선택한다.
사이클 판별에는 Union-Find를 사용한다.

기대 결과
---------
선택 가중치: 5, 6, 11, 16, 18
총비용: 56
"""

VERTEX_COUNT = 6
EDGES = [
    (1, 2, 16),
    (1, 6, 21),
    (1, 5, 19),
    (2, 6, 11),
    (2, 3, 5),
    (2, 4, 6),
    (3, 4, 10),
    (4, 6, 14),
    (4, 5, 18),
    (5, 6, 33),
]


def find_root(parent, vertex):
    if parent[vertex] != vertex:
        parent[vertex] = find_root(parent, parent[vertex])
    return parent[vertex]


def union_sets(parent, tree_rank, a, b):
    root_a = find_root(parent, a)
    root_b = find_root(parent, b)

    if root_a == root_b:
        return

    if tree_rank[root_a] < tree_rank[root_b]:
        parent[root_a] = root_b
    elif tree_rank[root_a] > tree_rank[root_b]:
        parent[root_b] = root_a
    else:
        parent[root_b] = root_a
        tree_rank[root_a] += 1


def kruskal(vertex_count, edges):
    parent = list(range(vertex_count + 1))
    tree_rank = [0] * (vertex_count + 1)
    selected_edges = []
    total_cost = 0

    for start, end, weight in sorted(edges, key=lambda edge: edge[2]):
        if find_root(parent, start) == find_root(parent, end):
            print(f"제외: {start} - {end} (가중치 {weight}, 사이클 발생)")
            continue

        union_sets(parent, tree_rank, start, end)
        selected_edges.append((start, end, weight))
        total_cost += weight
        print(f"선택: {start} - {end} (가중치 {weight})")

        if len(selected_edges) == vertex_count - 1:
            break

    return selected_edges, total_cost


if __name__ == "__main__":
    mst, cost = kruskal(VERTEX_COUNT, EDGES)

    if len(mst) != VERTEX_COUNT - 1:
        print("모든 정점을 연결할 수 없습니다.")
    else:
        print(f"총비용: {cost}")
```

---

## 3. 그리디 거스름돈 — Greedy Method

### Java

```java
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
    static int how_many(int change) {
        final int[] coins = {500, 100, 50, 10};
        int total_count = 0;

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

### Python

```python
"""
문제
----
500원, 100원, 50원, 10원 동전이 있다.
거스름돈을 입력받아 필요한 동전의 최소 개수를 출력한다.

해결 방법
---------
남은 금액을 넘지 않는 가장 큰 동전을 먼저 선택한다.

입력 예: 860
결과: 500원 1개, 100원 3개, 50원 1개, 10원 1개
전체 동전 수: 6개
"""

COINS = (500, 100, 50, 10)


def count_coins(change):
    result = {}

    for coin in COINS:
        quantity, change = divmod(change, coin)
        result[coin] = quantity

    return result, change


def main():
    try:
        change = int(input("거스름돈: "))
    except ValueError:
        print("금액은 정수로 입력하세요.")
        return

    if change < 0:
        print("0 이상의 금액을 입력하세요.")
        return

    result, remainder = count_coins(change)
    for coin, quantity in result.items():
        print(f"{coin}원 동전: {quantity}개")

    if remainder:
        print(f"주어진 동전으로 거슬러 줄 수 없는 금액: {remainder}원")

    print(f"전체 동전 수: {sum(result.values())}개")


if __name__ == "__main__":
    main()
```

---

## 4. 스택을 이용한 미로 찾기 — Backtracking

### Python

```python
"""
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
"""

MAZE = [
    [0, 0, 1, 0],
    [0, 1, 0, 0],
    [0, 1, 0, 1],
    [0, 0, 0, 0],
]

DIRECTIONS = [
    (0, 1, "오른쪽"),
    (1, 0, "아래"),
    (0, -1, "왼쪽"),
    (-1, 0, "위"),
]


def find_path(maze):
    size = len(maze)
    start = (0, 0)
    goal = (size - 1, size - 1)
    visited = [[False] * size for _ in range(size)]

    # 스택 원소: (행, 열, 다음에 확인할 방향 번호)
    stack = [(start[0], start[1], 0)]
    visited[start[0]][start[1]] = True
    print(f"push {start}: 탐색 시작")

    while stack:
        row, col, next_direction = stack[-1]

        if (row, col) == goal:
            return [(r, c) for r, c, _ in stack]

        if next_direction >= len(DIRECTIONS):
            popped = stack.pop()
            print(f"pop  {(popped[0], popped[1])}: 막다른 길")
            continue

        # 이 위치를 다시 확인할 때는 다음 방향부터 검사한다.
        stack[-1] = (row, col, next_direction + 1)

        dr, dc, direction_name = DIRECTIONS[next_direction]
        next_row = row + dr
        next_col = col + dc
        is_inside = 0 <= next_row < size and 0 <= next_col < size

        if (
            is_inside
            and maze[next_row][next_col] == 0
            and not visited[next_row][next_col]
        ):
            visited[next_row][next_col] = True
            stack.append((next_row, next_col, 0))
            print(
                f"push {(next_row, next_col)}: "
                f"{direction_name} 방향으로 이동"
            )

    return None


if __name__ == "__main__":
    path = find_path(MAZE)

    if path:
        formatted_path = " -> ".join(map(str, path))
        print(f"\n[성공] 최종 이동 경로: {formatted_path}")
    else:
        print("\n[실패] 도착점으로 가는 경로가 없습니다.")
```

---

## 5. 가장 가까운 배수 찾기

### Java

```java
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
    static int nearest_multiple(int call_number, int m) {
        int r = call_number % m;

        if (r == 0) {
            return call_number;
        }

        if (r < m - r) {
            return call_number - r;
        }

        return call_number + (m - r);
    }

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

### Python

```python
"""
문제
----
양의 정수 m을 입력받는다.
그다음 숫자 5개를 입력받아 각 숫자에서 가장 가까운 m의 배수를 출력한다.

계산 방법
---------
아래쪽 배수 = call_number - r
위쪽 배수 = call_number + (m - r)

두 배수까지의 거리가 같으면 위쪽 배수를 선택한다.
입력값이 이미 m의 배수이면 입력값을 그대로 출력한다.
"""


def nearest_multiple(call_number, m):
    remainder = call_number % m

    if remainder == 0:
        return call_number

    if remainder < m - remainder:
        return call_number - remainder

    return call_number + (m - remainder)


def main():
    try:
        m = int(input("몇으로 나누어떨어지는 놀이를 할까요? "))
    except ValueError:
        print("기준값은 정수로 입력하세요.")
        return

    if m <= 0:
        print("0보다 큰 기준값을 입력하세요.")
        return

    print(f"{m}로 나누어떨어지는 가장 가까운 수로 답합니다.")

    for _ in range(5):
        try:
            call_number = int(input("숫자 입력: "))
        except ValueError:
            print("숫자는 정수로 입력하세요.")
            return

        if call_number < 0:
            print("0 이상의 정수를 입력하세요.")
            return

        answer = nearest_multiple(call_number, m)
        print(f"가장 가까운 수: {answer}")


if __name__ == "__main__":
    main()
```

---

## 실행 방법

Java 코드는 원하는 코드 블록을 `Main.java` 파일로 저장한 뒤 다음과 같이 실행합니다.

```bash
javac -encoding utf8 Main.java
java Main
```

Python 코드는 `.py` 파일로 저장한 뒤 실행합니다.

```bash
python3 파일이름.py
```

---

- **이전**: [Week03 · 분할정복·그리디·MST·백트래킹](Week03_Greedy_Backtracking_Concept.md)
- **다음**: [Week04 · 재귀 알고리즘](Week04_Recursion.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](Week01~14.md)
