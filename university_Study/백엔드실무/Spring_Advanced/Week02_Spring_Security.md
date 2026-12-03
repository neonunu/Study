# Week02 Spring Security

- **이어지는 수업 노트**: Week04 세션·쿠키, Week06 BCrypt, Week13 필터·인터셉터·인증과 권한
- **예제 기준**: `articleProjectC` 게시판에 회원(`MemberEntity`) 로그인 추가, Spring Boot 3 · Spring Security 6
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 구조 | 필터 체인, `SecurityFilterChain` 설정 |
| 인증 흐름 | `AuthenticationManager` → `UserDetailsService` → `PasswordEncoder` → `SecurityContext` |
| 인가 | URL별 권한, `hasRole`, `@PreAuthorize`, 401과 403 |
| 로그인 방식 | 세션 로그인(`formLogin`), JWT 필터, OAuth2 소셜 로그인 |
| 보안 설정 | CSRF, CORS |

- **인증(Authentication)**: 요청한 사용자가 누구인지 확인
- **인가(Authorization)**: 확인된 사용자가 이 작업을 해도 되는지 판단

---

## 2. Spring Security 구조

### 2.1 필터 체인

> **쉬운 정의:** 요청이 컨트롤러에 도착하기 전에 여러 보안 검문소(필터)를 차례로 통과시키는 구조

**Spring Security**: 서블릿 필터를 이용해 인증·인가·보안 공격 방어를 처리하는 Spring 프레임워크

**`SecurityFilterChain`**: 보안 필터들을 순서대로 묶은 목록. 요청 URL에 맞는 체인 하나가 선택되어 실행

**작동 원리**

```mermaid
flowchart LR
    C["클라이언트"] --> F["서블릿 필터<br/>DelegatingFilterProxy"]
    F --> P["FilterChainProxy"]
    P --> S["SecurityFilterChain"]
    S --> F1["인증 필터<br/>(로그인 처리)"]
    F1 --> F2["예외 처리 필터"]
    F2 --> F3["인가 필터<br/>(권한 확인)"]
    F3 --> D["DispatcherServlet"]
    D --> CT["컨트롤러"]
```

- **`DelegatingFilterProxy`**: 서블릿 컨테이너의 필터와 Spring Bean인 보안 필터를 연결하는 다리
- **`FilterChainProxy`**: 요청에 맞는 `SecurityFilterChain`을 골라 실행
- 수업 노트 Week13의 필터 위치(클라이언트 ↔ DispatcherServlet)에서 동작 → 인증되지 않은 요청은 컨트롤러까지 가지 못함

| 필터 | 역할 |
|---|---|
| `UsernamePasswordAuthenticationFilter` | 폼 로그인 요청(`POST /login`)의 아이디·비밀번호로 인증 |
| `SecurityContextHolderFilter` | 세션 등에 저장된 인증 정보를 요청마다 불러옴 |
| `ExceptionTranslationFilter` | 인증·인가 예외를 401·403 응답이나 로그인 페이지 이동으로 변환 |
| `AuthorizationFilter` | URL별 접근 권한 확인 |

### 2.2 의존성만 추가했을 때

```gradle
implementation 'org.springframework.boot:spring-boot-starter-security'
```

**예상 결과 (실행 전)**

- 모든 URL이 로그인 필요 상태로 바뀜 → `/`에 접속해도 `/login` 기본 로그인 화면으로 이동
- 실행 로그에 임시 비밀번호 출력: `Using generated security password: 8f3c...`
- 아이디 `user` + 임시 비밀번호로 로그인 가능

**그 결과가 나온 이유**

- Spring Boot 자동 설정이 "모든 요청 인증 필요 + 기본 로그인 폼 + 메모리 사용자 1명" 설정을 등록
- 직접 `SecurityFilterChain` Bean을 만들면 이 기본 설정은 사라짐

### 2.3 `SecurityFilterChain` 설정

> **쉬운 정의:** "어떤 주소는 누구나, 어떤 주소는 로그인한 사람만, 어떤 주소는 관리자만" 같은 규칙을 코드로 적는 곳

**아주 간단한 핵심 예시**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    // 요청별 접근 규칙과 로그인·로그아웃 방식 설정
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/signup", "/css/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .formLogin(form -> form
                .loginPage("/login")         // 직접 만든 로그인 화면
                .defaultSuccessUrl("/"))     // 로그인 성공 후 이동
            .logout(logout -> logout
                .logoutSuccessUrl("/"));
        return http.build();
    }

    // 비밀번호 해시 도구를 Bean으로 등록
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

**예상 결과 (실행 전)**

| 요청 | 로그인 안 함 | 일반 회원(`USER`) | 관리자(`ADMIN`) |
|---|---|---|---|
| `GET /` | 통과 | 통과 | 통과 |
| `GET /article/new` | `/login`으로 이동 | 통과 | 통과 |
| `GET /admin/members` | `/login`으로 이동 | `403` | 통과 |

**그 결과가 나온 이유**

- 규칙은 **위에서부터 차례로** 비교, 처음 일치한 규칙 적용
- `/article/new`는 앞의 두 규칙과 맞지 않아 마지막 `anyRequest().authenticated()` 적용

**주의점**

- `anyRequest()`는 반드시 마지막에 작성. 앞에 두면 뒤의 규칙이 모두 무시되어 시작 시 오류
- `permitAll()` 경로에 정적 파일(`/css/**`, `/js/**`)과 오류 페이지(`/error`)를 빠뜨리면 화면이 깨지거나 오류 응답이 로그인 페이지로 바뀜

---

## 3. 인증 흐름

### 3.1 전체 흐름

> **쉬운 정의:** 입력한 아이디로 회원을 찾고, 비밀번호 해시를 비교해서 맞으면 "로그인한 사용자" 정보를 보관하는 과정

```mermaid
sequenceDiagram
    participant F as 인증 필터
    participant M as AuthenticationManager
    participant P as AuthenticationProvider
    participant U as UserDetailsService
    participant E as PasswordEncoder
    participant C as SecurityContext
    F->>M: 아이디·비밀번호 전달
    M->>P: 인증 위임
    P->>U: loadUserByUsername(아이디)
    U-->>P: UserDetails (해시된 비밀번호, 권한)
    P->>E: matches(입력 비밀번호, 해시)
    E-->>P: true
    P-->>M: 인증 완료 Authentication
    M-->>F: Authentication
    F->>C: 저장 (세션 방식이면 세션에도 저장)
```

| 구성요소 | 역할 |
|---|---|
| `AuthenticationManager` | 인증 요청을 받아 알맞은 Provider에 맡기는 관리자 |
| `AuthenticationProvider` | 실제 인증 수행 (기본: `DaoAuthenticationProvider`) |
| `UserDetailsService` | 아이디로 회원 정보를 DB에서 조회 (직접 구현) |
| `PasswordEncoder` | 입력 비밀번호와 저장된 해시 비교 |
| `SecurityContext` | 인증된 사용자 정보(`Authentication`) 보관 |

### 3.2 `UserDetailsService` 구현

**`UserDetailsService`**: 로그인 아이디로 사용자 정보를 찾아 `UserDetails`로 돌려주는 인터페이스

**`UserDetails`**: Spring Security가 이해하는 사용자 정보 형식 (아이디, 비밀번호, 권한, 계정 상태)

**아주 간단한 핵심 예시**

```java
@Service
@RequiredArgsConstructor
public class MemberDetailsService implements UserDetailsService {
    private final MemberRepository memberRepository;

    // 로그인 아이디로 회원을 찾아 Spring Security용 사용자 정보로 변환
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        MemberEntity member = memberRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException(username));

        return User.builder()
                .username(member.getUsername())
                .password(member.getPassword())  // BCrypt 해시값
                .roles(member.getRole())         // "USER" → 권한 "ROLE_USER"
                .build();
    }
}
```

**예상 결과 (실행 전)**: `kim` / `1234`로 로그인 → `MemberDetailsService`가 `kim` 회원 조회 → 해시 비교 성공 → `/`로 이동

**그 결과가 나온 이유**

- `UserDetailsService` Bean이 하나 있으면 Spring Security가 자동으로 인증에 사용
- `PasswordEncoder` Bean(`BCryptPasswordEncoder`)으로 비밀번호 비교

**주의점**

- 회원가입 때 `passwordEncoder.encode()`로 해시한 값을 저장해야 로그인 가능 (평문 저장 시 항상 실패)
- 아이디가 없을 때와 비밀번호가 틀릴 때 모두 같은 "로그인 실패"로 처리됨 → 가입 여부 노출 방지 (수업 노트 Week06)

### 3.3 회원가입 시 비밀번호 해시

```java
@Service
@RequiredArgsConstructor
public class MemberService {
    private final MemberRepository memberRepository;
    private final PasswordEncoder passwordEncoder;

    // 비밀번호를 해시해서 회원 저장
    @Transactional
    public Long join(String username, String rawPassword) {
        String hash = passwordEncoder.encode(rawPassword);
        return memberRepository.save(new MemberEntity(username, hash, "USER")).getId();
    }
}
```

### 3.4 로그인 사용자 꺼내기

> **쉬운 정의:** 지금 요청을 보낸 사람이 누구인지 컨트롤러나 서비스에서 확인하는 방법

**`SecurityContextHolder`**: 현재 요청의 `SecurityContext`를 보관하는 저장소. 요청을 처리하는 스레드마다 따로 보관

```java
// 방법 1: 컨트롤러 매개변수로 받기
@GetMapping("/mypage")
public String mypage(@AuthenticationPrincipal UserDetails user, Model model) {
    model.addAttribute("username", user.getUsername());
    return "members/mypage";
}
```

```java
// 방법 2: 어디서든 직접 꺼내기
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String username = auth.getName();
```

- 세션 방식: 로그인 성공 시 `SecurityContext`를 세션에 저장 → 다음 요청에서 필터가 세션에서 다시 꺼냄
- 수업 노트 Week06의 `session.getAttribute("loginUser")`를 Spring Security가 대신 처리하는 구조

---

## 4. 인가

### 4.1 URL별 권한

> **쉬운 정의:** 주소마다 "누가 들어올 수 있는지"를 정하는 것

| 메서드 | 의미 |
|---|---|
| `permitAll()` | 누구나 허용 |
| `authenticated()` | 로그인한 사용자만 |
| `hasRole("ADMIN")` | 권한 `ROLE_ADMIN`을 가진 사용자만 |
| `hasAuthority("ROLE_ADMIN")` | 권한 이름을 그대로 비교 |
| `hasAnyRole("ADMIN", "MANAGER")` | 둘 중 하나라도 있으면 허용 |
| `denyAll()` | 모두 거부 |

- `hasRole("ADMIN")`은 내부에서 `ROLE_`을 붙여 `ROLE_ADMIN`과 비교
- `User.builder().roles("ADMIN")`도 `ROLE_ADMIN` 권한을 만듦 → 둘을 함께 쓰면 접두어가 자동으로 맞음

### 4.2 `@PreAuthorize`: 메서드 단위 권한

> **쉬운 정의:** 주소가 아니라 메서드 앞에 "이 메서드는 관리자만 실행 가능" 같은 조건을 붙이는 방법

```java
@Configuration
@EnableMethodSecurity  // @PreAuthorize 사용 설정
public class MethodSecurityConfig { }
```

```java
@Service
public class AdminService {
    // 관리자만 회원 강제 탈퇴 가능
    @PreAuthorize("hasRole('ADMIN')")
    public void banMember(Long memberId) { ... }
}
```

**본인 데이터 확인**: URL 권한만으로는 "본인 글인지"를 판단할 수 없음 → 서비스에서 직접 비교

```java
// 글 수정: 작성자 본인만 가능
@Transactional
public void update(Long articleId, String username, String title, String content) {
    ArticleEntity article = articleRepository.findById(articleId).orElseThrow();

    // 로그인 사용자와 작성자가 다르면 거부 → 403
    if (!article.getMember().getUsername().equals(username)) {
        throw new AccessDeniedException("본인 글만 수정 가능");
    }
    article.update(title, content);
}
```

- 수업 노트 Week13의 IDOR 대비 방법을 Spring Security 예외로 구현한 형태

### 4.3 401과 403

| 상황 | 처리 구성요소 | 폼 로그인 | REST API |
|---|---|---|---|
| 로그인 안 함 | `AuthenticationEntryPoint` | 로그인 페이지로 `302` 이동 | `401 Unauthorized` |
| 로그인했지만 권한 없음 | `AccessDeniedHandler` | `403` 오류 페이지 | `403 Forbidden` |

- REST API에서는 로그인 페이지 이동 대신 `401` JSON 응답이 필요 → `exceptionHandling()`에서 두 구성요소를 직접 등록

---

## 5. 로그인 방식

### 5.1 세션 로그인 (`formLogin`)

> **쉬운 정의:** 로그인에 성공하면 서버가 세션에 사용자 정보를 저장하고, 브라우저는 `JSESSIONID` 쿠키로 자신을 증명하는 방식

- 2.3의 `formLogin()` 설정이 이 방식
- `POST /login` 처리는 `UsernamePasswordAuthenticationFilter`가 담당 → 로그인 컨트롤러를 직접 만들 필요 없음
- 로그인 성공 시 세션 ID 자동 교체 → 세션 고정 공격 방어 (수업 노트 Week04)
- 적합한 경우: Mustache·JSP 같은 서버 렌더링 화면

### 5.2 JWT 로그인

> **쉬운 정의:** 로그인에 성공하면 서버가 위조할 수 없는 출입증(토큰)을 발급하고, 클라이언트가 매 요청마다 그 출입증을 보여 주는 방식

**JWT(JSON Web Token)**: 사용자 정보와 서명을 `헤더.페이로드.서명` 세 부분으로 담은 토큰

```text
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJraW0iLCJyb2xlIjoiVVNFUiJ9.k3J...
└─ 헤더(알고리즘) ──┘ └──── 페이로드(아이디, 권한, 만료) ────┘ └ 서명
```

**작동 원리**

```mermaid
sequenceDiagram
    participant R as React
    participant L as 로그인 API
    participant J as JWT 필터
    participant A as 게시글 API
    R->>L: POST /api/login (아이디, 비밀번호)
    L-->>R: 토큰 발급
    R->>J: GET /api/articles (Authorization: Bearer 토큰)
    J->>J: 서명·만료 검증 → SecurityContext에 사용자 저장
    J->>A: 요청 전달
    A-->>R: 게시글 목록
```

**JWT 필터 예시**: 토큰 생성·검증은 `JwtProvider`가 담당한다고 가정 (jjwt 같은 라이브러리 사용)

```java
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    private final JwtProvider jwtProvider;
    private final UserDetailsService userDetailsService;

    // 요청마다 Authorization 헤더의 토큰을 검증해 로그인 사용자로 등록
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String header = request.getHeader("Authorization");

        // "Bearer "로 시작하는 유효한 토큰이 있을 때만 인증 정보 등록
        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);
            if (jwtProvider.isValid(token)) {
                UserDetails user = userDetailsService.loadUserByUsername(jwtProvider.getUsername(token));
                Authentication auth = new UsernamePasswordAuthenticationToken(
                        user, null, user.getAuthorities());
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        }
        chain.doFilter(request, response);  // 다음 필터로 진행
    }
}
```

```java
// JWT 방식 SecurityFilterChain: 세션·폼 로그인·CSRF 끄고 JWT 필터 추가
@Bean
public SecurityFilterChain apiFilterChain(HttpSecurity http, JwtAuthenticationFilter jwtFilter)
        throws Exception {
    http
        .csrf(csrf -> csrf.disable())
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .formLogin(form -> form.disable())
        .httpBasic(basic -> basic.disable())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/login", "/api/signup").permitAll()
            .anyRequest().authenticated())
        .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);
    return http.build();
}
```

**예상 결과 (실행 전)**

- 토큰 없이 `GET /api/articles` → `401` (또는 `403`, 진입점 설정에 따라 다름)
- 올바른 토큰과 함께 요청 → 게시글 목록 응답

**그 결과가 나온 이유**

- `STATELESS` → 세션을 만들지 않으므로 매 요청마다 JWT 필터가 인증 정보를 새로 등록해야 함
- `addFilterBefore(...)` → 폼 로그인 필터 위치보다 앞에서 토큰 검사

**주의점**

- 페이로드는 암호화가 아니라 Base64URL 인코딩 → 누구나 내용을 읽을 수 있음, 비밀번호 같은 값 저장 금지
- 토큰은 서버에서 강제로 무효화하기 어려움 → 접근 토큰(Access Token)은 짧게(예: 30분), 재발급용 리프레시 토큰(Refresh Token)을 따로 운영
- 토큰 보관 위치: `localStorage`는 XSS 공격에 노출, `HttpOnly` 쿠키는 스크립트에서 읽을 수 없지만 CSRF 대비 필요
- 서명 키는 충분히 길게 만들고 환경변수로 관리 (수업 노트 Week08)

### 5.3 OAuth2 소셜 로그인

> **쉬운 정의:** 우리 서비스가 비밀번호를 받지 않고, 구글·카카오 같은 외부 서비스가 "이 사람이 맞다"고 확인해 준 결과로 로그인하는 방식

**OAuth2**: 사용자의 비밀번호를 넘기지 않고, 외부 서비스가 발급한 권한(토큰)으로 사용자 정보에 접근하는 표준 인증·인가 규약

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant S as 우리 서버
    participant G as 구글
    B->>S: "구글로 로그인" 클릭
    S-->>B: 구글 로그인 페이지로 이동
    B->>G: 로그인 + 정보 제공 동의
    G-->>B: 인가 코드와 함께 우리 서버로 이동
    B->>S: 인가 코드 전달
    S->>G: 인가 코드 → 액세스 토큰 교환
    S->>G: 토큰으로 사용자 정보(이메일, 이름) 조회
    S-->>B: 로그인 완료 (회원 저장·세션 생성)
```

```yaml
# application.yml: 클라이언트 ID·비밀값은 환경변수로
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: profile, email
```

```java
http.oauth2Login(oauth -> oauth.defaultSuccessUrl("/"));
```

- 의존성: `spring-boot-starter-oauth2-client`
- 처음 로그인한 사용자를 회원 테이블에 저장하려면 `OAuth2UserService`를 구현해 사용자 정보를 받아 처리
- 카카오·네이버는 기본 제공되지 않아 `provider` 설정(인증 주소, 사용자 정보 주소)을 직접 추가

---

## 6. CSRF·CORS 설정

### 6.1 CSRF

- 기본값: CSRF 보호 켜짐 → POST·PUT·DELETE 요청에 CSRF 토큰 필요 (수업 노트 Week09)
- 세션 로그인 + 서버 렌더링 폼: 켜 둔 상태로 폼에 토큰 포함
- JWT + REST API: 쿠키 기반 세션을 쓰지 않으므로 `csrf.disable()`이 일반적

| 로그인 방식 | CSRF |
|---|---|
| 세션 + Mustache 폼 | 켜기 |
| JWT를 `Authorization` 헤더로 전송 | 끄기 |
| JWT를 쿠키로 전송 | 켜기 (쿠키는 자동 전송되므로 위조 요청 가능) |

### 6.2 CORS

> **쉬운 정의:** Spring Security를 쓰면 CORS 허용 설정도 보안 필터 쪽에 등록해야 브라우저의 사전 요청이 통과함

```java
// SecurityFilterChain 안
http.cors(Customizer.withDefaults());
```

```java
// 허용할 프론트엔드 주소·메서드·헤더 설정
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("http://localhost:5173"));
    config.setAllowedMethods(List.of("GET", "POST", "PATCH", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    config.setAllowCredentials(true);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

**주의점**

- 브라우저는 실제 요청 전에 `OPTIONS` 사전 요청(Preflight)을 보냄 → Security에 CORS 설정이 없으면 이 요청이 인증 실패로 막혀 CORS 오류 발생
- 수업 노트 Week13의 `WebMvcConfigurer` CORS 설정만으로는 Security 필터를 먼저 통과하지 못함

---

## 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 구조 | 보안은 DispatcherServlet 앞의 필터 체인에서 처리 |
| 설정 | `SecurityFilterChain` Bean, 규칙은 위에서부터, `anyRequest()`는 마지막 |
| 인증 | `UserDetailsService`로 회원 조회 + `PasswordEncoder`로 해시 비교 |
| 로그인 사용자 | `@AuthenticationPrincipal` 또는 `SecurityContextHolder` |
| 인가 | `hasRole("ADMIN")` = `ROLE_ADMIN`, 본인 확인은 서비스에서 직접 |
| 401·403 | 로그인 안 함 = 401, 권한 없음 = 403 |
| JWT | `STATELESS` + `OncePerRequestFilter`, 페이로드는 암호화 아님 |
| CSRF·CORS | 세션 폼은 CSRF 켜기, Security 쪽에 CORS 등록 |

---

## 확인 질문

2.3의 설정에서 ① 로그인하지 않은 사용자와 ② 권한이 `USER`인 회원이 각각 `GET /admin/members`를 요청하면 어떤 결과가 나오는지?

<details>
<summary>정답 보기</summary>

- ① 로그인 안 함: 인증 필요 → `formLogin` 설정에 따라 `/login`으로 `302` 이동
- ② `USER` 회원: 인증은 됐지만 `ROLE_ADMIN` 권한 없음 → `403 Forbidden`

</details>

---

- **이전**: [Week01 · Spring Data JPA 심화](Week01_Spring_Data_JPA.md)
- **다음**: [Week03 · 테스트](Week03_Spring_Test.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
