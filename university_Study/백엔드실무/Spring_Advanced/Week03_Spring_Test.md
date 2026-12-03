# Week03 테스트

- **이어지는 수업 노트**: Week08 `main`과 `test` 폴더·JUnit, Week08 보충 테스트 종류
- **예제 기준**: `articleProjectC`의 `ArticleService`·`ArticleController`·`ArticleRepository`
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 기본 도구 | JUnit5, AssertJ |
| 단위 테스트 | Mockito(`@Mock`, `@InjectMocks`), Spring 없이 서비스만 검증 |
| 계층별 테스트 | `@WebMvcTest` + MockMvc, `@DataJpaTest` |
| 통합 테스트 | `@SpringBootTest`, 테스트 `@Transactional` 자동 롤백 |

---

## 2. 테스트가 필요한 이유

> **쉬운 정의:** 내가 만든 코드가 의도대로 동작하는지 코드로 자동 확인하는 것

**테스트 코드**: 실제 코드를 호출하고 결과가 기대값과 같은지 검사하는 코드

**왜 필요한가**

- 매번 서버를 켜고 브라우저로 눌러 보는 확인은 느리고 빠뜨리기 쉬움
- 기능을 고친 뒤 다른 기능이 망가졌는지(회귀 버그) 몇 초 만에 확인
- 테스트가 곧 "이 메서드는 이렇게 동작해야 함"을 보여 주는 문서

**테스트 피라미드**

```mermaid
flowchart TB
    E2E["통합 테스트 (@SpringBootTest)<br/>적게: 느리지만 전체 흐름 확인"]
    SLICE["계층 테스트 (@WebMvcTest, @DataJpaTest)<br/>중간"]
    UNIT["단위 테스트 (JUnit + Mockito)<br/>많이: 빠르고 원인 찾기 쉬움"]
    E2E --- SLICE --- UNIT
```

**given-when-then 구조**: 테스트를 준비·실행·검증 세 부분으로 나누는 작성 방식

```java
// given: 준비 / when: 실행 / then: 검증
```

---

## 3. JUnit5 기본

> **쉬운 정의:** 메서드에 `@Test`를 붙이면 그 메서드를 테스트로 실행해 주는 Java 테스트 도구

**JUnit5**: Java 표준 테스트 프레임워크. `spring-boot-starter-test`에 포함

| 어노테이션 | 역할 |
|---|---|
| `@Test` | 테스트 메서드 지정 |
| `@DisplayName("...")` | 실행 결과에 보일 테스트 이름 |
| `@BeforeEach` | 각 테스트 실행 전마다 실행 |
| `@AfterEach` | 각 테스트 실행 후마다 실행 |
| `@Disabled` | 테스트 잠시 제외 |

**아주 간단한 핵심 예시**: 수업 노트 Week09 보충의 `ArticleEntity.update()` 검증

```java
class ArticleEntityTest {

    // 제목·내용 수정 메서드가 두 필드를 모두 바꾸는지 확인
    @Test
    @DisplayName("update()는 제목과 내용을 변경")
    void update() {
        // given
        ArticleEntity article = new ArticleEntity("옛 제목", "옛 내용");

        // when
        article.update("새 제목", "새 내용");

        // then
        assertThat(article.getTitle()).isEqualTo("새 제목");
        assertThat(article.getContent()).isEqualTo("새 내용");
    }
}
```

**예상 결과 (실행 전)**: IntelliJ 실행 결과 창에 `update()는 제목과 내용을 변경` ✔ 표시

**그 결과가 나온 이유**

- Spring을 띄우지 않는 순수 Java 객체 테스트 → 수 밀리초 안에 끝남
- `assertThat(...)`의 기대값과 실제값이 같으면 통과, 다르면 실패 메시지 출력

**주의점**

- 테스트 클래스는 `src/test/java`의 같은 패키지에 작성
- 테스트끼리 순서에 의존하지 않게 작성 → 실행 순서는 보장되지 않음

---

## 4. AssertJ

> **쉬운 정의:** "실제값이 기대값과 같은가"를 영어 문장처럼 이어서 쓰는 검증 도구

**AssertJ**: `assertThat(실제값).검증메서드(기대값)` 형태로 결과를 검사하는 라이브러리

| 검증 | 예 |
|---|---|
| 같은 값 | `assertThat(title).isEqualTo("제목")` |
| null 여부 | `assertThat(article).isNotNull()` |
| 크기 | `assertThat(list).hasSize(3)` |
| 포함 | `assertThat(title).contains("spring")` |
| 필드 추출 | `assertThat(list).extracting("title").containsExactly("A", "B")` |
| 예외 발생 | `assertThatThrownBy(() -> service.show(99L)).isInstanceOf(IllegalArgumentException.class)` |

- import: `import static org.assertj.core.api.Assertions.*;`
- JUnit의 `assertEquals(기대값, 실제값)`보다 순서를 헷갈릴 일이 적고 실패 메시지가 자세함

---

## 5. Mockito로 서비스 단위 테스트

> **쉬운 정의:** 진짜 Repository 대신 "이렇게 물어보면 이렇게 답해"라고 정해 둔 가짜 객체를 넣어 서비스만 따로 시험하는 방법

**Mock 객체**: 실제 객체 대신 정해 둔 값을 돌려주도록 만든 가짜 객체

**Mockito**: Mock 객체를 만들고 동작을 지정·검증하는 라이브러리

**왜 필요한가**

- 서비스 테스트에 실제 DB를 쓰면 느리고, DB 상태에 따라 결과가 달라짐
- 서비스의 판단 로직(없는 글이면 예외 등)만 빠르게 검증

**테스트 대상 서비스**

```java
@Service
@RequiredArgsConstructor
public class ArticleService {
    private final ArticleRepository articleRepository;

    // id로 글 조회, 없으면 예외
    public ArticleEntity show(Long id) {
        return articleRepository.findById(id)
                .orElseThrow(() -> new IllegalArgumentException("글 없음: " + id));
    }
}
```

**아주 간단한 핵심 예시**

```java
@ExtendWith(MockitoExtension.class)
class ArticleServiceTest {

    @Mock
    ArticleRepository articleRepository;   // 가짜 Repository

    @InjectMocks
    ArticleService articleService;         // 가짜를 주입받은 실제 서비스

    // 글이 있으면 그 글을 반환
    @Test
    void show_found() {
        given(articleRepository.findById(1L))
                .willReturn(Optional.of(new ArticleEntity("제목", "내용")));

        ArticleEntity result = articleService.show(1L);

        assertThat(result.getTitle()).isEqualTo("제목");
        verify(articleRepository).findById(1L);  // 실제로 1번 호출했는지 확인
    }

    // 글이 없으면 예외
    @Test
    void show_notFound() {
        given(articleRepository.findById(99L)).willReturn(Optional.empty());

        assertThatThrownBy(() -> articleService.show(99L))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("99");
    }
}
```

**예상 결과 (실행 전)**: 두 테스트 모두 통과, DB 연결 없이 1초 이내 종료

**그 결과가 나온 이유**

- `@Mock` → `ArticleRepository` 가짜 객체 생성, 정해 두지 않은 호출은 기본값(`null`, 빈 `Optional`) 반환
- `given(...).willReturn(...)` → `findById(1L)` 호출 시 돌려줄 값 지정
- `@InjectMocks` → 생성자 주입으로 가짜 Repository를 받은 `ArticleService` 생성

| 구분 | `@Mock` | `@MockitoBean` |
|---|---|---|
| 사용 위치 | Spring 없는 단위 테스트 | Spring 컨텍스트를 띄우는 테스트 (`@WebMvcTest` 등) |
| 하는 일 | 가짜 객체 생성 | 가짜 객체를 **Spring Bean으로 등록**해 기존 Bean 대체 |
| 비고 | Mockito 기능 | Spring Boot 3.4부터 `@MockBean` 대신 사용 |

**주의점**

- import: `import static org.mockito.BDDMockito.*;` (`given`), `import static org.mockito.Mockito.*;` (`verify`)
- Mock으로 모든 것을 가짜로 만들면 실제 연동 오류(쿼리 오타 등)는 찾지 못함 → Repository는 `@DataJpaTest`로 따로 검증

---

## 6. `@WebMvcTest` + MockMvc

> **쉬운 정의:** 서버를 실제로 띄우지 않고, 가짜 HTTP 요청을 컨트롤러에 보내 응답 코드와 JSON을 확인하는 방법

**`@WebMvcTest`**: 컨트롤러·필터·`@ControllerAdvice` 같은 웹 계층 Bean만 띄우는 테스트

**MockMvc**: 가짜 HTTP 요청을 만들어 DispatcherServlet에 전달하고 응답을 검사하는 도구

**테스트 대상 컨트롤러**

```java
@RestController
@RequiredArgsConstructor
public class ArticleApiController {
    private final ArticleService articleService;

    // 글 상세 조회 API
    @GetMapping("/api/articles/{id}")
    public ArticleResponse show(@PathVariable Long id) {
        return ArticleResponse.from(articleService.show(id));
    }
}
```

**아주 간단한 핵심 예시**

```java
@WebMvcTest(ArticleApiController.class)
class ArticleApiControllerTest {

    @Autowired
    MockMvc mockMvc;

    @MockitoBean
    ArticleService articleService;  // 서비스는 가짜 Bean으로 대체

    // GET /api/articles/1 → 200과 글 제목 JSON
    @Test
    void show() throws Exception {
        given(articleService.show(1L)).willReturn(new ArticleEntity("제목", "내용"));

        mockMvc.perform(get("/api/articles/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("제목"));
    }
}
```

**예상 결과 (실행 전)**: 테스트 통과, 응답 `200` + `{"title":"제목", ...}`

**그 결과가 나온 이유**

- `@WebMvcTest(ArticleApiController.class)` → 이 컨트롤러와 MVC 구성요소만 로드, 서비스·Repository는 로드하지 않음
- 서비스가 없으면 주입 실패 → `@MockitoBean`으로 가짜 서비스 Bean 등록
- `jsonPath("$.title")` → 응답 JSON의 `title` 필드 값 검사

**POST 요청과 검증 실패 테스트**

```java
// 제목이 비어 있으면 400
@Test
void create_invalid() throws Exception {
    String json = """
            {"title": "", "content": "내용"}
            """;

    mockMvc.perform(post("/api/articles")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(json))
            .andExpect(status().isBadRequest());
}
```

**주의점**

- Spring Security가 있으면 `@WebMvcTest`에도 보안 필터가 적용 → 인증이 필요한 URL은 `@WithMockUser`를 붙여 로그인 사용자로 실행
- POST 테스트에서 CSRF가 켜져 있으면 `.with(csrf())` 추가 필요
- import: `MockMvcRequestBuilders.*`, `MockMvcResultMatchers.*` (static)

---

## 7. `@DataJpaTest`

> **쉬운 정의:** JPA 관련 Bean만 띄워서 Repository의 저장·조회 쿼리가 맞는지 실제 DB(보통 메모리 DB)로 확인하는 테스트

**`@DataJpaTest`**: Entity·Repository·DataSource 등 JPA 구성요소만 로드하고, 각 테스트를 트랜잭션 안에서 실행한 뒤 롤백하는 테스트

**아주 간단한 핵심 예시**

```java
@DataJpaTest
class ArticleRepositoryTest {

    @Autowired
    ArticleRepository articleRepository;

    // 제목 검색 쿼리 메서드가 포함 검색으로 동작하는지 확인
    @Test
    void findByTitleContaining() {
        articleRepository.save(new ArticleEntity("spring 입문", "내용"));
        articleRepository.save(new ArticleEntity("java 기초", "내용"));

        List<ArticleEntity> result = articleRepository.findByTitleContaining("spring");

        assertThat(result).hasSize(1);
        assertThat(result.get(0).getTitle()).isEqualTo("spring 입문");
    }
}
```

**예상 결과 (실행 전)**: 테스트 통과, 실행 로그에 `INSERT` 2번과 `SELECT ... WHERE title LIKE ?` 출력

**그 결과가 나온 이유**

- 기본 설정: 메모리 DB(H2)로 DataSource 교체 → 실제 운영 DB를 건드리지 않음
- 테스트가 끝나면 롤백 → 저장한 두 글은 다음 테스트에 남지 않음

**주의점**

- 쿼리 메서드 이름 오타, JPQL 문법 오류, fetch join 결과 같은 **DB와 맞물리는 부분**을 검증하는 용도
- 운영 DB가 MySQL이면 H2와 문법 차이로 결과가 다를 수 있음 → 필요하면 Testcontainers로 실제 MySQL 사용

---

## 8. `@SpringBootTest`와 테스트 롤백

### 8.1 `@SpringBootTest`

> **쉬운 정의:** 애플리케이션 전체를 실제처럼 띄워서 컨트롤러부터 DB까지 한 번에 확인하는 테스트

**`@SpringBootTest`**: 모든 Bean을 로드하는 통합 테스트

```java
@SpringBootTest
@Transactional
class ArticleServiceIntegrationTest {

    @Autowired ArticleService articleService;
    @Autowired ArticleRepository articleRepository;

    // 서비스로 저장한 글을 Repository로 다시 조회
    @Test
    void createAndFind() {
        Long id = articleService.create("제목", "내용");

        ArticleEntity found = articleRepository.findById(id).orElseThrow();
        assertThat(found.getTitle()).isEqualTo("제목");
    }
}
```

### 8.2 테스트의 `@Transactional`이 롤백되는 원리

> **쉬운 정의:** 테스트 메서드에 붙은 `@Transactional`은 커밋 대신 항상 롤백하도록 정해져 있음

**작동 원리**

```mermaid
sequenceDiagram
    participant T as 테스트 프레임워크
    participant M as 테스트 메서드
    participant DB as DB
    T->>DB: 트랜잭션 시작
    T->>M: 테스트 실행 (INSERT 등)
    M-->>T: 테스트 종료
    T->>DB: 롤백 (커밋하지 않음)
```

- Spring 테스트 프레임워크가 테스트마다 트랜잭션을 시작하고, 끝나면 롤백
- 서비스 메서드의 `@Transactional`은 테스트 트랜잭션에 합류(`REQUIRED`) → 함께 롤백
- 커밋이 필요한 테스트: 메서드에 `@Commit` 또는 `@Rollback(false)`

**주의점**

- `@SpringBootTest(webEnvironment = RANDOM_PORT)`로 실제 HTTP 요청을 보내면 서버가 다른 스레드에서 처리 → 테스트 트랜잭션과 무관하게 **커밋됨** → 데이터가 남음
- 롤백되는 테스트는 `flush`가 일어나지 않아 UPDATE SQL 오류를 놓칠 수 있음 → 필요하면 `entityManager.flush()` 호출
- `@SpringBootTest`는 느림 → 대부분은 단위·계층 테스트로, 핵심 흐름만 통합 테스트로 작성

---

## 9. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 구조 | given-when-then, 단위 테스트를 가장 많이 |
| AssertJ | `assertThat(실제).isEqualTo(기대)`, 예외는 `assertThatThrownBy` |
| Mockito | `@Mock` + `@InjectMocks` + `given().willReturn()` + `verify()` |
| `@MockitoBean` | Spring 컨텍스트 안의 Bean을 가짜로 교체 (Boot 3.4+) |
| `@WebMvcTest` | 웹 계층만, MockMvc로 상태 코드·JSON 검사 |
| `@DataJpaTest` | JPA만, 메모리 DB + 자동 롤백 |
| `@SpringBootTest` | 전체 로드, 느림, 테스트 `@Transactional`은 롤백 |

---

## 확인 질문

`@SpringBootTest` + `@Transactional`이 붙은 테스트 클래스에서 첫 번째 테스트가 글 1개를 저장함. 두 번째 테스트에서 `articleRepository.count()`를 호출하면 첫 번째 테스트의 글이 포함되는지와 그 이유는?

<details>
<summary>정답 보기</summary>

- 포함되지 않음
- 테스트 메서드의 `@Transactional`은 테스트가 끝날 때 커밋하지 않고 롤백 → 첫 번째 테스트의 INSERT가 취소됨
- 예외: `RANDOM_PORT`로 실제 HTTP 요청을 보내 저장했다면 서버 스레드에서 커밋되어 남음

</details>

---

- **이전**: [Week02 · Spring Security](Week02_Spring_Security.md)
- **다음**: [Week04 · Spring MVC 심화](Week04_Spring_MVC.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
