# Week13 API 문서화

- **이어지는 수업 노트**: Week13 REST 컨트롤러·CORS(프론트 5173 포트), Spring 심화 Week02 Security·JWT, Week04 예외 응답, Week10 페이징
- **예제 기준**: `articleProjectC` 게시글 REST API (`/api/articles`)
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 개념 | OpenAPI 명세, Swagger UI |
| 설정 | springdoc-openapi 의존성 하나로 자동 문서 |
| 설명 추가 | `@Tag`, `@Operation`, `@ApiResponse`, `@Schema`, `@Parameter` |
| 실무 설정 | JWT 인증 버튼, Security 허용 경로, 운영 환경 비공개 |

---

## 2. API 문서가 필요한 이유

> **쉬운 정의:** 프론트엔드 개발자가 "어느 주소로, 무엇을 보내면, 무엇이 돌아오는지"를 코드를 열지 않고 알 수 있게 정리한 설명서

- REST API를 만들면 화면(프론트엔드)은 다른 사람·다른 프로젝트가 담당하는 경우가 많음 (수업 노트 Week13 CORS 예제)
- 문서를 손으로 쓰면 코드가 바뀔 때 문서가 따라가지 못함 → 코드에서 자동 생성

**용어**

- **OpenAPI**: REST API를 설명하는 표준 형식(JSON·YAML), 경로·매개변수·요청·응답 구조를 기술
- **Swagger UI**: OpenAPI 명세를 웹 화면으로 보여 주고, 화면에서 API를 직접 호출해 볼 수 있는 도구
- **springdoc-openapi**: Spring 컨트롤러를 분석해 OpenAPI 명세와 Swagger UI를 자동으로 만들어 주는 라이브러리

---

## 3. 설정과 기본 동작

```groovy
dependencies {
    // Spring Boot 버전에 맞는 springdoc 버전 확인 (Boot 3.4 → 2.8.x)
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.8.0'
}
```

**아주 간단한 핵심 예시**: 의존성만 추가하고 아래 컨트롤러 실행

```java
@RestController
@RequestMapping("/api/articles")
@RequiredArgsConstructor
public class ArticleApiController {
    private final ArticleService articleService;

    @GetMapping("/{id}")
    public ArticleResponse show(@PathVariable Long id) {
        return articleService.show(id);
    }

    @PostMapping
    public ResponseEntity<ArticleResponse> create(@RequestBody @Valid ArticleRequest req) { ... }
}
```

**예상 결과 (실행 전)**

- `http://localhost:8080/swagger-ui/index.html` → `article-api-controller` 아래 `GET /api/articles/{id}`, `POST /api/articles` 표시
- `http://localhost:8080/v3/api-docs` → 같은 내용의 OpenAPI JSON

**그 결과가 나온 이유**

- springdoc이 시작할 때 `@RestController`의 매핑 어노테이션·매개변수·반환 타입을 분석
- `ArticleRequest`의 `@NotBlank`·`@Size` 같은 검증 어노테이션도 문서의 필수·길이 조건으로 반영
- 설명 문구가 없으므로 클래스 이름·메서드 이름이 그대로 표시 → 4장에서 설명 추가

**Swagger UI 사용 순서**

1. API 항목 클릭 → **Try it out**
2. 매개변수·요청 바디 입력 → **Execute**
3. 실제 요청 URL(curl), 응답 코드, 응답 바디 확인 → Postman 없이 테스트 가능

---

## 4. 설명 추가하기

> **쉬운 정의:** 자동 문서에 "이 API는 무엇을 하는지, 어떤 응답이 올 수 있는지"를 사람이 읽을 문장으로 덧붙이는 어노테이션

```java
@Tag(name = "게시글", description = "게시글 조회·작성 API")
@RestController
@RequestMapping("/api/articles")
public class ArticleApiController {

    @Operation(summary = "게시글 단건 조회", description = "id로 게시글 1개 조회")
    @ApiResponse(responseCode = "200", description = "조회 성공")
    @ApiResponse(responseCode = "404", description = "글 없음",
            content = @Content(schema = @Schema(implementation = ErrorResponse.class)))
    @GetMapping("/{id}")
    public ArticleResponse show(@Parameter(description = "게시글 id", example = "1")
                                @PathVariable Long id) { ... }

    @Operation(summary = "게시글 목록", description = "최신순 페이징 조회")
    @GetMapping
    public Page<ArticleResponse> list(@ParameterObject Pageable pageable) { ... }
}
```

```java
@Schema(description = "게시글 작성 요청")
public record ArticleRequest(
        @Schema(description = "제목", example = "오늘 점심 메뉴")
        @NotBlank String title,

        @Schema(description = "내용", example = "학식 돈가스", maxLength = 1000)
        @Size(max = 1000) String content) {}
```

| 어노테이션 | 붙이는 곳 | 역할 |
|---|---|---|
| `@Tag` | 컨트롤러 | API 묶음 이름 |
| `@Operation` | 메서드 | 요약·설명 |
| `@ApiResponse` | 메서드 | 응답 코드별 설명·바디 형식 |
| `@Parameter` | 매개변수 | 경로·쿼리 값 설명, 예시 |
| `@Schema` | DTO·필드 | 필드 설명, 예시 값 |
| `@ParameterObject` | `Pageable` 등 객체 매개변수 | 필드를 `page`, `size`, `sort` 쿼리 파라미터로 펼쳐 표시 |

**예상 결과 (실행 전)**: Swagger UI에 `게시글` 묶음, `게시글 단건 조회` 요약, `404` 응답 형식(`code`, `message`), 요청 바디 예시 `{"title": "오늘 점심 메뉴", "content": "학식 돈가스"}` 표시

**주의점**

- 어노테이션이 많아지면 컨트롤러 코드가 길어짐 → 꼭 필요한 설명(요약, 오류 응답, 예시 값) 위주로
- 응답에 Entity를 직접 반환하면 연관관계·내부 필드까지 문서에 노출 → 응답 DTO 사용 (Spring 심화 Week04)

---

## 5. 실무 설정

### 5.1 전체 정보와 JWT 인증 버튼

```java
@Configuration
@SecurityScheme(name = "bearerAuth", type = SecuritySchemeType.HTTP,
                scheme = "bearer", bearerFormat = "JWT")
public class OpenApiConfig {

    // 문서 상단 제목·버전, 모든 API에 bearerAuth 적용
    @Bean
    public OpenAPI openAPI() {
        return new OpenAPI()
                .info(new Info().title("Article API").version("v1"))
                .addSecurityItem(new SecurityRequirement().addList("bearerAuth"));
    }
}
```

- Swagger UI 오른쪽 위 **Authorize** 버튼 → 토큰 입력 → 이후 요청에 `Authorization: Bearer 토큰` 자동 포함 (Spring 심화 Week02 JWT)

### 5.2 Spring Security 허용 경로

```java
// SecurityConfig 안: 문서 경로는 로그인 없이 접근 (개발 환경)
.requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()
```

- 허용하지 않으면 Swagger UI 접속 시 로그인 페이지로 이동하거나 `401`

### 5.3 운영 환경에서 숨기기

```yaml
# application-prod.yml
springdoc:
  api-docs:
    enabled: false
  swagger-ui:
    enabled: false
```

- 운영 서버에 문서가 공개되면 전체 API 구조가 외부에 노출 → 운영에서는 끄거나 관리자만 접근
- 프로파일별 설정 파일 활용 (Spring 심화 Week07 설정 우선순위)

---

## 6. 다른 방식과 비교

| 구분 | springdoc (Swagger) | Spring REST Docs |
|---|---|---|
| 문서 생성 방식 | 실행 중인 코드를 분석 | 테스트가 통과해야 문서 조각 생성 |
| 장점 | 설정이 쉽고 화면에서 바로 호출 | 문서와 실제 동작이 항상 일치, 컨트롤러 코드 깔끔 |
| 단점 | 설명 어노테이션이 컨트롤러에 섞임 | 테스트 작성 필수, 설정이 복잡 |
| 적합한 곳 | 학습·소규모·빠른 협업 | 테스트 문화가 있는 팀 |

- REST Docs는 MockMvc 테스트 기반 (Spring 심화 Week03)

---

## 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 개념 | OpenAPI = 명세 형식, Swagger UI = 화면, springdoc = 자동 생성 |
| 주소 | `/swagger-ui/index.html`, `/v3/api-docs` |
| 설명 | `@Tag`·`@Operation`·`@ApiResponse`·`@Schema`, `Pageable`은 `@ParameterObject` |
| 인증 | `@SecurityScheme` + Authorize 버튼 |
| 보안 | Security에서 문서 경로 허용, 운영에서는 비공개 |

---

## 확인 질문

springdoc 의존성을 추가했는데 Swagger UI 주소에 접속하면 로그인 페이지로 이동한다. 원인과 해결 방법은?

<details>
<summary>정답 보기</summary>

- 원인: Spring Security가 `/swagger-ui/**`, `/v3/api-docs/**`도 인증이 필요한 경로로 처리
- 해결: `SecurityConfig`에서 두 경로를 `permitAll()`로 허용 (운영 환경에서는 문서를 끄거나 관리자만 허용)

</details>

---

- **이전**: [Week12 · 로깅](Week12_Logging.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
