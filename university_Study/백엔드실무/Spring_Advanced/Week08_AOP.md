# Week08 AOP 심화

- **이어지는 수업 노트**: Week13 AOP 개념·`@Aspect`·프록시, 필터·인터셉터와 비교
- **예제 기준**: `articleProjectC`의 서비스 메서드 실행 시간 측정
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 용어 | Aspect, Advice, Pointcut, JoinPoint, Target |
| Advice 종류 | `@Before`, `@AfterReturning`, `@AfterThrowing`, `@After`, `@Around` |
| 포인트컷 | `execution`, `within`, `@annotation`, 조합 |
| 한계 | 자기 호출, `private`·`final` 메서드 |

---

## 2. AOP 용어

> **쉬운 정의:** 여러 메서드에 똑같이 들어가는 일(로그, 시간 측정)을 한곳에 모아 두고, "어디에 끼워 넣을지"만 지정하는 방식

| 용어 | 정의 | 예 |
|---|---|---|
| **Aspect** | 부가 기능 + 적용 위치를 묶은 모듈 | `TimeTraceAspect` 클래스 |
| **Advice** | 실제로 실행할 부가 기능 코드 | 시간 측정 메서드 |
| **Pointcut** | Advice를 적용할 위치를 고르는 조건식 | `service` 패키지의 모든 메서드 |
| **JoinPoint** | Advice가 끼어들 수 있는 지점 (Spring AOP는 메서드 실행만) | `ArticleService.create()` 실행 |
| **Target** | Advice가 적용되는 원래 객체 | `ArticleService` |
| **Proxy** | Target 대신 호출을 받아 Advice를 실행하는 객체 | Spring이 만든 `ArticleService$$SpringCGLIB` |

---

## 3. Advice 5종

| 어노테이션 | 실행 시점 | 사용 예 |
|---|---|---|
| `@Before` | 메서드 실행 전 | 입력값 로그 |
| `@AfterReturning` | 정상 반환 후 | 반환값 로그 |
| `@AfterThrowing` | 예외 발생 후 | 오류 알림 |
| `@After` | 정상·예외 상관없이 끝난 후 (`finally`) | 자원 정리 |
| `@Around` | 실행 전후 전체, 실행 여부까지 제어 | 시간 측정, 재시도 |

### 3.1 `@Around`로 실행 시간 측정

> **쉬운 정의:** 원래 메서드를 감싸서 "시작 시각 기록 → 원래 메서드 실행 → 걸린 시간 출력"을 하는 Advice

```java
@Slf4j
@Aspect
@Component
public class TimeTraceAspect {

    // service 패키지와 하위 패키지의 모든 메서드에 적용
    @Around("execution(* com.dongyang.articleProjectC.service..*(..))")
    public Object trace(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return joinPoint.proceed();   // 원래 메서드 실행
        } finally {
            // 예외가 나도 시간은 기록
            long time = System.currentTimeMillis() - start;
            log.info("{} {}ms", joinPoint.getSignature().toShortString(), time);
        }
    }
}
```

**예상 결과 (실행 전)**: 게시글 저장 요청 → 로그 `ArticleService.create(..) 12ms` (시간은 환경마다 다름)

**그 결과가 나온 이유**

- `ArticleService` 대신 프록시가 컨트롤러에 주입됨
- 컨트롤러가 `create()`를 호출 → 프록시가 `trace()` 실행 → `proceed()`에서 실제 `create()` 실행 → `finally`에서 시간 출력

**주의점**

- `proceed()`를 호출하지 않으면 원래 메서드가 실행되지 않음
- `proceed()`의 반환값을 `return`하지 않으면 호출한 쪽이 `null`을 받음
- 의존성: `spring-boot-starter-aop` (Spring Boot 3 기준, Spring Boot 4부터는 `spring-boot-starter-aspectj`)

---

## 4. 포인트컷 표현식

### 4.1 `execution` 문법

> **쉬운 정의:** "반환 타입, 패키지·클래스, 메서드 이름, 매개변수" 순서로 적용할 메서드 모양을 적는 식

```text
execution( 반환타입  패키지.클래스.메서드(매개변수) )
execution( *        com.dongyang.articleProjectC.service..*(..) )
```

| 기호 | 의미 |
|---|---|
| `*` | 아무 값 하나 (반환 타입, 이름) |
| `..` (패키지 위치) | 이 패키지와 모든 하위 패키지 |
| `(..)` | 매개변수 개수·타입 상관없음 |
| `()` | 매개변수 없음 |

| 표현식 | 적용 대상 |
|---|---|
| `execution(* com.dongyang.articleProjectC.service.ArticleService.*(..))` | `ArticleService`의 모든 메서드 |
| `execution(* com.dongyang.articleProjectC..*Service.*(..))` | 이름이 `Service`로 끝나는 모든 클래스 |
| `execution(* *..*.find*(..))` | 이름이 `find`로 시작하는 모든 메서드 |
| `within(com.dongyang.articleProjectC.controller..*)` | controller 패키지 안의 모든 메서드 |
| `@annotation(com.dongyang.articleProjectC.aop.LogExecutionTime)` | 해당 어노테이션이 붙은 메서드 |

### 4.2 `@Pointcut` 재사용과 조합

```java
@Aspect
@Component
public class LogAspect {

    // 이름을 붙여 재사용
    @Pointcut("execution(* com.dongyang.articleProjectC.service..*(..))")
    private void allService() {}

    @Pointcut("execution(* *..*.delete*(..))")
    private void deleteMethod() {}

    // 서비스 메서드 중 delete로 시작하는 것만
    @Before("allService() && deleteMethod()")
    public void logDelete(JoinPoint joinPoint) {
        log.info("삭제 요청: {}", Arrays.toString(joinPoint.getArgs()));
    }
}
```

- 조합 연산자: `&&`(그리고), `||`(또는), `!`(제외)

---

## 5. 커스텀 어노테이션으로 적용

> **쉬운 정의:** 패키지 규칙 대신, 원하는 메서드에 어노테이션을 붙여 "여기만 적용"하는 방식

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LogExecutionTime { }
```

```java
@Aspect
@Component
public class ExecutionTimeAspect {

    // @LogExecutionTime이 붙은 메서드만
    @Around("@annotation(com.dongyang.articleProjectC.aop.LogExecutionTime)")
    public Object measure(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.nanoTime();
        Object result = joinPoint.proceed();
        log.info("{} {}ms", joinPoint.getSignature().getName(), (System.nanoTime() - start) / 1_000_000);
        return result;
    }
}
```

```java
@Service
public class ArticleService {
    @LogExecutionTime          // 이 메서드만 측정
    public List<ArticleDTO> search(String keyword) { ... }

    public ArticleDTO show(Long id) { ... }   // 측정 안 함
}
```

**예상 결과 (실행 전)**: `search()` 호출 시에만 `search 35ms` 로그

- 장점: 적용 대상이 코드에 드러남 → 패키지 규칙보다 의도가 분명

---

## 6. Aspect 순서와 한계

### 6.1 `@Order`

- Aspect가 여러 개면 실행 순서가 보장되지 않음 → `@Order(숫자)`를 클래스에 지정, **숫자가 작을수록 바깥**(먼저 시작, 나중에 끝)
- 예: `@Order(1)` 트랜잭션 로그 → `@Order(2)` 시간 측정
- `@Transactional`도 AOP로 동작 → 직접 만든 Aspect와 순서 관계가 결과에 영향 가능

### 6.2 Spring AOP의 한계

> **쉬운 정의:** Spring AOP는 "바깥에서 프록시를 통해 들어오는 호출"에만 끼어들 수 있음

```java
@Service
public class ArticleService {

    public void createAll(List<ArticleDTO> list) {
        for (ArticleDTO dto : list) {
            this.create(dto);   // 프록시를 거치지 않는 내부 호출
        }
    }

    @LogExecutionTime
    public void create(ArticleDTO dto) { ... }
}
```

**예상 결과 (실행 전)**: 컨트롤러가 `createAll()`을 호출하면 `create()`의 시간 측정 로그는 출력되지 않음

**그 결과가 나온 이유**

- 프록시는 `ArticleService` 바깥을 감쌀 뿐
- `this.create()`는 프록시가 아닌 실제 객체의 메서드를 직접 호출 → Advice 실행 안 됨
- 같은 이유로 같은 클래스 안의 `@Transactional` 메서드 호출도 트랜잭션 설정이 적용되지 않음 (Week05)

| 적용 안 되는 경우 | 이유 |
|---|---|
| 같은 클래스 안 메서드 호출 (`this.xxx()`) | 프록시를 거치지 않음 |
| `private` 메서드 | 자식 클래스(CGLIB 프록시)가 재정의 불가 |
| `final` 메서드·클래스 | 재정의·상속 불가 |
| Bean이 아닌 객체 (`new`로 직접 생성) | 프록시가 만들어지지 않음 |

- 해결: 부가 기능이 필요한 메서드를 별도 Bean으로 분리

---

## 7. 실무에서 쓰는 곳

| 용도 | 예 |
|---|---|
| 실행 시간 측정·느린 메서드 경고 | 500ms 넘으면 `warn` 로그 |
| 공통 로그 | 서비스 호출 인자·결과 기록 |
| 재시도 | 일시적 오류 시 `proceed()`를 다시 호출 |
| Spring 내장 기능 | `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize` 모두 AOP 프록시 기반 |

- HTTP 요청·응답 단위 작업(인코딩, 인증 헤더)은 필터·인터셉터, 메서드 단위 작업은 AOP (수업 노트 Week13 비교표)

---

## 8. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 용어 | Aspect = Advice(무엇을) + Pointcut(어디에) |
| `@Around` | `proceed()` 호출·반환 필수, `finally`로 예외 시에도 처리 |
| 포인트컷 | `execution(반환 패키지.클래스.메서드(인자))`, `..`는 하위 전체 |
| 커스텀 어노테이션 | `@annotation(...)`으로 원하는 메서드만 |
| 순서 | `@Order` 숫자가 작을수록 바깥 |
| 한계 | 자기 호출·`private`·`final`·Bean 아님 → 적용 안 됨 |

---

## 확인 질문

`@Around` Advice 안에서 `joinPoint.proceed()`를 호출하지 않고 `return null;`만 하면 어떻게 되는지?

<details>
<summary>정답 보기</summary>

- 실제 Target 메서드가 실행되지 않음 → 저장·조회 등 원래 동작이 일어나지 않음
- 호출한 쪽은 `null`을 반환값으로 받음

</details>

---

- **이전**: [Week07 · Spring Boot 심화](Week07_Spring_Boot.md)
- **다음**: [Week09 · Spring 부가 기능](Week09_Spring_Features.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
