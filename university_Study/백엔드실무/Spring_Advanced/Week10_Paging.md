# Week10 페이징·정렬

- **이어지는 수업 노트**: Week10 Repository, Week12 쿼리 메서드·페이징 보충, Spring 심화 Week01 fetch join과 페이징
- **예제 기준**: `articleProjectC` 게시글 목록 `/articles?page=0&size=10`, 템플릿 `articles/index`
- **Repository 변경**: 수업의 `CrudRepository` 대신 페이징 메서드가 있는 `JpaRepository` 사용
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 기본 타입 | `Pageable`, `PageRequest`, `Sort`, `Page`, `Slice` |
| 컨트롤러 | `?page=&size=&sort=` 자동 바인딩, `@PageableDefault` |
| 화면 | Mustache로 페이지 번호·이전·다음 표시 |
| 성능 | count 쿼리, offset 방식의 한계, 정렬 컬럼 제한 |

---

## 2. 페이징 기본 타입

> **쉬운 정의:** "몇 번째 페이지를, 몇 개씩, 어떤 순서로" 달라고 요청하는 쪽지(`Pageable`)와, 그 결과 상자(`Page`)

| 타입 | 정의 |
|---|---|
| **`Pageable`** | 페이지 번호·크기·정렬을 담은 요청 정보 인터페이스 |
| **`PageRequest`** | `Pageable` 구현체, `PageRequest.of(page, size, sort)`로 생성 |
| **`Sort`** | 정렬 조건, `Sort.by("id").descending()` |
| **`Page<T>`** | 현재 페이지 데이터 + 전체 개수·전체 페이지 수 |
| **`Slice<T>`** | 현재 페이지 데이터 + 다음 페이지 존재 여부만 (전체 개수 없음) |

**아주 간단한 핵심 예시**

```java
public interface ArticleRepository extends JpaRepository<ArticleEntity, Long> {
    // 메서드 이름 규칙 + Pageable → 검색 결과도 페이징
    Page<ArticleEntity> findByTitleContaining(String keyword, Pageable pageable);
}
```

```java
// 글 25개가 저장된 상태에서 3번째 페이지(page=2), 10개씩, 최신순
Page<ArticleEntity> page = articleRepository.findAll(
        PageRequest.of(2, 10, Sort.by("id").descending()));

System.out.println(page.getContent().size());   // 현재 페이지 글 수
System.out.println(page.getTotalElements());    // 전체 글 수
System.out.println(page.getTotalPages());       // 전체 페이지 수
System.out.println(page.getNumber());           // 현재 페이지 번호
System.out.println(page.hasNext());             // 다음 페이지 존재 여부
```

**예상 결과 (실행 전)**

```text
5
25
3
2
false
```

**그 결과가 나온 이유**

- 페이지 번호는 **0부터 시작** → `page=2`는 3번째 페이지, 21~25번째 글 5개
- 전체 25개 ÷ 10개 → 3페이지, 마지막 페이지이므로 `hasNext()`는 `false`
- 실행 SQL은 2개: 데이터 조회 `select ... order by id desc limit 10 offset 20`, 전체 개수 `select count(*) from article`

---

## 3. 컨트롤러에서 받기

> **쉬운 정의:** URL의 `page`, `size`, `sort` 값을 Spring이 `Pageable` 객체로 바꿔 매개변수에 넣어 주는 기능

```java
@Controller
@RequiredArgsConstructor
public class ArticleController {
    private final ArticleService articleService;

    // 값이 없으면 0페이지, 10개, id 내림차순
    @GetMapping("/articles")
    public String index(@PageableDefault(size = 10, sort = "id", direction = Sort.Direction.DESC)
                        Pageable pageable, Model model) {
        Page<ArticleDTO> page = articleService.list(pageable);
        model.addAttribute("articles", page.getContent());
        model.addAttribute("paging", PageInfo.of(page));   // 4장의 화면용 정보
        return "articles/index";
    }
}
```

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ArticleService {
    private final ArticleRepository articleRepository;

    // Entity 페이지 → DTO 페이지 (페이지 정보는 그대로 유지)
    public Page<ArticleDTO> list(Pageable pageable) {
        return articleRepository.findAll(pageable).map(ArticleDTO::from);
    }
}
```

| 요청 URL | 바인딩 결과 |
|---|---|
| `/articles` | 0페이지, 10개, `id DESC` (`@PageableDefault`) |
| `/articles?page=1&size=20` | 1페이지, 20개, `id DESC` |
| `/articles?sort=title,asc` | 0페이지, 10개, `title ASC` |

**주의점**

- 사용자가 `size=100000`을 보내면 대량 조회 → 최대 크기 제한 `spring.data.web.pageable.max-page-size=100` (기본값 2000)
- `sort`에 Entity에 없는 필드 이름이 오면 `PropertyReferenceException` → 정렬 가능한 필드만 허용하도록 검사
- `Page.map()`으로 DTO 변환 → Entity를 화면·JSON에 직접 노출하지 않음 (수업 노트 Week09 DTO)

---

## 4. Mustache로 페이지 번호 표시

> **쉬운 정의:** 목록 아래에 `« 1 2 3 »` 같은 페이지 번호 링크를 만드는 일

- Mustache는 로직이 없는 템플릿 → `if (번호 == 현재)` 같은 계산을 할 수 없음
- 계산은 Java에서 끝내고, 템플릿은 값만 출력

```java
// 화면에 필요한 값만 담은 객체 (번호는 사람이 읽는 1부터)
public record PageInfo(List<PageLink> pages, boolean hasPrev, boolean hasNext,
                       int prevPage, int nextPage) {

    public record PageLink(int index, int display, boolean current) {}

    // 현재 페이지 주변 최대 5개 번호 생성
    public static PageInfo of(Page<?> page) {
        int current = page.getNumber();
        int total = Math.max(page.getTotalPages(), 1);
        int start = Math.max(0, Math.min(current - 2, total - 5));
        int end = Math.min(total, start + 5);

        List<PageLink> links = new ArrayList<>();
        for (int i = start; i < end; i++) {
            links.add(new PageLink(i, i + 1, i == current));
        }
        return new PageInfo(links, page.hasPrevious(), page.hasNext(), current - 1, current + 1);
    }
}
```

```html
<!-- templates/articles/index.mustache -->
<table class="table">
  {{#articles}}
  <tr>
    <td>{{id}}</td>
    <td><a href="/article/{{id}}">{{title}}</a></td>
  </tr>
  {{/articles}}
</table>

{{#paging}}
<ul class="pagination">
  {{#hasPrev}}<li class="page-item"><a class="page-link" href="/articles?page={{prevPage}}">«</a></li>{{/hasPrev}}
  {{#pages}}
  <li class="page-item {{#current}}active{{/current}}">
    <a class="page-link" href="/articles?page={{index}}">{{display}}</a>
  </li>
  {{/pages}}
  {{#hasNext}}<li class="page-item"><a class="page-link" href="/articles?page={{nextPage}}">»</a></li>{{/hasNext}}
</ul>
{{/paging}}
```

**예상 결과 (실행 전)**: 글 25개, `/articles?page=1` 요청 → 목록 아래 `« 1 [2] 3 »`, 2번이 강조(Bootstrap `active`)

**그 결과가 나온 이유**

- `page=1` → `current = 1`, 전체 3페이지 → `start = 0`, `end = 3` → 링크 3개
- `{{#current}}active{{/current}}`: `current`가 `true`인 항목에만 `active` 출력
- `{{#hasPrev}}...{{/hasPrev}}`: 값이 `true`일 때만 블록 출력 → 첫 페이지에서는 `«` 없음

**주의점**

- 검색과 함께 쓰면 페이지 링크에 검색어도 넣어야 함 → `/search?mainSearch={{keyword}}&page={{index}}`
- 화면 번호(1부터)와 요청 번호(0부터)를 섞어 쓰면 한 페이지씩 밀림 → `display`·`index`를 분리한 이유

---

## 5. `Page`와 `Slice`

> **쉬운 정의:** 전체 페이지 수가 필요하면 `Page`, "더 보기" 버튼처럼 다음 페이지가 있는지만 알면 되면 `Slice`

```java
// 무한 스크롤용: count 쿼리 없이 size + 1개 조회해 다음 페이지 여부 판단
Slice<ArticleEntity> findSliceBy(Pageable pageable);
```

| 구분 | `Page` | `Slice` |
|---|---|---|
| 실행 쿼리 | 데이터 + `count(*)` | 데이터만 (`size + 1`개 조회) |
| 전체 개수·페이지 수 | 제공 | 없음 |
| 적합한 화면 | 페이지 번호 게시판 | 더 보기, 무한 스크롤 |

---

## 6. 성능 주의점

### 6.1 count 쿼리

- `Page`는 매번 `count(*)` 실행 → 조인이 많은 `@Query`에서는 count도 같은 조인을 하며 느려짐
- `@Query(value = "...", countQuery = "select count(a) from ArticleEntity a")`로 가벼운 count 쿼리 분리

### 6.2 offset 방식의 한계

> **쉬운 정의:** 뒤쪽 페이지일수록 앞의 행을 전부 세고 버려야 해서 느려지는 문제

- `limit 10 offset 100000` → DB가 100,010행을 읽고 앞의 100,000행을 버림
- 해결: 마지막으로 본 id 기준 조회(커서·keyset 방식)

```java
// 마지막으로 본 글의 id보다 작은 글 10개 → offset 없이 인덱스로 바로 찾음
List<ArticleEntity> findTop10ByIdLessThanOrderByIdDesc(Long lastId);
```

### 6.3 기타

- 정렬 컬럼에 인덱스가 없으면 전체 정렬 발생 → 자주 정렬하는 컬럼에 인덱스
- 컬렉션 fetch join + 페이징은 메모리 페이징 경고 (Spring 심화 Week01)

---

## 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 기본 | `PageRequest.of(page, size, sort)`, 페이지 번호는 0부터 |
| 컨트롤러 | `Pageable` 매개변수 자동 바인딩, `@PageableDefault`, 최대 크기 제한 |
| 변환 | `Page.map(DTO::from)` |
| 화면 | Mustache는 계산 불가 → Java에서 번호·현재 여부 계산 |
| `Page`·`Slice` | 번호 게시판은 `Page`, 무한 스크롤은 `Slice` |
| 성능 | count 쿼리 분리, 깊은 offset은 커서 방식 |

---

## 확인 질문

글이 25개일 때 `PageRequest.of(2, 10)`으로 조회한 `Page`의 `getContent().size()`, `getTotalPages()`, `hasNext()` 값은?

<details>
<summary>정답 보기</summary>

- `getContent().size()`: 5 → 0부터 시작하므로 3번째 페이지, 21~25번째 글
- `getTotalPages()`: 3
- `hasNext()`: `false` → 마지막 페이지

</details>

---

- **이전**: [Week09 · Spring 부가 기능](Week09_Spring_Features.md)
- **다음**: [Week11 · 동적 쿼리](Week11_Dynamic_Query.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
