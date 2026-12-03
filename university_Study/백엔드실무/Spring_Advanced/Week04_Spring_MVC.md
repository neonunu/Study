# Week04 Spring MVC 심화

- **이어지는 수업 노트**: Week07 Spring MVC 처리 흐름, Week09 폼 바인딩·Bean Validation, Week13 REST 컨트롤러·`ResponseEntity`, 튜터 4차시 전역 예외 처리
- **예제 기준**: `articleProjectC` 게시글 REST API (`/api/articles`)
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 요청 처리 흐름 | HandlerMapping → HandlerAdapter → ArgumentResolver → HttpMessageConverter → ViewResolver |
| 예외 처리 | `@ResponseStatus`, `@ExceptionHandler`, `@RestControllerAdvice` |
| 검증 심화 | 검증 실패 응답, 커스텀 검증 어노테이션, 검증 그룹 |
| 응답 다루기 | `ResponseEntity` 헤더, 파일 다운로드 |

---

## 2. 요청 처리 전체 흐름

### 2.1 구성요소와 순서

> **쉬운 정의:** 요청 하나가 들어오면 "누가 처리할지 찾고 → 매개변수를 만들어 호출하고 → 결과를 화면이나 JSON으로 바꾸는" 과정

**작동 원리**

```mermaid
flowchart TD
    R["HTTP 요청"] --> DS["DispatcherServlet"]
    DS --> HM["HandlerMapping<br/>처리할 컨트롤러 메서드 찾기"]
    HM --> HA["HandlerAdapter<br/>메서드 호출 담당"]
    HA --> AR["ArgumentResolver<br/>매개변수 값 만들기"]
    AR --> C["컨트롤러 메서드 실행"]
    C --> Q{"반환 방식"}
    Q -->|"뷰 이름 (@Controller)"| VR["ViewResolver<br/>템플릿 찾기"] --> V["Mustache 렌더링 → HTML"]
    Q -->|"객체 (@RestController)"| MC["HttpMessageConverter<br/>객체 → JSON"]
```

| 구성요소 | 역할 | 수업에서 본 예 |
|---|---|---|
| `HandlerMapping` | URL·HTTP 메서드로 실행할 메서드 결정 | `@GetMapping("/article/{id}")` |
| `HandlerAdapter` | 찾은 메서드를 실제로 호출 | (자동) |
| `ArgumentResolver` | 매개변수에 넣을 값 생성 | `@PathVariable`, DTO 바인딩, `Model` |
| `HttpMessageConverter` | 요청 바디 ↔ 객체 변환 | `@RequestBody`, `@RestController` 반환값 |
| `ViewResolver` | 뷰 이름 → 템플릿 파일 | `"articles/show"` → `show.mustache` |

- 수업 노트 Week07은 HandlerMapping·ViewResolver까지, 이 절은 그 사이의 매개변수·JSON 변환 단계를 추가

### 2.2 ArgumentResolver

> **쉬운 정의:** 컨트롤러 매개변수를 보고 "이 자리에는 이 값이 들어가야 해"를 판단해 채워 주는 구성요소

**`HandlerMethodArgumentResolver`**: 컨트롤러 메서드의 매개변수 값을 만들어 주는 인터페이스

| 매개변수 | 값을 만드는 방법 |
|---|---|
| `@RequestParam String q` | 쿼리 스트링·폼 파라미터 |
| `@PathVariable Long id` | URL 경로 값 |
| `ArticleDTO dto` (`@ModelAttribute`) | 파라미터 이름 → 객체 필드 |
| `@RequestBody ArticleDTO dto` | HttpMessageConverter로 JSON → 객체 |
| `Model`, `HttpServletRequest` | Spring이 가진 객체 그대로 |
| `@AuthenticationPrincipal UserDetails user` | Spring Security의 로그인 사용자 |

**커스텀 ArgumentResolver**: 세션의 로그인 회원을 매개변수로 바로 받기

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface LoginMember { }
```

```java
public class LoginMemberArgumentResolver implements HandlerMethodArgumentResolver {

    // @LoginMember가 붙은 MemberEntity 매개변수만 처리
    @Override
    public boolean supportsParameter(MethodParameter parameter) {
        return parameter.hasParameterAnnotation(LoginMember.class)
                && parameter.getParameterType().equals(MemberEntity.class);
    }

    // 세션에서 로그인 회원을 꺼내 매개변수 값으로 사용
    @Override
    public Object resolveArgument(MethodParameter parameter, ModelAndViewContainer mav,
                                  NativeWebRequest webRequest, WebDataBinderFactory binder) {
        HttpServletRequest request = (HttpServletRequest) webRequest.getNativeRequest();
        HttpSession session = request.getSession(false);
        return session == null ? null : session.getAttribute("loginUser");
    }
}
```

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    // 커스텀 ArgumentResolver 등록
    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
        resolvers.add(new LoginMemberArgumentResolver());
    }
}
```

```java
// 사용: 매번 session.getAttribute()를 쓰지 않아도 됨
@GetMapping("/mypage")
public String mypage(@LoginMember MemberEntity member, Model model) { ... }
```

### 2.3 HttpMessageConverter

> **쉬운 정의:** HTTP 바디의 글자(JSON 등)와 Java 객체를 서로 바꿔 주는 번역기

**`HttpMessageConverter`**: 요청 바디를 객체로 읽고, 반환 객체를 응답 바디로 쓰는 변환기

| 변환기 | 담당 형식 |
|---|---|
| `StringHttpMessageConverter` | `String` ↔ `text/plain` |
| `MappingJackson2HttpMessageConverter` | 객체 ↔ `application/json` (Jackson 사용) |
| `ByteArrayHttpMessageConverter` | `byte[]` ↔ 파일 등 바이너리 |

**아주 간단한 핵심 예시**

```java
public record ArticleResponse(Long id, String title, LocalDateTime createdAt) {}

@GetMapping("/api/articles/{id}")
public ArticleResponse show(@PathVariable Long id) {
    return new ArticleResponse(id, "첫 글", LocalDateTime.of(2026, 12, 1, 9, 0));
}
```

**예상 결과 (실행 전)**

```json
{"id": 1, "title": "첫 글", "createdAt": "2026-12-01T09:00:00"}
```

**그 결과가 나온 이유**

- `@RestController`의 반환값 → ViewResolver를 거치지 않고 HttpMessageConverter로 이동
- 요청의 `Accept`와 반환 타입을 보고 Jackson 변환기 선택 → record의 필드를 JSON으로 변환
- `LocalDateTime`은 Spring Boot 기본 설정으로 ISO 형식 문자열 변환

**주의점**

- Jackson은 getter(또는 record 접근자)로 필드를 읽음 → getter 없는 클래스는 빈 JSON `{}`
- 요청의 `Content-Type`을 처리할 변환기가 없으면 `415`, 요청한 `Accept` 형식으로 응답할 수 없으면 `406`

---

## 3. 예외 처리 3단계

> **쉬운 정의:** 예외가 났을 때 500 오류 화면 대신, 상황에 맞는 상태 코드와 메시지로 바꿔 응답하는 방법

### 3.1 `@ResponseStatus`: 예외 클래스에 상태 코드 지정

```java
// 이 예외가 컨트롤러 밖으로 던져지면 404 응답
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ArticleNotFoundException extends RuntimeException {
    public ArticleNotFoundException(Long id) {
        super("글 없음: " + id);
    }
}
```

- 가장 간단하지만 응답 바디 형식은 Spring Boot 기본 오류 형식으로 고정

### 3.2 `@ExceptionHandler`: 컨트롤러 안에서 처리

```java
@RestController
public class ArticleApiController {

    // 이 컨트롤러에서 발생한 ArticleNotFoundException 처리
    @ExceptionHandler(ArticleNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ArticleNotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorResponse("ARTICLE_NOT_FOUND", e.getMessage()));
    }
}
```

- 그 컨트롤러 안에서 발생한 예외에만 적용

### 3.3 `@RestControllerAdvice`: 전역 처리

**`@RestControllerAdvice`**: 모든 컨트롤러의 예외를 한곳에서 처리하는 클래스 지정 (`@ControllerAdvice` + `@ResponseBody`)

```java
public record ErrorResponse(String code, String message) {}
```

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // 글 없음 → 404
    @ExceptionHandler(ArticleNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ArticleNotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorResponse("ARTICLE_NOT_FOUND", e.getMessage()));
    }

    // 예상하지 못한 모든 예외 → 500, 내부 메시지는 로그에만
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnknown(Exception e) {
        log.error("처리되지 않은 예외", e);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(new ErrorResponse("SERVER_ERROR", "서버 오류가 발생했습니다"));
    }
}
```

**예상 결과 (실행 전)**: `GET /api/articles/999` → `404` + `{"code":"ARTICLE_NOT_FOUND","message":"글 없음: 999"}`

**그 결과가 나온 이유**

- 서비스에서 던진 `ArticleNotFoundException`이 컨트롤러 밖으로 전파
- DispatcherServlet이 예외 처리기를 찾음: 컨트롤러 안의 `@ExceptionHandler` → `@RestControllerAdvice` 순서
- 여러 핸들러가 맞으면 더 구체적인 예외 타입(`ArticleNotFoundException`)이 `Exception`보다 우선

| 방식 | 적용 범위 | 응답 바디 지정 | 사용 시점 |
|---|---|---|---|
| `@ResponseStatus` | 예외 클래스 | 불가 (기본 형식) | 상태 코드만 바꾸면 될 때 |
| `@ExceptionHandler` | 그 컨트롤러 | 가능 | 한 컨트롤러만의 특별한 처리 |
| `@RestControllerAdvice` | 전체 컨트롤러 | 가능 | 응답 형식을 통일할 때 (기본 선택) |

**주의점**

- 아무 처리도 없으면 Spring Boot 기본 오류 처리(`/error`, `BasicErrorController`)가 응답 → 화면은 Whitelabel Error Page, API는 기본 JSON
- `@ExceptionHandler(Exception.class)`에서 `e.getMessage()`를 그대로 응답하면 SQL·내부 구조 노출 위험
- Spring 6의 표준 오류 형식 `ProblemDetail`(RFC 9457)을 반환하는 방법도 있음

---

## 4. 검증 심화

### 4.1 검증 실패 응답 만들기

> **쉬운 정의:** `@Valid` 검사에 실패했을 때 어떤 필드가 왜 틀렸는지 JSON으로 알려 주는 응답

- `@RequestBody @Valid` 실패 → `MethodArgumentNotValidException` 발생 → 처리하지 않으면 `400` + 기본 오류 형식
- 프론트엔드가 입력칸마다 오류를 표시하려면 필드별 메시지가 필요

```java
public record ArticleRequest(
        @NotBlank(message = "제목은 필수") String title,
        @Size(max = 1000, message = "내용은 1000자 이하") String content) {}
```

```java
// GlobalExceptionHandler 안: 검증 실패 → 400 + 필드별 메시지
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException e) {
    Map<String, String> errors = new LinkedHashMap<>();

    // 실패한 필드마다 이름과 메시지 저장
    for (FieldError fe : e.getBindingResult().getFieldErrors()) {
        errors.put(fe.getField(), fe.getDefaultMessage());
    }
    return ResponseEntity.badRequest().body(errors);
}
```

**예상 결과 (실행 전)**: `{"title": "", "content": "..."}` 전송 → `400` + `{"title": "제목은 필수"}`

**주의점**

- 폼(`@ModelAttribute`) 검증 실패는 `BindException`, `@RequestBody`는 `MethodArgumentNotValidException` (Spring 6에서는 후자가 전자를 상속)
- 매개변수에 `BindingResult`를 함께 받으면 예외가 발생하지 않고 결과가 `BindingResult`에 담김 (수업 노트 Week09 보충)

### 4.2 커스텀 검증 어노테이션

> **쉬운 정의:** 기본 어노테이션으로 표현할 수 없는 규칙을 `@NotBlank`처럼 쓸 수 있는 새 어노테이션으로 만드는 것

**아주 간단한 핵심 예시**: 아이디로 `admin` 사용 금지

```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = NotReservedValidator.class)
public @interface NotReserved {
    String message() default "사용할 수 없는 아이디";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

```java
public class NotReservedValidator implements ConstraintValidator<NotReserved, String> {
    private static final Set<String> RESERVED = Set.of("admin", "root", "system");

    // 예약어 목록에 없으면 통과 (null은 @NotBlank가 따로 검사)
    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value == null || !RESERVED.contains(value.toLowerCase());
    }
}
```

```java
public record SignupRequest(@NotBlank @NotReserved String username, @NotBlank String password) {}
```

**예상 결과 (실행 전)**: `username = "Admin"` → 검증 실패, 메시지 `사용할 수 없는 아이디`

- `message`, `groups`, `payload` 세 속성은 Bean Validation 규칙상 필수

### 4.3 검증 그룹

> **쉬운 정의:** 같은 DTO라도 "등록할 때"와 "수정할 때" 다른 검사 규칙을 적용하는 방법

```java
public interface OnCreate { }
public interface OnUpdate { }

public class ArticleForm {
    @NotNull(groups = OnUpdate.class)   // 수정할 때만 id 필수
    private Long id;

    @NotBlank(groups = {OnCreate.class, OnUpdate.class})
    private String title;
}
```

```java
@PostMapping("/api/articles")
public ArticleResponse create(@RequestBody @Validated(OnCreate.class) ArticleForm form) { ... }
```

- 그룹은 `@Valid`가 아니라 Spring의 `@Validated(그룹.class)`로 지정
- 실무에서는 그룹 대신 `ArticleCreateRequest`, `ArticleUpdateRequest`처럼 **요청별 DTO를 나누는 방식**이 더 읽기 쉬워 많이 사용

---

## 5. `ResponseEntity` 헤더와 파일 다운로드

### 5.1 헤더 설정

> **쉬운 정의:** 응답의 상태 코드·헤더·바디를 직접 조립하는 응답 상자 (수업 노트 Week13)

```java
// 생성 성공: 201 + Location 헤더(새 글 주소) + 바디
@PostMapping("/api/articles")
public ResponseEntity<ArticleResponse> create(@RequestBody @Valid ArticleRequest req) {
    ArticleResponse saved = articleService.create(req);
    return ResponseEntity
            .created(URI.create("/api/articles/" + saved.id()))
            .body(saved);
}
```

**예상 결과 (실행 전)**

```http
HTTP/1.1 201 Created
Location: /api/articles/7
Content-Type: application/json

{"id":7,"title":"새 글","createdAt":"..."}
```

| 메서드 | 결과 |
|---|---|
| `ResponseEntity.ok(body)` | `200` |
| `ResponseEntity.created(uri).body(body)` | `201` + `Location` |
| `ResponseEntity.noContent().build()` | `204` |
| `ResponseEntity.status(코드).header(이름, 값).body(body)` | 직접 지정 |

### 5.2 파일 다운로드

> **쉬운 정의:** 응답 바디에 파일 내용을 담고, 헤더로 "화면에 띄우지 말고 이 이름으로 저장해"라고 알려 주는 것

```java
// 첨부파일 다운로드: DB에 저장된 id로만 파일을 찾음
@GetMapping("/api/files/{id}")
public ResponseEntity<Resource> download(@PathVariable Long id) throws MalformedURLException {
    FileEntity file = fileRepository.findById(id).orElseThrow();
    Resource resource = new UrlResource(Path.of("/uploads", file.getSavedName()).toUri());

    ContentDisposition disposition = ContentDisposition.attachment()
            .filename(file.getOriginalName(), StandardCharsets.UTF_8)  // 한글 파일명 인코딩
            .build();

    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, disposition.toString())
            .contentType(MediaType.APPLICATION_OCTET_STREAM)
            .body(resource);
}
```

**예상 결과 (실행 전)**: 브라우저가 파일을 화면에 열지 않고 `원본파일명.pdf`로 저장

**그 결과가 나온 이유**

- `Content-Disposition: attachment` → 브라우저에 "다운로드"로 처리하라는 지시
- `Resource` 반환 → `ResourceHttpMessageConverter`가 파일 내용을 바디에 씀

**주의점**

- 요청 파라미터의 파일 이름으로 경로를 만들면 경로 조작 공격 → DB의 id로 저장 이름을 찾아 사용 (수업 노트 Week05 보충)
- 한글 파일명은 `filename(이름, UTF_8)`으로 인코딩하지 않으면 깨짐

---

## 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 처리 흐름 | 찾기(HandlerMapping) → 호출(HandlerAdapter) → 매개변수(ArgumentResolver) → 변환(MessageConverter 또는 ViewResolver) |
| ArgumentResolver | 매개변수 값을 만드는 구성요소, 직접 만들어 등록 가능 |
| MessageConverter | `@RequestBody`·`@RestController` 반환값 ↔ JSON, 415·406 |
| 예외 처리 | 기본은 `@RestControllerAdvice`, 구체적인 예외 타입이 우선 |
| 검증 실패 | `MethodArgumentNotValidException` → 필드별 메시지 400 |
| 커스텀 검증 | 어노테이션 + `ConstraintValidator` |
| 응답 | `created()`·`noContent()`, 다운로드는 `Content-Disposition: attachment` |

---

## 확인 질문

`@RestController`의 메서드가 `ArticleResponse` 객체를 반환할 때, 이 객체를 JSON으로 바꾸는 구성요소는 무엇이며 ViewResolver를 거치는지?

<details>
<summary>정답 보기</summary>

- `HttpMessageConverter` 중 `MappingJackson2HttpMessageConverter`(Jackson)가 JSON으로 변환
- ViewResolver는 거치지 않음 → `@ResponseBody`(또는 `@RestController`) 반환값은 뷰 이름이 아니라 응답 바디로 처리

</details>

---

- **이전**: [Week03 · 테스트](Week03_Spring_Test.md)
- **다음**: [Week05 · 트랜잭션 심화](Week05_Transaction.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
