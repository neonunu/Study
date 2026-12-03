# Week09 Spring 부가 기능

- **이어지는 수업 노트**: Week13 AOP·서비스 레이어·REST, Spring 심화 Week05 트랜잭션, Week08 AOP 한계
- **예제 기준**: `articleProjectC`의 정리 작업·알림·조회 캐시·외부 API 호출
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 기능 | 켜는 어노테이션 | 쓰는 어노테이션·클래스 |
|---|---|---|
| 스케줄링 | `@EnableScheduling` | `@Scheduled` |
| 비동기 | `@EnableAsync` | `@Async` |
| 이벤트 | (필요 없음) | `ApplicationEventPublisher`, `@EventListener`, `@TransactionalEventListener` |
| 캐시 | `@EnableCaching` | `@Cacheable`, `@CacheEvict` |
| HTTP 클라이언트 | (필요 없음) | `RestClient` |

---

## 2. 스케줄링 `@Scheduled`

> **쉬운 정의:** 정해진 시간·간격마다 메서드를 자동으로 실행하는 알람

```java
@SpringBootApplication
@EnableScheduling            // 스케줄링 켜기
public class ArticleProjectCApplication { ... }
```

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class ArticleCleanupJob {
    private final ArticleRepository articleRepository;

    // 매일 새벽 3시: 삭제 표시 후 30일 지난 글 정리
    @Scheduled(cron = "0 0 3 * * *")
    @Transactional
    public void cleanup() {
        int count = articleRepository.deleteOldDeleted(LocalDateTime.now().minusDays(30));
        log.info("오래된 삭제 글 정리: {}건", count);
    }
}
```

| 속성 | 의미 | 예 |
|---|---|---|
| `fixedRate = 5000` | 이전 실행 **시작** 기준 5초마다 | 상태 수집 |
| `fixedDelay = 5000` | 이전 실행 **종료** 후 5초 뒤 | 앞 작업이 끝나야 하는 처리 |
| `initialDelay = 10000` | 시작 후 10초 기다렸다가 첫 실행 | 다른 속성과 함께 사용 |
| `cron = "0 0 3 * * *"` | 초 분 시 일 월 요일 (6자리) | 매일 03:00:00 |

**cron 읽는 법**: `0 */10 9-18 * * MON-FRI` → 평일 9시~18시대, 10분마다 0초

**주의점**

- 기본 스케줄러 스레드는 1개 → 작업 하나가 오래 걸리면 다른 작업이 밀림 (`spring.task.scheduling.pool.size`로 조정)
- 서버를 여러 대 띄우면 서버마다 같은 작업이 동시에 실행 → 한 대만 실행되도록 별도 처리(ShedLock 같은 분산 락) 필요
- 리눅스 cron(5자리)과 달리 Spring cron은 **초**가 맨 앞에 있는 6자리

---

## 3. 비동기 `@Async`

> **쉬운 정의:** 오래 걸리는 일을 다른 스레드에 맡기고, 요청 처리는 기다리지 않고 바로 이어 가는 방식

```java
@SpringBootApplication
@EnableAsync                 // 비동기 켜기
public class ArticleProjectCApplication { ... }
```

```java
@Slf4j
@Service
public class MailService {
    // 호출한 스레드와 다른 스레드에서 실행
    @Async
    public void sendWelcome(String email) {
        log.info("[{}] 메일 발송 시작", Thread.currentThread().getName());
        // 외부 메일 서버 호출 (약 3초)
    }
}
```

```java
@Transactional
public Long join(MemberDTO dto) {
    Long id = memberRepository.save(dto.toEntity()).getId();
    mailService.sendWelcome(dto.getEmail());   // 기다리지 않고 바로 다음 줄
    log.info("[{}] 가입 처리 완료", Thread.currentThread().getName());
    return id;
}
```

**예상 결과 (실행 전)**

```text
[http-nio-8080-exec-1] 가입 처리 완료
[task-1] 메일 발송 시작
```

**그 결과가 나온 이유**

- `MailService`는 프록시로 주입 → `sendWelcome()` 호출 시 프록시가 작업을 스레드 풀(`task-*`)에 넘기고 즉시 반환
- 요청 스레드는 3초를 기다리지 않음 (두 로그의 순서는 실행 상황에 따라 바뀔 수 있음)

**주의점**

- 반환 타입은 `void` 또는 `CompletableFuture<T>` → `void`에서 난 예외는 호출한 쪽에 전달되지 않음
- 트랜잭션이 전파되지 않음 → 비동기 메서드 안의 DB 작업은 별도 트랜잭션
- 같은 클래스 안에서 호출하면 비동기로 동작하지 않음 (AOP 자기 호출 한계, Week08)
- 위 예시는 가입 트랜잭션이 롤백되어도 메일이 이미 발송될 수 있음 → 4.2의 커밋 후 이벤트로 해결

---

## 4. 이벤트

### 4.1 `ApplicationEventPublisher`와 `@EventListener`

> **쉬운 정의:** "가입 완료!"라고 방송만 하면, 관심 있는 쪽이 각자 알아서 처리하게 하는 구조

- 장점: `MemberService`가 메일·포인트·알림 서비스를 몰라도 됨 → 기능을 추가해도 가입 코드 수정 없음

```java
// 이벤트: 무슨 일이 일어났는지 담는 객체
public record MemberJoinedEvent(Long memberId, String email) {}
```

```java
@Service
@RequiredArgsConstructor
public class MemberService {
    private final MemberRepository memberRepository;
    private final ApplicationEventPublisher publisher;

    @Transactional
    public Long join(MemberDTO dto) {
        Long id = memberRepository.save(dto.toEntity()).getId();
        publisher.publishEvent(new MemberJoinedEvent(id, dto.getEmail()));   // 방송
        return id;
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class WelcomePointListener {
    private final PointService pointService;

    // 가입 이벤트 수신 → 같은 스레드·같은 트랜잭션에서 즉시 실행
    @EventListener
    public void onJoined(MemberJoinedEvent event) {
        pointService.addPoint(event.memberId(), 1000);
    }
}
```

- `@EventListener`는 기본적으로 `publishEvent()`를 부른 스레드에서 바로 실행 → 리스너 예외는 가입 트랜잭션도 롤백

### 4.2 `@TransactionalEventListener`

> **쉬운 정의:** 트랜잭션이 정말로 commit된 뒤에만 이벤트를 처리하는 리스너

```java
@Component
@RequiredArgsConstructor
public class WelcomeMailListener {
    private final MailService mailService;

    // 가입 트랜잭션이 commit된 뒤에만 실행
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onJoined(MemberJoinedEvent event) {
        mailService.sendWelcome(event.email());
    }
}
```

```mermaid
sequenceDiagram
    participant S as MemberService.join()
    participant TX as 트랜잭션
    participant L as WelcomeMailListener
    S->>TX: 회원 저장
    S->>TX: publishEvent(가입 이벤트) → 보류
    alt commit 성공
        TX->>L: AFTER_COMMIT → 메일 발송
    else 롤백
        TX--xL: 이벤트 버림 → 메일 없음
    end
```

| phase | 실행 시점 |
|---|---|
| `AFTER_COMMIT` (기본) | commit 성공 후 |
| `AFTER_ROLLBACK` | 롤백 후 |
| `AFTER_COMPLETION` | commit·롤백 상관없이 끝난 후 |
| `BEFORE_COMMIT` | commit 직전 |

**주의점**

- 트랜잭션 없이 이벤트를 발행하면 `@TransactionalEventListener`는 실행되지 않음 (`fallbackExecution = true`로 변경 가능)
- `AFTER_COMMIT` 리스너에서 DB에 쓰려면 새 트랜잭션 필요 → `@Transactional(propagation = REQUIRES_NEW)` (Week05)
- 메일처럼 느린 작업은 `@Async`를 함께 붙여 요청 응답을 늦추지 않게 구성

---

## 5. 캐시

> **쉬운 정의:** 한 번 조회한 결과를 메모리에 적어 두고, 같은 요청이 오면 DB에 가지 않고 바로 돌려주는 기능

```java
@SpringBootApplication
@EnableCaching               // 캐시 켜기
public class ArticleProjectCApplication { ... }
```

```java
@Service
@RequiredArgsConstructor
public class CategoryService {
    private final CategoryRepository categoryRepository;

    // 결과를 "categories" 캐시에 저장, 다음 호출부터는 메서드 실행 안 함
    @Cacheable("categories")
    public List<CategoryDTO> findAll() {
        log.info("DB 조회");
        return categoryRepository.findAll().stream().map(CategoryDTO::from).toList();
    }

    // 카테고리가 바뀌면 캐시 전체 삭제
    @CacheEvict(value = "categories", allEntries = true)
    public void create(CategoryDTO dto) {
        categoryRepository.save(dto.toEntity());
    }
}
```

**예상 결과 (실행 전)**: `findAll()`을 3번 호출 → `DB 조회` 로그는 1번만 출력

**그 결과가 나온 이유**

- 프록시가 캐시를 먼저 확인 → 첫 호출만 실제 메서드 실행 후 결과 저장
- 두 번째부터는 저장된 결과를 반환하고 메서드는 실행하지 않음

| 어노테이션 | 동작 |
|---|---|
| `@Cacheable("이름")` | 캐시에 있으면 반환, 없으면 실행 후 저장 (키는 기본적으로 매개변수) |
| `@CacheEvict` | 캐시 삭제 (`allEntries = true`면 전체) |
| `@CachePut` | 항상 실행하고 결과로 캐시 갱신 |

**주의점**

- 기본 구현은 서버 메모리의 `ConcurrentHashMap` → 만료 시간 없음, 서버를 여러 대 띄우면 서버마다 캐시 내용이 다름 → 운영에서는 Redis·Caffeine 같은 캐시 사용
- 자주 바뀌는 데이터, 사용자별로 달라지는 데이터는 캐시 대상에서 제외
- 같은 클래스 안에서 호출하면 캐시가 동작하지 않음 (프록시 기반)

---

## 6. 외부 API 호출 `RestClient`

> **쉬운 정의:** 내 서버가 다른 서버의 API를 호출할 때 쓰는 HTTP 요청 도구

```java
@Component
public class WeatherClient {
    private final RestClient restClient;

    // 기본 주소를 정해 둔 RestClient 생성
    public WeatherClient(RestClient.Builder builder) {
        this.restClient = builder.baseUrl("https://api.example.com").build();
    }

    public WeatherResponse today(String city) {
        return restClient.get()
                .uri("/weather?city={city}", city)
                .retrieve()
                // 4xx 응답이면 직접 만든 예외로 변환
                .onStatus(HttpStatusCode::is4xxClientError, (req, res) -> {
                    throw new IllegalArgumentException("잘못된 도시: " + city);
                })
                .body(WeatherResponse.class);   // JSON → 객체
    }
}

public record WeatherResponse(String city, double temperature) {}
```

**예상 결과 (실행 전)**: `today("Seoul")` → `WeatherResponse[city=Seoul, temperature=3.5]` (외부 API 응답이 해당 JSON이라고 가정)

**그 결과가 나온 이유**: `body(WeatherResponse.class)`에서 HttpMessageConverter(Jackson)가 응답 JSON을 record로 변환 (Week04)

| 도구 | 방식 | 상태 |
|---|---|---|
| `RestTemplate` | 동기 | 유지보수 모드, 기존 코드에서 많이 보임 |
| `WebClient` | 비동기·논블로킹 (WebFlux 의존성) | 리액티브 환경 |
| `RestClient` | 동기, 메서드 체인 방식 | Spring 6.1+ 동기 호출의 기본 선택 |

**주의점**

- 외부 서버가 느리면 내 요청 스레드도 묶임 → 연결·응답 타임아웃 설정 필요
- `@Transactional` 안에서 외부 API를 호출하면 응답을 기다리는 동안 DB 커넥션도 붙잡힘 → 트랜잭션 밖에서 호출

---

## 7. 핵심 정리

| 기능 | 기억할 것 |
|---|---|
| `@Scheduled` | cron은 초부터 6자리, 기본 스레드 1개, 서버 여러 대면 중복 실행 |
| `@Async` | 다른 스레드, 예외·트랜잭션 전파 안 됨, 자기 호출 불가 |
| `@EventListener` | 발행한 스레드·트랜잭션에서 즉시 실행 |
| `@TransactionalEventListener` | commit 후 실행 → 메일·알림처럼 되돌릴 수 없는 작업에 사용 |
| `@Cacheable` | 첫 호출만 실행, 변경 시 `@CacheEvict`, 운영은 Redis 등 |
| `RestClient` | Spring 6.1+ 동기 HTTP 호출, `onStatus`로 오류 처리, 타임아웃 필수 |

---

## 확인 질문

회원 가입 직후 환영 메일을 `@EventListener`로 보내도록 만들었다. 메일 발송 뒤 가입 트랜잭션이 다른 오류로 롤백되면 어떤 일이 생기고, 어떻게 바꿔야 하는지?

<details>
<summary>정답 보기</summary>

- 회원은 저장되지 않았는데 환영 메일은 이미 발송됨 → `@EventListener`는 `publishEvent()` 시점에 바로 실행
- `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`으로 바꾸면 commit 성공 후에만 발송

</details>

---

- **이전**: [Week08 · AOP 심화](Week08_AOP.md)
- **다음**: [Week10 · 페이징·정렬](Week10_Paging.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
