# Week12 로깅

- **이어지는 수업 노트**: Week08 `@Slf4j`·`log.info()`, Week13 필터·인터셉터, Spring 심화 Week04 전역 예외 처리
- **예제 기준**: `articleProjectC`의 서비스 로그, SQL 로그, 요청별 추적 ID
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 구조 | SLF4J(사용하는 API)와 Logback(실제 출력) |
| 레벨 | TRACE·DEBUG·INFO·WARN·ERROR, 패키지별 설정 |
| 작성법 | `{}` 자리 표시자, 예외 로그 |
| 파일 로그 | 파일 저장, 롤링(크기·날짜별 분리) |
| 요청 추적 | MDC로 요청마다 ID 붙이기 |

---

## 2. 왜 `System.out.println` 대신 로그인가

> **쉬운 정의:** 로그는 "언제, 어느 클래스에서, 얼마나 중요한 일이 있었는지"를 남기는 서버의 일기장

| 구분 | `System.out.println` | 로그 (`log.info`) |
|---|---|---|
| 시간·스레드·클래스 | 없음 | 자동으로 붙음 |
| 중요도 구분 | 불가 | 레벨로 구분 |
| 운영에서 끄기 | 코드 삭제 | 설정만 변경 |
| 파일 저장 | 직접 구현 | 설정만 추가 |

- 수업 노트 Week12의 `System.out.println(keyword)` 같은 확인 코드는 실무에서 `log.debug()`로 대체

---

## 3. SLF4J와 Logback

> **쉬운 정의:** 코드는 "로그 남겨 줘"라는 공통 창구(SLF4J)에만 말하고, 실제로 화면·파일에 쓰는 일은 뒤에 있는 구현체(Logback)가 하는 구조

- **SLF4J**: 로그 API(인터페이스) → 코드가 의존하는 대상
- **Logback**: SLF4J 구현체 → Spring Boot 기본 포함 (`spring-boot-starter-logging`)
- 구현체를 바꿔도(예: Log4j2) 코드 수정 없음

```java
@Slf4j          // Lombok: private static final Logger log = LoggerFactory.getLogger(ArticleService.class);
@Service
public class ArticleService { ... }
```

---

## 4. 로그 레벨

> **쉬운 정의:** 로그마다 "얼마나 중요한가" 등급을 붙이고, 설정한 등급 이상만 출력하는 필터

| 레벨 | 용도 | 예 |
|---|---|---|
| `TRACE` | 아주 자세한 흐름 | SQL 바인딩 값 |
| `DEBUG` | 개발 중 확인용 | 검색 조건, 분기 결과 |
| `INFO` | 정상 동작의 중요한 사건 | 서버 시작, 글 저장 완료 |
| `WARN` | 문제는 아니지만 주의 | 재시도 발생, 느린 요청 |
| `ERROR` | 처리 실패, 확인 필요 | 예상하지 못한 예외 |

- 순서: `TRACE < DEBUG < INFO < WARN < ERROR`, 기본 레벨 `INFO` → `DEBUG`·`TRACE`는 출력되지 않음

```yaml
# application.yml
logging:
  level:
    root: info
    com.dongyang.articleProjectC: debug        # 내 코드는 debug까지
    org.hibernate.SQL: debug                   # 실행 SQL
    org.hibernate.orm.jdbc.bind: trace         # SQL 바인딩 값 (Hibernate 6)
```

**아주 간단한 핵심 예시**

```java
public Long create(ArticleDTO dto) {
    log.debug("글 저장 요청: title={}", dto.getTitle());
    Long id = articleRepository.save(dto.toEntity()).getId();
    log.info("글 저장 완료: id={}", id);
    return id;
}
```

**예상 결과 (실행 전)**: 위 설정에서 `create()` 호출

```text
2026-12-03T10:15:30.120+09:00 DEBUG 8123 --- [nio-8080-exec-1] c.d.a.service.ArticleService : 글 저장 요청: title=첫 글
2026-12-03T10:15:30.180+09:00 DEBUG 8123 --- [nio-8080-exec-1] org.hibernate.SQL : insert into article (content,title) values (?,?)
2026-12-03T10:15:30.190+09:00  INFO 8123 --- [nio-8080-exec-1] c.d.a.service.ArticleService : 글 저장 완료: id=7
```

**그 결과가 나온 이유**

- `com.dongyang.articleProjectC` 패키지 레벨이 `debug` → `log.debug()`도 출력
- `org.hibernate.SQL`이 `debug` → Hibernate가 SQL을 로그로 남김
- 형식: 시간, 레벨, 프로세스 ID, 스레드 이름, 클래스(줄임), 메시지

**주의점**

- `spring.jpa.show-sql=true`는 `System.out`으로 출력 → 레벨·파일 설정을 따르지 않으므로 `org.hibernate.SQL` 로그 레벨 방식 권장
- 운영에서 `root: debug`는 로그 양이 폭증 → 운영은 `info`, 필요할 때만 특정 패키지를 잠시 낮춤

---

## 5. 로그 작성법

### 5.1 `{}` 자리 표시자

```java
log.debug("검색: keyword=" + keyword + ", page=" + page);   // 레벨이 꺼져 있어도 문자열 연결 실행
log.debug("검색: keyword={}, page={}", keyword, page);       // 레벨이 꺼져 있으면 문자열 생성 안 함
```

- `{}` 방식: 출력할 때만 값을 끼워 넣음 → 불필요한 연산 없음

### 5.2 예외 로그

```java
try {
    fileService.save(file);
} catch (IOException e) {
    log.error("파일 저장 실패: name={}", file.getOriginalFilename(), e);   // 예외는 마지막 인자
}
```

**예상 결과 (실행 전)**: 메시지 한 줄 + 예외 스택 트레이스 전체 출력

- 마지막 인자가 예외 객체면 `{}`에 쓰이지 않고 스택 트레이스로 출력
- `log.error("실패: " + e.getMessage())`는 스택 트레이스가 없어 원인 위치를 찾기 어려움

### 5.3 남기면 안 되는 값

- 비밀번호, JWT·세션 토큰, 카드 번호, 주민등록번호
- DTO를 통째로 로그에 남기면 `toString()`에 비밀번호 필드가 포함될 수 있음 → Lombok `@ToString.Exclude`로 제외
- 개인정보(이메일·전화번호)는 필요하면 일부 가림 (`ma***@...`)

---

## 6. 파일 로그와 롤링

> **쉬운 정의:** 로그를 파일에 저장하되, 파일 하나가 끝없이 커지지 않도록 크기·날짜별로 잘라 보관하는 설정

```yaml
logging:
  file:
    name: logs/article.log                 # 저장 위치
  logback:
    rollingpolicy:
      max-file-size: 10MB                  # 10MB가 넘으면 새 파일
      max-history: 30                      # 30일 지난 파일 삭제
      file-name-pattern: logs/article-%d{yyyy-MM-dd}.%i.log
```

**예상 결과 (실행 전)**: `logs/article.log`에 기록, 날짜가 바뀌거나 10MB를 넘으면 `logs/article-2026-12-03.0.log`처럼 분리

- 더 세밀한 설정(레벨별 파일 분리, JSON 형식 출력)은 `src/main/resources/logback-spring.xml` 작성
- `logs/` 폴더는 `.gitignore`에 추가

---

## 7. MDC로 요청 추적

> **쉬운 정의:** 요청 하나에 번호표를 붙여, 동시에 들어온 여러 요청의 로그가 섞여도 같은 번호끼리 모아 볼 수 있게 하는 방법

**MDC (Mapped Diagnostic Context)**: 현재 스레드에 키·값을 저장해 두고 로그 출력 형식에서 꺼내 쓰는 SLF4J 기능

```java
@Component
public class RequestIdFilter extends OncePerRequestFilter {

    // 요청마다 짧은 ID를 만들어 MDC에 저장, 요청이 끝나면 삭제
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String requestId = UUID.randomUUID().toString().substring(0, 8);
        MDC.put("requestId", requestId);
        response.setHeader("X-Request-Id", requestId);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear();   // 스레드는 재사용되므로 반드시 정리
        }
    }
}
```

```yaml
logging:
  pattern:
    level: "%5p [%X{requestId:-}]"   # 레벨 옆에 requestId 출력, 없으면 빈칸
```

**예상 결과 (실행 전)**: 동시에 두 요청이 들어와도 ID로 구분

```text
 INFO [3f9a1c2e] ... ArticleService : 글 저장 완료: id=7
 INFO [b71d004a] ... ArticleService : 검색: keyword=점심
 WARN [3f9a1c2e] ... FileService    : 첨부파일 용량 초과
```

**그 결과가 나온 이유**

- 필터가 모든 요청의 맨 앞에서 ID를 MDC에 저장 (수업 노트 Week13 Filter)
- 같은 요청을 처리하는 동안 같은 스레드이므로 서비스·Repository 로그에도 같은 ID 출력
- `finally`에서 삭제하지 않으면 스레드 풀에서 재사용된 스레드에 이전 요청 ID가 남음

**주의점**

- `@Async`처럼 다른 스레드로 넘어가면 MDC 값이 전달되지 않음 → `TaskDecorator`로 복사 필요
- 오류 응답 바디에 `requestId`를 넣으면 사용자 문의 시 로그를 바로 찾을 수 있음 (Spring 심화 Week04 `ErrorResponse`)

---

## 8. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 구조 | 코드는 SLF4J, 출력은 Logback, `@Slf4j`로 사용 |
| 레벨 | 기본 `INFO`, 패키지별 `logging.level.패키지` |
| SQL 로그 | `org.hibernate.SQL: debug`, `show-sql`보다 권장 |
| 작성법 | `{}` 자리 표시자, 예외는 마지막 인자, 민감 정보 금지 |
| 파일 | `logging.file.name` + 롤링 정책 |
| MDC | 필터에서 요청 ID 저장, `finally`에서 정리 |

---

## 확인 질문

`logging.level.root: info`이고 다른 설정이 없을 때, 서비스의 `log.debug("검색: keyword={}", keyword)`는 출력되는지?

<details>
<summary>정답 보기</summary>

- 출력되지 않음 → `DEBUG`는 `INFO`보다 낮은 레벨
- 출력하려면 `logging.level.com.dongyang.articleProjectC: debug` 추가
- `{}` 방식이라 출력되지 않을 때는 문자열도 만들어지지 않음

</details>

---

- **이전**: [Week11 · 동적 쿼리](Week11_Dynamic_Query.md)
- **다음**: [Week13 · API 문서화](Week13_API_Docs.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
