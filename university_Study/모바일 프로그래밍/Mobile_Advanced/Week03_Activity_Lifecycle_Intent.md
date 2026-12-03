# Week03 Activity 생명주기와 Intent

- **이어지는 수업 노트**: [Week05 안드로이드 앱](../Week05_Android_Gugudan_Greeting.md), [Week13 구성 변경과 ViewModel](../Week13_ViewModel_StateFlow.md#3-viewmodel과-stateflow), [Week14 `repeatOnLifecycle`](../Week14_MVVM_Compose.md#3-6-mainactivitykt-xml-버전)
- **예제 언어**: Kotlin (안드로이드 코드, 결과는 Logcat 기준)
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 안드로이드 공식 생명주기 순서로 추적한 값

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 생명주기 | `onCreate` → `onStart` → `onResume` → (사용 중) → `onPause` → `onStop` → `onDestroy` |
| 화면 회전 | Activity를 부수고 다시 만듦 → 일반 변수 초기화 (Week13의 문제 상황) |
| 상태 보존 | ViewModel(회전), `onSaveInstanceState`(작은 값), Room·DataStore(영구) |
| Intent | 다른 화면이나 다른 앱을 여는 메시지 |
| 데이터 전달 | `putExtra()`로 담고 `getStringExtra()`로 꺼냄 |

---

## 2. Activity 생명주기

> **쉬운 정의:** 화면 하나가 태어나서(만들기) 보이고, 손으로 만질 수 있다가, 가려지고, 사라지는 단계마다 안드로이드가 자동으로 불러 주는 함수들

| 콜백 | 상태 | 주로 하는 일 |
|---|---|---|
| `onCreate` | 생성 | `setContentView`, 바인딩, ViewModel 연결 (한 번) |
| `onStart` | 화면에 보임 | 화면 갱신 준비 |
| `onResume` | 사용자와 상호작용 | 카메라·센서 시작 |
| `onPause` | 일부 가려짐 | 짧은 정리 (오래 걸리는 작업 금지) |
| `onStop` | 완전히 안 보임 | 무거운 자원 해제 |
| `onRestart` | 멈췄다 다시 시작 | `onStart` 직전 호출 |
| `onDestroy` | 파괴 | 최종 정리 |

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d("Life", "onCreate")
    }
    override fun onStart() { super.onStart(); Log.d("Life", "onStart") }
    override fun onResume() { super.onResume(); Log.d("Life", "onResume") }
    override fun onPause() { super.onPause(); Log.d("Life", "onPause") }
    override fun onStop() { super.onStop(); Log.d("Life", "onStop") }
    override fun onDestroy() { super.onDestroy(); Log.d("Life", "onDestroy") }
}
```

**예상 결과 (실행 전)**

| 동작 | Logcat 출력 순서 |
|---|---|
| 앱 실행 | `onCreate` → `onStart` → `onResume` |
| 홈 버튼 | `onPause` → `onStop` |
| 다시 앱으로 | (`onRestart`) → `onStart` → `onResume` |
| 화면 회전 | `onPause` → `onStop` → `onDestroy` → `onCreate` → `onStart` → `onResume` |
| 뒤로 가기로 종료 | `onPause` → `onStop` → `onDestroy` |

- **이유**: 회전은 구성 변경 → 새 화면 크기에 맞는 레이아웃을 쓰려고 Activity 전체를 다시 생성
- **수업 연결**
  - Week13 카운터가 회전 후 0으로 돌아가는 이유 = `onCreate` 재호출로 일반 변수가 새로 만들어짐
  - `repeatOnLifecycle(Lifecycle.State.STARTED)` = `onStart`부터 `onStop` 전까지만 수집
- **주의점**: 오버라이드한 콜백에서 `super.onXxx()` 호출 누락 시 앱이 예외로 종료

---

## 3. 상태를 어디에 보존할까

| 방법 | 회전 | 프로세스 종료 (메모리 부족으로 앱이 정리됨) | 앱 재시작 | 예 |
|---|---|---|---|---|
| 일반 변수 | 사라짐 | 사라짐 | 사라짐 | 임시 계산값 |
| ViewModel | **유지** | 사라짐 | 사라짐 | Week13 카운터, Week14 학생 목록 상태 |
| `onSaveInstanceState` / `rememberSaveable` | 유지 | 유지 | 사라짐 | 입력 중인 글자, 스크롤 위치 |
| Room·DataStore | 유지 | 유지 | **유지** | Week12 학생 DB, 다크 모드 설정 |

- 큰 데이터는 ViewModel·DB, 작은 UI 상태는 `onSaveInstanceState`
- 저장소 고르는 기준 상세: [Week08 DataStore와 Room](Week08_DataStore_vs_Room.md)

---

## 4. Intent로 화면 이동

> **쉬운 정의:** "이 화면을 열어 줘" 또는 "웹페이지를 볼 수 있는 앱 아무거나 열어 줘"라고 안드로이드에 보내는 요청서

- **명시적 Intent**: 열 Activity 클래스를 직접 지정 (내 앱 안의 화면 이동)
- **암시적 Intent**: 하고 싶은 동작(`ACTION_VIEW` 등)만 지정, 처리할 앱은 시스템이 고름
- **Extra**: Intent에 담는 키-값 데이터

### 4.1 명시적 Intent와 데이터 전달

```kotlin
// MainActivity: 버튼 클릭 → DetailActivity로 이동
binding.buttonDetail.setOnClickListener {
    val intent = Intent(this, DetailActivity::class.java).apply {
        putExtra("student_name", "Kim")
        putExtra("student_id", 3)
    }
    startActivity(intent)
}
```

```kotlin
// DetailActivity: 받은 데이터 꺼내기
class DetailActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val name = intent.getStringExtra("student_name") ?: "이름 없음"
        val id = intent.getIntExtra("student_id", -1)   // 없으면 기본값 -1
        Log.d("Detail", "$id: $name")
    }
}
```

```xml
<!-- AndroidManifest.xml: 새 Activity는 반드시 등록 -->
<activity android:name=".DetailActivity" />
```

**예상 결과 (실행 전)**

```text
D/Detail: 3: Kim
```

- **이유**: `getIntExtra("student_id", -1)`이 담긴 값 `3`을 찾음, 키가 없거나 철자가 다르면 `-1`
- **주의점**
  - Manifest 등록 누락 → `ActivityNotFoundException`으로 종료
  - 키 문자열 오타를 막으려면 `const val EXTRA_NAME = "student_name"`처럼 상수로 관리
  - 객체 전체보다 `id`만 넘기고, 받는 쪽에서 DB로 다시 조회하는 방식이 안전

### 4.2 결과 받아 오기

```kotlin
// 이동한 화면이 돌려준 결과 받기 (예전 startActivityForResult 대체)
private val editLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == RESULT_OK) {
        val newName = result.data?.getStringExtra("new_name")
        Log.d("Main", "수정된 이름: $newName")
    }
}

// 호출: editLauncher.launch(Intent(this, EditActivity::class.java))
// EditActivity 쪽: setResult(RESULT_OK, Intent().putExtra("new_name", "Lee")); finish()
```

### 4.3 암시적 Intent

```kotlin
// 웹 브라우저 열기
startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://developer.android.com")))

// 전화 앱에 번호 채워서 열기 (권한 불필요)
startActivity(Intent(Intent.ACTION_DIAL, Uri.parse("tel:01012345678")))
```

---

## 5. 백 스택

> **쉬운 정의:** 열린 화면을 접시처럼 쌓아 두고, 뒤로 가기를 누르면 맨 위 접시부터 치우는 구조 (자료구조의 스택)

| 동작 | 백 스택 (아래 → 위) |
|---|---|
| 앱 실행 | `[Main]` |
| Detail 열기 | `[Main, Detail]` |
| 뒤로 가기 | `[Main]` (Detail은 `onDestroy`) |
| Detail에서 `finish()` | 뒤로 가기와 같은 결과 |

---

## 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 생명주기 | Create → Start → Resume → Pause → Stop → Destroy |
| 회전 | Destroy 후 Create 다시 → ViewModel로 값 보존 |
| `STARTED` | `onStart` ~ `onStop` 사이 |
| 명시적 Intent | `Intent(this, 대상::class.java)` + Manifest 등록 |
| 데이터 전달 | `putExtra` ↔ `getXxxExtra(키, 기본값)` |
| 백 스택 | 화면 스택, 뒤로 가기 = pop |

---

## 확인 질문

`MainActivity`에서 `DetailActivity`를 열 때 두 화면의 콜백은 어떤 순서로 호출될까?

<details>
<summary>정답 보기</summary>

- `Main.onPause` → `Detail.onCreate` → `Detail.onStart` → `Detail.onResume` → `Main.onStop`
- Main이 먼저 멈춰야(`onPause`) 새 화면이 시작되고, 새 화면이 완전히 보인 뒤에 Main이 `onStop`
- 그래서 `onPause`에서 오래 걸리는 작업을 하면 다음 화면이 늦게 뜸

</details>

---

- **이전**: [Week02 · sealed class로 UI 상태 표현](Week02_Sealed_Class_UI_State.md)
- **다음**: [Week04 · 코루틴](Week04_Coroutines.md)
- **전체 정리**: [모바일 프로그래밍 Week02~14 통합 정리](../Week02~14.md)
