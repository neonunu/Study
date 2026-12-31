# 자료구조와 함께 배우는 알고리즘 - 2주차

- **이전**: [Week01 · 컴퓨팅 사고](Week01_Computational_Thinking.md)
- **다음**: [Week03 · 분할정복·그리디·MST·백트래킹](Week03_Greedy_Backtracking.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](Week01~14.md)

## 1. 프로그램, 자료구조, 알고리즘

프로그램은 **자료구조**에 저장된 데이터를 **알고리즘**으로 처리하는 구조

```text
프로그램 = 자료구조 + 알고리즘
```

```mermaid
flowchart LR
    A["입력 데이터"] --> B["자료구조<br/>데이터 저장과 구성"]
    B --> C["알고리즘<br/>문제 해결 절차"]
    C --> D["출력 결과"]
```

### 주요 자료구조

| 구분 | 예 |
|---|---|
| 기본 자료형 | `int`, `float`, `double`, `char` |
| 데이터 묶음 | 배열, 클래스 |
| 선형 자료구조 | 스택, 큐, 연결 리스트 |
| 비선형 자료구조 | 트리, 그래프 |

#### 선형·비선형 자료구조의 차이

> **쉬운 정의:** 데이터가 한 줄로 이어져 있으면 선형, 한 데이터에서 여러 갈래로 뻗어 나가면 비선형

| 구분 | 연결 형태 | 예 | 이 과목에서 다루는 곳 |
|---|---|---|---|
| 선형 | 앞·뒤 1:1 | 배열, 스택, 큐, 연결 리스트 | 배열 Week02·05·06, 스택 Week09, 큐·연결 리스트 자료구조 심화 |
| 비선형 (계층) | 부모 1 : 자식 여러 개 | 트리, 힙 | 트리·BST Week10, 힙 Week11 |
| 비선형 (망) | 다 : 다 | 그래프 | MST Week03, DFS Week09, BFS 자료구조 심화 |

- 선형 구조는 "다음 값"이 하나뿐 → 반복문 하나로 처음부터 끝까지 순회
- 비선형 구조는 갈림길이 있음 → 재귀나 스택·큐를 이용한 순회 필요

---

## 2. 알고리즘의 정의와 조건

특정한 목표를 해결하기 위해 컴퓨터가 수행할 명령어를 순서대로 정리한 절차

### 알고리즘의 5가지 조건

| 번호 | 조건 | 한글 뜻 | 의미 |
|---|---|---|---|
| 1 | Input | 입력 | 필요한 데이터를 0개 이상 입력 |
| 2 | Output | 출력 | 처리 결과를 1개 이상 출력 |
| 3 | Definiteness | 명확성 | 명령의 내용과 실행 순서가 명확한 상태 |
| 4 | Finiteness | 유한성 | 정해진 단계 수행 후 반드시 종료 |
| 5 | Effectiveness | 효과성·실행 가능성 | 실제 실행 가능한 연산으로 구성 |

```mermaid
flowchart LR
    A(["시작"]) --> B[/"입력"/]
    B --> C["명확하고 실행 가능한 처리"]
    C --> D[/"출력"/]
    D --> E(["종료"])
```

---

## 3. 알고리즘의 표현

| 번호 | 표현 방법 | 특징 |
|---|---|---|
| 1 | 자연어 | 일반적인 문장으로 처리 과정 표현 |
| 2 | 그래픽 | 순서도와 구조도로 실행 흐름 표현 |
| 3 | 의사코드 | 프로그래밍 언어와 비슷한 형태로 표현 |
| 4 | 프로그래밍 언어 | C, Python, Java 등 실제 코드로 표현 |

### 보편적인 명령문

| 명령문 | 용도 | 예 |
|---|---|---|
| 대입문 | 값을 변수에 저장 | `sum = sum + data` |
| 조건문 | 조건에 따라 실행 분기 | `if (data > max)` |
| 반복문 | 조건 또는 횟수에 따라 반복 | `while`, `for` |
| 입출력문 | 데이터 입력과 결과 출력 | `Scanner`, `System.out.println` |
| 함수 호출문 | 분리된 기능 실행 | `find_max(data, n)` |

### 조건문의 선택 구조

`Alternative`는 조건에 따라 선택할 수 있는 실행 경로를 의미

| 구조 | 한글 뜻 | 실행 방식 |
|---|---|---|
| Single Alternative | 단일 선택 | 조건이 참일 때만 문장 실행 |
| Double Alternative | 이중 선택 | 참과 거짓 중 하나의 문장 실행 |
| Multi Alternative | 다중 선택 | 여러 조건 중 처음 만족하는 문장 실행 |

```java
// Single Alternative - 단일 선택
if (score >= 60) {
    System.out.println("Pass");
}

// Double Alternative - 이중 선택
if (score >= 60) {
    System.out.println("Pass");
} else {
    System.out.println("Fail");
}

// Multi Alternative - 다중 선택
if (score >= 90) {
    grade = 'A';
} else if (score >= 80) {
    grade = 'B';
} else if (score >= 70) {
    grade = 'C';
} else {
    grade = 'F';
}
```

### 주요 연산자

```text
산술 연산자 : +, -, *, /, %
비교 연산자 : <, <=, >, >=, !=, ==
논리 연산자 : &&(AND), ||(OR), !(NOT)
```

알고리즘 작성 시 시작과 끝, 제어문의 범위, 문장의 끝, 들여쓰기, 주석을 명확하게 표현

---

## 4. 알고리즘 작성과 구현

### 작성 단계

1. **문제 파악** - 해결해야 할 목표 확인
2. **문제 재정의** - 입력 변수와 출력 변수 결정
3. **알고리즘 구상** - 예시 데이터를 사용한 실행 과정 시뮬레이션
4. **알고리즘 검토** - 여러 테스트 케이스로 수정·보완

```mermaid
flowchart LR
    A["문제 파악"] --> B["입력·출력 정의"]
    B --> C["알고리즘 구상"]
    C --> D["테스트와 검토"]
    D -->|"오류·누락"| C
    D -->|"완성"| E["Java 코드 구현"]
```

### 구현 전 확인 사항

| 확인 항목 | 핵심 내용 |
|---|---|
| 일반·예외 상황 | 모든 경우가 포함되는지 확인 |
| 조건과 반복 | 조건식과 반복 횟수 확인 |
| 변수와 배열 | 자료형과 배열 크기 확인 |
| 계산 방식 | 정수 나눗셈과 형 변환 확인 |
| 사용자 입력 | 입력 전에 필요한 값 안내 |

### 평균 계산 예 — Brute Force · Linear

입력한 `n`개 성적의 평균을 계산하는 알고리즘

```text
START
    sum = 0
    read(n)

    for i = 0 to n - 1
        read(data)
        sum = sum + data
    endfor

    avg = sum / n
    print(avg)
END
```

```java
// Average
import java.util.Scanner;

public class Main {
    // n개의 정수를 입력받아 평균 출력
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n, data, sum = 0;
        double avg;

        System.out.print("데이터 개수: ");
        n = sc.nextInt();

        // 데이터 개수가 1 미만이면 종료
        if (n <= 0) {
            System.out.println("데이터 개수는 1 이상이어야 합니다.");
            System.exit(1);
        }

        // 값을 하나씩 읽어 합계에 누적
        for (int i = 0; i < n; i++) {
            data = sc.nextInt();
            sum += data;
        }

        avg = (double) sum / n;
        System.out.printf("평균: %.2f%n", avg);
    }
}
```

`(double)sum / n`을 사용해 정수 나눗셈으로 소수 부분이 사라지는 문제 방지

---

## 5. 알고리즘 설계 방법론

### 1. Divide and Conquer (분할 정복)

> **쉬운 정의:** 큰 문제를 작게 쪼개 각각 풀고 합치는 방법

**왜 필요한가**: 큰 문제를 한 번에 풀기 어렵거나 느릴 때, 작은 같은 문제로 바꿔 해결

큰 문제를 작은 문제로 나누어 해결한 후 결과를 합치는 방식

- 분할 과정: Top-down 방식
- 정복·결합 과정: Bottom-up 방식
- 대표 예: 이진 탐색, 병합 정렬, 퀵 정렬

```mermaid
flowchart TD
    A["큰 문제"] --> B["작은 문제 1"]
    A --> C["작은 문제 2"]
    B --> D["부분 문제 해결"]
    C --> E["부분 문제 해결"]
    D --> F["결과 결합"]
    E --> F
```

**주의점**: 부분 문제가 원래보다 작아지지 않으면 재귀가 끝나지 않음

### 2. Greedy Method (탐욕법)

> **쉬운 정의:** 지금 가장 좋아 보이는 것을 고르고 되돌리지 않는 방법

**왜 필요한가**: 모든 경우를 따지지 않고 빠르게 답을 구성

현재 상황에서 가장 좋아 보이는 선택을 반복하는 방식

- 대표 예: 거스름돈 계산, 최소 신장 트리, 최단 경로 탐색
- 문제의 조건에 따라 전체 최적해를 보장하지 못할 수 있는 방식

**주의점**: 문제에 따라 최적해가 아닐 수 있음

### 3. Backtracking (백트래킹)

> **쉬운 정의:** 가 보고 막히면 되돌아와 다른 길을 고르는 방법

**왜 필요한가**: 가능한 선택을 빠짐없이 확인하면서 답이 안 되는 길은 일찍 중단

해를 탐색하다 진행할 수 없으면 이전 단계로 돌아가 다른 경로를 선택하는 방식

- 재귀 호출 또는 스택의 LIFO 구조 활용
- LIFO: 마지막에 저장된 데이터가 가장 먼저 나오는 구조
- 대표 예: 미로 찾기, 스도쿠, N-Queen 문제

**주의점**: 경우의 수가 많으면 실행 시간이 급증

### 설계 방법 비교

| 방법 | 처리 방식 | 대표 예 |
|---|---|---|
| 분할 정복 | 분할 → 해결 → 결합 | 병합 정렬 |
| 탐욕법 | 현재의 최선 선택 반복 | 거스름돈 계산 |
| 백트래킹 | 탐색 실패 시 이전 단계로 복귀 | 미로 찾기 |

---

## 6. 배열을 활용한 알고리즘

### 최댓값 구하기 — Brute Force · Linear

> **쉬운 정의:** 지금까지 본 값 중 가장 큰 값을 기억하며 끝까지 확인하는 방법

**왜 필요한가**: 정렬하지 않고 한 번의 순회로 최댓값 확인 가능

첫 번째 데이터를 최댓값으로 설정한 후 나머지 데이터와 비교하는 방식

```text
read(n)
read(data)
max = data

for count = 1 to n - 1
    read(data)
    if data > max
        max = data
    endif
endfor

print(max)
```

**주의점**: 초깃값을 `0`으로 두면 값이 모두 음수일 때 오답 → 첫 원소로 초기화

### 자주 사용되는 처리 방식

| 문제 | 핵심 처리 |
|---|---|
| 0이 아닌 값의 곱 | `mult`를 1로 초기화한 후 `data != 0`인 값만 곱셈 |
| 모든 값이 0인 경우 | `allzero` 변수를 사용해 결과를 0으로 변경 |
| 평균 이상 데이터 수 | 첫 반복에서 평균 계산, 두 번째 반복에서 `scores[i] >= avg` 비교 `🟨 빈칸 정답` |
| 학생 성적과 등수 | 학번·성적을 2차원 배열에 저장한 후 높은 점수의 수 + 1 계산 |

```mermaid
flowchart LR
    A["배열에 데이터 저장"] --> B["합계와 평균 계산"]
    B --> C["배열 다시 순회"]
    C --> D["조건을 만족하는 데이터 수 계산"]
```

### 배열의 메모리 구조

> **쉬운 정의:** 배열은 같은 크기의 칸이 메모리에 빈틈없이 한 줄로 붙어 있는 구조

- **위치 계산**: `a[i]`의 위치 = 시작 위치 + `i` × 원소 크기 → JVM이 계산 한 번으로 접근, `O(1)` (코드에서 주소는 볼 수 없음)
- **중간 삽입·삭제**: 뒤쪽 값을 한 칸씩 밀거나 당겨야 함 → 최악 `O(n)` (Week05 배열 삭제)

**아주 간단한 핵심 예시**

```java
int[] a = {10, 20, 30, 40, 50};
// Java는 원소의 주소를 볼 수 없음: 길이와 인덱스로 접근
System.out.println(a.length);
System.out.println(a[4]);   // 시작 위치에서 4칸 뒤의 원소
```

**예상 결과 (실행 전)**: `5`, `50`

**그 결과가 나온 이유**: 배열 길이는 `a.length`로 알 수 있고, `a[4]`는 시작에서 4칸 뒤인 마지막 원소

**주의점**

- Java는 실행 중에 인덱스 범위를 검사함 → `a[5]`를 읽으면 `ArrayIndexOutOfBoundsException` 발생
- 크기를 실행 중에 늘릴 수 없음 → 크기가 자주 바뀌면 연결 리스트(자료구조 심화 Week01) 또는 `ArrayList` 사용

---

## 7. Java 메서드

반복되는 기능을 독립적인 코드로 분리한 구조

### 함수 구성 요소

```text
Java 메서드
├── 메서드 선언부(이름, 매개변수, 반환형)
├── 메서드 정의(본문)
└── 메서드 호출
(C와 달리 원형 선언은 필요 없음)
```

```java
// Power
public class Main {
    // my_pow를 호출해 2의 3제곱 출력
    public static void main(String[] args) {
        int result = my_pow(2, 3);  // 메서드 호출
        System.out.println(result);
    }

    static int my_pow(int x, int y)  // 메서드 정의 (원형 선언 불필요)
    {
        int result = 1;

        // y번 반복해 x를 곱함
        for (int i = 0; i < y; i++) {
            result *= x;
        }

        return result;
    }
}
```

### 매개변수 전달

| 방식 | 특징 |
|---|---|
| 일반 변수 | 값이 복사되는 Call by Value 방식 |
| 1차원 배열 | 배열을 가리키는 참조가 값으로 전달 |
| 2차원 배열 | 배열의 배열을 가리키는 참조 전달: `int[][] data` |

```mermaid
flowchart LR
    A["main 함수<br/>scores 배열"] -->|"배열 이름과 크기 전달"| B["find_avg"]
    A -->|"배열 이름과 크기 전달"| C["find_max"]
    A -->|"배열 이름·크기·학번 전달"| D["find_rank"]
```

#### 배열 매개변수와 `length`

> **쉬운 정의:** 메서드에 배열을 넘기면 배열을 복사하지 않고 "어느 배열인지"를 가리키는 참조를 넘기며, 배열이 자기 길이를 알고 있음

```java
public class Main {
    // 매개변수 a는 main의 배열을 가리키는 참조
    static void print_size(int[] a) {
        System.out.println("메서드 안: " + a.length);
    }

    // 배열을 메서드에 전달해 길이 확인
    public static void main(String[] args) {
        int[] data = new int[10];
        System.out.println("main: " + data.length);
        print_size(data);
    }
}
```

**예상 결과 (실행 전)**: `main: 10`, `메서드 안: 10`

**그 결과가 나온 이유**

- `data`와 `a`는 같은 배열 객체를 가리킴
- 길이는 배열 객체에 저장되어 있어 메서드 안에서도 `a.length`가 그대로 10

**주의점**

- 참조가 넘어가므로 메서드 안에서 `a[i]`를 바꾸면 원래 배열도 바뀜
- 매개변수 `a`에 새 배열을 대입해도 호출한 쪽의 `data`는 바뀌지 않음

### 학생 성적 처리 함수 — Brute Force · Linear

`sdata[i][0]`은 학번, `sdata[i][1]`은 성적을 의미하는 구조

```java
// Student Scores
// 학생 성적의 평균 계산
static double find_avg(int[][] sdata, int n)
{
    int sum = 0;

    // 모든 학생의 점수를 합산
    for (int i = 0; i < n; i++) {
        sum += sdata[i][1];
    }

    return (double) sum / n;
}

// 학생 성적 중 최고점 탐색
static int find_max(int[][] sdata, int n)
{
    int max = sdata[0][1];

    // 현재 최댓값보다 큰 점수로 갱신
    for (int i = 1; i < n; i++) {
        if (sdata[i][1] > max) {  // 🟨 빈칸 정답
            max = sdata[i][1];
        }
    }

    return max;
}

// 해당 학번의 등수 계산 (없으면 -1)
static int find_rank(int[][] sdata, int n, int sid)
{
    int jumsu = -1;
    int rank = 0;

    // 조회할 학번의 점수 탐색
    for (int i = 0; i < n; i++) {
        if (sdata[i][0] == sid) {
            jumsu = sdata[i][1];  // 🟨 빈칸 정답
            break;
        }
    }

    if (jumsu == -1) {
        return -1;
    }

    // 점수가 더 높은 학생 수만큼 등수 증가
    for (int i = 0; i < n; i++) {
        if (sdata[i][1] > jumsu) {  // 🟨 빈칸 정답
            rank++;
        }
    }

    return rank + 1;
}
```

---

## 8. 수업자료 빈칸 정답

### 곱셈 퀴즈

| 문제 | 정답 |
|---|---|
| 출제되는 곱셈 | `20×12`, `21×13`, `22×14`, `23×15`, `24×16` |
| 문제당 기회 | `2번` |
| 시도 횟수 확인 | `try` |
| 정답 여부 확인 | `ok` |

```java
// Multiplication Quiz
if (dab == (k + 10) * (k + 2)) {  // 🟨 빈칸 정답
    System.out.println("Correct!!");
}
```

두 번 모두 틀린 경우 정답 출력

```java
// Multiplication Quiz
tryCount++;   // try는 Java 예약어라 변수 이름으로 쓸 수 없음

// 시도 횟수가 남았으면 다시 입력 안내
if (tryCount < 2) {
    System.out.println("Try Again!!");
} else {
    System.out.println("정답: " + (k + 10) * (k + 2));  // 🟨 수정 정답
}
```

### 배열과 함수

```java
// Array Method Practice
// 평균 이상인 데이터의 수
if (scores[i] >= avg) {                // 🟨 빈칸 정답
    over_count++;
}

// 배열을 메서드의 매개변수로 전달
System.out.println("곱: " + multex(data, n));  // 🟨 빈칸 정답

// 최고점 갱신
if (sdata[i][1] > max) {               // 🟨 빈칸 정답
    max = sdata[i][1];
}

// 학번에 해당하는 성적 저장
jumsu = sdata[i][1];                    // 🟨 빈칸 정답

// 자신보다 점수가 높은 학생의 수 계산
if (sdata[i][1] > jumsu) {             // 🟨 빈칸 정답
    rank++;
}
```

---

## 9. 핵심 주의 사항

| 상황 | 올바른 처리 |
|---|---|
| 평균 계산 | `avg = (double)sum / n` |
| 최댓값 초기화 | 임의의 0보다 첫 번째 데이터 사용 |
| 여러 값의 곱 | `mult = 1`로 초기화 |
| 반복문 | 반복 변수 증가와 종료 조건 확인 |
| 배열 입력 | 선언된 최대 크기를 넘지 않도록 확인 |
| 2차원 배열 | 행은 학생, 열은 학번·성적으로 구분 |
| Java 실행 | 파일을 `Main.java`로 저장 후 `javac Main.java && java Main` |

## 전체 구조

```text
알고리즘 기초
├── 프로그램 = 자료구조 + 알고리즘
├── 정의와 5가지 조건
├── 표현 방법과 기본 명령문
├── 작성·검토·구현 과정
├── 분할 정복·탐욕법·백트래킹
├── 배열을 활용한 데이터 처리
└── Java 메서드와 배열 매개변수
```

---

## 10. 구현 연습: 0이 아닌 값의 곱 — Brute Force · Linear

`n`개의 정수를 입력받아 0이 아닌 값만 곱한 결과를 출력하는 알고리즘

모든 입력값이 0인 경우 결과로 0 출력

### 입력과 출력

| 구분 | 변수 | 의미 |
|---|---|---|
| 입력 | `n` | 입력할 데이터 개수 |
| 입력 | `x` | 입력받은 정수 |
| 출력 | `mult` | 0이 아닌 값의 곱 |
| 상태 확인 | `allzero` | 모든 입력값이 0인지 확인 |
| 반복 제어 | `i` | 반복 횟수 관리 |

### 슈도코드

```text
START
    mult = 1
    allzero = 1

    read(n)

    for i = 0 to n - 1 do
        read(x)

        if x != 0 then
            mult = mult * x
            allzero = 0
        endif
    endfor

    if allzero == 1 then
        mult = 0
    endif

    print(mult)
END
```

### 실행 구조도

```mermaid
flowchart TD
    A([시작]) --> B["mult = 1<br/>allzero = 1"]
    B --> C[/데이터 개수 n 입력/]
    C --> D["i = 0"]
    D --> E{"i < n ?"}
    E -->|예| F[/정수 x 입력/]
    F --> G{"x != 0 ?"}
    G -->|예| H["mult = mult × x<br/>allzero = 0"]
    G -->|아니요| I["곱셈 생략"]
    H --> J["i = i + 1"]
    I --> J
    J --> E
    E -->|아니요| K{"allzero == 1 ?"}
    K -->|예| L["mult = 0"]
    K -->|아니요| M[/mult 출력/]
    L --> M
    M --> N([종료])
```

### Java 코드

```java
// Product of Non-Zero Values
import java.util.Scanner;

public class Main {
    // 입력한 정수 중 0이 아닌 값의 곱 출력
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n, i, x;
        int allzero = 1;
        long mult = 1;

        System.out.print("데이터 개수: ");
        n = sc.nextInt();

        if (n <= 0) {
            System.out.println("데이터 개수는 1 이상이어야 합니다.");
            System.exit(1);
        }

        System.out.printf("%d개의 정수 입력: ", n);

        // 정수를 하나씩 읽어 처리
        for (i = 0; i < n; i++) {
            x = sc.nextInt();

            // 0이 아닌 값만 곱함
            if (x != 0) {
                mult *= x;       // 🟨 mult = mult * x
                allzero = 0;
            }
        }

        // 모두 0이면 결과를 0으로 처리
        if (allzero == 1) {
            mult = 0;
        }

        System.out.printf("0이 아닌 값의 곱: %d%n", mult);
    }
}
```

### 실행 예시

```text
데이터 개수: 7
7개의 정수 입력: 3 4 0 1 10 0 5
0이 아닌 값의 곱: 600
```

계산 과정:

```text
3 × 4 × 1 × 10 × 5 = 600
```

### 모든 값이 0인 경우

```text
데이터 개수: 4
4개의 정수 입력: 0 0 0 0
0이 아닌 값의 곱: 0
```

### 핵심 처리

```text
mult = 1
└── 곱셈을 위한 초기값

allzero = 1
└── 모든 값이 0이라고 가정

x != 0
├── mult에 x를 곱하기
└── allzero를 0으로 변경

allzero == 1
└── 모든 입력값이 0이므로 mult를 0으로 변경
```

---

- **이전**: [Week01 · 컴퓨팅 사고](Week01_Computational_Thinking.md)
- **다음**: [Week03 · 분할정복·그리디·MST·백트래킹](Week03_Greedy_Backtracking.md)
- **전체 정리**: [자료구조 Week01~14 통합 정리](Week01~14.md)
