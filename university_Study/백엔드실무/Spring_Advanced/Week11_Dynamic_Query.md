# Week11 동적 쿼리

- **이어지는 수업 노트**: Week12 검색 폼·쿼리 메서드, Spring 심화 Week01 JPQL·`@Query`, Week10 페이징
- **예제 기준**: `articleProjectC` 게시글 검색 (검색어, 작성일 기간, 정렬·페이징)
- **Entity 기준**: `ArticleEntity`(`title`, `content`) + Auditing `BaseEntity`(`createdAt`)
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 문제 | 검색 조건이 있을 때만 `WHERE`에 넣어야 하는 상황 |
| Specification | Spring Data JPA 기본 제공, 조건을 객체로 만들어 조합 |
| QueryDSL | Java 코드로 타입 안전하게 쿼리 작성, 별도 설정 필요 |
| 선택 기준 | 방식별 장단점 비교 |

---

## 2. 왜 동적 쿼리가 필요한가

> **쉬운 정의:** 사용자가 입력한 검색 조건만 골라서 SQL의 `WHERE`를 그때그때 조립하는 것

- 검색 화면: 검색어(선택), 시작일(선택), 종료일(선택)
- 조건 3개 → 입력 조합 8가지

**쿼리 메서드로 하면**

```java
// 조합마다 메서드가 필요 → 조건이 늘면 감당 불가
Page<ArticleEntity> findByTitleContaining(String keyword, Pageable p);
Page<ArticleEntity> findByCreatedAtAfter(LocalDateTime from, Pageable p);
Page<ArticleEntity> findByTitleContainingAndCreatedAtAfter(String keyword, LocalDateTime from, Pageable p);
// ... 5개 더
```

**JPQL 문자열로 하면**

```java
// 문자열 이어 붙이기 → 공백·AND 누락 같은 오류가 실행할 때에야 드러남
String jpql = "select a from ArticleEntity a where 1=1";
if (keyword != null) jpql += " and a.title like :keyword";
if (from != null) jpql += "and a.createdAt >= :from";   // 앞 공백 누락 → 실행 시 문법 오류
```

- 해결: 조건을 **코드 조각(객체)**으로 만들어 필요한 것만 조합 → Specification, QueryDSL

---

## 3. Specification

### 3.1 개념

> **쉬운 정의:** "제목에 검색어 포함", "작성일이 언제 이후" 같은 조건 하나하나를 레고 블록으로 만들고, 필요한 블록만 끼워 맞추는 방식

**`Specification<T>`**: JPA Criteria API의 조건(`Predicate`) 하나를 만드는 함수형 인터페이스

```java
// Repository에 JpaSpecificationExecutor 추가 → findAll(spec, pageable) 사용 가능
public interface ArticleRepository extends JpaRepository<ArticleEntity, Long>,
                                           JpaSpecificationExecutor<ArticleEntity> { }
```

### 3.2 조건 블록 만들기

```java
public final class ArticleSpecs {
    private ArticleSpecs() {}

    // 제목 또는 내용에 검색어 포함
    public static Specification<ArticleEntity> keyword(String keyword) {
        return (root, query, cb) -> cb.or(
                cb.like(root.get("title"), "%" + keyword + "%"),
                cb.like(root.get("content"), "%" + keyword + "%"));
    }

    // 작성일이 from 이후
    public static Specification<ArticleEntity> createdFrom(LocalDate from) {
        return (root, query, cb) -> cb.greaterThanOrEqualTo(root.get("createdAt"), from.atStartOfDay());
    }

    // 작성일이 to 이전 (to 당일 포함)
    public static Specification<ArticleEntity> createdTo(LocalDate to) {
        return (root, query, cb) -> cb.lessThan(root.get("createdAt"), to.plusDays(1).atStartOfDay());
    }
}
```

| 매개변수 | 의미 |
|---|---|
| `root` | 조회 대상 Entity (`ArticleEntity a`의 `a`) |
| `query` | 쿼리 전체 (`distinct`, 정렬 등) |
| `cb` | 조건을 만드는 도구 (`like`, `equal`, `and`, `or`) |

### 3.3 입력된 조건만 조합하기

```java
public record ArticleSearch(String keyword, LocalDate from, LocalDate to) {}
```

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ArticleService {
    private final ArticleRepository articleRepository;

    public Page<ArticleDTO> search(ArticleSearch cond, Pageable pageable) {
        List<Specification<ArticleEntity>> specs = new ArrayList<>();

        // 값이 들어온 조건만 목록에 추가
        if (StringUtils.hasText(cond.keyword())) specs.add(ArticleSpecs.keyword(cond.keyword()));
        if (cond.from() != null) specs.add(ArticleSpecs.createdFrom(cond.from()));
        if (cond.to() != null) specs.add(ArticleSpecs.createdTo(cond.to()));

        // 모두 AND로 연결 (조건이 없으면 전체 조회)
        return articleRepository.findAll(Specification.allOf(specs), pageable)
                .map(ArticleDTO::from);
    }
}
```

```java
// /articles/search?keyword=점심&from=2026-11-01&page=0
@GetMapping("/articles/search")
public String search(@ModelAttribute ArticleSearch cond, Pageable pageable, Model model) { ... }
```

**예상 결과 (실행 전)**: `keyword=점심`, `from=2026-11-01`, `to` 없음 → 실행 SQL

```sql
select ... from article a
where (a.title like '%점심%' or a.content like '%점심%')
  and a.created_at >= '2026-11-01 00:00:00'
order by a.id desc limit 10
```

**그 결과가 나온 이유**

- `to`가 비어 있어 `createdTo` 블록은 목록에 들어가지 않음
- `Specification.allOf()`가 남은 두 블록을 `and`로 연결
- `like` 값은 실제로 바인딩 파라미터(`?`)로 전달 → 문자열을 이어 붙인 SQL이 아니므로 SQL 인젝션 걱정 없음

**주의점**

- `root.get("title")`처럼 필드 이름을 문자열로 씀 → 필드 이름을 바꾸면 컴파일 오류 없이 실행 시 실패
- `like '%검색어%'`는 앞에 `%`가 있어 일반 인덱스를 쓰지 못함 → 데이터가 많으면 전문 검색(Full-Text) 고려
- 조건이 복잡해지면 람다 안 코드가 길어져 읽기 어려움 → 이 지점에서 QueryDSL 검토

---

## 4. QueryDSL

### 4.1 개념

> **쉬운 정의:** 쿼리를 문자열이 아니라 Java 메서드 체인으로 쓰고, 오타는 컴파일 단계에서 잡아 주는 쿼리 작성 도구

- 빌드할 때 Entity마다 **Q클래스**(`QArticleEntity`) 자동 생성 → `article.title`처럼 필드를 코드로 참조
- 필드 이름이 바뀌면 Q클래스도 바뀌어 컴파일 오류 → 실행 전에 발견

### 4.2 설정 (Spring Boot 3, Gradle)

```groovy
dependencies {
    implementation 'com.querydsl:querydsl-jpa:5.1.0:jakarta'
    annotationProcessor 'com.querydsl:querydsl-apt:5.1.0:jakarta'
    annotationProcessor 'jakarta.annotation:jakarta.annotation-api'
    annotationProcessor 'jakarta.persistence:jakarta.persistence-api'
}
```

```java
@Configuration
public class QuerydslConfig {
    // QueryDSL 쿼리를 만드는 객체를 Bean으로 등록
    @Bean
    public JPAQueryFactory jpaQueryFactory(EntityManager em) {
        return new JPAQueryFactory(em);
    }
}
```

- Spring Boot 3은 `jakarta` 패키지 → 의존성 끝의 `:jakarta` 필수 (빠지면 `javax` 버전이 들어와 Q클래스 생성 실패)
- 원래 QueryDSL 프로젝트는 업데이트가 느려져, 관리가 이어지는 포크(OpenFeign QueryDSL)를 쓰는 곳도 있음

### 4.3 같은 검색을 QueryDSL로

```java
@Repository
@RequiredArgsConstructor
public class ArticleQueryRepository {
    private final JPAQueryFactory query;
    private static final QArticleEntity article = QArticleEntity.articleEntity;

    public List<ArticleEntity> search(ArticleSearch cond, Pageable pageable) {
        return query.selectFrom(article)
                .where(keyword(cond.keyword()),      // null이면 조건에서 자동 제외
                       createdFrom(cond.from()),
                       createdTo(cond.to()))
                .orderBy(article.id.desc())
                .offset(pageable.getOffset())
                .limit(pageable.getPageSize())
                .fetch();
    }

    // 검색어가 없으면 null 반환 → where()가 무시
    private BooleanExpression keyword(String keyword) {
        if (!StringUtils.hasText(keyword)) return null;
        return article.title.contains(keyword).or(article.content.contains(keyword));
    }

    private BooleanExpression createdFrom(LocalDate from) {
        return from == null ? null : article.createdAt.goe(from.atStartOfDay());
    }

    private BooleanExpression createdTo(LocalDate to) {
        return to == null ? null : article.createdAt.lt(to.plusDays(1).atStartOfDay());
    }
}
```

**예상 결과 (실행 전)**: 3장 Specification과 같은 SQL

**그 결과가 나온 이유**

- `where(a, b, c)`는 여러 조건을 `and`로 연결하고, `null`인 조건은 건너뜀
- `article.title.contains(...)`는 `like '%...%'`로 변환

**주의점**

- 위 예시는 목록만 반환 → `Page`가 필요하면 count 쿼리(`select(article.count())`)를 따로 작성해 `PageImpl`로 묶음
- Q클래스는 빌드 결과물 → `build/generated` 폴더는 Git에 올리지 않음

---

## 5. 방식 비교

| 구분 | 쿼리 메서드 | `@Query` (JPQL) | Specification | QueryDSL |
|---|---|---|---|---|
| 동적 조건 | 불가 | 어려움 | 가능 | 가능 |
| 오타 발견 | 시작 시 | 시작 시 | 실행 시 (필드 문자열) | 컴파일 시 |
| 추가 설정 | 없음 | 없음 | 없음 | 의존성·Q클래스 |
| 읽기 쉬움 | 조건 2~3개까지 좋음 | 좋음 | 조건이 늘면 나빠짐 | 좋음 |
| 적합한 곳 | 단순 조회 | 고정된 복잡 쿼리 | 검색 조건 몇 개 | 검색·통계 화면이 많은 프로젝트 |

- 수업 규모 게시판: 쿼리 메서드 + Specification으로 충분
- 실무 채용 공고에서 자주 보이는 것: QueryDSL → 읽을 수 있는 수준은 필요

---

## 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 동적 쿼리 | 입력된 조건만 `WHERE`에 넣기, 문자열 이어 붙이기 금지 |
| Specification | `JpaSpecificationExecutor` + 조건 블록 + `Specification.allOf()` |
| QueryDSL | Q클래스로 컴파일 시 오류 발견, `where()`는 `null` 조건 무시 |
| 공통 | 값은 바인딩 파라미터로 전달, `%검색어%`는 인덱스 사용 불가 |

---

## 확인 질문

QueryDSL `where(keyword(null), createdFrom(LocalDate.of(2026, 11, 1)), createdTo(null))`이 만드는 `WHERE` 조건은?

<details>
<summary>정답 보기</summary>

- `where a.created_at >= '2026-11-01 00:00:00'` 하나만 남음
- `keyword(null)`, `createdTo(null)`은 `null`을 반환하고, `where()`는 `null` 조건을 건너뜀

</details>

---

- **이전**: [Week10 · 페이징·정렬](Week10_Paging.md)
- **다음**: [Week12 · 로깅](Week12_Logging.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
