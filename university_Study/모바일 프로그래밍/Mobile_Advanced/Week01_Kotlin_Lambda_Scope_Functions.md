# Week01 람다·고차 함수·확장 함수·스코프 함수

- **이어지는 수업 노트**: [Week03 변수와 함수](../Week03_Kotlin_Variables_Functions.md), [Week04 Kotlin과 Python 비교](../Week04_Kotlin_vs_Python.md), [Week14 StudentItem의 `onDeleteClick: () -> Unit`](../Week14_MVVM_Compose.md#5-3-studentitem--item_studentxml)
- **예제 언어**: Kotlin (`fun main()`으로 실행하는 순수 코틀린 코드)
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 손으로 추적해 확인한 값

---

## 1. 한눈에 보는 내용

| 구분 | 핵심 | 안드로이드에서 보이는 곳 |
|---|---|---|
| 람다 | 이름 없는 함수 값 `{ x -> x * 2 }` | `setOnClickListener { }`, `onClick = { }` |
| 고차 함수 | 함수를 인자로 받거나 반환하는 함수 | `StudentItem(onDeleteClick = ...)` |
| 확장 함수 | 기존 클래스에 함수를 붙여 쓰는 문법 | `"...".toUri()`, `Modifier.padding()` |
| 스코프 함수 | 객체 하나를 잠깐 다루는 블록 (`let`·`run`·`with`·`apply`·`also`) | `binding.apply { }`, `intent.apply { putExtra() }` |

---

## 2. 람다

> **쉬운 정의:** 이름 없이 바로 만들어 변수에 담거나 다른 함수에 넘길 수 있는 짧은 함수

- **람다(lambda)**: `{ 매개변수 -> 본문 }` 형태의 함수 리터럴, 마지막 식의 값이 반환값
- **함수 타입**: `(Int) -> Int`처럼 "받는 타입 → 돌려주는 타입"으로 표기
- **`it`**: 매개변수가 하나일 때 이름을 생략하면 자동으로 붙는 이름

```kotlin
fun main() {
    val square: (Int) -> Int = { x -> x * x }
    val add = { a: Int, b: Int -> a + b }

    println(square(4))
    println(add(2, 3))

    val nums = listOf(1, 2, 3, 4, 5)
    println(nums.filter { it % 2 == 0 }.map { it * 10 })
}
```

**예상 결과 (실행 전)**

```text
16
5
[20, 40]
```

- **이유**
  - `square(4)` → `4 * 4`
  - `filter`가 짝수 `[2, 4]`만 남기고, `map`이 각각 10을 곱함
- **주의점**: 람다 안에 `return`을 쓰면 람다가 아니라 바깥 함수가 끝남 → 람다의 값은 마지막 식으로 돌려줌

---

## 3. 고차 함수

> **쉬운 정의:** "무엇을 할지"를 함수로 받아서, 받은 함수를 대신 실행해 주는 함수

- **고차 함수(higher-order function)**: 함수를 매개변수로 받거나 함수를 반환하는 함수
- **후행 람다(trailing lambda)**: 마지막 인자가 함수면 괄호 밖 `{ }`로 꺼내 쓰는 문법
- **함수 참조**: 이미 있는 함수를 `::함수이름`으로 넘김

```kotlin
fun calc(a: Int, b: Int, op: (Int, Int) -> Int): Int = op(a, b)

fun mul(a: Int, b: Int): Int = a * b

fun repeatTwice(action: () -> Unit) {
    action()
    action()
}

fun main() {
    println(calc(6, 3) { x, y -> x - y })   // 후행 람다
    println(calc(6, 3, ::mul))              // 함수 참조
    repeatTwice { println("Hi") }
}
```

**예상 결과 (실행 전)**

```text
3
18
Hi
Hi
```

- **이유**: `calc`는 계산 방법을 모르고, 받은 `op`에 `a`, `b`를 넘겨 실행만 함
- **수업 연결**
  - `binding.buttonPlus.setOnClickListener { viewModel.increment() }` → 클릭 때 실행할 람다를 넘기는 후행 람다
  - Week14 `StudentItem(student, onDeleteClick: () -> Unit)` → 삭제 동작을 함수로 받는 고차 함수
  - Week14 `StudentListScreen(onAddClick: (String) -> Unit)` → 입력한 이름 하나를 받는 함수 타입

---

## 4. 확장 함수

> **쉬운 정의:** 남이 만든 클래스(String, Int 등)를 고치지 않고, 바깥에서 그 클래스용 함수를 하나 붙여 쓰는 방법

- **확장 함수(extension function)**: `fun 클래스.함수이름()` 형태, 본문의 `this`가 그 객체
- **실제 동작**: 클래스를 바꾸지 않음, 첫 번째 인자로 객체를 받는 일반 함수로 컴파일됨

```kotlin
fun String.addExclamation(): String = this + "!"
fun Int.isEvenNumber(): Boolean = this % 2 == 0

fun main() {
    println("Hello".addExclamation())
    println(7.isEvenNumber())
}
```

**예상 결과 (실행 전)**

```text
Hello!
false
```

- **이유**: `"Hello".addExclamation()`에서 `this`는 `"Hello"`
- **안드로이드 예**: `Modifier.padding()`, `Modifier.fillMaxWidth()`, `"https://...".toUri()` 모두 확장 함수
- **주의점**: 클래스의 `private` 멤버에는 접근 불가, 같은 이름의 멤버 함수가 있으면 멤버 함수가 우선

---

## 5. 스코프 함수

> **쉬운 정의:** 객체 하나를 잡고 `{ }` 안에서 그 객체를 여러 번 다룬 뒤, 객체 자체나 계산 결과를 돌려주는 도구

| 함수 | 블록 안 객체 이름 | 돌려주는 값 | 자주 쓰는 상황 |
|---|---|---|---|
| `let` | `it` | 블록의 마지막 값 | null이 아닐 때만 실행 `?.let { }` |
| `run` | `this` | 블록의 마지막 값 | 객체로 계산한 결과 하나 얻기 |
| `with(obj)` | `this` | 블록의 마지막 값 | 확장 함수가 아닌 형태, 여러 속성 읽기 |
| `apply` | `this` | **객체 자신** | 객체 생성 직후 설정 |
| `also` | `it` | **객체 자신** | 로그 출력 등 부가 작업 |

- **고르는 기준 2개**
  - 결과로 객체 자신이 필요 → `apply`, `also`
  - 계산 결과가 필요 → `let`, `run`, `with`

```kotlin
data class Student(var name: String = "", var grade: Int = 1)

fun main() {
    val s = Student().apply {
        name = "Kim"
        grade = 2
    }
    println(s)

    val nickname: String? = null
    val length = nickname?.let { it.length } ?: 0
    println(length)

    val info = with(s) { "$name / ${grade}학년" }
    println(info)

    val list = mutableListOf(1, 2).also { println("before: $it") }
    list.add(3)
    println(list)

    val total = s.run { grade * 10 }
    println(total)
}
```

**예상 결과 (실행 전)**

```text
Student(name=Kim, grade=2)
0
Kim / 2학년
before: [1, 2]
[1, 2, 3]
20
```

- **이유**
  - `apply`는 설정을 끝낸 `Student` 객체를 그대로 돌려줌
  - `nickname`이 `null` → `?.let` 블록 건너뜀 → 엘비스 `?:`의 `0`
  - `also`는 로그만 찍고 리스트 자신을 돌려줌
- **안드로이드 예**

```kotlin
// 화면 이동 Intent를 만들면서 데이터 담기
val intent = Intent(this, DetailActivity::class.java).apply {
    putExtra("student_name", "Kim")
}

// binding. 반복 줄이기
binding.apply {
    textViewCount.text = "0"
    buttonReset.isEnabled = false
}
```

- **주의점**
  - `let` 안에 `let`을 겹치면 `it`이 무엇인지 헷갈림 → 바깥 매개변수에 이름 붙이기 (`student -> ...`)
  - `apply` 블록의 마지막 줄은 반환값이 아님, 항상 객체 자신

---

## 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 람다 | `{ 매개변수 -> 본문 }`, 마지막 식이 반환값, 매개변수 하나면 `it` |
| 함수 타입 | `(String) -> Unit` = 문자열을 받고 돌려주는 값 없음 |
| 고차 함수 | 함수를 인자로 받음, 마지막 인자면 후행 람다 |
| 확장 함수 | `fun String.f()`, 본문의 `this`가 객체 |
| `apply`·`also` | 객체 자신 반환 |
| `let`·`run`·`with` | 블록 결과 반환 |

---

## 확인 질문

아래 코드의 출력은?

```kotlin
val r = mutableListOf(1, 2).apply { add(3) }.let { it.size * 2 }
println(r)
```

<details>
<summary>정답 보기</summary>

- 출력 `6`
- `apply`가 `add(3)` 후 리스트 자신 `[1, 2, 3]`을 돌려줌
- `let`은 블록 결과 `3 * 2`를 돌려줌

</details>

---

- **다음**: [Week02 · sealed class로 UI 상태 표현](Week02_Sealed_Class_UI_State.md)
- **전체 정리**: [모바일 프로그래밍 Week02~14 통합 정리](../Week02~14.md)
