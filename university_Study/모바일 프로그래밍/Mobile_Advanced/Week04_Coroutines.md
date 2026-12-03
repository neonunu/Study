# Week04 코루틴

- **이어지는 수업 노트**: [Week12 동기와 비동기·코루틴](../Week12_Room_Database.md#2-도입-동기와-비동기), [Week13 `suspend`와 코루틴](../Week13_ViewModel_StateFlow.md#2-11주차-복습-코드-다이어트), [Week14 `viewModelScope`](../Week14_MVVM_Compose.md#3-5-studentviewmodelkt--시험)
- **예제 언어**: Kotlin (`kotlinx-coroutines-core`를 쓰는 순수 코틀린 코드, 안드로이드 코드는 5장)
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 시간 순서로 손 추적한 값

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| `suspend` | 잠깐 멈췄다 이어서 실행할 수 있는 함수 표시 |
| 빌더 | `launch`(결과 없음, `Job`), `async`(결과 있음, `Deferred`) |
| 디스패처 | `Main`(UI), `IO`(DB·네트워크·파일), `Default`(계산) |
| 스코프 | `lifecycleScope`(Activity), `viewModelScope`(ViewModel) |
| 취소 | 스코프가 끝나면 안의 코루틴이 모두 취소 |

---

## 2. suspend와 launch

> **쉬운 정의:** 코루틴은 "기다리는 동안 스레드를 붙잡고 있지 않고 잠깐 내려놓았다가, 준비되면 이어서 하는" 작업 단위

- **`suspend` 함수**: 코루틴이나 다른 `suspend` 함수 안에서만 호출 가능, 멈춘 동안 스레드를 다른 일에 양보
- **`delay(ms)`**: 스레드를 막지 않고 코루틴만 멈춤 (`Thread.sleep`은 스레드 자체를 막음)
- **`launch`**: 새 코루틴 시작, 결과값 없이 `Job` 반환
- **`runBlocking`**: 안의 코루틴이 끝날 때까지 현재 스레드를 막음 → 연습용 `main`·테스트에서만 사용

```kotlin
import kotlinx.coroutines.*

suspend fun loadName(): String {
    delay(1000)          // 1초 걸리는 DB·네트워크 작업이라고 가정
    return "Kim"
}

fun main() = runBlocking {
    println("시작")
    val job = launch {
        val name = loadName()
        println("받은 이름: $name")
    }
    println("launch 직후")
    job.join()           // job이 끝날 때까지 기다림
    println("끝")
}
```

**예상 결과 (실행 전)**

```text
시작
launch 직후
받은 이름: Kim      ← 약 1초 뒤
끝
```

- **이유**
  - `launch`는 코루틴을 예약만 하고 바로 다음 줄로 진행 → `launch 직후`가 먼저
  - `join()`에서 바깥 코루틴이 멈추고, 1초 뒤 `loadName()`이 끝나면 이어서 실행
- **수업 연결**: Week12·13의 DAO `suspend fun insertStudent()`가 메인 화면을 멈추지 않는 이유

---

## 3. async로 동시에 실행

> **쉬운 정의:** 결과가 필요한 작업 여러 개를 동시에 시작해 두고, 나중에 `await()`로 결과를 받는 방법

```kotlin
fun main() = runBlocking {
    val start = System.currentTimeMillis()
    val a = async { delay(1000); 10 }
    val b = async { delay(1000); 20 }
    println("합: ${a.await() + b.await()}")
    println("약 ${(System.currentTimeMillis() - start) / 1000}초")
}
```

**예상 결과 (실행 전)**

```text
합: 30
약 1초
```

- **이유**: 두 `delay(1000)`이 동시에 진행 → 2초가 아니라 약 1초
- **주의점**: `async { }.await()`를 한 줄에 붙여 쓰면 하나씩 순서대로 기다리게 되어 2초

| 빌더 | 반환 | 결과 받기 | 쓰임 |
|---|---|---|---|
| `launch` | `Job` | 없음 (`join()`으로 끝날 때까지 대기만) | 저장, 삭제, 화면 갱신 |
| `async` | `Deferred<T>` | `await()` | 두 API를 동시에 호출해 합치기 |

---

## 4. 디스패처와 withContext

> **쉬운 정의:** 디스패처는 코루틴을 어느 일꾼(스레드 묶음)에게 맡길지 정하는 배정 담당

| 디스패처 | 스레드 | 용도 |
|---|---|---|
| `Dispatchers.Main` | 메인(UI) 스레드 1개 | 화면 갱신, `binding.textView.text = ...` |
| `Dispatchers.IO` | 대기 작업용 스레드 묶음 | DB, 네트워크, 파일 |
| `Dispatchers.Default` | CPU 코어 수만큼 | 정렬, JSON 대량 변환 같은 계산 |

```kotlin
// 메인에서 호출해도 안쪽 작업은 IO 스레드에서 실행, 끝나면 원래 스레드로 복귀
suspend fun readBigFile(): String = withContext(Dispatchers.IO) {
    // 파일·DB·네트워크 작업
    "data"
}
```

- **`withContext`**: 블록 동안만 디스패처를 바꾸고 결과를 돌려줌
- **Room·Retrofit의 `suspend` 함수**: 라이브러리가 내부에서 백그라운드 스레드로 전환 → 직접 `withContext(Dispatchers.IO)` 불필요 (Week12·14 코드가 그대로 동작하는 이유)
- **주의점**: 메인 스레드에서 5초 넘게 막히면 ANR(앱 응답 없음) 대화상자

---

## 5. 안드로이드의 코루틴 스코프

> **쉬운 정의:** 스코프는 코루틴들이 사는 집. 집이 철거되면(화면·ViewModel 종료) 안에 있던 코루틴도 모두 정리됨

| 스코프 | 수명 | 수업에서 쓴 곳 |
|---|---|---|
| `lifecycleScope` | Activity가 `onDestroy`될 때 취소 | Week13·14 `setupObservers()` |
| `viewModelScope` | ViewModel의 `onCleared` 때 취소, 회전에는 유지 | Week14 `StudentViewModel`의 `init`, `addStudent` |
| `rememberCoroutineScope()` | Composable이 화면에서 사라질 때 취소 | Compose 버튼 클릭에서 suspend 호출 |
| `GlobalScope` | 앱 전체, 자동 취소 없음 | 사용 금지 (메모리 누수) |

```kotlin
// ViewModel: 회전해도 작업이 끊기지 않음
fun addStudent(name: String) {
    viewModelScope.launch {
        repository.addStudent(Student(name = name))   // suspend 함수
    }
}
```

---

## 6. 취소

```kotlin
fun main() = runBlocking {
    val job = launch {
        repeat(5) { i ->
            println("작업 $i")
            delay(300)
        }
    }
    delay(700)
    job.cancel()
    println("취소")
}
```

**예상 결과 (실행 전)**

```text
작업 0      ← 0ms
작업 1      ← 300ms
작업 2      ← 600ms
취소        ← 700ms
```

- **이유**: 700ms에 `cancel()` → 900ms에 끝날 예정이던 `delay(300)`이 취소 신호를 받고 즉시 종료, `작업 3`은 출력 안 됨
- **수업 연결**: `repeatOnLifecycle(STARTED)`가 `onStop`에서 수집을 멈추는 것도 이 취소 방식

---

## 7. Flow 맛보기

```kotlin
fun countDown(): Flow<Int> = flow {
    for (i in 3 downTo 1) {
        emit(i)          // 값 하나 내보내기
        delay(500)
    }
}

fun main() = runBlocking {
    countDown().map { it * 10 }.collect { println(it) }
}
```

**예상 결과 (실행 전)**

```text
30
20
10
```

- **Flow**: 값을 여러 번 `emit`하는 비동기 스트림, `collect`해야 실행 시작 (차가운 스트림)
- Room의 `Flow<List<Student>>`, ViewModel의 `StateFlow` 모두 같은 원리 → [Week13 Flow와 collect](../Week13_ViewModel_StateFlow.md#flow와-collect)

---

## 8. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| `suspend` | 코루틴 안에서만 호출, 스레드를 막지 않고 멈춤 |
| `launch` vs `async` | `Job` vs `Deferred` + `await()` |
| 디스패처 | Main(UI), IO(DB·네트워크), Default(계산) |
| `withContext` | 블록 동안만 스레드 전환 |
| 스코프 | `viewModelScope`는 회전에도 유지, `onCleared`에서 취소 |
| `runBlocking` | 연습·테스트용, 안드로이드 메인에서 금지 |

---

## 확인 질문

2장 코드에서 `job.join()` 줄을 지우면 출력 순서는?

<details>
<summary>정답 보기</summary>

```text
시작
launch 직후
끝
받은 이름: Kim
```

- `join()`이 없으면 바깥 코루틴이 기다리지 않고 `끝`까지 출력
- 그래도 `받은 이름`이 출력되는 이유: `runBlocking`은 안에서 시작한 자식 코루틴이 모두 끝날 때까지 종료하지 않음 (구조화된 동시성)

</details>

---

- **이전**: [Week03 · Activity 생명주기와 Intent](Week03_Activity_Lifecycle_Intent.md)
- **다음**: [Week05 · Compose 상태 관리](Week05_Compose_State.md)
- **전체 정리**: [모바일 프로그래밍 Week02~14 통합 정리](../Week02~14.md)
