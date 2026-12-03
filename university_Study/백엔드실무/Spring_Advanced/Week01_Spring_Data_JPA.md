# Week01 Spring Data JPA 심화

- **이어지는 수업 노트**: Week09 Entity 작성, Week10 Repository·영속성 컨텍스트, Week12 변경 감지·페이징
- **예제 기준**: 수업의 `articleProjectC` 게시판에 회원(`MemberEntity`)과 댓글(`CommentEntity`)을 추가한 구조
- **Repository 변경**: 수업의 `CrudRepository` 대신 페이징·`@EntityGraph` 예제를 위해 `JpaRepository` 사용
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 연관관계 매핑 | `@ManyToOne`, `@OneToMany`, `@JoinColumn`, `mappedBy`, 연관관계의 주인 |
| 로딩 전략 | 지연 로딩·즉시 로딩, N+1 문제, fetch join, `@EntityGraph` |
| 영속성 전이 | `cascade`, `orphanRemoval` |
| 조회 심화 | JPQL, `@Query`, DTO 프로젝션, `@Modifying` 벌크 연산 |
| 공통 필드 | JPA Auditing, `BaseEntity` |
| 영속성 컨텍스트 범위 | OSIV(Open Session In View) |

예제에서 사용하는 테이블 관계:

```mermaid
erDiagram
    MEMBER_ENTITY ||--o{ ARTICLE_ENTITY : "작성"
    ARTICLE_ENTITY ||--o{ COMMENT_ENTITY : "포함"
    MEMBER_ENTITY ||--o{ COMMENT_ENTITY : "작성"
```

- 회원 1명 → 게시글 여러 개, 게시글 1개 → 댓글 여러 개

---

## 2. 연관관계 매핑

### 2.1 연관관계가 필요한 이유

> **쉬운 정의:** 테이블끼리 외래키로 연결된 관계를, 객체끼리 서로를 가리키는 참조로 표현하는 것

**연관관계 매핑**: 테이블의 외래키(FK) 관계를 Entity의 필드 참조로 연결하는 JPA 설정

- **테이블**: `comment_entity.article_id` 외래키 컬럼으로 게시글과 연결
- **객체**: `comment.getArticle()`처럼 참조로 게시글에 접근
- 연관관계 매핑이 없으면: 댓글 Entity에 `Long articleId`만 저장 → 게시글 제목이 필요할 때마다 `articleRepository.findById(articleId)`를 직접 호출

| 구분 | 테이블 | 객체 |
|---|---|---|
| 연결 방법 | 외래키 컬럼 (`article_id`) | 참조 필드 (`ArticleEntity article`) |
| 방향 | 양쪽 모두 JOIN 가능 (방향 없음) | 참조를 가진 쪽에서만 접근 가능 (방향 있음) |
| 다른 쪽 찾기 | `JOIN ... ON` | `comment.getArticle()` |

### 2.2 `@ManyToOne`: 다대일 단방향

> **쉬운 정의:** "댓글 여러 개가 게시글 하나에 속함"을 댓글 쪽에 적어 두는 설정

**`@ManyToOne`**: 현재 Entity 여러 개가 상대 Entity 하나를 참조하는 다대일 관계 지정

**`@JoinColumn`**: 외래키 컬럼 이름 지정

**아주 간단한 핵심 예시**

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class CommentEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String content;

    @ManyToOne(fetch = FetchType.LAZY)   // 댓글 N : 게시글 1
    @JoinColumn(name = "article_id")     // 외래키 컬럼 이름
    private ArticleEntity article;

    public CommentEntity(String content, ArticleEntity article) {
        this.content = content;
        this.article = article;
    }
}
```

**예상 결과 (실행 전)**: `ddl-auto=create`일 때 생성되는 테이블

```sql
CREATE TABLE comment_entity (
    id         BIGINT AUTO_INCREMENT PRIMARY KEY,
    content    VARCHAR(255),
    article_id BIGINT,
    FOREIGN KEY (article_id) REFERENCES article_entity (id)
);
```

**그 결과가 나온 이유**

- `@ManyToOne` 필드 → 테이블에는 객체가 아니라 상대 Entity의 기본키(`id`)가 저장
- `@JoinColumn(name = "article_id")` → 외래키 컬럼 이름이 `article_id`로 결정
- 외래키는 항상 "N" 쪽 테이블(댓글)에 생성

**주의점**

- `@JoinColumn`을 생략하면 `필드명_상대기본키`(`article_id`)로 자동 생성되지만, 명시하는 편이 읽기 쉬움
- `fetch = FetchType.LAZY`는 3장에서 설명. `@ManyToOne`의 기본값은 즉시 로딩이라 항상 직접 지정

### 2.3 `@OneToMany`와 양방향 연관관계

> **쉬운 정의:** 게시글 쪽에서도 "내 댓글 목록"을 꺼낼 수 있게 반대 방향 참조를 추가하는 것

**양방향 연관관계**: 두 Entity가 서로를 참조하는 관계. 실제로는 단방향 두 개를 합친 구조

**`@OneToMany`**: 현재 Entity 하나가 상대 Entity 여러 개를 가지는 일대다 관계 지정

**`mappedBy`**: 외래키를 관리하지 않고, 상대 Entity의 어떤 필드에 의해 매핑되는지만 알려 주는 속성

**아주 간단한 핵심 예시**

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class ArticleEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String content;
    // 생성자·update()는 수업 노트 Week09 Entity 작성 규칙과 동일

    // CommentEntity의 article 필드가 외래키를 관리 → 여기는 읽기 전용
    @OneToMany(mappedBy = "article")
    private List<CommentEntity> comments = new ArrayList<>();
}
```

**예상 결과 (실행 전)**

- `article_entity` 테이블에 새 컬럼 생성 없음
- `article.getComments()` 호출 시 `SELECT * FROM comment_entity WHERE article_id = ?` 실행

**그 결과가 나온 이유**

- 외래키는 이미 `comment_entity.article_id`에 존재
- `mappedBy = "article"` → "이 목록은 `CommentEntity.article` 필드가 관리하는 관계를 반대편에서 보는 것"이라는 의미

**주의점**

- 컬렉션은 선언과 동시에 `new ArrayList<>()`로 초기화 → `NullPointerException` 방지
- 양방향은 필요할 때만 추가. 게시글에서 댓글 목록을 꺼낼 일이 없으면 `@ManyToOne` 단방향으로 충분

### 2.4 연관관계의 주인

> **쉬운 정의:** 양방향 관계에서 외래키 값을 실제로 바꿀 수 있는 쪽 하나

**연관관계의 주인(Owner)**: 양방향 관계에서 외래키를 등록·수정하는 Entity 필드. 주인이 아닌 쪽은 조회만 가능

- 주인 결정 규칙: **외래키가 있는 테이블의 Entity** = "N" 쪽 = `@ManyToOne` 쪽
- 주인 표시: `mappedBy`가 **없는** 쪽이 주인

| 구분 | `CommentEntity.article` | `ArticleEntity.comments` |
|---|---|---|
| 어노테이션 | `@ManyToOne` + `@JoinColumn` | `@OneToMany(mappedBy = "article")` |
| 역할 | 연관관계의 주인 | 주인이 아님 (읽기 전용) |
| 값을 넣으면 | `article_id`에 저장 | DB에 반영 안 됨 |

**작동 원리**

```mermaid
flowchart LR
    A["comment.article = article<br/>(주인 쪽에 값 설정)"] -->|"INSERT 시 반영"| DB[("comment_entity.article_id")]
    B["article.comments.add(comment)<br/>(주인 아닌 쪽에 값 설정)"] -.->|"반영 안 됨"| DB
```

**아주 간단한 핵심 예시**

```java
// 잘못된 예: 주인이 아닌 쪽에만 값 설정
CommentEntity comment = new CommentEntity("좋은 글");
article.getComments().add(comment);
commentRepository.save(comment);
```

**예상 결과 (실행 전)**: `comment_entity.article_id`가 `NULL`로 저장

**그 결과가 나온 이유**

- JPA는 외래키 값을 주인인 `comment.article`에서만 읽음
- `article.getComments()` 목록은 객체 안에서만 바뀌고 SQL에는 사용되지 않음

**연관관계 편의 메서드**: 양쪽 값을 한 번에 맞춰 주는 메서드

```java
// ArticleEntity 안: 댓글 추가 시 양쪽 참조를 함께 설정
public void addComment(CommentEntity comment) {
    comments.add(comment);
    comment.setArticle(this);  // 주인 쪽에 값 설정 → 외래키 저장
}
```

```java
// CommentEntity 안: 내용만 받는 생성자 (게시글은 편의 메서드에서 설정)
public CommentEntity(String content) {
    this.content = content;
}

// CommentEntity 안: 편의 메서드에서만 사용하는 설정 메서드
void setArticle(ArticleEntity article) {
    this.article = article;
}
```

**주의점**

- 주인 쪽에만 값을 넣어도 DB는 정상 저장되지만, 같은 트랜잭션 안의 `article.getComments()`에는 새 댓글이 보이지 않음 → 편의 메서드로 양쪽을 함께 설정
- 양방향 Entity에 Lombok `@ToString`·`@Data`를 쓰면 `article.toString()` → `comments.toString()` → `article.toString()` 무한 반복

---

## 3. 로딩 전략과 N+1 문제

### 3.1 지연 로딩과 즉시 로딩

> **쉬운 정의:** 연결된 Entity를 처음부터 같이 가져올지(즉시), 실제로 사용하는 순간에 가져올지(지연) 정하는 설정

**즉시 로딩(EAGER)**: Entity를 조회할 때 연관 Entity도 함께 조회

**지연 로딩(LAZY)**: 연관 Entity 자리에 가짜 객체(프록시)를 두고, 실제 필드를 사용하는 순간 조회

**프록시(Proxy)**: 실제 Entity를 상속해 만든 대리 객체. 처음 사용할 때 DB에서 실제 값을 채움

| 구분 | 즉시 로딩 `EAGER` | 지연 로딩 `LAZY` |
|---|---|---|
| 조회 시점 | 부모 조회와 함께 | 연관 필드를 실제로 사용할 때 |
| 연관 필드에 들어가는 것 | 실제 Entity | 프록시 객체 |
| 기본값 | `@ManyToOne`, `@OneToOne` | `@OneToMany`, `@ManyToMany` |
| 문제 | 필요 없는 JOIN, 예상 못 한 N+1 | 트랜잭션 밖에서 사용하면 예외 |

**아주 간단한 핵심 예시**

```java
CommentEntity comment = commentRepository.findById(1L).orElseThrow();
System.out.println(comment.getArticle().getClass());  // ①
System.out.println(comment.getArticle().getTitle());  // ②
```

**예상 결과 (실행 전)**: `fetch = FetchType.LAZY`일 때

```text
SELECT * FROM comment_entity WHERE id = 1            ← findById
class ArticleEntity$HibernateProxy$...               ← ① 프록시 클래스
SELECT * FROM article_entity WHERE id = ?            ← ② getTitle() 순간 실행
첫 번째 글
```

**그 결과가 나온 이유**

- 지연 로딩 → `article` 필드에 프록시가 들어감, 이 시점에는 게시글 SQL 없음
- `getTitle()`로 실제 값이 필요해지는 순간 프록시가 게시글을 조회

**주의점**

- 실무 원칙: **모든 연관관계를 `LAZY`로 설정**하고, 함께 필요한 경우에만 fetch join으로 한 번에 조회
- 트랜잭션이 끝난 뒤 프록시를 사용하면 `LazyInitializationException` 발생 (7장 OSIV)

### 3.2 N+1 문제

> **쉬운 정의:** 목록을 1번 조회했는데, 목록 안의 항목 수(N)만큼 추가 조회가 더 실행되는 문제

**N+1 문제**: 첫 조회 1번의 결과 N건 각각에 대해 연관 Entity 조회가 1번씩 추가로 실행되는 성능 문제

**왜 문제인가**

- 댓글 100개 목록 → SQL 101번 실행
- 데이터가 적은 개발 환경에서는 티가 나지 않다가, 실제 데이터가 쌓이면 응답이 급격히 느려짐

**아주 간단한 핵심 예시**

```java
// 댓글 목록과 각 댓글의 게시글 제목 출력
@Transactional(readOnly = true)
public void printComments() {
    List<CommentEntity> comments = commentRepository.findAll();  // 1번

    // 댓글마다 게시글 제목에 접근 → 지연 로딩 프록시 초기화
    for (CommentEntity c : comments) {
        System.out.println(c.getContent() + " / " + c.getArticle().getTitle());
    }
}
```

**예상 결과 (실행 전)**: 댓글 3개가 서로 다른 게시글 3개에 달려 있을 때

```text
SELECT * FROM comment_entity                     ← 1
SELECT * FROM article_entity WHERE id = 1        ← N (게시글마다 1번)
SELECT * FROM article_entity WHERE id = 2
SELECT * FROM article_entity WHERE id = 3
```

**그 결과가 나온 이유**

```mermaid
sequenceDiagram
    participant S as 서비스
    participant JPA as JPA
    participant DB as DB
    S->>JPA: findAll()
    JPA->>DB: 댓글 전체 조회 (1번)
    loop 댓글마다
        S->>JPA: c.getArticle().getTitle()
        JPA->>DB: 게시글 조회 (N번)
    end
```

- `findAll()`은 댓글 테이블만 조회, 게시글은 프록시 상태
- 반복문에서 프록시를 하나씩 초기화할 때마다 SELECT 실행
- 같은 게시글이면 1차 캐시 덕분에 다시 조회하지 않지만, 게시글이 모두 다르면 N번

**주의점**

- 즉시 로딩으로 바꿔도 해결되지 않음 → `findAll()`이 JPQL로 실행된 뒤 연관 Entity를 다시 하나씩 조회
- SQL 확인 설정: `spring.jpa.show-sql=true` 또는 `logging.level.org.hibernate.SQL=debug`

### 3.3 fetch join

> **쉬운 정의:** "댓글을 가져올 때 게시글도 같이 JOIN해서 한 번에 가져와"라고 JPQL에 명시하는 방법

**fetch join**: JPQL에서 연관 Entity를 SQL JOIN으로 함께 조회해 영속성 컨텍스트에 한 번에 올리는 기능

**아주 간단한 핵심 예시**

```java
public interface CommentRepository extends JpaRepository<CommentEntity, Long> {

    // 댓글과 게시글을 한 번의 SQL로 조회
    @Query("SELECT c FROM CommentEntity c JOIN FETCH c.article")
    List<CommentEntity> findAllWithArticle();
}
```

**예상 결과 (실행 전)**: 3.2 예제에서 `findAll()` 대신 `findAllWithArticle()` 사용

```text
SELECT c.*, a.* FROM comment_entity c
INNER JOIN article_entity a ON a.id = c.article_id   ← 1번으로 끝
```

**그 결과가 나온 이유**

- `JOIN FETCH c.article` → 게시글 컬럼까지 함께 SELECT
- `article` 필드에 프록시가 아닌 실제 Entity가 채워짐 → 반복문에서 추가 SQL 없음

**일반 JOIN과 fetch join**

| 구분 | `JOIN` | `JOIN FETCH` |
|---|---|---|
| SELECT 대상 | `c`(댓글)만 | 댓글 + 게시글 |
| `article` 필드 | 여전히 프록시 → N+1 발생 | 실제 Entity |
| 용도 | 조인 조건으로 필터링만 할 때 | 연관 Entity를 함께 사용할 때 |

**주의점**

- **컬렉션(`@OneToMany`) fetch join + 페이징 금지**: 게시글 1개 × 댓글 N개로 행이 늘어나 DB 페이징이 불가능 → Hibernate가 전체를 메모리로 가져와 페이징(경고 로그 출력)
- 컬렉션 + 페이징이 필요하면 batch size 설정으로 N+1을 "1 + 1"로 줄임

```properties
# 지연 로딩 시 IN 절로 최대 100개씩 묶어서 조회
spring.jpa.properties.hibernate.default_batch_fetch_size=100
```

### 3.4 `@EntityGraph`

> **쉬운 정의:** JPQL을 직접 쓰지 않고, 어노테이션으로 "이 필드도 같이 가져와"라고 지정하는 방법

**`@EntityGraph`**: Repository 메서드에 함께 조회할 연관 필드를 지정해 fetch join과 같은 효과를 내는 어노테이션

**아주 간단한 핵심 예시**

```java
public interface CommentRepository extends JpaRepository<CommentEntity, Long> {

    // 쿼리 메서드 + 게시글 함께 조회
    @EntityGraph(attributePaths = "article")
    List<CommentEntity> findByContentContaining(String keyword);
}
```

**예상 결과 (실행 전)**

```text
SELECT c.*, a.* FROM comment_entity c
LEFT OUTER JOIN article_entity a ON a.id = c.article_id
WHERE c.content LIKE ?
```

**그 결과가 나온 이유**

- `attributePaths = "article"` → `article` 필드를 함께 조회
- `@EntityGraph`는 LEFT OUTER JOIN 사용 → 게시글이 없는 댓글도 결과에 포함

| 구분 | fetch join (`@Query`) | `@EntityGraph` |
|---|---|---|
| 작성 방법 | JPQL 직접 작성 | 어노테이션 + 쿼리 메서드 |
| JOIN 종류 | 직접 지정 (기본 INNER) | LEFT OUTER JOIN |
| 적합한 경우 | 조건이 복잡한 조회 | 단순 조회에 연관 필드만 추가 |

---

## 4. 영속성 전이와 고아 객체

### 4.1 `cascade`

> **쉬운 정의:** 부모 Entity를 저장·삭제할 때 자식 Entity도 함께 저장·삭제되게 하는 설정

**영속성 전이(Cascade)**: 부모 Entity에 적용한 영속성 작업(저장·삭제 등)을 연관된 자식 Entity에도 전파하는 기능

| 옵션 | 전파되는 작업 |
|---|---|
| `CascadeType.PERSIST` | 저장 |
| `CascadeType.REMOVE` | 삭제 |
| `CascadeType.ALL` | 저장·삭제·병합 등 모든 작업 |

**아주 간단한 핵심 예시**

```java
// ArticleEntity 안
@OneToMany(mappedBy = "article", cascade = CascadeType.ALL)
private List<CommentEntity> comments = new ArrayList<>();
```

```java
ArticleEntity article = new ArticleEntity("제목", "내용");
article.addComment(new CommentEntity("댓글1"));
article.addComment(new CommentEntity("댓글2"));
articleRepository.save(article);  // 게시글만 저장 호출
```

**예상 결과 (실행 전)**

```text
INSERT INTO article_entity ...
INSERT INTO comment_entity ... (댓글1)
INSERT INTO comment_entity ... (댓글2)
```

**그 결과가 나온 이유**

- `cascade = CascadeType.ALL` → `save(article)`의 저장 작업이 `comments` 목록의 댓글에도 전파
- 편의 메서드로 `comment.article`이 설정되어 있어 `article_id`도 정상 저장

### 4.2 `orphanRemoval`

> **쉬운 정의:** 부모의 목록에서 빠진 자식을 DB에서도 자동으로 삭제하는 설정

**고아 객체(Orphan)**: 부모와의 연관관계가 끊어진 자식 Entity

**`orphanRemoval = true`**: 고아 객체를 자동으로 DELETE하는 옵션

```java
// ArticleEntity 안
@OneToMany(mappedBy = "article", cascade = CascadeType.ALL, orphanRemoval = true)
private List<CommentEntity> comments = new ArrayList<>();
```

```java
// 트랜잭션 안에서 첫 번째 댓글을 목록에서 제거
article.getComments().remove(0);
```

**예상 결과 (실행 전)**: 커밋 시점에 `DELETE FROM comment_entity WHERE id = ?` 실행

**주의점**

- **자식의 부모가 하나일 때만 사용**: 게시글-댓글은 적합, 회원-댓글처럼 자식을 다른 Entity도 참조하면 의도치 않은 삭제 발생
- `@ManyToOne` 쪽(자식 → 부모)에 `CascadeType.REMOVE` 금지 → 댓글 하나를 지우면 게시글까지 삭제
- 부모 삭제 시 자식 수만큼 DELETE가 따로 실행 → 자식이 매우 많으면 벌크 삭제(5.4) 고려

---

## 5. JPQL과 `@Query`

### 5.1 JPQL

> **쉬운 정의:** 테이블이 아니라 Entity 클래스와 필드 이름으로 쓰는 SQL 비슷한 조회 언어

**JPQL(Java Persistence Query Language)**: Entity 객체를 대상으로 하는 JPA 표준 객체 지향 쿼리 언어. 실행 시 SQL로 변환

| 구분 | SQL | JPQL |
|---|---|---|
| 대상 | 테이블·컬럼 (`article_entity.title`) | Entity·필드 (`ArticleEntity.title`) |
| 대소문자 | 키워드·이름 구분 안 함 (DB 설정에 따름) | Entity·필드 이름은 구분 |
| 별칭 | 생략 가능 | 필수 (`ArticleEntity a`) |

```java
// JPQL: Entity 이름과 필드 이름 사용
@Query("SELECT a FROM ArticleEntity a WHERE a.title = :title")
List<ArticleEntity> findByTitleJpql(@Param("title") String title);
```

### 5.2 `@Query`와 파라미터 바인딩

> **쉬운 정의:** 메서드 이름 규칙으로 표현하기 어려운 조회를 직접 쿼리로 적고, 값은 `:이름` 자리에 안전하게 넣는 방법

```java
public interface ArticleRepository extends JpaRepository<ArticleEntity, Long> {

    // 제목 또는 내용에 검색어가 포함된 글을 최신순으로 조회
    @Query("SELECT a FROM ArticleEntity a " +
           "WHERE a.title LIKE %:keyword% OR a.content LIKE %:keyword% " +
           "ORDER BY a.id DESC")
    List<ArticleEntity> search(@Param("keyword") String keyword);
}
```

**예상 결과 (실행 전)**: `search("spring")` → 제목이나 내용에 `spring`이 포함된 글 목록

**주의점**

- 값은 반드시 `:keyword` 바인딩 사용. 문자열 이어 붙이기는 SQL 인젝션 위험 (수업 노트 Week06)
- JPQL 문법 오류는 애플리케이션 **시작 시점**에 발견 → 실행 전에 오타를 잡을 수 있음
- DB 고유 기능이 필요하면 `nativeQuery = true`로 SQL 직접 작성 가능

### 5.3 DTO 프로젝션

> **쉬운 정의:** Entity 전체가 아니라 화면에 필요한 필드만 골라 DTO로 바로 받는 조회 방법

**프로젝션(Projection)**: 조회 결과에서 필요한 필드만 선택해 받는 것

**왜 필요한가**

- 목록 화면에 제목만 필요한데 내용(긴 본문)까지 전부 조회 → 불필요한 데이터 전송
- Entity를 그대로 응답에 쓰지 않고 DTO로 반환 (수업 노트 Week07)

**아주 간단한 핵심 예시**

```java
// 목록 화면용 DTO
public record ArticleSummary(Long id, String title, Long commentCount) {}
```

```java
// 게시글별 댓글 수를 DTO로 바로 조회
@Query("SELECT new com.dongyang.articleProjectC.dto.ArticleSummary(a.id, a.title, COUNT(c)) " +
       "FROM ArticleEntity a LEFT JOIN a.comments c " +
       "GROUP BY a.id, a.title")
List<ArticleSummary> findSummaries();
```

**예상 결과 (실행 전)**

```text
ArticleSummary[id=1, title=첫 번째 글, commentCount=3]
ArticleSummary[id=2, title=두 번째 글, commentCount=0]
```

**그 결과가 나온 이유**

- `SELECT new 패키지.클래스(...)` → 조회 결과로 DTO 생성자를 바로 호출
- `LEFT JOIN` → 댓글이 없는 글도 `commentCount=0`으로 포함

**주의점**

- `new` 뒤에는 패키지를 포함한 전체 클래스 이름 필요
- DTO로 조회한 결과는 Entity가 아니라서 영속성 컨텍스트가 관리하지 않음 → 값을 바꿔도 UPDATE 없음

### 5.4 `@Modifying` 벌크 연산

> **쉬운 정의:** 여러 행을 하나씩 바꾸지 않고, UPDATE·DELETE 쿼리 한 번으로 한꺼번에 바꾸는 방법

**벌크 연산(Bulk Operation)**: 여러 행을 한 번의 UPDATE·DELETE로 처리하는 쿼리

**`@Modifying`**: `@Query`가 조회가 아닌 변경 쿼리임을 알리는 어노테이션

**아주 간단한 핵심 예시**: 게시글에 조회수 필드 `viewCount`가 있다고 가정

```java
// 조회수 1 증가: Entity를 조회하지 않고 UPDATE 한 번
@Modifying(clearAutomatically = true)
@Query("UPDATE ArticleEntity a SET a.viewCount = a.viewCount + 1 WHERE a.id = :id")
int increaseViewCount(@Param("id") Long id);
```

**예상 결과 (실행 전)**: `UPDATE article_entity SET view_count = view_count + 1 WHERE id = ?` 1번 실행, 반환값 = 변경된 행 수(1)

**그 결과가 나온 이유**

- 변경 감지 방식: 조회 → 값 변경 → UPDATE (SQL 2번 + 동시에 요청하면 값이 덮어써질 위험)
- 벌크 연산: DB에서 직접 `+ 1` 계산 → SQL 1번

**주의점**

- 벌크 연산은 **영속성 컨텍스트를 거치지 않고** DB에 바로 실행 → 이미 조회해 둔 Entity는 옛날 값 유지
- `clearAutomatically = true` → 실행 후 영속성 컨텍스트를 비워 다음 조회에서 DB의 새 값을 읽음
- `@Transactional` 안에서 실행해야 함

---

## 6. JPA Auditing

> **쉬운 정의:** 작성일·수정일처럼 모든 Entity에 반복되는 시간 기록을 JPA가 자동으로 채우게 하는 기능

**JPA Auditing**: Entity의 생성·수정 시점(또는 작성자)을 자동으로 기록하는 Spring Data JPA 기능

**`@MappedSuperclass`**: 테이블 없이 필드만 자식 Entity에 물려주는 부모 클래스 지정

**왜 필요한가**

- 게시글·댓글·회원마다 `createdAt`, `updatedAt` 필드와 값 설정 코드를 반복 작성
- 저장·수정할 때 `LocalDateTime.now()`를 깜빡하면 값이 비어 있음

**아주 간단한 핵심 예시**

```java
// 생성일·수정일 공통 필드
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
@Getter
public abstract class BaseEntity {
    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}
```

```java
@EnableJpaAuditing  // Auditing 기능 켜기
@SpringBootApplication
public class ArticleProjectCApplication { ... }
```

```java
@Entity
public class ArticleEntity extends BaseEntity { ... }  // 상속만으로 두 필드 추가
```

**예상 결과 (실행 전)**

- `article_entity` 테이블에 `created_at`, `updated_at` 컬럼 추가
- 저장 시 두 값 모두 현재 시각, 변경 감지로 수정 시 `updated_at`만 갱신

**그 결과가 나온 이유**

- `AuditingEntityListener` → 저장 직전(`@PrePersist`)·수정 직전(`@PreUpdate`)에 시간 값 설정
- `@Column(updatable = false)` → 수정 SQL에서 `created_at` 제외

**주의점**

- `@EnableJpaAuditing`을 빠뜨리면 오류 없이 값만 `null`로 저장
- 5.4의 벌크 UPDATE는 Entity를 거치지 않아 `updatedAt`이 갱신되지 않음

---

## 7. OSIV

> **쉬운 정의:** 영속성 컨텍스트(와 DB 연결)를 서비스 계층에서 끝낼지, 응답이 나갈 때까지 열어 둘지 정하는 설정

**OSIV(Open Session In View)**: HTTP 요청이 끝날 때까지 영속성 컨텍스트를 유지하는 기능. Spring Boot 설정 이름은 `spring.jpa.open-in-view`

**작동 원리**

```mermaid
flowchart TB
    subgraph TRUE["open-in-view = true: 영속성 컨텍스트 범위"]
        direction LR
        C1["컨트롤러"] --> S1["서비스<br/>@Transactional"] --> V1["뷰·JSON 변환"]
    end
    C2["컨트롤러"] --> FALSE
    subgraph FALSE["open-in-view = false: 영속성 컨텍스트 범위"]
        S2["서비스<br/>@Transactional"]
    end
    FALSE --> V2["뷰·JSON 변환"]
```

- 상자 안이 영속성 컨텍스트가 열려 있는 구간, 상자 밖에서는 지연 로딩 불가

| 구분 | `true` (기본값) | `false` |
|---|---|---|
| 영속성 컨텍스트 범위 | 요청 시작 ~ 응답 완료 | 트랜잭션(서비스 메서드) 안 |
| 컨트롤러·뷰에서 지연 로딩 | 가능 | `LazyInitializationException` |
| DB 연결 사용 시간 | 응답이 끝날 때까지 점유 | 트랜잭션이 끝나면 반납 |
| 적합한 경우 | 트래픽이 적은 서버 렌더링 화면 | 트래픽이 많은 API 서버 |

**아주 간단한 핵심 예시**: `open-in-view=false`일 때

```java
// 컨트롤러: 트랜잭션 밖에서 지연 로딩 프록시 사용
@GetMapping("/comment/{id}")
public String show(@PathVariable Long id, Model model) {
    CommentEntity comment = commentService.find(id);        // 트랜잭션 종료
    model.addAttribute("title", comment.getArticle().getTitle());
    return "comments/show";
}
```

**예상 결과 (실행 전)**: `LazyInitializationException: could not initialize proxy - no Session`

**그 결과가 나온 이유**

- `commentService.find()`가 끝나면서 영속성 컨텍스트 종료
- 컨트롤러에서 `getTitle()` 호출 → 프록시가 DB를 조회해야 하지만 연결할 영속성 컨텍스트가 없음

**해결 방법**

- 서비스 안에서 필요한 데이터를 모두 조회: fetch join·`@EntityGraph`로 함께 조회
- 서비스에서 DTO로 변환해 반환 → 컨트롤러는 Entity를 직접 다루지 않음

**주의점**

- 기본값이 `true`라서 애플리케이션 시작 시 경고 로그 출력: `spring.jpa.open-in-view is enabled by default`
- `true`로 두고 컨트롤러에서 지연 로딩을 쓰면 편하지만, 요청이 많아지면 DB 연결이 부족해짐
- REST API + DTO 반환 구조라면 `false` 설정 권장

```properties
spring.jpa.open-in-view=false
```

---

## 8. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 연관관계 주인 | 외래키가 있는 쪽(`@ManyToOne`)이 주인, `mappedBy` 쪽은 읽기 전용 |
| 로딩 전략 | 모든 연관관계는 `LAZY`, 함께 필요할 때만 fetch join |
| N+1 | 목록 1번 + 항목마다 1번. fetch join·`@EntityGraph`·batch size로 해결 |
| cascade·orphanRemoval | 부모가 하나뿐인 자식(게시글-댓글)에만 사용 |
| `@Query` | 값은 `:이름` 바인딩, 필요한 필드만 DTO 프로젝션 |
| 벌크 연산 | 영속성 컨텍스트를 거치지 않음 → `clearAutomatically = true` |
| Auditing | `BaseEntity` 상속 + `@EnableJpaAuditing` |
| OSIV | API 서버는 `false` + 서비스에서 DTO 변환 |

---

## 확인 질문

댓글 10개를 `findAll()`로 조회한 뒤 반복문에서 각 댓글의 게시글 제목을 출력함. 댓글 10개가 모두 서로 다른 게시글에 달려 있고 `@ManyToOne(fetch = FetchType.LAZY)`일 때, 실행되는 SQL 수와 이를 1번으로 줄이는 방법 두 가지는?

<details>
<summary>정답 보기</summary>

- SQL 수: 11번 (댓글 목록 1번 + 게시글 10번, N+1 문제)
- 방법 1: `@Query("SELECT c FROM CommentEntity c JOIN FETCH c.article")` fetch join
- 방법 2: `@EntityGraph(attributePaths = "article")`
- 참고: `default_batch_fetch_size` 설정은 1 + 1 = 2번으로 줄이는 방법

</details>

---

- **다음**: [Week02 · Spring Security](Week02_Spring_Security.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
