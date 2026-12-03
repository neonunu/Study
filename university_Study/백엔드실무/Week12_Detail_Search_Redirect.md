# Spring 강의 정리: 파라미터 유형·상세 글 페이지·Redirect

- **이전**: [Week10 · IoC·DI·Repository·DB 저장](Week10_IoC_DI_Repository.md)
- **다음**: [Week13 · 필터·인터셉터·AOP·서비스 레이어·REST](Week13_Filter_AOP_REST.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](Week01~13+Spring심화.md)

- **강의 코드**: `articleProjectC` (Spring Boot + Mustache + JPA)
- **오늘 범위**: 파라미터 유형, 상세 글 보기, 검색 폼, 저장 후 리다이렉트, forward/redirect 비교
- **프로젝트 공지**: 기획서 제출 (마지막 절)

---

## 1. 한눈에 보는 오늘 내용

| 구분 | 내용 |
|---|---|
| 목표 | 글 저장 후 상세 페이지로 이동, 검색어를 컨트롤러로 전달 |
| 핵심 개념 | 쿼리 스트링, 패스 베리어블, `Model`, `redirect:` |
| 새로 만든 파일 | `articles/show.mustache` |
| 수정한 파일 | `ArticleController`, `MainController`, `layouts/header.mustache` |
| 사용한 어노테이션 | `@GetMapping`, `@PathVariable`, `@RequestParam` |

---

## 2. 파라미터 유형

- **파라미터**: 클라이언트가 요청하면서 백엔드로 넘기는 데이터
- **쿼리 스트링(Query String)**: `?키=값&키=값` 형태, 키 이름과 함께 전달
  - 예: 네이트 검색 `?q=검색어`
  - 키가 필요한 이유: 값만 넘기면 `창`과 `123` 중 무엇이 아이디인지 구분 불가
  - 수신: `@RequestParam` (서블릿의 `request.getParameter()`에 해당)
- **패스 베리어블(Path Variable)**: 키 없이 값만 URL 경로에 포함
  - 예: 오늘의집 `/products/3457551` (뒤의 값이 상품의 PK)
  - 수신: `@PathVariable`
  - 값이 여러 개면 `/` 구분자로 연결
  - REST API에서 많이 사용
- 두 유형은 **혼합 가능**, 한 가지 유형만 고집할 필요 없음

### REST API와 HTTP 메서드

- **API**: 요청한 데이터를 형식에 맞춰 응답으로 제공하는 인터페이스
- **풀스택 구조**: 백엔드는 데이터만 응답, 프론트 프로젝트가 받아서 UI 구성
- 같은 URL이라도 메서드에 따라 해석이 달라짐

| 메서드 | 같은 URL `/article/3457551` 요청의 의미 |
|---|---|
| GET | PK에 해당하는 레코드 조회 후 응답 |
| DELETE | PK에 해당하는 레코드 삭제 |
| PUT | PK에 해당하는 레코드를 요청 바디의 JSON 값으로 수정 |

### PUT과 PATCH

- **PUT**: 자원 전체를 보낸 내용으로 교체. 보내지 않은 필드는 비워짐
- **PATCH**: 보낸 필드만 일부 수정

```text
기존 글: {"title": "제목", "content": "내용"}
PUT   {"title": "새 제목"} → {"title": "새 제목", "content": null}
PATCH {"title": "새 제목"} → {"title": "새 제목", "content": "내용"}
```

- HTML 폼은 GET·POST만 지원 → 폼에서 수정·삭제는 POST로 보내거나 JavaScript `fetch` 사용

---

## 3. 상세 글 보기 구현

### 컨트롤러

```java
@GetMapping("/article/{ID}")
public String show(@PathVariable("ID") Long id, Model model) {
    ArticleEntity an = articleRepository.findById(id).orElse(null);
    model.addAttribute("resultAn", an);
    return "articles/show";
}
```

- **`{ID}`**: 중괄호로 표시한 변수명, 이름은 자유
  - `@PathVariable("ID")`의 속성으로 URL의 변수명과 매칭
  - 매개변수명과 URL 변수명이 같으면 속성 생략 가능
- **`findById()`**: `Optional<ArticleEntity>` 반환
  - 레코드가 없을 때 예외 대신 `null`을 돌려받으려고 `orElse(null)` 사용
  - `null`일 때의 처리 코드(404 응답 등)는 강의에서 생략
- **반환 문자열**: 뷰 리졸버를 거쳐 `templates/articles/show.mustache`로 연결

### Model 객체

- **`Model`**: 컨트롤러에서 뷰로 데이터를 옮기는 객체, 서블릿의 **request 영역**에 해당
- **import 주의**: `org.springframework.ui.Model` (lombok 등 같은 이름의 다른 클래스 선택 금지)
- **사용법**: 매개변수에 선언하면 스프링 컨테이너가 객체를 주입
- **`addAttribute(이름, 값)`**: 서블릿의 `request.setAttribute()`와 같은 역할
- **전달 비유**: 안방에서 거실로 짐을 들고 이동할 수 없으니 짐은 천장에 올려 두고, 이동 후 꺼내 쓰는 방식
- 값이 많을 때: List에 담아 `addAttribute`를 한 번만 호출

### 뷰: `show.mustache`

```html
<input readonly value="{{resultAn.title}}" type="text" class="form-control">
<textarea readonly class="form-control" rows="3">{{resultAn.content}}</textarea>
```

- **`new.mustache` 복사 후 수정**: 제목을 `상세 글 보기`로 변경
- **`{{ }}`**: 머스타치 표현식 (서블릿의 `${ }`에 해당)
  - 단일 값: `{{속성명}}`
  - 객체: `{{속성명.필드}}` (private 필드도 getter로 접근)
- **삭제**: `<form>` 태그, 완료(submit) 버튼
- **`readonly`**: 값만 보이고 편집 불가
- **`<textarea>`**: `value` 속성 없음, 시작·종료 태그 사이에 값 삽입
- **강의 지시**: 제목 라벨 옆에 `{{resultAn.id}}` 표시 (현재 `show.mustache`에는 미반영)

### 테스트 순서

- H2 DB라서 재부팅 시 데이터 초기화, 글을 먼저 2개 등록
- 주소 줄에 `/article/1` 직접 입력 → 첫 번째 레코드 표시 확인
- 메뉴에 연결하지 않았으므로 URL 직접 입력으로 요청

### Optional과 없는 글 처리

> **쉬운 정의:** `Optional`은 "값이 있을 수도, 없을 수도 있음"을 표현하는 상자

- `orElse(null)`: 글이 없으면 `null` → 이후 코드에서 `NullPointerException` 또는 빈 화면

| 메서드 | 값이 없을 때 |
|---|---|
| `get()` | `NoSuchElementException` 발생 |
| `orElse(기본값)` | 기본값 반환 |
| `orElseThrow()` | 지정한 예외 발생 |
| `isPresent()` / `isEmpty()` | 값 존재 여부 확인 |

```java
// 없는 id면 404 응답
ArticleEntity an = articleRepository.findById(id)
        .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
```

- `/article/9999`처럼 없는 글 요청 → `500`이 아니라 `404`가 올바른 응답

### 사용자 입력 출력과 XSS

> **쉬운 정의:** 사용자가 글에 넣은 `<script>` 코드가 다른 사람 화면에서 실행되는 공격

- **XSS(Cross-Site Scripting)**: 저장되거나 전달된 스크립트가 다른 사용자 브라우저에서 실행되는 취약점

| Mustache 문법 | 출력 방식 |
|---|---|
| `{{content}}` | HTML 특수문자를 글자로 바꿔 출력 (`<` → `&lt;`) |
| `{{{content}}}` | HTML을 그대로 출력 → 스크립트 실행 가능 |

- 사용자 입력은 `{{ }}`로 출력

---

## 4. 검색 폼

### 헤더 (`layouts/header.mustache`)

```html
<form class="d-flex" role="search" action="/search" method="GET">
    <input name="mainSearch" class="form-control me-2" type="search" placeholder="Search"/>
    <button class="btn btn-outline-success" type="submit">Search</button>
</form>
```

- **`name`**: 파라미터의 키 이름이 되는 속성
- **`action` / `method`**: 서브밋 시 만들어질 요청의 URL과 전송 방식
- **전달되는 요청**: `/search?mainSearch=점심` (쿼리 스트링)

### 컨트롤러 (`MainController`)

```java
@GetMapping("/search")
public String mainSearch(@RequestParam("mainSearch") String keyword){
    System.out.println(keyword);
    return "";
}
```

- **`@RequestParam`**: 쿼리 스트링 형태의 파라미터 값을 매개변수에 바인딩
  - 위치에 따라 동작이 달라지는 어노테이션, 다음 시간에 추가 설명 예정
  - 속성 `name`: 파라미터의 키 이름
- **현재 상태**: 검색 결과 뷰 없이 `""`를 반환하므로 화이트라벨 404 발생, 콘솔 출력만 확인
- **한글 로그**: 콘솔 인코딩 미설정 시 깨질 수 있어 테스트는 `hello` 사용
- **이후 계획**: 서버가 `LIKE` 쿼리로 검색 결과 페이지 생성

### 쿼리 메서드

- 메서드 이름 규칙으로 SQL을 자동 생성하는 Spring Data JPA 기능

| 메서드 이름 | 만들어지는 조건 |
|---|---|
| `findByTitle(String title)` | `WHERE title = ?` |
| `findByTitleContaining(String keyword)` | `WHERE title LIKE %keyword%` |
| `findByTitleOrContent(String t, String c)` | `WHERE title = ? OR content = ?` |
| `findAllByOrderByIdDesc()` | `ORDER BY id DESC` |

- 이름 규칙으로 표현하기 어려운 조회: `@Query`로 JPQL 직접 작성

### 페이징

> **쉬운 정의:** 목록을 한 번에 다 가져오지 않고 한 페이지 분량씩 나눠 조회하는 방법

```java
// 0번 페이지(첫 페이지), 10개씩, id 내림차순
Page<ArticleEntity> page = articleRepository.findAll(
        PageRequest.of(0, 10, Sort.by("id").descending()));
page.getContent();    // 현재 페이지 글 목록
page.getTotalPages(); // 전체 페이지 수
```

- `findAll()`은 전체 행 조회 → 데이터가 많아지면 메모리 사용·응답 시간 증가
- 페이징 메서드는 `JpaRepository`(또는 `PagingAndSortingRepository`) 상속 필요, 수업의 `CrudRepository`에는 없음
- 컨트롤러에서 `Pageable`을 매개변수로 받으면 `?page=0&size=10`이 자동 바인딩

---

## 5. 저장 후 상세 페이지로 이동

```java
@PostMapping("/article/new")
public String createArticle(ArticleDTO dto){
    ArticleEntity an = dto.toEntity();
    ArticleEntity saved = articleRepository.save(an);
    return "redirect:/article/" + saved.getId();
}
```

- **`save()` 반환값**: 인서트에 성공한 엔티티
  - 원본 `an`의 id는 `null` (auto increment는 인서트 시점에 값 생성)
  - 따라서 URL에 붙일 id는 반환된 `saved`에서 추출
  - 인서트 결과가 필요 없으면 반환값 없이 `save()`만 호출해도 됨
- **직접 뷰로 이동하면 실패하는 두 경우**
  - `return "articles/show"`: 모델에 값이 없어 에러
  - `return "/article/1"`: 뷰 리졸버가 템플릿 파일명(`article/1.mustache`)으로 해석, 404
- **접두어 규칙**: 반환 문자열에 `redirect:` 또는 `forward:`를 붙이면 뷰 리졸버를 거치지 않고 요청 URL로 인식
- **서블릿 대비**: 서블릿은 수십 줄, 스프링은 4~5줄로 처리

---

## 6. forward와 redirect

| 구분 | forward | redirect |
|---|---|---|
| 이동 방식 | 서버 내부에서 해당 지점에서 즉시 이동 | 응답 후 클라이언트가 재요청 |
| 응답 상태 | 없음 (응답 전 이동) | 302 |
| 요청 객체 | 유지 (request 영역 공유) | 새로 생성 (기존 영역 소멸) |
| 재요청 메서드 | 원래 메서드 유지 | 항상 GET |
| URL 표시 | 변경 없음 | 새 URL로 변경 |

- **redirect 동작**
  - 해당 지점에서 바로 302 응답
  - 응답 메시지에 재요청할 주소 포함
  - 브라우저가 GET으로 재요청해서 이동
- **forward 제약**: 요청의 메서드가 유지되므로 POST 요청은 `@PostMapping`이 붙은 메서드로만 이동 가능
  - 예: `@GetMapping`인 `show`로는 forward 불가
  - 해결: `@PostMapping`을 붙인 복사본(`show1`)을 만들어 연결
- **현재 구현이 동작하는 이유**: redirect는 항상 

## 7. 수정·삭제와 변경 감지

> **쉬운 정의:** 변경 감지는 트랜잭션 안에서 조회한 Entity의 값만 바꾸면 `save()` 없이도 UPDATE가 실행되는 JPA 기능

- **변경 감지(Dirty Checking)**: 영속성 컨텍스트가 조회 시점과 커밋 시점의 상태를 비교해 바뀐 필드를 UPDATE (Week10)

```java
// 글 수정: 조회 → 값 변경 → 메서드가 끝날 때 UPDATE 자동 실행
@Transactional
public void update(Long id, String title, String content) {
    ArticleEntity an = articleRepository.findById(id).orElseThrow();
    an.update(title, content);
}

// 글 삭제
@Transactional
public void delete(Long id) {
    articleRepository.deleteById(id);
}
```

- `@Transactional`이 없으면 조회 직후 영속성 컨텍스트가 닫혀 변경 감지 미동작 → `save()`를 다시 호출해야 반영
- 수정·삭제 전에 로그인 사용자가 작성자인지 확인 필요 (Week13 인증과 권한)
- 수정·삭제 후에도 redirect로 화면 이동 (PRG 패턴)

---

- **이전**: [Week10 · IoC·DI·Repository·DB 저장](Week10_IoC_DI_Repository.md)
- **다음**: [Week13 · 필터·인터셉터·AOP·서비스 레이어·REST](Week13_Filter_AOP_REST.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](Week01~13+Spring심화.md)
