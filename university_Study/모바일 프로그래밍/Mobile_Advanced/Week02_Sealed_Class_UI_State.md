# Week02 sealed class로 UI 상태 표현

- **이어지는 수업 노트**: [Week13 ViewModel과 StateFlow](../Week13_ViewModel_StateFlow.md), [Week14 MVVM과 Compose](../Week14_MVVM_Compose.md)
- **예제 언어**: Kotlin (2~3장은 순수 코틀린, 4장은 안드로이드 코드)
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 손으로 추적해 확인한 값

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 문제 | 수업 앱은 "목록이 있다"만 표현, 로딩 중·오류 상태가 없음 |
| 해결 | 화면 상태를 `Loading`, `Success`, `Error` 세 가지로 묶은 `sealed class` |
| 핵심 문법 | `sealed class`, `object`, `data class`, `when`의 `is` 검사 |
| 장점 | `when`에서 빠진 경우를 컴파일러가 잡아 줌 |
| 연결 | ViewModel의 `StateFlow<UiState>` → Compose `when`으로 화면 분기 |

---

## 2. sealed class

> **쉬운 정의:** "이 타입은 딱 이 몇 가지 경우뿐"이라고 미리 정해 두는 클래스. 경우마다 다른 데이터를 담을 수 있음

- **sealed class**: 하위 클래스를 같은 파일(같은 패키지·모듈)에서만 정의할 수 있는 클래스 → 컴파일러가 모든 경우를 앎
- **`object`**: 담을 데이터가 없는 경우, 인스턴스가 하나뿐
- **`data class`**: 경우마다 다른 데이터를 담는 경우

```kotlin
sealed class UiState {
    object Loading : UiState()
    data class Success(val students: List<String>) : UiState()
    data class Error(val message: String) : UiState()
}

fun render(state: UiState): String = when (state) {
    is UiState.Loading -> "로딩 중..."
    is UiState.Success -> "학생 ${state.students.size}명"
    is UiState.Error -> "오류: ${state.message}"
}

fun main() {
    val states = listOf(
        UiState.Loading,
        UiState.Success(listOf("Kim", "Lee")),
        UiState.Error("네트워크 끊김")
    )
    for (s in states) println(render(s))
}
```

**예상 결과 (실행 전)**

```text
로딩 중...
학생 2명
오류: 네트워크 끊김
```

- **이유**
  - `is UiState.Success` 검사 후 그 가지 안에서는 `state`가 자동으로 `Success` 타입(스마트 캐스트) → `state.students` 바로 사용
  - 세 경우를 모두 다뤘으므로 `else` 불필요
- **참고**: Kotlin 1.9부터 `data object Loading`을 쓰면 `println` 결과가 `Loading`으로 깔끔하게 출력

---

## 3. enum class와 비교

| 항목 | `enum class` | `sealed class` |
|---|---|---|
| 경우의 수 | 고정 | 고정 |
| 경우마다 다른 데이터 | 불가 (모든 상수가 같은 속성) | 가능 (`Success`는 목록, `Error`는 메시지) |
| 인스턴스 | 상수마다 하나 | `data class`는 여러 개 생성 가능 |
| 쓰임 | 정렬 기준, 요일, 레이아웃 모드 | 화면 상태, 네트워크 결과, 사용자 이벤트 |

- Week09·10의 Linear·Grid 레이아웃 전환처럼 "종류만 구분"하면 `enum`으로 충분
- "성공하면 목록, 실패하면 메시지"처럼 경우마다 담을 값이 다르면 `sealed class`

---

## 4. ViewModel과 Compose에 적용

### 4.1 ViewModel

```kotlin
class StudentUiViewModel(
    private val repository: StudentRepository   // 생성 방식(Factory)은 생략, Week14 구조 유지
) : ViewModel() {

    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)   // 처음은 로딩
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    init {
        viewModelScope.launch {
            repository.getAllStudents()
                .catch { e -> _uiState.value = UiState.Error(e.message ?: "알 수 없는 오류") }
                .collect { list -> _uiState.value = UiState.Success(list.map { it.name }) }
        }
    }
}
```

- Week14 `StudentViewModel`의 `MutableStateFlow<List<Student>>`를 `MutableStateFlow<UiState>`로 바꾼 형태
- **`catch`**: Flow에서 예외가 나면 실행되는 연산자, 앱이 죽는 대신 `Error` 상태로 전환

### 4.2 Compose 화면

```kotlin
@Composable
fun StudentScreen(viewModel: StudentUiViewModel) {
    val state by viewModel.uiState.collectAsState()

    when (val s = state) {          // 위임 프로퍼티는 스마트 캐스트가 안 되므로 지역 변수에 담음
        is UiState.Loading -> CircularProgressIndicator()
        is UiState.Success -> LazyColumn {
            items(s.students) { name -> Text(name) }
        }
        is UiState.Error -> Text("오류: ${s.message}")
    }
}
```

**예상 결과 (실행 전)**

| 시점 | `uiState` 값 | 화면 |
|---|---|---|
| 앱 시작 직후 | `Loading` | 원형 진행 표시 |
| Room Flow가 첫 목록 emit | `Success(["Kim", "Lee"])` | 이름 2줄 |
| 학생 추가 → Flow 재emit | `Success(["Park", "Kim", "Lee"])` | 이름 3줄 (자동 리컴포지션) |
| DB 오류 발생 | `Error("...")` | 오류 문구 |

- **주의점**
  - `when (state)`로 바로 쓰면 `by`로 위임된 값이라 `state.students`에서 컴파일 오류 → `val s = state`로 받기
  - 상태 클래스와 화면용 클래스를 섞지 않기: UI에 필요한 값만 `Success`에 담음

---

## 5. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| sealed class | 경우의 수가 고정, 경우마다 다른 데이터 |
| `object` vs `data class` | 데이터 없음 vs 데이터 있음 |
| `when` + `is` | 스마트 캐스트, 모든 경우를 다루면 `else` 불필요 |
| enum과 차이 | enum은 종류만, sealed는 종류 + 경우별 데이터 |
| UI 상태 | `StateFlow<UiState>` 하나로 로딩·성공·오류 표현 |

---

## 확인 질문

2장 `UiState`에 `object Empty : UiState()`를 추가하고 `render` 함수는 그대로 두면?

<details>
<summary>정답 보기</summary>

- 컴파일 오류: `when` 식이 모든 경우를 다루지 않음 (`'when' expression must be exhaustive`)
- `is UiState.Empty -> "학생 없음"` 가지를 추가하면 해결
- 새 상태를 추가했을 때 고칠 곳을 컴파일러가 알려 주는 것이 sealed class의 장점

</details>

---

- **이전**: [Week01 · 람다·고차 함수·확장 함수·스코프 함수](Week01_Kotlin_Lambda_Scope_Functions.md)
- **다음**: [Week03 · Activity 생명주기와 Intent](Week03_Activity_Lifecycle_Intent.md)
- **전체 정리**: [모바일 프로그래밍 Week02~14 통합 정리](../Week02~14.md)
