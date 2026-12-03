# 13주차 강의 정리: MVVM 학생 앱, XML에서 Jetpack Compose로

---

## 1. 한눈에 보는 오늘 내용

| 구분 | AppWeek13a | AppWeek13b |
|---|---|---|
| 목표 | 지난주 코드를 MVVM으로 정리 (XML 버전) | 같은 앱을 Jetpack Compose로 마이그레이션 |
| 프로젝트 템플릿 | Empty **Views** Activity | **Empty Activity** (Compose) |
| UI | `activity_main.xml`, `item_student.xml`, `ic_close.xml` | `StudentListScreen.kt` (XML 없음) |
| 목록 위젯 | `RecyclerView` + `ListAdapter` | `LazyColumn` + `items()` |
| 백엔드 5개 파일 | `Student`, `StudentDao`, `StudentDatabase`, `StudentRepository`, `StudentViewModel` | **13a에서 그대로 복사** (패키지명만 변경) |
| 상태 수집 | `repeatOnLifecycle { collect { } }` | `collectAsState()` |

- **핵심 메시지**: 모델·뷰모델은 그대로 두고 **뷰(UI)만 교체**
- **시험 포인트**: StateFlow와 Flow 차이, Column과 LazyColumn 사용 구분, Compose 프로젝트에 `layout` 폴더가 없는 이유

---

## 2. MVVM 구조

> **쉬운 정의:** 화면(View), 화면에 보낼 데이터를 관리하는 중개자(ViewModel), 실제 데이터(Model)를 나눠서 각자 자기 일만 하게 하는 설계 방식

- **Model**: 데이터와 저장소 (`Student`, `StudentDao`, `StudentDatabase`, `StudentRepository`)
- **ViewModel**: UI와 Model 사이의 브로커, 상태를 `StateFlow`로 보관 (`StudentViewModel`)
- **View**: 그리기만 담당, DB 세부 사항을 모름 (13a: Activity + XML / 13b: Activity + Composable)

```mermaid
flowchart TB
    subgraph View["View (13a와 13b가 다른 부분)"]
        A["13a: MainActivity + XML<br/>RecyclerView + StudentAdapter"]
        B["13b: MainActivity + StudentListScreen<br/>LazyColumn"]
    end
    VM["StudentViewModel<br/>StateFlow&lt;List&lt;Student&gt;&gt;"]
    R["StudentRepository"]
    D["StudentDao"]
    DB[("StudentDatabase<br/>Room / SQLite")]

    A -- "collect()" --> VM
    B -- "collectAsState()" --> VM
    VM --> R --> D --> DB
```

---

## 3. AppWeek13a: XML 버전 (지난주 코드 분리·간소화)

### 3-1. 파일 생성 순서 (강의 진행 순)

1. `Student.kt` → `StudentAdapter.kt` → `StudentDao.kt`
2. `build.gradle.kts` 의존성 추가 (빨간 줄 해결)
3. `StudentDatabase.kt` → `StudentRepository.kt` → `StudentViewModel.kt` (백엔드 끝)
4. `MainActivity.kt`
5. `res/drawable/ic_close.xml` → `res/layout/item_student.xml` → `activity_main.xml`
6. Gradle **Sync** → 실행

- 패키지를 따로 나누지 않고 모든 `.kt` 파일을 `com.appweek13a` 한 폴더에 생성

### 3-2. `Student.kt` (Entity)

```kotlin
@Entity(tableName = "students")
data class Student(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,

    @ColumnInfo(name = "student_name")   // 컬럼명을 변수명 대신 지정
    val name: String,

    val department: String = "Computer Science",
    val grade: String = "1st Year"
)
```

| 어노테이션 | 역할 |
|---|---|
| `@Entity` | 클래스 전체를 테이블로 매핑 |
| `@PrimaryKey(autoGenerate = true)` | NOT NULL + UNIQUE, 값 자동 생성 |
| `@ColumnInfo(name = ...)` | 변수명(`name`)과 다른 컬럼명(`student_name`) 사용 |

- 조인 없이 클래스(테이블) 하나만 사용 (DB 수업이 아니므로)

### 3-3. `StudentDao.kt`, `StudentDatabase.kt`

- **DAO**: SQL 쿼리와 함수를 매핑한 인터페이스, 11주차와 동일
- **Database**: 싱글턴 패턴 + `synchronized`, 11주차보다 간소화

```kotlin
@Query("SELECT * FROM students ORDER BY id DESC")
fun getAllStudents(): Flow<List<Student>>        // 실시간 반영

@Insert(onConflict = OnConflictStrategy.REPLACE)
suspend fun insertStudent(student: Student)      // 백그라운드 실행
```

### 3-4. `StudentRepository.kt` (오늘 새로 등장) ⭐

> **쉬운 정의:** ViewModel과 DAO 사이에서 데이터를 꺼내 주는 창고 관리자

- 지난주 코드에서 데이터 접근 부분만 **분리**한 것, 새 기능 아님
- 나중에 Room 대신 네트워크 API를 붙여도 ViewModel은 그대로 유지 가능 (README의 14주차 예고 내용)

| 함수 | 형태 | 의미 |
|---|---|---|
| `getAllStudents()` | 일반 함수, `Flow` 반환 | 즉각 반영, DB 변경 시 계속 emit |
| `addStudent()`, `deleteStudent()`, `deleteAllStudents()` | `suspend` 함수 | 후순위, 백그라운드에서 실행되어 메인 화면이 버벅이지 않음 |

- `kotlinx.coroutines` 패키지: `androidx`가 아닌 코틀린 범용 경량 스레드 라이브러리, 백엔드에서도 사용

### 3-5. `StudentViewModel.kt` ⭐ (시험)

```kotlin
private val _students = MutableStateFlow<List<Student>>(emptyList())   // 내부에서만 수정
val students: StateFlow<List<Student>> = _students.asStateFlow()       // 외부에는 읽기 전용

init {
    viewModelScope.launch {
        // DB의 Flow를 받아 StateFlow에 최신 값 저장
        repository.getAllStudents().collect { list ->
            _students.value = list
        }
    }
}
```

> **쉬운 정의:** StateFlow는 흘러가는 데이터 중 **가장 마지막 값 하나를 기억하는** Flow

| 구분 | Flow | StateFlow |
|---|---|---|
| 동작 | 값을 계속 emit만 함 | emit + 최신 값 1개 보관 |
| 상태 저장 | 불가 | 가능 (`.value`) |
| 화면 회전 시 | 다시 수집해야 값 확보 | Activity가 재생성(`onCreate`)돼도 마지막 값을 바로 화면에 표시 |

- **`MutableStateFlow`**: 값 변경 가능한 StateFlow, `private`로 숨김
- **`asStateFlow()`**: `MutableStateFlow`를 읽기 전용 `StateFlow` 타입으로 변환하는 함수
- **왜 DB가 아닌 메모리에 두는가**: 매번 DB 접근은 느림. 게임의 실시간 체력처럼 순간순간 변하는 값은 RAM, 최종 결과만 DB에 백업하는 것과 같은 원리

### 3-6. `MainActivity.kt` (XML 버전)

```mermaid
flowchart LR
    A["onCreate()"] --> B["ViewBinding inflate"]
    B --> C["setupAdapter()<br/>삭제 콜백 연결"]
    C --> D["setupObservers()<br/>StateFlow 수집 → submitList"]
    D --> E["setupListeners()<br/>Add 버튼 클릭 처리"]
```

```kotlin
// STARTED 상태일 때만 StateFlow를 수집해 목록과 개수 갱신
repeatOnLifecycle(Lifecycle.State.STARTED) {
    viewModel.students.collect { students ->
        adapter.submitList(students)                         // 수동 갱신
        binding.textViewCount.text = "Total: ${students.size}"
    }
}
```

### 3-7. UI 리소스

- **`drawable/ic_close.xml`**: 벡터로 그린 X자 아이콘 (`ic_` = icon), `pathData` 값은 시험 범위 아님
  - drawable에 따로 두는 이유: 다른 화면·앱에서도 재사용
- **`item_student.xml`**: 학생 이름, 학과·학년, 삭제용 `ImageButton`(`@drawable/ic_close`, `tint="#FF2222"`로 빨간색)
- **`activity_main.xml`**: 제목, `EditText` + Add 버튼, `Total` 텍스트, `RecyclerView`

### 3-8. `build.gradle.kts` 추가 내용

- `plugins`: `id("kotlin-kapt")`
- `buildFeatures { viewBinding = true }`
- 의존성: Room(`runtime`, `ktx`, `kapt compiler`), lifecycle(viewmodel·runtime), coroutines, RecyclerView, Material
  - **Material**: 구글의 머티리얼 디자인 라이브러리, 버튼 모양·테마(라이트/다크) 제공
  - coroutines만 `org.jetbrains.kotlinx`, 나머지는 `androidx`·`com.google.android.material`
- 설정 파일 수정 후 반드시 **Sync**

---

## 4. Compose 기초: Column과 LazyColumn ⭐ (시험)

### 4-1. 새 프로젝트 생성

- **Empty Activity** 선택 (Empty Views Activity 아님)
- 결과: `res/layout` 폴더와 `activity_main.xml`이 **없음**, 모든 컴포넌트를 코틀린 파일에서 그림
- 자동 생성 파일만 있는 상태에서 먼저 초기 커밋 → 직접 작성한 코드와 구분
- 실행 시 의존성 오류 → `build.gradle.kts` 두 줄 수정 후 Sync

> **쉬운 정의:** Jetpack Compose는 XML 대신 `@Composable` **함수**로 화면을 그리는 방식

- **`setContent { }`**: `onCreate()` 안에서 Compose 코드가 시작되는 곳

### 4-2. 실습 코드 (강의 화면 기준 재구성, 최종 커밋에는 없음)

```kotlin
// LazyColumn: 화면에 보이는 항목만 생성
val itemCount = 20000
LazyColumn(modifier = Modifier.fillMaxSize()) {
    items(itemCount) { index ->
        Log.d("ScrollTest", "LazyColumn item ${index + 1}")
        Text("Kotlin ${index + 1}")
    }
}

// Column: 모든 항목을 한 번에 생성
Column(modifier = Modifier.verticalScroll(rememberScrollState())) {
    for (i in 1..itemCount) {
        Log.d("ScrollTest", "Column item $i")
        Text("Kotlin $i")
    }
}
```

- **`fillMaxWidth()`**: 너비 가득 채움, 제거하면 글자 크기만큼만 배경 표시
- **`verticalScroll(rememberScrollState())`**: Column에 세로 스크롤 추가 (Column은 기본 스크롤 없음)

### 4-3. 실험 결과 

| 항목 수 | Column | LazyColumn |
|---|---|---|
| 90개 | 차이 없음 | 차이 없음 |
| 20,000개 | 실행이 느리고 스크롤이 버벅임, 화면이 뜨기 전 Logcat에 2만 줄 출력 | 바로 뜨고 부드러움, 약 40여 개만 생성, 스크롤할 때마다 Logcat 반응 |

- **LazyColumn의 Lazy**: "게으르다"가 아닌 **지연**의 의미, 필요한 순간에 생성
- 대응 관계: `LazyColumn` ↔ `RecyclerView`, `Column` ↔ `ListView`

### 4-4. 언제 무엇을 쓰는가

| 상황 | 선택 | 예 |
|---|---|---|
| 데이터가 많고 계속 변함 (동적) | `LazyColumn` | 게시판, 학생 목록 |
| 항목이 적고 변하지 않음 (정적) | `Column` | 로그인·회원가입 창 |

- 정적 화면에 LazyColumn을 쓰면 오히려 **오버헤드** 발생 가능
- 비유: 오토와 수동 운전처럼 장단점이 있으니 상황에 맞게 둘 다 쓸 줄 알아야 함
- 면접 포인트: AI가 짠 코드에서 "왜 여기는 Column, 저기는 LazyColumn인가"를 설명할 수 있어야 함

---

## 5. AppWeek13b: Compose 버전

### 5-1. 파일 구성

| 구분 | 파일 |
|---|---|
| 그대로 복사 (5개) | `Student.kt`, `StudentDao.kt`, `StudentDatabase.kt`, `StudentRepository.kt`, `StudentViewModel.kt` |
| 복사하지 않음 | `MainActivity.kt`(XML·바인딩 의존), `StudentAdapter.kt`(어댑터 불필요) |
| 새로 작성 | `StudentListScreen.kt` (XML 두 개의 역할) |
| 수정 | `MainActivity.kt`, `build.gradle.kts` |

- 복사 경로: `AppWeek13a/app/src/main/java/com/appweek13a/` → `AppWeek13b/.../com/appweek13b/`
- 복사 직후 오류 "StudentViewModel을 참조할 수 없음" → 각 파일의 `package com.appweek13a`를 **`com.appweek13b`로 수정**하면 해결 (로직은 한 글자도 안 바뀜)

### 5-2. `build.gradle.kts` 변경점

- `plugins`: `id("kotlin-kapt")` 추가
- `buildFeatures { compose = true }` (viewBinding 없음), `composeOptions` 추가
- 의존성: Room, Compose UI·Material3·activity-compose·lifecycle-runtime-compose, lifecycle, coroutines, core
- **RecyclerView 의존성 삭제**: Compose에는 RecyclerView가 존재하지 않음

### 5-3. `StudentItem` (= `item_student.xml`)

```kotlin
// 학생 한 명을 카드 형태로 그림, 삭제 동작은 함수로 전달받음
@Composable
fun StudentItem(student: Student, onDeleteClick: () -> Unit) {
    Card(modifier = Modifier.fillMaxWidth().padding(8.dp)) {
        Row(
            modifier = Modifier.fillMaxWidth().padding(16.dp),
            verticalAlignment = Alignment.CenterVertically   // 세로 중앙 정렬
        ) {
            Column(modifier = Modifier.weight(1f)) {          // 남은 공간 차지
                Text(student.name, fontSize = 18.sp)
                Text("${student.department} • ${student.grade}", fontSize = 12.sp, color = Color.Gray)
            }
            Button(
                onClick = onDeleteClick,
                modifier = Modifier.size(40.dp),
                contentPadding = PaddingValues(0.dp),
                colors = ButtonDefaults.buttonColors(containerColor = Color(0xFFEF4444))
            ) { Text("×", fontSize = 20.sp, color = Color.White) }
        }
    }
}
```

```mermaid
flowchart TB
    C["Card (학생 1명)"] --> R["Row (가로 배치, 세로 중앙)"]
    R --> Col["Column (weight 1f)"]
    R --> Btn["Button (× 삭제, 빨간 원)"]
    Col --> T1["Text: 이름"]
    Col --> T2["Text: 학과 • 학년"]
```

- **고차 함수 매개변수** `onDeleteClick: () -> Unit`: 삭제 시 실행할 함수를 받음, 반환값 없음
- 13a의 `ic_close.xml` 이미지 대신 텍스트 `×`로 버튼 표현
- **`Modifier`**: 크기·여백·정렬 등을 지정하는 수정자, `weight(1f)`는 가중치

### 5-4. `StudentListScreen` (= `activity_main.xml`)

```kotlin
@Composable
fun StudentListScreen(
    students: List<Student>,            // 데이터
    onAddClick: (String) -> Unit,       // 함수
    onDeleteClick: (Student) -> Unit    // 함수
) {
    var studentName by remember { mutableStateOf("") }   // 입력창 상태

    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {   // 정적 영역
        Text("Student Manager", fontSize = 24.sp)
        Row {
            TextField(
                value = studentName,
                onValueChange = { studentName = it },
                label = { Text("Student name") },
                singleLine = true
            )
            Button(onClick = { onAddClick(studentName); studentName = "" }) { Text("Add") }
        }
        Text("Total: ${students.size}")

        // 학생이 없으면 안내 문구, 있으면 LazyColumn 목록
        if (students.isEmpty()) {
            Text("No students yet. Add one!")
        } else {
            LazyColumn {                                  // 동적 영역
                items(students) { student ->
                    StudentItem(student = student, onDeleteClick = { onDeleteClick(student) })
                }
            }
        }
    }
}
```

| Compose | XML 대응 |
|---|---|
| `TextField` | `EditText` |
| `Button(onClick = { })` | `Button` + `setOnClickListener` |
| `LazyColumn` + `items()` | `RecyclerView` + `Adapter` |
| `StudentItem` | `item_student.xml` |

- **`remember { mutableStateOf("") }`**: 화면이 다시 그려져도 입력값을 기억하는 로컬 상태
- **바깥은 `Column`인 이유**: 제목·입력창·Total은 개수가 늘지 않는 정적 영역 → 4-4의 원칙 적용
- `items()`가 어댑터 역할을 대신하므로 별도 Adapter 클래스 불필요

### 5-5. `MainActivity.kt` (Compose 버전)

```kotlin
class MainActivity : ComponentActivity() {
    private val viewModel: StudentViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            // StateFlow를 Compose 상태로 수집, 값이 바뀌면 자동 리컴포지션
            val students by viewModel.students.collectAsState()

            StudentListScreen(
                students = students,
                onAddClick = { name -> viewModel.addStudent(name) },
                onDeleteClick = { student -> viewModel.deleteStudent(student) }
            )
        }
    }
}
```

- **`collectAsState()`**: 13a의 `lifecycleScope` + `repeatOnLifecycle` + `collect`를 한 줄로 대체
- 13a MainActivity 약 50줄 → 13b 약 30줄

### 5-6. 학생 추가 흐름

```mermaid
sequenceDiagram
    actor U as 사용자
    participant S as StudentListScreen
    participant M as MainActivity
    participant VM as StudentViewModel
    participant R as Repository/DAO
    participant DB as Room DB

    U->>S: 이름 입력 후 Add 클릭
    S->>M: onAddClick(studentName)
    M->>VM: addStudent(name)
    VM->>R: viewModelScope.launch { addStudent() } (suspend)
    R->>DB: INSERT
    DB-->>R: Flow가 새 목록 emit
    R-->>VM: _students.value = list
    VM-->>M: StateFlow 값 변경
    M-->>S: collectAsState → 리컴포지션
    S-->>U: 목록·Total 자동 갱신
```

---

## 6. XML과 Compose 비교 

| 항목 | AppWeek13a (XML) | AppWeek13b (Compose) |
|---|---|---|
| Activity | `AppCompatActivity` | `ComponentActivity` |
| 레이아웃 | XML + ViewBinding | `@Composable` 함수 |
| 목록 | `RecyclerView` | `LazyColumn` |
| 어댑터 | `ListAdapter` + `ViewHolder` + `DiffCallback` | `items { }` |
| 입력 | `EditText.text.toString()` | `TextField` + 상태 |
| 상태 수집 | `repeatOnLifecycle { collect { } }` | `collectAsState()` |
| 버튼 | `setOnClickListener { }` | `onClick = { }` |
| UI 갱신 | 수동 `adapter.submitList()` | 상태 변경 시 자동 리컴포지션 |

- **어댑터가 사라진 이유 (USB-C 비유)**: 예전에는 앱(학생·장바구니·일정)마다 전용 어댑터(돼지코)를 만들었지만, 지금은 USB-C처럼 `items()` 하나로 통일
- 단, 레거시 코드를 고치려면 XML 방식도 알아야 함

---

## 7. MVVM의 장점

- **테스트 용이성**: ViewModel 로직이 Activity·Composable과 독립
- **관심사 분리**: UI는 그리기만, DB 세부 사항은 모름, 중간에 ViewModel이 브로커
- **재사용성**: 같은 ViewModel을 XML과 Compose 양쪽에서 그대로 사용 (오늘 실습으로 확인)

---

## 8. 주의점

- **패키지명**: 다른 프로젝트에서 파일 복사 시 `package` 선언을 현재 프로젝트에 맞게 수정
- **Gradle Sync**: 설정 파일 수정 후 Sync 안 하면 빨간 줄 유지
- **이전 DB 잔재**: 같은 앱 ID로 실행하면 에뮬레이터에 이전 데이터가 남아 있음
- **`collectAsState()`는 생명주기를 모름**: 앱이 백그라운드여도 수집 계속, 실무에서는 `collectAsStateWithLifecycle()` 권장 (13b에 `lifecycle-runtime-compose` 의존성이 이미 있음)
- **`getDatabase()` 이중 검사 누락**: `synchronized` 안에서 `INSTANCE`를 다시 확인하지 않아, 두 스레드가 동시에 진입하면 DB 객체가 두 번 생성될 수 있음 (11주차 방식처럼 `INSTANCE ?: synchronized(this) { INSTANCE ?: ... }`가 안전)
- **README의 "~400 vs ~250 LOC"**: XML까지 합친 수치, MainActivity만 보면 약 50줄 vs 30줄

---

## 9. Git 작업 흐름 (강의 중)

- 13a 완성 후 커밋: 설정 파일, Student 시리즈, XML, MainActivity 전체
- 13b는 **자동 생성 상태로 초기 커밋** 먼저 → 이후 직접 작성 코드 커밋 (공부할 때 초기 커밋은 건너뛰면 됨)
- 커밋 메시지 오타 수정

```bash
git commit --amend -m "새 커밋 메시지"
```

```bash
git push --force origin main
```

- `--amend`: 마지막 커밋 메시지 변경, 원격과 이력이 달라지므로 `--force`로 덮어쓰기
- 현재 저장소 커밋: `AppWeek13a v0.1`, `AppWeek13b v0.1`

