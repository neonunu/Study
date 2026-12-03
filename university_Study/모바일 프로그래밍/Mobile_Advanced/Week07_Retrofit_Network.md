# Week07 Retrofit과 네트워크

- **이어지는 수업 노트**: [Week14 Repository](../Week14_MVVM_Compose.md#3-4-studentrepositorykt-오늘-새로-등장-), [Advanced Week02 UI 상태](Week02_Sealed_Class_UI_State.md), [Advanced Week04 코루틴](Week04_Coroutines.md)
- **백엔드 연결**: [백엔드실무 Week13 Filter·AOP·REST](../../백엔드실무/Week13_Filter_AOP_REST.md)
- **예제 언어**: Kotlin (Android + Retrofit), 서버 쪽은 Java (Spring)
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 라이브러리 버전은 예시이므로 최신 버전 확인

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 목표 | Room 대신(또는 함께) 서버의 REST API에서 학생 목록 가져오기 |
| 도구 | Retrofit(HTTP 요청), Gson 컨버터(JSON ↔ 코틀린 객체) |
| 구성 | DTO `data class` → API `interface` → Retrofit 객체 → Repository → ViewModel |
| 필수 설정 | `INTERNET` 권한, 에뮬레이터에서 PC 서버는 `10.0.2.2` |
| 오류 처리 | `IOException`(연결 실패), `HttpException`(4xx·5xx) |

---

## 2. REST와 JSON

> **쉬운 정의:** 앱이 서버에 "학생 목록 줘(GET)", "이 학생 추가해(POST)"처럼 URL과 동작으로 요청하고, 서버는 JSON이라는 글자 형식으로 답하는 약속

| HTTP 메서드 | 의미 | 예시 URL |
|---|---|---|
| `GET` | 조회 | `/api/students`, `/api/students/3` |
| `POST` | 생성 | `/api/students` (본문에 JSON) |
| `PUT` | 수정 | `/api/students/3` |
| `DELETE` | 삭제 | `/api/students/3` |

```json
[
  {"id": 1, "name": "Kim", "department": "Computer Science", "grade": "1st Year"},
  {"id": 2, "name": "Lee", "department": "Design", "grade": "2nd Year"}
]
```

- 서버 쪽 Spring 컨트롤러 예

```java
@RestController
@RequestMapping("/api/students")
public class StudentApiController {

    @GetMapping
    public List<StudentDto> list() {
        return studentService.findAll();   // List → JSON 배열로 자동 변환
    }
}
```

---

## 3. 설정

```kotlin
// build.gradle.kts (app)
dependencies {
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-gson:2.11.0")
}
```

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.INTERNET" />

<application
    android:usesCleartextTraffic="true"
    ... >
```

- **`INTERNET` 권한**: 없으면 모든 요청이 실패
- **`usesCleartextTraffic="true"`**: `http://`(암호화 없음) 허용, 로컬 개발 서버용, 배포 앱은 `https://` 사용

---

## 4. Retrofit 코드

### 4.1 DTO

> **쉬운 정의:** DTO는 서버와 주고받는 JSON 모양 그대로 만든 상자 클래스

```kotlin
data class StudentDto(
    val id: Int,
    @SerializedName("student_name")    // JSON 키와 변수명이 다를 때 (Room의 @ColumnInfo와 같은 역할)
    val name: String,
    val department: String,
    val grade: String
)
```

- 위 JSON 예시처럼 키가 `name`이면 `@SerializedName` 없이 `val name`으로 충분

### 4.2 API 인터페이스

```kotlin
interface StudentApi {
    @GET("api/students")
    suspend fun getStudents(): List<StudentDto>

    @GET("api/students/{id}")
    suspend fun getStudent(@Path("id") id: Int): StudentDto

    @POST("api/students")
    suspend fun addStudent(@Body student: StudentDto): StudentDto

    @DELETE("api/students/{id}")
    suspend fun deleteStudent(@Path("id") id: Int): Response<Unit>
}
```

- **인터페이스만 작성**: 실제 HTTP 코드는 Retrofit이 자동 생성 (Room DAO와 같은 방식)
- **`@Path`**: URL의 `{id}` 자리에 값 대입, **`@Body`**: 객체를 JSON으로 바꿔 요청 본문에 담음
- **`suspend`**: Retrofit이 백그라운드에서 요청 → 메인 스레드에서 호출해도 안전

### 4.3 Retrofit 객체 (싱글턴)

```kotlin
object RetrofitClient {
    private const val BASE_URL = "http://10.0.2.2:8080/"   // 에뮬레이터 → PC의 localhost:8080

    val api: StudentApi by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(StudentApi::class.java)
    }
}
```

- **`10.0.2.2`**: 에뮬레이터 안에서 `localhost`는 에뮬레이터 자신 → PC를 가리키는 특수 주소
- **`object` + `by lazy`**: 앱 전체에서 하나만, 처음 쓸 때 생성 (Week12 `StudentDatabase` 싱글턴과 같은 목적)

---

## 5. Repository와 ViewModel

```kotlin
class StudentRemoteRepository(private val api: StudentApi = RetrofitClient.api) {
    suspend fun getStudents(): List<StudentDto> = api.getStudents()
}
```

```kotlin
class StudentRemoteViewModel : ViewModel() {
    private val repository = StudentRemoteRepository()

    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    init { load() }

    fun load() {
        viewModelScope.launch {
            _uiState.value = UiState.Loading
            _uiState.value = try {
                UiState.Success(repository.getStudents().map { it.name })
            } catch (e: IOException) {
                UiState.Error("네트워크 연결 확인")
            } catch (e: HttpException) {
                UiState.Error("서버 오류 ${e.code()}")
            }
        }
    }
}
```

- `UiState`는 [Advanced Week02](Week02_Sealed_Class_UI_State.md)의 `sealed class` 그대로 사용
- Week14 3-4의 설명처럼 Repository만 바꾸면 화면 코드는 그대로 → MVVM의 장점

**예상 결과 (실행 전)**

| 상황 | 예외 | `uiState` |
|---|---|---|
| 서버 정상, 학생 2명 | 없음 | `Success(["Kim", "Lee"])` |
| PC 서버를 안 켬 | `ConnectException` (`IOException`의 하위) | `Error("네트워크 연결 확인")` |
| URL 오타로 404 | `HttpException` | `Error("서버 오류 404")` |
| `usesCleartextTraffic` 없이 `http://` | `UnknownServiceException` (`IOException`의 하위) | `Error("네트워크 연결 확인")` |

- **이유**: 응답을 못 받으면 `IOException` 계열, 응답은 받았지만 상태 코드가 200번대가 아니면 Retrofit이 `HttpException`을 던짐

---

## 6. Room과 함께 쓰기 (오프라인 캐시)

```mermaid
flowchart LR
    API["서버 REST API"] -- "새 목록" --> R["Repository"]
    R -- "insertAll" --> DB[("Room")]
    DB -- "Flow" --> R
    R --> VM["ViewModel StateFlow"] --> UI["Compose 화면"]
```

- 화면은 항상 Room의 `Flow`만 봄, 네트워크 결과는 Room에 저장만 함
- 인터넷이 끊겨도 마지막으로 저장한 목록 표시 → 실무 앱의 기본 구조

---

## 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| DTO | JSON 모양 그대로, 키가 다르면 `@SerializedName` |
| API 인터페이스 | `@GET`·`@POST`·`@DELETE` + `suspend` |
| `baseUrl` | 반드시 `/`로 끝남, 에뮬레이터에서 PC는 `10.0.2.2` |
| 권한 | `INTERNET`, 개발용 `http`는 `usesCleartextTraffic` |
| 오류 | `IOException` = 연결 실패, `HttpException` = 4xx·5xx |
| 구조 | Repository 교체만으로 Room ↔ 네트워크 전환 |

---

## 확인 질문

`baseUrl("http://10.0.2.2:8080/api")`와 `@GET("students")` 조합으로 실행하면?

<details>
<summary>정답 보기</summary>

- `Retrofit.Builder().build()` 단계에서 `IllegalArgumentException` (`baseUrl must end in /`)
- `baseUrl("http://10.0.2.2:8080/api/")`로 고치면 요청 URL은 `http://10.0.2.2:8080/api/students`
- 참고: `@GET("/students")`처럼 앞에 `/`를 붙이면 `api/`가 무시되어 `http://10.0.2.2:8080/students`

</details>

---

- **이전**: [Week06 · Compose Navigation](Week06_Compose_Navigation.md)
- **다음**: [Week08 · DataStore와 Room](Week08_DataStore_vs_Room.md)
- **전체 정리**: [모바일 프로그래밍 Week02~14 통합 정리](../Week02~14.md)
