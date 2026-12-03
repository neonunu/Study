# 웹 프로그램 동작 과정

- **다음**: [Week02 · Java 객체지향·MVC](Week02_Java_OOP_MVC.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](Week01~13+Spring심화.md)

웹 프로그램은 클라이언트가 서버에 **요청(Request)**을 보내고, 서버가 처리 결과를 **응답(Response)**하는 방식으로 동작한다.

## 전체 흐름

```text
사용자
  ↓
클라이언트(브라우저)
  ↓ HTTP 리퀘스트(Request)
서버
  ↓
서블릿(Servlet)
  ↔ 데이터베이스
  ↓ HTTP 리스폰스(Response)
클라이언트 화면 표시
```

### 무상태(stateless)

> **쉬운 정의:** HTTP는 바로 앞의 요청을 기억하지 못함

- **무상태(stateless)**: 각 요청을 서로 독립적으로 처리하는 HTTP의 성질
- 로그인 요청이 성공해도 다음 요청만으로는 보낸 사람을 알 수 없음
- 해결: 세션·쿠키·토큰으로 사용자 구분 (Week04 세션, Week13 JWT)

```text
POST /login                        → 로그인 성공
GET  /mypage                       → 서버는 보낸 사람을 모름
GET  /mypage  (Cookie: JSESSIONID) → 쿠키의 세션 ID로 사용자 확인
```

## 클라이언트의 역할

클라이언트는 사용자가 직접 이용하는 브라우저나 앱이다.

- 사용자의 입력을 받는다.
- 서버에 HTTP 요청을 보낸다.
- 서버의 응답을 화면에 표시한다.

## 서버의 역할

서버는 클라이언트의 요청을 받아 실제 작업을 처리한다.

- 요청과 입력값을 검증한다.
- 로그인과 사용자 권한을 확인한다.
- 서비스에 필요한 기능을 실행한다.
- 데이터베이스를 조회하거나 수정한다.
- 처리 결과를 클라이언트에 반환한다.
- 중요한 데이터와 시스템을 보호한다.

### 요청이 서버에 도착하는 과정

> **쉬운 정의:** 도메인 이름을 숫자 주소(IP)로 바꾼 뒤, 그 컴퓨터 안에서 요청을 받을 프로그램(포트)까지 찾아가는 과정

- **DNS**: 도메인 이름을 IP 주소로 바꿔 주는 시스템
- **IP 주소**: 네트워크에서 컴퓨터를 찾는 주소
- **포트**: 한 컴퓨터 안에서 프로그램을 구분하는 번호 (Tomcat 기본값 `8080`)

```mermaid
flowchart LR
    A["브라우저<br/>example.com:8080/login"] -->|"도메인 조회"| B["DNS"]
    B -->|"IP 주소 반환"| A
    A -->|"IP + 포트 8080"| C["서버 컴퓨터"]
    C --> D["Tomcat<br/>8080 포트 사용"]
```

## 서블릿(Servlet)이란?

서블릿은 **클라이언트의 HTTP 요청을 받아 처리하고 응답을 만드는 Java 클래스**이다.

클라이언트가 요청을 보내면 톰캣과 같은 서블릿 컨테이너가 요청에 맞는 서블릿을 찾아 실행한다.

```text
클라이언트 요청
  ↓
서블릿 컨테이너(Tomcat)
  ↓
서블릿
  ↓
요청 처리 및 데이터베이스 조회
  ↓
HTML 또는 JSON 응답
  ↓
클라이언트
```

서블릿에서는 요청 방식에 따라 실행되는 메서드가 달라진다.

- `doGet()` : 화면이나 데이터를 조회할 때 사용
- `doPost()` : 로그인, 회원가입, 데이터 등록 등에 사용
- `HttpServletRequest` : 클라이언트가 보낸 요청 정보를 저장
- `HttpServletResponse` : 클라이언트에게 보낼 응답 정보를 저장
- `HttpSession` : 로그인 상태와 같은 사용자 정보를 유지

## 로그인 요청 처리 과정

사용자가 로그인 버튼을 누르면 다음 과정이 진행된다.

```text
1. 사용자가 아이디와 비밀번호 입력
2. 클라이언트가 POST /login 요청
3. 서블릿 컨테이너가 LoginServlet 실행
4. LoginServlet이 입력값 확인
5. 데이터베이스에서 사용자 정보 조회
6. 로그인 성공 시 세션 생성
7. 메인 화면 또는 결과 반환
```

간단한 로그인 서블릿은 다음과 같이 작성할 수 있다.

```java
@WebServlet("/login")
public class LoginServlet extends HttpServlet {

    @Override
    protected void doPost(
            HttpServletRequest request,
            HttpServletResponse response
    ) throws IOException {

        String username = request.getParameter("username");
        String password = request.getParameter("password");

        // 실제로는 데이터베이스에서 사용자 정보를 확인한다.
        boolean loginSuccess =
                username.equals("admin") &&
                password.equals("1234");

        if (loginSuccess) {
            HttpSession session = request.getSession();
            session.setAttribute("username", username);

            response.sendRedirect("/main");
        } else {
            response.sendRedirect("/login?error=true");
        }
    }
}
```

### 로그인 예제의 한계

흐름 설명용 코드라서 실제 서비스와 다른 부분 존재

- **null 위험**: 파라미터가 없으면 `getParameter()`가 `null` 반환 → `username.equals(...)`에서 `NullPointerException`
  - 해결: 상수를 앞에 두는 `"admin".equals(username)` 방식 또는 null 검사
- **비밀번호 평문 비교**: 실제로는 BCrypt로 해시한 값과 비교 (Week06)
- **세션 고정**: 로그인 성공 직후 세션 ID 재발급 필요 (Week04)

```java
// 파라미터가 null이어도 예외 없이 false
boolean loginSuccess = "admin".equals(username) && "1234".equals(password);
```

## 요청과 응답 예시

사용자가 로그인을 시도하면 클라이언트가 정보를 서버로 보낸다.

```http
POST /login
Content-Type: application/x-www-form-urlencoded

username=admin&password=1234
```

서버는 사용자 정보를 확인한 뒤 처리 결과를 반환한다.

```json
{
  "success": true,
  "message": "로그인 성공"
}
```

### HTTP 요청 메시지 구조

> **쉬운 정의:** 브라우저가 서버에 보내는 편지. 봉투에 적는 정보(헤더)와 편지 내용(본문)으로 구성

- 구성: 시작줄(메서드·경로·버전) → 헤더 → 빈 줄 → 본문
- 위 예시에서 생략된 HTTP 버전과 `Host` 헤더가 실제 요청에는 포함됨

```http
POST /login HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded
Content-Length: 28

username=admin&password=1234
```

### 주요 HTTP 헤더

> **쉬운 정의:** 요청·응답에 붙는 부가 정보. 본문이 무엇인지, 누가 보냈는지 등을 알려 줌

- **HTTP 헤더**: `이름: 값` 형태로 요청·응답의 형식, 인증, 쿠키 같은 정보를 전달하는 줄

| 헤더 | 의미 |
|---|---|
| `Host` | 요청을 받을 서버 주소 |
| `Content-Type` | 본문 형식 (`application/json`, `text/html`) |
| `Accept` | 클라이언트가 받고 싶은 응답 형식 |
| `Authorization` | 인증 정보 (JWT 토큰 등) |
| `Set-Cookie` | 서버가 브라우저에 쿠키 저장 요청 |
| `Cookie` | 브라우저가 저장된 쿠키를 서버로 전송 |
| `Location` | redirect할 주소 (`302` 응답과 함께 사용) |

### 폼 방식과 API 방식의 응답 차이

> **쉬운 정의:** redirect는 서버가 "이 주소로 다시 요청하세요"라고 알려 주는 응답

- 위 서블릿 코드: `sendRedirect()` → `302` 응답 + `Location` 헤더 → 브라우저가 해당 주소로 다시 GET 요청
- 위 JSON 응답: JavaScript `fetch`로 요청하는 API 방식에서 사용

| 구분 | 폼 방식 | API 방식 |
|---|---|---|
| 요청 주체 | HTML `<form>` 제출 | JavaScript `fetch` |
| 요청 본문 | `application/x-www-form-urlencoded` | `application/json` |
| 응답 | `302` redirect 또는 HTML | JSON + 상태 코드 |
| 화면 이동 결정 | 서버 | 프론트엔드 |
| 이 수업에서 | Servlet·JSP, Mustache | 기말 프로젝트 (React + Spring) |

### HTTPS

> **쉬운 정의:** 주고받는 내용을 암호로 바꿔서, 중간에서 가로채도 읽을 수 없게 만든 HTTP

- **HTTPS**: HTTP 통신을 TLS로 암호화한 방식
- 위 요청처럼 비밀번호가 본문에 그대로 담겨 전송 → HTTP에서는 중간 경로에서 내용이 그대로 노출
- 로그인·개인정보를 다루는 서비스에서는 필수

## 주요 HTTP 상태 코드

| 코드 | 의미 |
|---|---|
| `200` | 요청 성공 |
| `400` | 잘못된 요청 |
| `401` | 인증 실패 |
| `403` | 권한 없음 |
| `404` | 요청한 데이터를 찾을 수 없음 |
| `500` | 서버 내부 오류 |

### 상태 코드 범위와 추가 코드

> **쉬운 정의:** 서버가 요청 결과를 세 자리 숫자로 알려 주는 것. 첫 자리로 결과의 종류를 구분

- **2xx**: 성공
- **3xx**: 다른 주소로 이동
- **4xx**: 클라이언트 쪽 원인의 실패 (잘못된 입력, 로그인 안 함)
- **5xx**: 서버 쪽 원인의 실패 (코드 오류, DB 장애)

| 코드 | 의미 | 사용 예 |
|---|---|---|
| `201` | 생성 성공 | 회원가입, 글 등록 |
| `204` | 성공, 응답 본문 없음 | 삭제 |
| `302` | 다른 주소로 이동 | 로그인 후 `sendRedirect()` |
| `409` | 충돌 | 이미 있는 아이디로 가입 |

- **401 vs 403**: 401은 사용자를 확인하지 못한 상태(로그인 안 함·인증 실패), 403은 사용자는 확인했지만 권한이 없는 상태(일반 사용자의 관리자 페이지 접근)

## 핵심 정리

> 클라이언트는 서버에 HTTP 요청을 보내고, 서버의 서블릿은 요청을 처리한 뒤 HTML이나 JSON 형태로 결과를 응답한다.

> Spring MVC에서는 `DispatcherServlet`이 모든 요청을 먼저 받은 후 알맞은 Controller로 전달한다.

## Servlet과 JSP 동작 구조

```mermaid
flowchart TD
    A["사용자"] -->|로그인 클릭| B["클라이언트<br/>웹 브라우저"]
    B -->|"POST /login"| C["Tomcat<br/>서블릿 컨테이너"]

    C --> D["LoginServlet<br/>요청 처리"]
    D -->|"사용자 조회"| E[("데이터베이스")]
    E -->|"조회 결과"| D

    D -->|"데이터 전달"| F["JSP<br/>화면 작성"]
    F -->|"Servlet으로 변환"| G["JSP Servlet"]
    G -->|"HTML 생성"| C

    C -->|"HTTP Response"| B
    B --> H["화면 표시"]
```

## 각 기술의 역할

```text
Servlet API : Java 웹 프로그램의 표준 규칙
Tomcat      : Servlet과 JSP를 실행하는 컨테이너
Servlet     : 요청과 비즈니스 로직 처리
JSP         : HTML 화면 작성
Spring MVC  : Servlet 사용을 편리하게 해주는 프레임워크
```

> JSP는 작성할 때는 HTML 형태의 파일이지만, 실행할 때 Tomcat에 의해 Servlet으로 변환된다.

## Servlet, JSP, Tomcat, Spring MVC 관계

```mermaid
flowchart LR
    API["Servlet API<br/>표준과 규칙"] -->|"규칙을 구현"| TOMCAT["Tomcat<br/>Servlet Container"]

    TOMCAT -->|"실행"| SERVLET["직접 작성한 Servlet<br/>요청과 로직 처리"]
    TOMCAT -->|"Servlet으로 변환 후 실행"| JSP["JSP<br/>화면 작성"]

    SPRING["Spring MVC<br/>웹 프레임워크"] --> DISPATCHER["DispatcherServlet<br/>요청을 가장 먼저 받음"]
    TOMCAT -->|"실행"| DISPATCHER

    DISPATCHER --> CONTROLLER["Controller<br/>요청별 기능 처리"]
    CONTROLLER --> JSP
```

Servlet API
    └─ Java 웹 기술의 표준 규칙

Tomcat
    ├─ 직접 작성한 Servlet 실행
    ├─ JSP를 Servlet으로 변환하여 실행
    └─ Spring의 DispatcherServlet 실행

Spring MVC
    └─ DispatcherServlet을 통해 요청을 Controller로 전달

---

- **다음**: [Week02 · Java 객체지향·MVC](Week02_Java_OOP_MVC.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](Week01~13+Spring심화.md)
