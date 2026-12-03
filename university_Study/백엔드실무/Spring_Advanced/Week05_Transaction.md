# Week05 트랜잭션 심화

- **이어지는 수업 노트**: Week10 DB 저장, Week13 서비스 레이어·`@Transactional`·AOP 프록시
- **예제 기준**: `articleProjectC` 게시글·회원·포인트 서비스
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 전파 | 이미 트랜잭션이 있을 때 새 메서드가 합류할지, 따로 시작할지 |
| 롤백 규칙 | 어떤 예외에서 롤백되는지, `rollbackFor`·`readOnly` |
| 격리 수준 | 동시에 실행되는 트랜잭션이 서로의 변경을 어디까지 보는지 |
| 락 | 동시 수정으로 값이 사라지는 문제와 낙관적·비관적 락 |

---

## 2. 물리 트랜잭션과 논리 트랜잭션

> **쉬운 정의:** DB에 실제로 걸리는 트랜잭션은 하나, 그 안에 여러 서비스 메서드가 "참여"하는 구조

- **물리 트랜잭션**: DB 커넥션에서 실제로 `commit`·`rollback`이 일어나는 단위
- **논리 트랜잭션**: `@Transactional` 메서드 하나하나가 가진 트랜잭션 범위

**작동 원리**

```mermaid
flowchart TD
    subgraph P["물리 트랜잭션 (커넥션 1개)"]
        O["ArticleService.write()<br/>논리 트랜잭션 ① (시작)"]
        I["PointService.addPoint()<br/>논리 트랜잭션 ② (합류)"]
        O --> I
    end
    P --> C{"모든 논리 트랜잭션 성공?"}
    C -->|"예"| CM["commit"]
    C -->|"아니오"| RB["rollback"]
```

- 규칙 1: 모든 논리 트랜잭션이 성공해야 물리 트랜잭션 commit
- 규칙 2: 논리 트랜잭션 하나라도 롤백되면 물리 트랜잭션 rollback
- 실제 commit은 처음 시작한 바깥 메서드가 끝날 때 한 번만 실행

---

## 3. 전파 (Propagation)

> **쉬운 정의:** 트랜잭션 안에서 다른 `@Transactional` 메서드를 부를 때 "같은 배에 탈지, 새 배를 띄울지" 정하는 규칙

### 3.1 REQUIRED (기본값)

**`REQUIRED`**: 진행 중인 트랜잭션이 있으면 합류, 없으면 새로 시작

**아주 간단한 핵심 예시**

```java
@Service
@RequiredArgsConstructor
public class ArticleService {
    private final ArticleRepository articleRepository;
    private final PointService pointService;

    // 글 저장 + 포인트 적립을 한 트랜잭션으로
    @Transactional
    public void write(ArticleDTO dto, Long memberId) {
        articleRepository.save(dto.toEntity());
        try {
            pointService.addPoint(memberId, 10);   // 안쪽에서 예외 발생
        } catch (RuntimeException e) {
            log.warn("포인트 적립 실패, 글은 저장 시도");   // 예외를 잡아서 무시
        }
    }
}
```

```java
@Service
public class PointService {
    @Transactional   // REQUIRED: 바깥 트랜잭션에 합류
    public void addPoint(Long memberId, int amount) {
        throw new IllegalStateException("포인트 서버 오류");
    }
}
```

**예상 결과 (실행 전)**

- 글도 저장되지 않음
- `write()` 종료 시 `UnexpectedRollbackException` 발생

**그 결과가 나온 이유**

- `addPoint()`는 바깥 트랜잭션에 합류한 논리 트랜잭션
- 예외가 `addPoint()` 프록시를 빠져나가는 순간 물리 트랜잭션에 **rollback-only** 표시
- 바깥에서 예외를 잡아도 표시는 그대로 → `write()`가 commit을 시도하면 Spring이 롤백하고 "commit하려 했지만 롤백됨"을 알리는 예외 발생

### 3.2 REQUIRES_NEW

**`REQUIRES_NEW`**: 진행 중인 트랜잭션을 잠시 멈추고 항상 새 물리 트랜잭션 시작

```java
@Service
public class LogService {
    // 바깥 트랜잭션과 별개로 commit·rollback
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveLog(String message) {
        logRepository.save(new LogEntity(message));
    }
}
```

```mermaid
sequenceDiagram
    participant A as ArticleService.write()
    participant L as LogService.saveLog()
    participant DB as DB
    A->>DB: 커넥션1 트랜잭션 시작
    A->>L: saveLog() 호출 (커넥션1 대기)
    L->>DB: 커넥션2 트랜잭션 시작
    L->>DB: 로그 INSERT, 커넥션2 commit
    L-->>A: 반환
    A->>DB: 예외 발생 → 커넥션1 rollback
```

**주의점**

- 요청 하나가 커넥션 2개를 동시에 사용 → 요청이 몰리면 커넥션 풀 고갈 위험
- **다른 Bean**의 메서드여야 적용 → 같은 클래스 안에서 `this.saveLog()`로 부르면 프록시를 거치지 않아 무시 (자기 호출 문제, 수업 노트 Week13)

### 3.3 전파 옵션 비교

| 옵션 | 기존 트랜잭션 있음 | 기존 트랜잭션 없음 |
|---|---|---|
| `REQUIRED` (기본) | 합류 | 새로 시작 |
| `REQUIRES_NEW` | 기존을 멈추고 새로 시작 | 새로 시작 |
| `SUPPORTS` | 합류 | 트랜잭션 없이 실행 |
| `MANDATORY` | 합류 | 예외 |
| `NOT_SUPPORTED` | 기존을 멈추고 트랜잭션 없이 실행 | 트랜잭션 없이 실행 |
| `NEVER` | 예외 | 트랜잭션 없이 실행 |
| `NESTED` | 저장점(savepoint) 생성 | 새로 시작 |

- 실무에서 주로 쓰는 것은 `REQUIRED`, `REQUIRES_NEW`
- `NESTED`는 JDBC savepoint 기반이라 JPA(`JpaTransactionManager`)에서는 사용이 제한적

### 3.4 상황별 결과

| 바깥 (`REQUIRED`) | 안쪽 | 안쪽 예외 처리 | 결과 |
|---|---|---|---|
| 정상 | `REQUIRED`, 예외 | 바깥이 잡지 않음 | 전체 롤백 |
| 정상 | `REQUIRED`, 예외 | 바깥이 잡음 | 전체 롤백 + `UnexpectedRollbackException` |
| 정상 | `REQUIRES_NEW`, 예외 | 바깥이 잡음 | 안쪽만 롤백, 바깥 commit |
| 예외 | `REQUIRES_NEW`, 정상 | - | 안쪽 commit 유지, 바깥 롤백 |

---

## 4. 롤백 규칙과 readOnly

### 4.1 기본 롤백 규칙

> **쉬운 정의:** Spring은 "예상하지 못한 오류(언체크 예외)"에서만 자동으로 되돌리고, "예상한 오류(체크 예외)"는 그대로 commit

| 예외 종류 | 예 | 기본 동작 |
|---|---|---|
| 언체크 (`RuntimeException`, `Error`) | `IllegalStateException`, `NullPointerException` | 롤백 |
| 체크 (`Exception` 하위, Runtime 제외) | `IOException`, 직접 만든 `PaymentException extends Exception` | commit |

```java
// 체크 예외에서도 롤백
@Transactional(rollbackFor = PaymentException.class)
public void pay(Long orderId) throws PaymentException { ... }

// 특정 언체크 예외는 롤백하지 않음
@Transactional(noRollbackFor = DuplicateNicknameException.class)
public void updateProfile(...) { ... }
```

**주의점**

- 메서드 안에서 `try-catch`로 예외를 잡고 끝내면 프록시는 예외를 보지 못함 → 롤백되지 않음
- 직접 만드는 비즈니스 예외는 `RuntimeException`을 상속하는 방식이 일반적

### 4.2 readOnly

**`@Transactional(readOnly = true)`**: 이 트랜잭션은 조회만 한다는 표시

- JPA: flush를 하지 않고 변경 감지용 스냅샷을 줄여 조회 성능 향상
- DB·드라이버에 따라 읽기 전용 커넥션·복제 DB로 보내는 데 사용 가능
- 흔한 패턴: 클래스에 `@Transactional(readOnly = true)`, 쓰기 메서드에만 `@Transactional`

```java
@Service
@Transactional(readOnly = true)   // 기본은 조회용
public class ArticleService {

    public ArticleDTO show(Long id) { ... }

    @Transactional                // 쓰기 메서드만 일반 트랜잭션
    public Long create(ArticleDTO dto) { ... }
}
```

---

## 5. 격리 수준 (Isolation)

> **쉬운 정의:** 동시에 실행 중인 다른 트랜잭션의 "아직 commit 안 된 변경"이나 "중간에 commit된 변경"을 내가 볼 수 있는지 정하는 단계

### 5.1 동시성 문제 3가지

| 문제 | 설명 |
|---|---|
| **Dirty Read** | 다른 트랜잭션이 commit하지 않은 값을 읽음 → 그쪽이 롤백하면 없는 값을 본 셈 |
| **Non-Repeatable Read** | 같은 행을 두 번 읽었는데 중간에 다른 트랜잭션이 수정·commit해서 값이 다름 |
| **Phantom Read** | 같은 조건으로 두 번 조회했는데 중간에 추가된 행이 새로 보임 |

### 5.2 격리 수준 4단계

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| `READ_UNCOMMITTED` | 발생 | 발생 | 발생 |
| `READ_COMMITTED` | 방지 | 발생 | 발생 |
| `REPEATABLE_READ` | 방지 | 방지 | 발생 가능 |
| `SERIALIZABLE` | 방지 | 방지 | 방지 |

- 아래로 갈수록 안전하지만 동시 처리 성능 저하
- MySQL(InnoDB) 기본값: `REPEATABLE_READ` (MVCC로 일반 조회의 Phantom Read도 대부분 방지)
- PostgreSQL·Oracle 기본값: `READ_COMMITTED`
- 지정: `@Transactional(isolation = Isolation.READ_COMMITTED)` → 보통은 DB 기본값 그대로 사용

---

## 6. 동시 수정과 락

### 6.1 갱신 분실 (Lost Update)

> **쉬운 정의:** 두 사람이 같은 값을 동시에 읽고 각자 고쳐 저장해서, 먼저 저장한 사람의 변경이 사라지는 문제

```mermaid
sequenceDiagram
    participant A as 요청 A
    participant DB as DB (조회수 10)
    participant B as 요청 B
    A->>DB: SELECT → 10
    B->>DB: SELECT → 10
    A->>DB: UPDATE 조회수 = 11
    B->>DB: UPDATE 조회수 = 11
    Note over DB: 2번 증가해야 하는데 결과는 11
```

- 격리 수준 `REPEATABLE_READ`에서도 발생 가능 → 락 또는 원자적 UPDATE로 해결
- 단순 숫자 증가는 `UPDATE article SET view_count = view_count + 1 WHERE id = ?` 한 문장으로 해결 가능

### 6.2 낙관적 락 (`@Version`)

> **쉬운 정의:** "충돌은 드물겠지" 하고 락 없이 진행하다가, 저장할 때 버전 번호가 바뀌었으면 실패로 처리하는 방식

```java
@Entity
public class ArticleEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;

    @Version          // 수정할 때마다 JPA가 1씩 증가
    private Long version;
}
```

**예상 결과 (실행 전)**: 요청 A·B가 `version = 1`인 글을 동시에 수정

- 먼저 저장한 A: `UPDATE ... SET title=?, version=2 WHERE id=? AND version=1` → 1행 변경, 성공
- 나중에 저장한 B: 같은 조건 `version=1` → 0행 변경 → `ObjectOptimisticLockingFailureException`

**그 결과가 나온 이유**

- JPA가 UPDATE 조건에 읽을 때의 버전을 넣음
- 이미 버전이 2로 바뀌었으므로 B의 UPDATE는 대상 행이 없음 → 다른 사람이 먼저 고쳤다고 판단

**주의점**

- 실패한 요청은 사용자에게 "다른 사람이 먼저 수정" 안내 또는 다시 조회 후 재시도
- 충돌이 잦은 곳에서는 실패·재시도가 반복되어 비효율

### 6.3 비관적 락 (`@Lock`)

> **쉬운 정의:** "충돌이 날 거야" 하고 읽을 때부터 행을 잠가, 다른 트랜잭션이 끝날 때까지 기다리게 하는 방식

```java
public interface ArticleRepository extends JpaRepository<ArticleEntity, Long> {

    // 조회와 동시에 행 잠금 → 트랜잭션이 끝날 때 해제
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select a from ArticleEntity a where a.id = :id")
    Optional<ArticleEntity> findByIdForUpdate(@Param("id") Long id);
}
```

- 실행 SQL: `SELECT ... FROM article WHERE id = ? FOR UPDATE`
- 다른 트랜잭션의 같은 행 `FOR UPDATE`·UPDATE는 앞 트랜잭션이 commit·rollback할 때까지 대기
- `@Transactional` 안에서 호출해야 의미 있음 (트랜잭션이 끝나면 락 해제)

### 6.4 낙관적 락과 비관적 락 비교

| 구분 | 낙관적 락 | 비관적 락 |
|---|---|---|
| 방법 | `@Version` 컬럼 비교 | `SELECT ... FOR UPDATE` |
| 충돌 시 | 나중 요청이 예외 | 나중 요청이 대기 |
| 장점 | DB 락 없음, 동시 처리량 높음 | 충돌을 확실히 막음 |
| 단점 | 재시도 처리 필요 | 대기·데드락 위험 |
| 적합한 곳 | 게시글 수정처럼 충돌이 드문 곳 | 재고 차감·좌석 예약처럼 충돌이 잦은 곳 |

---

## 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 물리·논리 | 실제 commit은 바깥에서 한 번, 하나라도 롤백되면 전체 롤백 |
| REQUIRED | 합류, 안쪽 예외를 바깥에서 잡아도 `UnexpectedRollbackException` |
| REQUIRES_NEW | 별도 커넥션·별도 commit, 다른 Bean에서 호출해야 적용 |
| 롤백 규칙 | 언체크 예외만 기본 롤백, 체크 예외는 `rollbackFor` |
| readOnly | 조회 전용 최적화, 클래스 기본값으로 많이 사용 |
| 격리 수준 | MySQL 기본 `REPEATABLE_READ`, 보통 DB 기본값 사용 |
| 락 | 충돌 드묾 → `@Version`, 충돌 잦음 → `PESSIMISTIC_WRITE` |

---

## 확인 질문

`ArticleService.write()`(`@Transactional`) 안에서 `LogService.saveLog()`(`REQUIRES_NEW`)를 먼저 호출한 뒤, `write()`에서 `RuntimeException`이 발생했다. 로그와 글은 각각 DB에 남는지?

<details>
<summary>정답 보기</summary>

- 로그: 남음 → `saveLog()`는 별도 물리 트랜잭션으로 이미 commit
- 글: 남지 않음 → `write()`의 트랜잭션은 언체크 예외로 롤백

</details>

---

- **이전**: [Week04 · Spring MVC 심화](Week04_Spring_MVC.md)
- **다음**: [Week06 · Spring Core 심화](Week06_Spring_Core.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
