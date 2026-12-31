# Week02 큐

- **이어지는 수업 노트**: Week09 스택(`top`, full·empty 검사), Week10 레벨 순회, Week11 우선순위 큐
- **예제 언어**: Java (마지막에 Java 컬렉션 대응표)
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 개념 | FIFO, `front`·`rear` |
| 선형 큐 | 배열로 만들 때 생기는 앞쪽 빈칸 문제 |
| 원형 큐 | 나머지 연산으로 칸 재사용, full·empty 구분 |
| 변형 | 연결 리스트 큐, 덱(deque) |

---

## 2. 큐란

> **쉬운 정의:** 먼저 줄 선 사람이 먼저 나가는 대기줄

**왜 필요한가**: 먼저 들어온 작업을 먼저 처리해야 하는 상황에 필요

- **큐(Queue)**: 한쪽 끝(`rear`)에서 삽입, 반대쪽 끝(`front`)에서 삭제가 일어나는 선형 리스트
- **FIFO(First In First Out)**: 가장 먼저 들어간 데이터가 가장 먼저 나오는 구조

| 연산 | 의미 |
|---|---|
| `enqueue(x)` | `rear` 쪽에 `x` 추가 |
| `dequeue()` | `front` 쪽 값 꺼내기 |
| `is_empty()`, `is_full()` | 상태 검사 |

| 구분 | 스택 (Week09) | 큐 |
|---|---|---|
| 꺼내는 값 | 가장 나중에 넣은 값 (LIFO) | 가장 먼저 넣은 값 (FIFO) |
| 위치 변수 | `top` 하나 | `front`, `rear` 두 개 |
| 활용 | 괄호 검사, DFS, 되돌리기 | BFS, 작업 대기열, 프린터 출력 순서 |

---

## 3. 선형 큐의 문제

> **쉬운 정의:** 배열로 큐를 만들면 앞에서 꺼낸 칸이 비어도 다시 쓰지 못해, 자리가 남는데도 "가득 찼다"고 판단하는 문제

```java
// Linear Queue
static final int MAX = 5;
static int[] queue = new int[MAX];
static int front = 0, rear = 0;   // front: 꺼낼 칸, rear: 넣을 칸

// rear가 배열 끝에 닿으면 가득 찬 것으로 판단
static void enqueue_linear(int x) {
    // 배열 끝에 도달했으면 넣지 않고 종료
    if (rear == MAX) { System.out.println("queue full"); return; }
    queue[rear++] = x;
}
```

**예상 결과 (실행 전)**: 1~5를 넣고 3개를 꺼낸 뒤 6을 넣으면 `queue full`

**그 결과가 나온 이유**: 앞쪽 0~2번 칸은 비었지만 `rear`가 이미 5(배열 끝) → 앞칸을 재사용하는 방법이 없음

- Week10 레벨 순회의 배열 큐도 같은 구조 → 노드 수만큼 배열 크기가 필요

---

## 4. 원형 큐 — Linear

**왜 필요한가**: 선형 큐에서 앞쪽 빈칸을 다시 쓰지 못하는 문제 해결

### 4.1 개념

> **쉬운 정의:** 배열의 끝 다음 칸을 다시 처음 칸으로 이어 붙여, 고리처럼 빙빙 돌며 쓰는 큐

- 인덱스를 1 늘릴 때 `(i + 1) % MAX` 사용 → `MAX - 1` 다음은 `0`
- `front == rear`이면 비어 있음
- 가득 찬 상태도 `front == rear`가 되는 문제 → **한 칸을 비워 두는 방식**으로 구분: `(rear + 1) % MAX == front`이면 가득 참

```mermaid
flowchart LR
    Q0["[0]"] --> Q1["[1]"] --> Q2["[2]"] --> Q3["[3]"] --> Q4["[4]"] --> Q0
```

### 4.2 구현

```java
// Circular Queue
static final int MAX = 5;
static int[] cq = new int[MAX];
static int front = 0, rear = 0;   // front: 첫 데이터 칸, rear: 다음에 넣을 칸

// front와 rear가 같으면 빈 큐
static boolean is_empty() { return front == rear; }
static boolean is_full()  { return (rear + 1) % MAX == front; }   // 한 칸은 비워 둠

// rear 칸에 넣고 rear를 한 칸 회전
static void enqueue(int x) {
    // 가득 찼으면 넣지 않고 종료
    if (is_full()) { System.out.println("queue full"); return; }
    cq[rear] = x;
    rear = (rear + 1) % MAX;
}

// front 칸 값을 꺼내고 front를 한 칸 회전
static int dequeue() {
    // 비어 있으면 -1 반환
    if (is_empty()) { System.out.println("queue empty"); return -1; }
    int x = cq[front];
    front = (front + 1) % MAX;
    return x;
}
```

### 4.3 추적

**아주 간단한 핵심 예시**: `enqueue` 1, 2, 3, 4 → `dequeue` 2번 → `enqueue` 5, 6

**예상 결과 (실행 전)**

| 동작 | [0] | [1] | [2] | [3] | [4] | front | rear | 비고 |
|---|---|---|---|---|---|---|---|---|
| 시작 | | | | | | 0 | 0 | empty |
| enqueue 1~4 | 1 | 2 | 3 | 4 | | 0 | 4 | full (`(4+1)%5 == 0`) |
| dequeue ×2 (1, 2 반환) | ~~1~~ | ~~2~~ | 3 | 4 | | 2 | 4 | |
| enqueue 5 | ~~1~~ | ~~2~~ | 3 | 4 | 5 | 2 | 0 | rear가 0으로 회전 |
| enqueue 6 | 6 | ~~2~~ | 3 | 4 | 5 | 2 | 1 | full (`(1+1)%5 == 2`) |

**그 결과가 나온 이유**

- 크기 5 배열에 최대 4개 저장 → 한 칸을 비워 full과 empty를 구분
- `rear`가 4 다음 0으로 돌아가 앞쪽 빈칸을 재사용 → 선형 큐의 문제 해결
- 이후 `dequeue`를 반복하면 3, 4, 5, 6 순서로 나옴 (FIFO 유지)

**주의점**

- 한 칸을 비우지 않으려면 `count` 변수로 저장 개수를 따로 관리 (`count == MAX`면 full)
- 지운 칸의 값(취소선)은 실제로 남아 있지만, `front`~`rear` 범위 밖이라 의미 없는 값

---

## 5. 변형

### 5.1 연결 리스트 큐

- 노드를 `rear`에 붙이고 `front`에서 떼어 냄 → 크기 제한 없음, full 검사 불필요
- `front`·`rear` 참조 두 개를 유지해 삽입·삭제 모두 `O(1)` (연결 리스트는 자료구조 심화 Week01)

### 5.2 덱 (Deque)

> **쉬운 정의:** 앞과 뒤 양쪽에서 넣고 뺄 수 있는 큐

| 쓰는 쪽 | 스택처럼 | 큐처럼 |
|---|---|---|
| 덱 | 한쪽 끝에서만 넣고 빼기 | 한쪽에서 넣고 반대쪽에서 빼기 |

---

## 6. 연산별 시간 복잡도

| 연산 | 원형 큐 (배열) | 연결 리스트 큐 |
|---|---|---|
| enqueue | `O(1)` | `O(1)` |
| dequeue | `O(1)` | `O(1)` |
| 크기 | 고정 (`MAX - 1`개) | 제한 없음 |

---

## 7. Java 컬렉션 대응

| 직접 구현 | Java 표준 | 특징 |
|---|---|---|
| 원형 큐 (배열) | `ArrayDeque` | 내부가 원형 배열, 크기 자동 확장, 큐·스택·덱 모두 사용 |
| 연결 리스트 큐 | `LinkedList` (`Queue` 인터페이스) | 노드 기반 |
| 힙 우선순위 큐 (Week11) | `PriorityQueue` | 최소 힙 |

```java
Queue<Integer> q = new ArrayDeque<>();
q.offer(1); q.offer(2);     // enqueue
q.poll();                   // dequeue → 1
```

- Java에서 스택이 필요할 때도 오래된 `Stack` 클래스 대신 `ArrayDeque`의 `push`·`pop` 권장

---

## 8. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 개념 | FIFO, `rear`에서 넣고 `front`에서 뺌 |
| 선형 큐 | 앞칸 재사용 불가 → 빈자리가 있어도 full |
| 원형 큐 | `(i + 1) % MAX`로 회전, empty `front == rear`, full `(rear + 1) % MAX == front` |
| 용량 | 한 칸 비우는 방식은 `MAX - 1`개 저장 |
| 활용 | BFS, 레벨 순회, 작업 대기열 |

---

## 확인 질문

`MAX = 5`인 원형 큐에서 `front = 3`, `rear = 2`일 때 큐는 비었는지, 가득 찼는지, 몇 개가 들어 있는지?

<details>
<summary>정답 보기</summary>

- 가득 참: `(rear + 1) % MAX = 3 == front`
- 저장 개수 4개: `(rear - front + MAX) % MAX = (2 - 3 + 5) % 5 = 4` → 인덱스 3, 4, 0, 1

</details>

---

- **이전**: [Week01 · 연결 리스트](Week01_Linked_List.md)
- **다음**: [Week03 · 해시 테이블](Week03_Hash_Table.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](../Week01~14.md)
