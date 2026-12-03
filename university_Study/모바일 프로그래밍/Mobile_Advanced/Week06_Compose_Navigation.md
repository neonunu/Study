# Week06 Compose Navigation

- **이어지는 수업 노트**: [Week14 MVVM과 Compose](../Week14_MVVM_Compose.md), [Advanced Week03 Intent와 백 스택](Week03_Activity_Lifecycle_Intent.md#5-백-스택)
- **예제 언어**: Kotlin (Jetpack Compose, Navigation Compose)
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 백 스택 변화를 손으로 추적한 값

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 방식 | Activity 하나 + 화면(Composable) 여러 개, 화면 전환은 `NavController` |
| 구성 요소 | `NavController`(이동 담당), `NavHost`(화면 지도), `composable("경로")`(화면 하나) |
| 인자 전달 | 경로에 `{studentId}`처럼 넣고 `navArgument`로 타입 지정 |
| 백 스택 | `navigate`는 push, `popBackStack`은 pop |
| 옵션 | `popUpTo`, `inclusive`, `launchSingleTop` |

---

## 2. Intent 방식과 비교

| 항목 | Intent (Advanced Week03) | Navigation Compose |
|---|---|---|
| 화면 단위 | Activity | `@Composable` 함수 |
| 등록 | `AndroidManifest.xml` | `NavHost` 안의 `composable()` |
| 데이터 전달 | `putExtra` | 경로 인자 `"detail/3"` |
| 화면 수 늘리기 | Activity 클래스 + Manifest 추가 | 함수 하나 + `composable()` 한 줄 |

---

## 3. 설정

```kotlin
// build.gradle.kts (app) — 버전은 Android Developers의 최신 버전 확인
dependencies {
    implementation("androidx.navigation:navigation-compose:2.8.5")
}
```

---

## 4. NavHost와 화면 이동

> **쉬운 정의:** `NavHost`는 "이 이름이면 이 화면"이라고 적어 둔 지도이고, `NavController`는 지도를 보고 화면을 바꿔 주는 운전사

- **경로(route)**: 화면을 구분하는 문자열 (`"list"`, `"detail/{studentId}"`)
- **`rememberNavController()`**: 리컴포지션에도 유지되는 `NavController` 생성
- **`startDestination`**: 앱을 켰을 때 처음 보여 줄 경로

```kotlin
@Composable
fun AppNavHost() {
    val navController = rememberNavController()

    NavHost(navController = navController, startDestination = "list") {
        composable("list") {
            StudentListRoute(
                onStudentClick = { id -> navController.navigate("detail/$id") }
            )
        }
        composable(
            route = "detail/{studentId}",
            arguments = listOf(navArgument("studentId") { type = NavType.IntType })
        ) { backStackEntry ->
            val id = backStackEntry.arguments?.getInt("studentId") ?: -1
            StudentDetailScreen(
                studentId = id,
                onBack = { navController.popBackStack() }
            )
        }
    }
}
```

```kotlin
// MainActivity: setContent에서 NavHost만 호출
setContent { AppNavHost() }
```

- **화면에는 `navController`를 넘기지 않음**: `onStudentClick` 같은 함수만 넘김 → 상태 끌어올리기와 같은 원리, 화면 재사용·미리보기가 쉬움
- **ID만 전달**: 상세 화면은 받은 `studentId`로 ViewModel·Repository에서 다시 조회 (Week12 DAO의 `getStudentById`)

**예상 결과 (실행 전)**

| 동작 | 백 스택 (아래 → 위) | 보이는 화면 |
|---|---|---|
| 앱 실행 | `[list]` | 목록 |
| id 3 학생 클릭 | `[list, detail/3]` | 3번 상세 |
| `onBack` 또는 뒤로 가기 | `[list]` | 목록 |
| 뒤로 가기 한 번 더 | `[]` | 앱 종료 |

---

## 5. popUpTo와 launchSingleTop

> **쉬운 정의:** 새 화면으로 갈 때 "쌓인 화면 중 어디까지 치우고 갈지"를 정하는 옵션

```kotlin
// 상세 → 목록으로 돌아갈 때 목록이 두 번 쌓이지 않게
navController.navigate("list") {
    popUpTo("list") { inclusive = false }   // list 위의 화면을 모두 제거, list는 남김
    launchSingleTop = true                  // 맨 위가 이미 list면 새로 만들지 않음
}

// 로그인 성공 → 홈, 뒤로 가기로 로그인 화면에 돌아가지 않게
navController.navigate("home") {
    popUpTo("login") { inclusive = true }   // login까지 제거
}
```

**예상 결과 (실행 전)**

| 시작 스택 | 호출 | 결과 스택 |
|---|---|---|
| `[list, detail/3]` | `navigate("list")` (옵션 없음) | `[list, detail/3, list]` |
| `[list, detail/3]` | `navigate("list") { popUpTo("list"); launchSingleTop = true }` | `[list]` |
| `[login]` | `navigate("home") { popUpTo("login") { inclusive = true } }` | `[home]` |

- **주의점**: 옵션 없이 `navigate`만 반복하면 같은 화면이 계속 쌓여 뒤로 가기를 여러 번 눌러야 함

---

## 6. 타입 안전 경로 (참고)

- Navigation 2.8부터 문자열 대신 `@Serializable` 클래스를 경로로 쓰는 방식 지원
- 예: `@Serializable data class Detail(val studentId: Int)` → `navController.navigate(Detail(3))`
- 경로 문자열 오타를 컴파일 단계에서 막음, Kotlin Serialization 플러그인 추가 필요
- 수업 수준에서는 문자열 경로로 원리를 먼저 익힘

---

## 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| `NavController` | `navigate(경로)` = push, `popBackStack()` = pop |
| `NavHost` | 경로 → 화면 지도, `startDestination` 필수 |
| 인자 | `"detail/{id}"` + `navArgument`, ID만 넘기고 다시 조회 |
| `popUpTo` | 지정 화면 위를 제거, `inclusive = true`면 그 화면까지 |
| `launchSingleTop` | 같은 화면 중복 생성 방지 |

---

## 확인 질문

스택이 `[list]`일 때 `navigate("detail/1")` → `navigate("detail/2")` → `popBackStack()` 순서로 호출하면 보이는 화면은?

<details>
<summary>정답 보기</summary>

- `detail/1` 화면
- 스택 변화: `[list]` → `[list, detail/1]` → `[list, detail/1, detail/2]` → pop → `[list, detail/1]`

</details>

---

- **이전**: [Week05 · Compose 상태 관리](Week05_Compose_State.md)
- **다음**: [Week07 · Retrofit과 네트워크](Week07_Retrofit_Network.md)
- **전체 정리**: [모바일 프로그래밍 Week02~14 통합 정리](../Week02~14.md)
