# Week01 연결 리스트

- **이어지는 수업 노트**: Week02 배열의 메모리 구조, Week05 배열 삭제, Week10 링크로 표현한 이진 트리(`left_child`, `right_child`)
- **예제 언어**: C (마지막에 Java 컬렉션 대응표)
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 구조 | 노드 = 데이터 + 다음 노드 주소 |
| 연산 | 맨 앞 삽입, 중간 삽입, 삭제, 순회, 메모리 해제 |
| 비교 | 배열과 연결 리스트의 연산별 시간 복잡도 |
| 변형 | 이중 연결 리스트, 원형 연결 리스트 |

---

## 2. 연결 리스트란

> **쉬운 정의:** 메모리 여기저기에 흩어진 칸들을 "다음 칸은 저기"라는 쪽지(주소)로 줄줄이 이어 놓은 구조

- **노드(node)**: 데이터와 다음 노드의 주소(링크)를 함께 담은 단위
- **head**: 첫 번째 노드의 주소, 리스트 전체의 출발점
- **NULL**: 마지막 노드의 링크 값, "다음 노드 없음"

```mermaid
flowchart LR
    H["head"] --> A["10 | •"] --> B["20 | •"] --> C["30 | NULL"]
```

**왜 필요한가**

- 배열은 크기가 고정되고, 중간에 넣거나 빼려면 뒤쪽 값을 전부 밀거나 당겨야 함 (Week05 배열 삭제)
- 연결 리스트는 링크만 바꾸면 삽입·삭제 끝 → 크기도 필요할 때마다 노드를 만들어 늘림

```c
typedef struct node {
    int data;
    struct node *next;   // 다음 노드의 주소
} Node;
```

- Week10 이진 트리 노드(`left_child`, `right_child`)는 링크가 2개인 연결 구조

---

## 3. 기본 연산

### 3.1 노드 만들기와 맨 앞 삽입

```c
// 새 노드를 만들어 리스트 맨 앞에 붙이고, 새 head 반환
Node *push_front(Node *head, int data) {
    Node *p = malloc(sizeof(Node));
    // 메모리 할당 실패 시 리스트를 그대로 반환
    if (p == NULL) return head;
    p->data = data;
    p->next = head;      // 새 노드가 기존 첫 노드를 가리킴
    return p;            // 새 노드가 새로운 head
}
```

### 3.2 순회

```c
// head부터 NULL을 만날 때까지 따라가며 출력
void print_list(const Node *head) {
    for (const Node *p = head; p != NULL; p = p->next) {
        printf("%d -> ", p->data);
    }
    printf("NULL\n");
}
```

**아주 간단한 핵심 예시**

```c
Node *head = NULL;
head = push_front(head, 30);
head = push_front(head, 20);
head = push_front(head, 10);
print_list(head);
```

**예상 결과 (실행 전)**: `10 -> 20 -> 30 -> NULL`

**그 결과가 나온 이유**: 맨 앞 삽입이라 나중에 넣은 10이 가장 앞, 처음 넣은 30이 가장 뒤

### 3.3 중간 삽입

> **쉬운 정의:** 줄 사이에 끼어들 때 "내 다음 사람"을 먼저 정하고, 그다음 "앞사람의 다음"을 나로 바꾸는 것

```c
// prev 노드 바로 뒤에 새 노드 삽입
void insert_after(Node *prev, int data) {
    // 기준 노드가 없으면 삽입 불가
    if (prev == NULL) return;
    Node *p = malloc(sizeof(Node));
    if (p == NULL) return;
    p->data = data;
    p->next = prev->next;   // ① 새 노드가 prev의 다음 노드를 가리킴
    prev->next = p;         // ② prev가 새 노드를 가리킴
}
```

```mermaid
flowchart LR
    A["10"] -->|"② 바뀐 링크"| N["15 (새 노드)"]
    N -->|"① 먼저 연결"| B["20"]
    B --> C["30"]
```

**주의점**: ①과 ②의 순서를 바꾸면 `prev->next`가 먼저 덮어써져 20 이후의 노드 주소를 잃어버림

### 3.4 삭제

```c
// 값이 key인 첫 노드를 삭제하고 새 head 반환
Node *delete_value(Node *head, int key) {
    Node *prev = NULL, *cur = head;

    // key를 찾을 때까지 이동
    while (cur != NULL && cur->data != key) {
        prev = cur;
        cur = cur->next;
    }
    // 찾지 못하면 변경 없음
    if (cur == NULL) return head;

    // 첫 노드 삭제면 head가 바뀜
    if (prev == NULL) head = cur->next;
    else prev->next = cur->next;   // 앞 노드가 삭제 노드를 건너뛰게 연결

    free(cur);                     // 삭제한 노드의 메모리 반환
    return head;
}
```

**예상 결과 (실행 전)**: `10 -> 15 -> 20 -> 30`에서 `delete_value(head, 15)` → `10 -> 20 -> 30 -> NULL`, `delete_value(head, 10)` → `20 -> 30 -> NULL`

**그 결과가 나온 이유**

- 15 삭제: 앞 노드 10의 `next`가 20을 가리키도록 바꾼 뒤 15를 `free`
- 10 삭제: 앞 노드가 없으므로(`prev == NULL`) `head`를 20으로 변경

### 3.5 전체 메모리 해제

```c
// 모든 노드를 앞에서부터 해제
void free_list(Node *head) {
    while (head != NULL) {
        Node *next = head->next;   // 해제 전에 다음 주소 보관
        free(head);
        head = next;
    }
}
```

**주의점**

- `free(head)` 뒤에 `head->next`를 읽으면 이미 반환한 메모리 접근 → 다음 주소를 먼저 보관
- `malloc`한 노드를 해제하지 않으면 메모리 누수

---

## 4. 배열과 연결 리스트 비교

| 연산 | 배열 | 연결 리스트 (단일) |
|---|---|---|
| `i`번째 값 접근 | `O(1)` (주소 계산) | `O(n)` (처음부터 따라감) |
| 맨 앞 삽입·삭제 | `O(n)` (전부 이동) | `O(1)` |
| 중간 삽입·삭제 (위치를 알 때) | `O(n)` | `O(1)` (링크만 변경) |
| 값 탐색 | `O(n)`, 정렬되어 있으면 이진 탐색 `O(log n)` | `O(n)` (이진 탐색 불가) |
| 크기 변경 | 고정 (다시 할당) | 자유 |
| 추가 메모리 | 없음 | 노드마다 링크 1개 |

- 연결 리스트에서 이진 탐색이 안 되는 이유: 가운데 노드로 바로 갈 수 없음 (Week06 이진 탐색은 `O(1)` 접근이 전제)
- Week11 우선순위 큐 비교표의 "순서 없는·정렬된 연결 리스트" 행이 이 표의 삽입·탐색 비용에서 나온 값

---

## 5. 변형

| 종류 | 구조 | 장점 |
|---|---|---|
| **이중 연결 리스트** | 노드마다 `prev`, `next` 두 링크 | 뒤로도 이동 가능, 노드 주소만 알면 `O(1)` 삭제 |
| **원형 연결 리스트** | 마지막 노드가 첫 노드를 가리킴 | 끝에서 처음으로 바로 이어짐 (차례 돌리기) |

```c
typedef struct dnode {
    int data;
    struct dnode *prev;   // 앞 노드
    struct dnode *next;   // 뒤 노드
} DNode;
```

---

## 6. Java 컬렉션 대응

| C 구현 | Java | 특징 |
|---|---|---|
| 배열 + 크기 재할당 | `ArrayList` | 내부가 배열, 인덱스 접근 `O(1)`, 공간이 부족하면 더 큰 배열로 복사 |
| 이중 연결 리스트 | `LinkedList` | 앞·뒤 삽입·삭제 `O(1)`, `get(i)`는 `O(n)` |

- 실무에서는 대부분 `ArrayList` 사용 → 메모리가 연속이라 순회가 빠르고, 중간 삽입이 많은 경우가 드묾

---

## 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 구조 | 노드 = 데이터 + 다음 주소, 마지막은 `NULL` |
| 삽입 | 새 노드의 `next`를 먼저 연결한 뒤 앞 노드의 `next` 변경 |
| 삭제 | 앞 노드가 건너뛰게 연결 → `free`, 첫 노드면 `head` 변경 |
| 비교 | 접근은 배열 `O(1)`, 위치를 아는 삽입·삭제는 리스트 `O(1)` |
| 메모리 | `malloc`한 노드는 반드시 `free` |

---

## 확인 질문

`insert_after()`에서 `prev->next = p;`를 `p->next = prev->next;`보다 먼저 실행하면 어떤 일이 생기는지?

<details>
<summary>정답 보기</summary>

- `prev->next`가 새 노드 `p`로 먼저 바뀜 → 이어서 `p->next = prev->next`는 `p` 자기 자신을 가리킴
- 원래 `prev` 뒤에 있던 노드들의 주소를 잃어버려 리스트가 끊기고, `p`에서 자기 자신으로 도는 순환이 생김

</details>

---

- **다음**: [Week02 · 큐](Week02_Queue.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](../Week01~14.md)
