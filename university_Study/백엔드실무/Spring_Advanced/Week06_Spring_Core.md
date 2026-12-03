# Week06 Spring Core 심화

- **이어지는 수업 노트**: Week07 IoC·DI 이론, Week10 IoC·DI·`@Autowired`·생성자 주입
- **예제 기준**: `articleProjectC`에 결제 기능을 붙인다고 가정한 `PaymentService`
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 컨테이너 | `ApplicationContext`, Bean 등록 방식 2가지 |
| 같은 타입 여러 Bean | `@Primary`, `@Qualifier`, `List`·`Map` 주입 |
| 환경별 Bean | `@Profile` |
| 생명주기 | `@PostConstruct`, `@PreDestroy` |

---

## 2. ApplicationContext

> **쉬운 정의:** Spring이 만든 객체(Bean)를 보관하고, 필요한 곳에 꽂아 주는 큰 상자

**`ApplicationContext`**: Bean 생성·의존관계 주입·생명주기 관리를 담당하는 Spring 컨테이너 인터페이스

- `SpringApplication.run(ArticleProjectCApplication.class, args)`의 반환값이 `ApplicationContext`
- Bean은 기본적으로 **싱글톤** → 컨테이너 안에 타입별로 객체 1개만 만들어 모든 곳에서 공유
- 싱글톤이므로 Bean에 요청마다 바뀌는 값을 필드로 두면 사용자끼리 값이 섞임 → 상태 없는(stateless) 설계

```java
// Bean 직접 꺼내 보기 (학습용, 실무 코드는 주입 사용)
ConfigurableApplicationContext ctx = SpringApplication.run(ArticleProjectCApplication.class, args);
ArticleService s1 = ctx.getBean(ArticleService.class);
ArticleService s2 = ctx.getBean(ArticleService.class);
System.out.println(s1 == s2);
```

**예상 결과 (실행 전)**: `true` → 같은 객체

---

## 3. Bean 등록 방식 2가지

### 3.1 `@Component` 스캔과 `@Configuration` + `@Bean`

> **쉬운 정의:** 내가 만든 클래스는 어노테이션을 붙여 자동 등록, 남이 만든 클래스는 설정 클래스에서 직접 만들어 등록

```java
// 방식 1: 컴포넌트 스캔 → @Service·@Repository·@Controller도 @Component 포함
@Service
public class ArticleService { ... }
```

```java
// 방식 2: 설정 클래스에서 직접 생성
@Configuration
public class AppConfig {

    // 외부 라이브러리 객체는 클래스에 어노테이션을 붙일 수 없어 @Bean으로 등록
    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper().registerModule(new JavaTimeModule());
    }
}
```

| 구분 | `@Component` 스캔 | `@Configuration` + `@Bean` |
|---|---|---|
| 붙이는 곳 | 클래스 | 설정 클래스의 메서드 |
| 대상 | 내가 작성한 클래스 | 외부 라이브러리, 생성 과정이 복잡한 객체 |
| 스캔 범위 | 메인 클래스 패키지(`com.dongyang.articleProjectC`)와 하위 | 설정 클래스가 스캔되면 등록 |

### 3.2 `@Configuration`이 싱글톤을 보장하는 방법

```java
@Configuration
public class AppConfig {
    @Bean
    public MemberRepository memberRepository() { return new MemberRepository(); }

    @Bean
    public MemberService memberService() {
        return new MemberService(memberRepository());   // 메서드를 직접 호출
    }

    @Bean
    public OrderService orderService() {
        return new OrderService(memberRepository());    // 또 호출
    }
}
```

**예상 결과 (실행 전)**: `MemberRepository`는 1개만 생성, 두 서비스가 같은 객체를 공유

**그 결과가 나온 이유**

- Spring은 `AppConfig`를 그대로 쓰지 않고 CGLIB로 만든 자식 클래스(프록시)를 Bean으로 등록
- 프록시의 `memberRepository()`는 "컨테이너에 이미 있으면 그것을 반환, 없으면 생성"
- `@Configuration` 없이 `@Bean`만 쓰면 이 처리가 없어 `new`가 두 번 실행 → 싱글톤 깨짐

---

## 4. 같은 타입의 Bean이 여러 개일 때

### 4.1 문제 상황

```mermaid
classDiagram
    class PaymentService {
        <<interface>>
        +pay(int amount)
    }
    class CardPaymentService
    class AccountPaymentService
    PaymentService <|.. CardPaymentService
    PaymentService <|.. AccountPaymentService
```

```java
@Service
public class CardPaymentService implements PaymentService { ... }

@Service
public class AccountPaymentService implements PaymentService { ... }

@Service
@RequiredArgsConstructor
public class OrderService {
    private final PaymentService paymentService;   // 어느 쪽?
}
```

**예상 결과 (실행 전)**: 애플리케이션 시작 실패, `NoUniqueBeanDefinitionException` (`expected single matching bean but found 2`)

**그 결과가 나온 이유**: 타입 `PaymentService`에 맞는 Bean이 2개라 Spring이 하나를 고를 수 없음

### 4.2 해결 방법

> **쉬운 정의:** "기본은 이것"이라고 정해 두거나(`@Primary`), 주입받는 쪽에서 이름을 콕 집어 고르는(`@Qualifier`) 방법

```java
// 방법 1: 기본으로 쓸 Bean 지정
@Service
@Primary
public class CardPaymentService implements PaymentService { ... }
```

```java
// 방법 2: 주입 지점에서 Bean 이름 지정 (생성자를 직접 작성)
@Service
public class RefundService {
    private final PaymentService paymentService;

    public RefundService(@Qualifier("accountPaymentService") PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

```java
// 방법 3: 전부 주입받아 상황에 따라 선택
@Service
@RequiredArgsConstructor
public class PaymentRouter {
    private final Map<String, PaymentService> services;   // 키: Bean 이름

    // 결제 수단 이름으로 구현체 선택
    public void pay(String type, int amount) {
        PaymentService service = services.get(type + "PaymentService");
        if (service == null) {
            throw new IllegalArgumentException("지원하지 않는 결제: " + type);
        }
        service.pay(amount);
    }
}
```

| 방법 | 동작 | 우선순위 |
|---|---|---|
| `@Primary` | 기본 Bean 지정 | 낮음 |
| `@Qualifier("이름")` | 주입 지점에서 지정 | `@Primary`보다 높음 |
| `List<T>`, `Map<String, T>` | 해당 타입 Bean 전부 주입 | 오류 없음 |

**주의점**

- Bean 기본 이름은 클래스 이름의 첫 글자를 소문자로 바꾼 것 (`CardPaymentService` → `cardPaymentService`)
- Lombok `@RequiredArgsConstructor`가 만든 생성자에는 필드의 `@Qualifier`가 기본으로 복사되지 않음 → 생성자를 직접 작성하거나 `lombok.config` 설정 필요

---

## 5. `@Profile`: 환경별 Bean

> **쉬운 정의:** 개발할 때와 운영할 때 서로 다른 Bean을 쓰도록 스위치를 다는 기능

```java
@Service
@Profile("dev")      // 개발: 실제 결제 없이 로그만
public class FakePaymentService implements PaymentService { ... }

@Service
@Profile("prod")     // 운영: 실제 결제 API 호출
public class CardPaymentService implements PaymentService { ... }
```

```yaml
# application.yml
spring:
  profiles:
    active: dev
```

**예상 결과 (실행 전)**: `active: dev` → `FakePaymentService`만 등록, 주입 충돌 없음

- 실행 시 변경: `java -jar app.jar --spring.profiles.active=prod`
- 설정 파일도 `application-dev.yml`, `application-prod.yml`로 나누면 프로파일에 맞는 파일이 추가로 적용 (Week07 설정 우선순위)

---

## 6. Bean 생명주기

> **쉬운 정의:** Bean이 만들어진 직후 준비 작업, 컨테이너가 닫히기 직전 정리 작업을 끼워 넣는 시점

**작동 원리**

```mermaid
flowchart LR
    A["객체 생성<br/>(생성자)"] --> B["의존관계 주입"]
    B --> C["초기화 콜백<br/>@PostConstruct"]
    C --> D["사용"]
    D --> E["소멸 전 콜백<br/>@PreDestroy"]
    E --> F["컨테이너 종료"]
```

```java
@Component
public class UploadDirInitializer {

    @Value("${app.upload.dir}")
    private String uploadDir;

    // 주입이 끝난 뒤 실행: 생성자 시점에는 uploadDir이 아직 null
    @PostConstruct
    public void init() throws IOException {
        Files.createDirectories(Path.of(uploadDir));
        log.info("업로드 폴더 준비: {}", uploadDir);
    }

    // 애플리케이션 종료 직전 실행
    @PreDestroy
    public void close() {
        log.info("업로드 정리 작업");
    }
}
```

**예상 결과 (실행 전)**: 시작 로그에 `업로드 폴더 준비: ...`, 정상 종료 시 `업로드 정리 작업`

**그 결과가 나온 이유**

- 필드 주입(`@Value`)은 생성자 실행 **뒤**에 일어남 → 주입값을 쓰는 준비 작업은 `@PostConstruct`에서
- 생성자 주입으로 받은 값은 생성자 안에서도 바로 사용 가능

**외부 라이브러리 객체**: 클래스를 고칠 수 없으므로 `@Bean(initMethod = "start", destroyMethod = "close")`로 지정

**주의점**

- `kill -9`처럼 강제 종료하면 `@PreDestroy`는 실행되지 않음
- `@PostConstruct`는 `jakarta.annotation` 패키지 (Spring Boot 3 기준)

---

## 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| ApplicationContext | Bean 보관 상자, 기본 싱글톤 → Bean은 상태 없이 |
| 등록 방식 | 내 클래스는 `@Component`, 외부 객체는 `@Bean` |
| `@Configuration` | CGLIB 프록시로 `@Bean` 메서드를 여러 번 불러도 싱글톤 |
| 여러 Bean | `NoUniqueBeanDefinitionException` → `@Primary`, `@Qualifier`, `List`·`Map` |
| `@Profile` | 환경별 Bean 선택, `spring.profiles.active` |
| 생명주기 | 생성 → 주입 → `@PostConstruct` → 사용 → `@PreDestroy` |

---

## 확인 질문

`CardPaymentService`와 `AccountPaymentService`가 모두 `@Service`로 등록되어 있고 `@Primary`·`@Qualifier`가 없다. `OrderService`가 생성자로 `PaymentService` 하나를 주입받으면 어떻게 되는지?

<details>
<summary>정답 보기</summary>

- 애플리케이션 시작 단계에서 `NoUniqueBeanDefinitionException` 발생, 실행 실패
- 해결: 한쪽에 `@Primary`, 주입 지점에 `@Qualifier`, 또는 `@Profile`로 하나만 등록

</details>

---

- **이전**: [Week05 · 트랜잭션 심화](Week05_Transaction.md)
- **다음**: [Week07 · Spring Boot 심화](Week07_Spring_Boot.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
