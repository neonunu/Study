- **이전**: [Week04 · JSP 스코프·forward·redirect](Week04_JSP_Scope_Forward_Redirect.md)
- **다음**: [Week06 · DTO·DAO·JDBC·빌드 도구](Week06_DTO_DAO_JDBC.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](Week01~13+Spring심화.md)

## 전체 구조

일반적인 요청 경로:

```mermaid
flowchart LR
    U[사용자] --> F[프론트엔드]
    F -->|HTTP 요청| B[백엔드]
    B -->|SQL 또는 ORM| D[(데이터베이스)]
    D -->|조회 결과| B
    B -->|HTML 또는 JSON| F
    F --> U
```

구성 요소별 책임:

| 구성 요소 | 책임 | 대표 기술 |
|---|---|---|
| 프론트엔드 | 화면 표시, 입력 수집, HTTP 요청 | HTML, CSS, JavaScript, React, Vue, JSP |
| 백엔드 | 요청 검증, 권한 확인, 비즈니스 로직, 응답 생성 | Java, Spring, Servlet |
| 데이터베이스 | 영속 데이터의 조회·등록·수정·삭제 | MySQL, PostgreSQL |

### 프론트엔드

- 사용자 화면 표시
- 폼과 버튼을 통한 입력 수집
- 백엔드 API 호출
- HTML 또는 JSON 응답을 화면에 반영

HTTP 요청 예시:

```http
GET /api/users/1 HTTP/1.1
Host: example.com
```

### 백엔드

- HTTP 요청 수신
- 입력값 형식 검사
- 인증·권한 검사
- 비즈니스 로직 실행
- DB·파일 저장소 접근
- HTTP 상태 코드와 응답 본문 생성

### 데이터베이스

- 회원, 주문, 게시글 같은 영속 데이터 보관
- 백엔드의 SQL 또는 ORM 요청 처리
- 트랜잭션과 무결성 제약 조건 제공

권장 접근 방향:

```text
프론트엔드 → 백엔드 → 데이터베이스
```

프론트엔드의 DB 직접 접근 문제:

- DB 계정과 비밀번호 노출 위험
- 인증·권한 검사 우회 위험
- DB 구조와 화면 코드의 강한 결합
- 비즈니스 규칙의 일관된 적용 곤란

### 프론트엔드와 백엔드 분리 시 CORS

> **쉬운 정의:** 브라우저는 다른 주소의 서버로 보내는 요청을 기본적으로 막고, 서버가 허용한 주소만 통과시킴

- **출처(Origin)**: 프로토콜 + 도메인 + 포트 조합 (예: `http://localhost:5173`)
- **CORS(Cross-Origin Resource Sharing)**: 다른 출처의 요청을 서버가 허용 목록으로 승인하는 방식
- React 개발 서버(`localhost:5173`)와 Spring(`localhost:8080`)은 포트가 달라 다른 출처 → 서버에서 허용 설정 필요
- 설정 방법: Week13 CORS

---

## 이미지 저장 전략

대표적인 세 가지 방식:

1. DB의 BLOB 컬럼에 이미지 바이트 저장
2. 백엔드 서버의 로컬 디스크에 이미지 저장
3. 오브젝트 스토리지에 이미지 저장 + DB에 메타데이터 기록

### 방식 비교

| 항목 | DB BLOB | 서버 디스크 | 오브젝트 스토리지 |
|---|---|---|---|
| 실제 이미지 위치 | 데이터베이스 | 백엔드 서버 | S3 같은 전용 저장소 |
| DB 기록 | 이미지 바이트와 메타데이터 | 파일 경로 | 객체 키와 메타데이터 |
| 구현 난이도 | 보통 | 낮음 | 보통 |
| 확장성 | 낮은 편 | 낮은 편 | 높은 편 |
| CDN 연동 | 불편 | 별도 구성 | 쉬운 편 |
| 주요 용도 | 소규모·강한 일관성 | 학습·단일 서버 | 일반 운영 서비스 |

### DB BLOB

`BLOB(Binary Large Object)`:

- 이미지·영상·문서 같은 이진 데이터용 DB 타입
- 파일 자체를 DB 행에 저장하는 방식

테이블 예시:

```sql
CREATE TABLE images (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    original_name VARCHAR(255) NOT NULL,
    content_type VARCHAR(100) NOT NULL,
    image_data LONGBLOB NOT NULL
);
```

조회 경로:

```mermaid
sequenceDiagram
    actor Client as 클라이언트
    participant Backend as 백엔드
    participant DB as 데이터베이스

    Client->>Backend: 이미지 조회 요청
    Backend->>DB: BLOB과 Content-Type 조회
    DB-->>Backend: 이미지 Byte와 Metadata
    Backend-->>Client: 이미지 Byte 응답
```

### Spring에서 파일 업로드 받기

> **쉬운 정의:** `multipart/form-data`로 전송된 파일을 Spring이 `MultipartFile` 객체로 바꿔 전달하는 기능

```html
<form action="/upload" method="post" enctype="multipart/form-data">
    <input type="file" name="file">
    <button>업로드</button>
</form>
```

```java
// 업로드 파일을 고유 이름으로 저장하고 저장 이름 반환 (@RestController 안의 메서드)
@PostMapping("/upload")
public String upload(@RequestParam MultipartFile file) throws IOException {
    String savedName = UUID.randomUUID().toString(); // 원본 이름 대신 고유 이름 사용
    file.transferTo(Path.of("/uploads", savedName));
    return savedName;
}
```

- `enctype="multipart/form-data"`가 없으면 파일 내용이 전송되지 않음

### 저장 파일 이름과 업로드 제한

- 원본 파일 이름을 그대로 쓰지 않는 이유
  - **이름 충돌**: 다른 사용자가 같은 이름(`photo.png`)의 파일을 올리면 덮어씀
  - **경로 조작(Path Traversal)**: 파일 이름에 `../`를 넣어 저장 폴더 밖의 파일을 덮어쓰는 공격
  - 해결: UUID 같은 고유 이름으로 저장하고 원본 이름은 DB에 따로 기록
- 업로드 제한: 확장자·MIME 타입 검사, 파일 크기 제한

```properties
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=10MB
```

---

- **이전**: [Week04 · JSP 스코프·forward·redirect](Week04_JSP_Scope_Forward_Redirect.md)
- **다음**: [Week06 · DTO·DAO·JDBC·빌드 도구](Week06_DTO_DAO_JDBC.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](Week01~13+Spring심화.md)
