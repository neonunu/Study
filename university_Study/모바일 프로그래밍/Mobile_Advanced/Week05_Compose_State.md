# Week05 Compose 상태 관리

- **이어지는 수업 노트**: [Week13 ViewModel과 StateFlow](../Week13_ViewModel_StateFlow.md), [Week14 `StudentListScreen`의 `remember`](../Week14_MVVM_Compose.md#5-4-studentlistscreen--activity_mainxml)
- **예제 언어**: Kotlin (Jetpack Compose)
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 화면 동작을 손으로 추적한 값

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 리컴포지션 | 상태가 바뀌면 그 상태를 읽는 Composable 함수를 다시 실행 |
| `mutableStateOf` | 바뀌면 리컴포지션을 일으키는 값 |
| `remember` | 리컴포지션 사이에 값을 기억 (회전하면 사라짐) |
| `rememberSaveable` | 회전 후에도 값 유지 |
| 상태 끌어올리기 | 상태는 부모가 갖고, 자식은 값과 이벤트 함수만 받음 |
| `collectAsState` | `StateFlow`를 Compose 상태로 변환 |

---

## 2. 리컴포지션과 mutableStateOf

> **쉬운 정의:** Compose 화면은 "값을 보고 그리는 함수". 값이 바뀌었다는 신호가 오면 함수를 다시 실행해서 새로 그림(리컴포지션)

- **리컴포지션(recomposition)**: 상태 변경 시 해당 Composable을 다시 호출해 UI를 갱신하는 과정
- **`mutableStateOf(초기값)`**: Compose가 지켜보는 상태 객체, `.value`가 바뀌면 리컴포지션 예약
- **`remember { }`**: 첫 실행 때 만든 값을 저장해 두고, 다시 실행될 때 그 값을 돌려줌

```kotlin
// 잘못된 예: 일반 변수
@Composable
fun BrokenCounter() {
    var count = 0
    Button(onClick = { count++ }) { Text("Count: $count") }
}

// 올바른 예
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    Button(onClick = { count++ }) { Text("Count: $count") }
}
```

**예상 결과 (실행 전)**: 버튼을 3번 누른 뒤 화면을 회전

| 코드 | 3번 클릭 후 | 회전 후 |
|---|---|---|
| `var count = 0` | `Count: 0` (변수는 바뀌지만 다시 그리지 않음) | `Count: 0` |
| `var count by mutableStateOf(0)` (`remember` 없음) | `Count: 0` (다시 그릴 때마다 0으로 새로 생성, 편집기 경고) | `Count: 0` |
| `var count by remember { mutableStateOf(0) }` | `Count: 3` | `Count: 0` |
| `var count by rememberSaveable { mutableStateOf(0) }` | `Count: 3` | `Count: 3` |

- **이유**
  - 일반 변수는 Compose가 변화를 모름 → 리컴포지션 없음
  - `remember`는 Composable이 화면에 있는 동안만 기억, 회전은 Activity 재생성이라 처음부터 다시 실행
  - `rememberSaveable`은 `onSaveInstanceState` 저장소(Bundle)에 값을 넣어 회전 후 복원
- **주의점**: `by` 문법에는 `import androidx.compose.runtime.getValue`, `setValue`가 필요 (빠지면 빨간 줄)

---

## 3. 상태 끌어올리기

> **쉬운 정의:** 상태(값)는 부모 한 곳에서 관리하고, 자식 화면은 "보여 줄 값"과 "눌렸을 때 부를 함수"만 받는 구조. 값은 아래로, 이벤트는 위로

- **상태 끌어올리기(state hoisting)**: 자식 Composable의 상태를 매개변수 `value`와 `onValueChange` 같은 함수로 바꿔 부모로 옮기는 패턴
- **상태 없는(stateless) Composable**: 받은 값만 그림 → 재사용, 미리보기, 테스트가 쉬움

```kotlin
@Composable
fun CounterScreen() {                                  // 상태를 가진 부모
    var count by rememberSaveable { mutableStateOf(0) }
    CounterView(
        count = count,
        onIncrement = { count++ },
        onReset = { count = 0 }
    )
}

@Composable
fun CounterView(count: Int, onIncrement: () -> Unit, onReset: () -> Unit) {   // 상태 없는 자식
    Column {
        Text("Count: $count")
        Row {
            Button(onClick = onIncrement) { Text("+") }
            Button(onClick = onReset) { Text("Reset") }
        }
    }
}
```

```mermaid
flowchart TB
    P["CounterScreen<br/>count 상태 보유"] -- "count (값)" --> C["CounterView<br/>그리기만"]
    C -- "onIncrement(), onReset() (이벤트)" --> P
```

- **수업 연결**: Week14 `StudentListScreen(students, onAddClick, onDeleteClick)`이 이 패턴
  - 학생 목록 상태는 ViewModel이 보유, 화면은 목록을 받아 그리고 클릭을 함수로 올려 보냄

---

## 4. ViewModel 상태와 연결

```kotlin
@Composable
fun CounterRoute(viewModel: CounterViewModel = viewModel()) {
    // StateFlow → Compose 상태, 화면이 STARTED일 때만 수집
    val count by viewModel.count.collectAsStateWithLifecycle()

    CounterView(
        count = count,
        onIncrement = viewModel::increment,
        onReset = viewModel::reset
    )
}
```

- Week13 `CounterViewModel`을 그대로 쓰고 화면만 Compose로 바꾼 형태
- **`viewModel()`**: Compose에서 `by viewModels()` 역할, `lifecycle-viewmodel-compose` 의존성 필요
- **`collectAsStateWithLifecycle()`**: `collectAsState()` + 생명주기 인식, `lifecycle-runtime-compose` 의존성 필요 (Week14 8장 주의점과 같은 내용)

| 상태 종류 | 둘 곳 | 예 |
|---|---|---|
| 화면 안에서만 쓰는 UI 상태 | `remember` / `rememberSaveable` | 입력 중인 글자, 펼침 여부 |
| 화면이 보여 줄 데이터·비즈니스 상태 | ViewModel `StateFlow` | 학생 목록, 카운터 값 |
| 앱을 꺼도 남아야 하는 값 | Room·DataStore | 학생 DB, 설정 |

---

## 5. LaunchedEffect

> **쉬운 정의:** Composable 안에서 "처음 나타날 때" 또는 "특정 값이 바뀔 때"만 코루틴 작업을 한 번 실행하는 도구

```kotlin
@Composable
fun GoalMessage(count: Int) {
    LaunchedEffect(count) {                 // count가 바뀔 때마다 블록 재시작
        if (count == 10) Log.d("Goal", "10 달성")
    }
    Text("Count: $count")
}
```

- **키(`count`)**: 키가 바뀌면 이전 작업을 취소하고 다시 실행, `LaunchedEffect(Unit)`은 처음 한 번만
- **주의점**: Composable 본문에 직접 `viewModel.load()` 같은 호출을 쓰면 리컴포지션마다 반복 실행 → `LaunchedEffect`나 ViewModel `init`으로 옮김

---

## 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 리컴포지션 | 상태가 바뀌면 그 상태를 읽는 함수만 다시 실행 |
| `remember` | 리컴포지션 사이 기억, 회전 시 초기화 |
| `rememberSaveable` | 회전 후에도 유지 |
| 상태 끌어올리기 | 값은 아래로, 이벤트는 위로 |
| `collectAsStateWithLifecycle` | StateFlow를 생명주기에 맞게 수집 |
| `LaunchedEffect(key)` | 키가 바뀔 때만 실행하는 부수 효과 |

---

## 확인 질문

Week14 `StudentListScreen`에서 입력창에 `Kim`을 입력하고 Add를 누르기 전에 화면을 회전하면, 입력창과 학생 목록은 어떻게 될까?

<details>
<summary>정답 보기</summary>

- 입력창: 빈 칸 → `studentName`이 `remember { mutableStateOf("") }`라서 회전 때 초기화
- 학생 목록: 그대로 → ViewModel의 `StateFlow`(와 Room DB)가 보관
- 입력값도 지키려면 `var studentName by rememberSaveable { mutableStateOf("") }`

</details>

---

- **이전**: [Week04 · 코루틴](Week04_Coroutines.md)
- **다음**: [Week06 · Compose Navigation](Week06_Compose_Navigation.md)
- **전체 정리**: [모바일 프로그래밍 Week02~14 통합 정리](../Week02~14.md)
