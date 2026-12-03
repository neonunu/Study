# 백엔드 실무 Week01~13 + Spring 심화 통합 정리

웹 통신의 기초부터 Servlet·JSP·JDBC를 거쳐 Spring Boot·JPA 게시판, 필터·AOP·REST까지, 13주 동안 배운 내용을 학습 순서대로 한 문서에 통합한 정리

15~27부는 수업 이후 신입 백엔드 개발자 수준을 목표로 정리한 Spring 심화 13개 주제 (`Spring_Advanced` 폴더 원문)

> 이 버전은 기존 내용을 그대로 유지하면서, 처음 배우는 사람이 개념의 역할을 먼저 이해할 수 있도록 주요 용어 아래에 `쉬운 정의`를 추가한 학습용 버전입니다.

> 여러 주차에 반복 등장한 주제(HTTP, 상태 코드, GET·POST, forward·redirect, MVC, DTO·DAO, 빌드 도구, 인터페이스, 3계층, `@Controller`·`@RestController`)는 처음 배운 위치 한 곳으로 통합
>
> 자동 전사에서 잘못 인식된 용어는 공식 명칭으로 보정하고, 강의의 단순화된 설명과 실제 기술 동작이 다른 부분은 `기술 보정`으로 구분
>
> 7~12주차 실습 코드는 `~/springworkspace/articleProjectC` 프로젝트 기준. Week11은 중간고사 주간이라 정리 없음. 이름·학번은 `이름 학번`으로 대체

## 목차

- [학습 로드맵](#학습-로드맵)
  - [0. 학습 순서와 주제 연결](#0-학습-순서와-주제-연결)
- [1부 웹 동작 원리 · Week01](#1부-웹-동작-원리--week01)
  - [1. 웹 프로그램 구조](#1-웹-프로그램-구조)
  - [2. HTTP 메시지](#2-http-메시지)
  - [3. HTTP 상태 코드](#3-http-상태-코드)
  - [4. 로그인 요청 예시](#4-로그인-요청-예시)
- [2부 Java 기초 · Week02](#2부-java-기초--week02)
  - [5. 클래스와 객체](#5-클래스와-객체)
  - [6. Java 패키지](#6-java-패키지)
  - [7. 객체지향의 세 가지 특징](#7-객체지향의-세-가지-특징)
  - [8. 업캐스팅과 다운캐스팅](#8-업캐스팅과-다운캐스팅)
  - [9. 싱글톤 패턴](#9-싱글톤-패턴)
  - [10. 오버로딩과 오버라이딩](#10-오버로딩과-오버라이딩)
  - [11. 추상 클래스와 인터페이스](#11-추상-클래스와-인터페이스)
  - [12. static](#12-static)
  - [13. 트랜잭션](#13-트랜잭션)
- [3부 MVC와 Servlet · Week02~03](#3부-mvc와-servlet--week0203)
  - [14. MVC 모델](#14-mvc-모델)
  - [15. HTTP 메서드와 CRUD](#15-http-메서드와-crud)
  - [16. URL과 파라미터](#16-url과-파라미터)
  - [17. Servlet과 관련 기술](#17-servlet과-관련-기술)
  - [18. Servlet Container와 생명주기](#18-servlet-container와-생명주기)
  - [19. URL Mapping](#19-url-mapping)
  - [20. HttpServletRequest와 Filter](#20-httpservletrequest와-filter)
- [4부 JSP 스코프와 화면 이동 · Week04](#4부-jsp-스코프와-화면-이동--week04)
  - [21. 요청 바디와 JSP 실행 결과](#21-요청-바디와-jsp-실행-결과)
  - [22. JSP 스코프](#22-jsp-스코프)
  - [23. forward와 redirect](#23-forward와-redirect)
  - [24. 로그인 Form·Controller 예시](#24-로그인-formcontroller-예시)
  - [25. Week04 헷갈리는 표현](#25-week04-헷갈리는-표현)
- [5부 서비스 데이터 설계 · Week05](#5부-서비스-데이터-설계--week05)
  - [26. 프론트엔드·백엔드·데이터베이스](#26-프론트엔드백엔드데이터베이스)
  - [27. 이미지 저장 전략](#27-이미지-저장-전략)
- [6부 DB 연동: DTO·DAO·JDBC · Week06](#6부-db-연동-dtodaojdbc--week06)
  - [28. DB 연동 전체 흐름](#28-db-연동-전체-흐름)
  - [29. DTO](#29-dto)
  - [30. 여러 레코드와 컬렉션](#30-여러-레코드와-컬렉션)
  - [31. 회원가입 요청 흐름](#31-회원가입-요청-흐름)
  - [32. DAO](#32-dao)
  - [33. JDBC와 Connector/J](#33-jdbc와-connectorj)
  - [34. 예외 처리](#34-예외-처리)
  - [35. JDBC 4단계](#35-jdbc-4단계)
  - [36. PreparedStatement](#36-preparedstatement)
  - [37. SQL 실행 메서드](#37-sql-실행-메서드)
  - [38. ResultSet](#38-resultset)
  - [39. Controller에서 DAO로 분리](#39-controller에서-dao로-분리)
  - [40. 로그인 구현](#40-로그인-구현)
  - [41. 세션과 메뉴 처리](#41-세션과-메뉴-처리)
  - [42. 과제 요구사항](#42-과제-요구사항)
  - [43. Servlet 프로젝트 구조](#43-servlet-프로젝트-구조)
  - [44. 빌드 도구와 의존성](#44-빌드-도구와-의존성)
- [7부 3계층과 Spring MVC · Week07](#7부-3계층과-spring-mvc--week07)
  - [45. 엔터프라이즈 3계층](#45-엔터프라이즈-3계층)
  - [46. DTO·VO·Entity](#46-dtovoentity)
  - [47. Servlet MVC와 Spring MVC](#47-servlet-mvc와-spring-mvc)
  - [48. Spring MVC 처리 흐름](#48-spring-mvc-처리-흐름)
  - [49. Model과 ModelAndView](#49-model과-modelandview)
  - [50. Spring Framework와 Spring Boot](#50-spring-framework와-spring-boot)
- [8부 Spring Boot 프로젝트 · Week08](#8부-spring-boot-프로젝트--week08)
  - [51. 프로젝트 생성](#51-프로젝트-생성)
  - [52. 프로젝트 폴더 구조](#52-프로젝트-폴더-구조)
  - [53. 설정 파일](#53-설정-파일)
  - [54. 템플릿 엔진](#54-템플릿-엔진)
  - [55. Spring Bean과 계층 어노테이션](#55-spring-bean과-계층-어노테이션)
  - [56. @Controller와 @RestController](#56-controller와-restcontroller)
  - [57. 요청 매핑 어노테이션](#57-요청-매핑-어노테이션)
  - [58. 화면 이동 실습](#58-화면-이동-실습)
- [9부 게시판 글쓰기와 JPA · Week09](#9부-게시판-글쓰기와-jpa--week09)
  - [59. Bootstrap과 CDN](#59-bootstrap과-cdn)
  - [60. 공통 레이아웃 분리](#60-공통-레이아웃-분리)
  - [61. 게시판 컨트롤러와 글쓰기 폼](#61-게시판-컨트롤러와-글쓰기-폼)
  - [62. 폼 데이터 바인딩](#62-폼-데이터-바인딩)
  - [63. DTO와 getter·setter·Lombok](#63-dto와-gettersetterlombok)
  - [64. JPA 개요](#64-jpa-개요)
  - [65. JPA Entity 작성](#65-jpa-entity-작성)
  - [66. 다음 수업과 시험 일정](#66-다음-수업과-시험-일정)
- [10부 IoC·DI와 JPA Repository · Week10](#10부-iocdi와-jpa-repository--week10)
  - [1. 전체 흐름](#1-전체-흐름)
  - [2. @Controller와 @RestController](#2-controller와-restcontroller)
  - [3. 요청 매핑 (GET/POST)](#3-요청-매핑-getpost)
  - [4. DTO 자동 바인딩](#4-dto-자동-바인딩)
  - [5. 스프링 컨테이너 특징](#5-스프링-컨테이너-특징)
  - [6. @Autowired](#6-autowired)
  - [7. JPA 핵심 객체](#7-jpa-핵심-객체)
  - [8. 컨트롤러 구현 (DTO → Entity → save)](#8-컨트롤러-구현-dto--entity--save)
  - [9. H2 콘솔로 확인 (강의 시연)](#9-h2-콘솔로-확인-강의-시연)
  - [10. 파라미터 전달 방식](#10-파라미터-전달-방식)
  - [11. 자바 복습 (인터페이스)](#11-자바-복습-인터페이스)
  - [12. 시험 대비 체크리스트](#12-시험-대비-체크리스트)
- [11부 상세 페이지·검색·Redirect · Week12](#11부-상세-페이지검색redirect--week12)
  - [1. 한눈에 보는 오늘 내용](#1-한눈에-보는-오늘-내용)
  - [2. 파라미터 유형](#2-파라미터-유형)
  - [3. 상세 글 보기 구현](#3-상세-글-보기-구현)
  - [4. 검색 폼](#4-검색-폼)
  - [5. 저장 후 상세 페이지로 이동](#5-저장-후-상세-페이지로-이동)
  - [6. forward와 redirect](#6-forward와-redirect)
  - [7. 수정·삭제와 변경 감지](#7-수정삭제와-변경-감지)
- [12부 필터·인터셉터·AOP·REST · Week13](#12부-필터인터셉터aoprest--week13)
  - [1. 컨테이너 2종](#1-컨테이너-2종)
  - [2. 필터와 인터셉터](#2-필터와-인터셉터)
  - [3. AOP](#3-aop)
  - [4. 서비스 레이어](#4-서비스-레이어)
  - [5. REST 컨트롤러](#5-rest-컨트롤러)
  - [6. 인증과 권한 (다음 주 주제)](#6-인증과-권한-다음-주-주제)
- [13부 실습 프로젝트 구조 · Week07~09](#13부-실습-프로젝트-구조--week0709)
  - [67. 주차별 프로젝트 변화](#67-주차별-프로젝트-변화)
  - [68. articleProjectC 전체 트리](#68-articleprojectc-전체-트리)
- [14부 시험 대비](#14부-시험-대비)
  - [69. 출제 강조 총정리](#69-출제-강조-총정리)
  - [70. 헷갈리는 개념 비교](#70-헷갈리는-개념-비교)
  - [71. 기술 보정 모음](#71-기술-보정-모음)
  - [72. JDBC·Java 핵심 용어](#72-jdbcjava-핵심-용어)
  - [73. 최종 암기 흐름](#73-최종-암기-흐름)
  - [74. 예상 문제](#74-예상-문제)
  - [75. 최종 체크리스트](#75-최종-체크리스트)
  - [76. 한눈에 보는 핵심](#76-한눈에-보는-핵심)
  - [77. Spring 심화 확인 질문 모음](#77-spring-심화-확인-질문-모음)
- [15부 Spring Data JPA 심화 · Spring 심화 Week01](#15부-spring-data-jpa-심화--spring-심화-week01)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용)
  - [2. 연관관계 매핑](#2-연관관계-매핑)
  - [3. 로딩 전략과 N+1 문제](#3-로딩-전략과-n1-문제)
  - [4. 영속성 전이와 고아 객체](#4-영속성-전이와-고아-객체)
  - [5. JPQL과 `@Query`](#5-jpql과-query)
  - [6. JPA Auditing](#6-jpa-auditing)
  - [7. OSIV](#7-osiv)
  - [8. 핵심 정리](#8-핵심-정리)
  - [확인 질문](#확인-질문)
- [16부 Spring Security · Spring 심화 Week02](#16부-spring-security--spring-심화-week02)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-1)
  - [2. Spring Security 구조](#2-spring-security-구조)
  - [3. 인증 흐름](#3-인증-흐름)
  - [4. 인가](#4-인가)
  - [5. 로그인 방식](#5-로그인-방식)
  - [6. CSRF·CORS 설정](#6-csrfcors-설정)
  - [7. 핵심 정리](#7-핵심-정리)
  - [확인 질문](#확인-질문-1)
- [17부 테스트 · Spring 심화 Week03](#17부-테스트--spring-심화-week03)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-2)
  - [2. 테스트가 필요한 이유](#2-테스트가-필요한-이유)
  - [3. JUnit5 기본](#3-junit5-기본)
  - [4. AssertJ](#4-assertj)
  - [5. Mockito로 서비스 단위 테스트](#5-mockito로-서비스-단위-테스트)
  - [6. `@WebMvcTest` + MockMvc](#6-webmvctest--mockmvc)
  - [7. `@DataJpaTest`](#7-datajpatest)
  - [8. `@SpringBootTest`와 테스트 롤백](#8-springboottest와-테스트-롤백)
  - [9. 핵심 정리](#9-핵심-정리)
  - [확인 질문](#확인-질문-2)
- [18부 Spring MVC 심화 · Spring 심화 Week04](#18부-spring-mvc-심화--spring-심화-week04)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-3)
  - [2. 요청 처리 전체 흐름](#2-요청-처리-전체-흐름)
  - [3. 예외 처리 3단계](#3-예외-처리-3단계)
  - [4. 검증 심화](#4-검증-심화)
  - [5. `ResponseEntity` 헤더와 파일 다운로드](#5-responseentity-헤더와-파일-다운로드)
  - [6. 핵심 정리](#6-핵심-정리)
  - [확인 질문](#확인-질문-3)
- [19부 트랜잭션 심화 · Spring 심화 Week05](#19부-트랜잭션-심화--spring-심화-week05)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-4)
  - [2. 물리 트랜잭션과 논리 트랜잭션](#2-물리-트랜잭션과-논리-트랜잭션)
  - [3. 전파 (Propagation)](#3-전파-propagation)
  - [4. 롤백 규칙과 readOnly](#4-롤백-규칙과-readonly)
  - [5. 격리 수준 (Isolation)](#5-격리-수준-isolation)
  - [6. 동시 수정과 락](#6-동시-수정과-락)
  - [7. 핵심 정리](#7-핵심-정리-1)
  - [확인 질문](#확인-질문-4)
- [20부 Spring Core 심화 · Spring 심화 Week06](#20부-spring-core-심화--spring-심화-week06)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-5)
  - [2. ApplicationContext](#2-applicationcontext)
  - [3. Bean 등록 방식 2가지](#3-bean-등록-방식-2가지)
  - [4. 같은 타입의 Bean이 여러 개일 때](#4-같은-타입의-bean이-여러-개일-때)
  - [5. `@Profile`: 환경별 Bean](#5-profile-환경별-bean)
  - [6. Bean 생명주기](#6-bean-생명주기)
  - [7. 핵심 정리](#7-핵심-정리-2)
  - [확인 질문](#확인-질문-5)
- [21부 Spring Boot 심화 · Spring 심화 Week07](#21부-spring-boot-심화--spring-심화-week07)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-6)
  - [2. `@SpringBootApplication`](#2-springbootapplication)
  - [3. 자동 설정 (Auto Configuration)](#3-자동-설정-auto-configuration)
  - [4. starter와 실행 방식](#4-starter와-실행-방식)
  - [5. 설정값 다루기](#5-설정값-다루기)
  - [6. Actuator](#6-actuator)
  - [7. 핵심 정리](#7-핵심-정리-3)
  - [확인 질문](#확인-질문-6)
- [22부 AOP 심화 · Spring 심화 Week08](#22부-aop-심화--spring-심화-week08)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-7)
  - [2. AOP 용어](#2-aop-용어)
  - [3. Advice 5종](#3-advice-5종)
  - [4. 포인트컷 표현식](#4-포인트컷-표현식)
  - [5. 커스텀 어노테이션으로 적용](#5-커스텀-어노테이션으로-적용)
  - [6. Aspect 순서와 한계](#6-aspect-순서와-한계)
  - [7. 실무에서 쓰는 곳](#7-실무에서-쓰는-곳)
  - [8. 핵심 정리](#8-핵심-정리-1)
  - [확인 질문](#확인-질문-7)
- [23부 Spring 부가 기능 · Spring 심화 Week09](#23부-spring-부가-기능--spring-심화-week09)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-8)
  - [2. 스케줄링 `@Scheduled`](#2-스케줄링-scheduled)
  - [3. 비동기 `@Async`](#3-비동기-async)
  - [4. 이벤트](#4-이벤트)
  - [5. 캐시](#5-캐시)
  - [6. 외부 API 호출 `RestClient`](#6-외부-api-호출-restclient)
  - [7. 핵심 정리](#7-핵심-정리-4)
  - [확인 질문](#확인-질문-8)

- [24부 페이징·정렬 · Spring 심화 Week10](#24부-페이징정렬--spring-심화-week10)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-9)
  - [2. 페이징 기본 타입](#2-페이징-기본-타입)
  - [3. 컨트롤러에서 받기](#3-컨트롤러에서-받기)
  - [4. Mustache로 페이지 번호 표시](#4-mustache로-페이지-번호-표시)
  - [5. `Page`와 `Slice`](#5-page와-slice)
  - [6. 성능 주의점](#6-성능-주의점)
  - [7. 핵심 정리](#7-핵심-정리-5)
  - [확인 질문](#확인-질문-9)
- [25부 동적 쿼리 · Spring 심화 Week11](#25부-동적-쿼리--spring-심화-week11)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-10)
  - [2. 왜 동적 쿼리가 필요한가](#2-왜-동적-쿼리가-필요한가)
  - [3. Specification](#3-specification)
  - [4. QueryDSL](#4-querydsl)
  - [5. 방식 비교](#5-방식-비교)
  - [6. 핵심 정리](#6-핵심-정리-1)
  - [확인 질문](#확인-질문-10)
- [26부 로깅 · Spring 심화 Week12](#26부-로깅--spring-심화-week12)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-11)
  - [2. 왜 `System.out.println` 대신 로그인가](#2-왜-systemoutprintln-대신-로그인가)
  - [3. SLF4J와 Logback](#3-slf4j와-logback)
  - [4. 로그 레벨](#4-로그-레벨)
  - [5. 로그 작성법](#5-로그-작성법)
  - [6. 파일 로그와 롤링](#6-파일-로그와-롤링)
  - [7. MDC로 요청 추적](#7-mdc로-요청-추적)
  - [8. 핵심 정리](#8-핵심-정리-2)
  - [확인 질문](#확인-질문-11)
- [27부 API 문서화 · Spring 심화 Week13](#27부-api-문서화--spring-심화-week13)
  - [1. 한눈에 보는 내용](#1-한눈에-보는-내용-12)
  - [2. API 문서가 필요한 이유](#2-api-문서가-필요한-이유)
  - [3. 설정과 기본 동작](#3-설정과-기본-동작)
  - [4. 설명 추가하기](#4-설명-추가하기)
  - [5. 실무 설정](#5-실무-설정)
  - [6. 다른 방식과 비교](#6-다른-방식과-비교)
  - [7. 핵심 정리](#7-핵심-정리-6)
  - [확인 질문](#확인-질문-12)
---

## 학습 로드맵

### 0. 학습 순서와 주제 연결

#### 0.1 한 줄 흐름

```text
웹 요청·응답(HTTP) → Java 객체지향 → MVC·Servlet → JSP 스코프·화면 이동
→ 서비스 데이터 설계 → JDBC·DTO·DAO → 3계층·Spring MVC → Spring Boot 프로젝트
→ Mustache 레이아웃·게시판 폼·JPA Entity → IoC·DI·Repository로 DB 저장
→ 상세 페이지·검색·redirect → 필터·인터셉터·AOP·서비스 레이어·REST
```

```mermaid
flowchart TD
    W1[Week01<br/>웹 동작 원리·HTTP] --> W2[Week02<br/>Java 객체지향·MVC]
    W2 --> W3[Week03<br/>Servlet·URL Mapping]
    W3 --> W4[Week04<br/>JSP 스코프·forward·redirect]
    W4 --> W5[Week05<br/>프론트·백엔드·DB 책임과 이미지 저장]
    W5 --> W6[Week06<br/>DTO·DAO·JDBC·빌드 도구]
    W6 --> W7[Week07<br/>3계층·Spring MVC 이론]
    W7 --> W8[Week08<br/>Spring Boot 프로젝트 생성·첫 화면]
    W8 --> W9[Week09<br/>레이아웃·게시판 폼·JPA Entity]
    W9 --> W10[Week10<br/>IoC·DI·Repository·DB 저장]
    W10 --> W11[Week11<br/>중간고사]
    W11 --> W12[Week12<br/>상세 페이지·검색·redirect]
    W12 --> W13[Week13<br/>필터·인터셉터·AOP·서비스 레이어·REST]
```

#### 0.2 주차별 학습 목표와 연결

| 주차 | 핵심 주제 | 이 주차에서 답할 질문 | 다음 주차와의 연결 |
| --- | --- | --- | --- |
| Week01 | 웹 프로그램, HTTP 메시지, 상태 코드 | 브라우저와 서버는 무엇을 주고받는가 | 요청을 처리할 Java 코드 필요 |
| Week02 | 클래스·객체, 상속·다형성·캡슐화, 오버로딩·오버라이딩, MVC | 서버 코드를 어떤 구조로 나누는가 | MVC의 Controller를 Servlet으로 구현 |
| Week03 | Servlet, Container, 생명주기, URL Mapping, Filter | 요청 URL이 어떻게 Java 메서드에 도착하는가 | 처리 결과를 화면에 넘기는 방법 필요 |
| Week04 | request 정보, JSP 4개 영역, forward·redirect | 처리 결과를 어디에 저장하고 어떻게 화면을 바꾸는가 | 영구 저장은 DB가 담당 |
| Week05 | 프론트·백엔드·DB 책임, 이미지 저장 전략 | 데이터는 어느 계층이 저장·보호하는가 | 백엔드에서 DB에 접근하는 코드 필요 |
| Week06 | DTO, DAO, JDBC 4단계, PreparedStatement, ResultSet, Maven·Gradle | Java 코드가 DB에 어떻게 저장·조회하는가 | 반복 코드를 프레임워크가 대신 처리 |
| Week07 | 엔터프라이즈 3계층, Servlet MVC와 Spring MVC, Gradle | Spring은 요청을 어떤 순서로 처리하는가 | 실제 Spring Boot 프로젝트 생성 |
| Week08 | Spring Initializr, 폴더 구조, 설정 파일, Bean, `@GetMapping`, Mustache | Spring Boot에서 첫 화면을 어떻게 띄우는가 | 공통 레이아웃과 게시판 기능 확장 |
| Week09 | Bootstrap, Mustache Partial, 글쓰기 폼, DTO 바인딩, JPA Entity | 폼 데이터를 받아 DB 저장을 어떻게 준비하는가 | Repository로 실제 DB 저장 (Week10) |
| Week10 | IoC·DI, `@Autowired`, Entity·Lombok, Repository, H2 콘솔 | 폼 데이터가 DTO → Entity → Repository를 거쳐 어떻게 DB에 저장되는가 | 저장한 글을 조회·이동하는 화면 필요 (Week12) |
| Week12 | 쿼리 스트링·패스 베리어블, 상세 글 보기, 검색 폼, 저장 후 redirect | 저장한 데이터를 id로 찾아 화면에 어떻게 보여 주는가 | 공통 처리와 계층 분리 필요 (Week13) |
| Week13 | 필터·인터셉터, AOP, 트랜잭션, 서비스 레이어, REST 컨트롤러 | 여러 요청에 공통 작업을 어떻게 끼워 넣고 계층을 나누는가 | 인증과 권한, 기말 프로젝트 |

#### 0.3 같은 개념이 기술만 바뀌어 반복되는 구조

| 역할 | Servlet·JSP (Week03~06) | Spring Boot (Week07~13) |
| --- | --- | --- |
| 요청 접수 | Servlet Container의 URL Mapping | `DispatcherServlet` + `HandlerMapping` |
| URL 연결 | `@WebServlet("/login.do")` | `@GetMapping("/")`, `@PostMapping("/article/new")` |
| 파라미터 수신 | `request.getParameter("id")` | 매개변수 DTO 자동 바인딩 |
| 데이터 운반 | `UsersDTO` | `ArticleDTO`, `ArticleEntity` |
| DB 접근 | `UsersDAO` + JDBC 4단계 | Repository (JPA) |
| 화면 | JSP | Mustache |
| 공통 화면 포함 | `<%@ include %>` | `{{>layouts/header}}` |
| 화면 이동 | `forward()`, `sendRedirect()` | 뷰 이름 반환, `"redirect:/"` |
| 라이브러리 | JAR 직접 복사 (`WEB-INF/lib`) | `build.gradle` 의존성 선언 |

#### 0.4 중복 주제의 통합 위치

| 주제 | 등장 주차 | 통합 위치 |
| --- | --- | --- |
| HTTP 메시지 구조·시작줄 | Week01, 04, 08, 09 | 2장 |
| 상태 코드 | Week01, 08, 09 | 3장 |
| 추상 클래스·인터페이스 | Week08, 09 | 11장 |
| MVC 모델 | Week02, 06, 07 | 14장 |
| HTTP 메서드·CRUD·GET 발생 상황 | Week02, 03, 08, 09 | 15장 |
| URL·URI·파라미터 | Week03, 08, 09 | 16장 |
| forward·redirect | Week04, 08, 09 | 23장 |
| DTO | Week06, 07, 09 | 29장, 46장 |
| 빌드 도구·의존성 | Week02, 06, 07, 09 | 44장 |
| 3계층·DataSource | Week07, 08 | 45장 |
| Spring MVC 처리 흐름·ViewResolver | Week07, 08, 09 | 48장 |
| Bean·계층 어노테이션 | Week08, 09 | 55장 |
| `@Controller`·`@RestController` | Week07, 08, 09 | 56장 |

#### 0.5 Spring 심화 학습 순서 (15~27부)

```mermaid
flowchart LR
    A[JPA 심화] --> B[Security] --> C[테스트] --> D[MVC 심화] --> E[트랜잭션 심화]
    E --> F[Core 심화] --> G[Boot 심화] --> H[AOP 심화] --> I[부가 기능]
    I --> J[페이징] --> K[동적 쿼리] --> L[로깅] --> M[API 문서화]
```

| 순서 | 주제 | 이어지는 수업 주차 |
| --- | --- | --- |
| 15부 | 연관관계, N+1, fetch join, JPQL, Auditing, OSIV | Week09·10 |
| 16부 | 필터 체인, 인증·인가, 세션·JWT·OAuth2, CSRF·CORS | Week06·13 |
| 17부 | JUnit5, Mockito, MockMvc, `@DataJpaTest`, `@SpringBootTest` | Week10·13 |
| 18부 | ArgumentResolver, MessageConverter, 전역 예외 처리, 검증 심화 | Week07·09·13 |
| 19부 | 전파, 롤백 규칙, 격리 수준, 낙관적·비관적 락 | Week13 |
| 20부 | ApplicationContext, 여러 Bean 주입, `@Profile`, 생명주기 | Week07·10 |
| 21부 | 자동 설정, starter, `@ConfigurationProperties`, Actuator | Week08 |
| 22부 | Advice 종류, 포인트컷, 커스텀 어노테이션, 프록시 한계 | Week13 |
| 23부 | 스케줄링, 비동기, 이벤트, 캐시, `RestClient` | Week13 |
| 24부 | `Pageable`, `Page`·`Slice`, Mustache 페이지 번호, count·offset 성능 | Week10·12 |
| 25부 | Specification, QueryDSL, 검색 조건 조합 | Week12 |
| 26부 | SLF4J·Logback 레벨, SQL 로그, 파일 롤링, MDC 요청 ID | Week08·13 |
| 27부 | springdoc-openapi, Swagger UI, 설명 어노테이션, JWT 인증 버튼 | Week13 |

---

## 1부 웹 동작 원리 · Week01

### 1. 웹 프로그램 구조

```mermaid
flowchart TD
    A[웹 통신]

    A --> B[HTTP]
    B --> B1[HTTP Request]
    B --> B2[HTTP Response]

    A --> C[HTTP 메서드]
    C --> C1[GET: 조회]
    C --> C2[POST: 생성과 전송]
    C --> C3[PUT과 PATCH: 수정]
    C --> C4[DELETE: 삭제]

    A --> D[URL]
    D --> D1[Scheme]
    D --> D2[Host]
    D --> D3[Path]
    D --> D4[Query Parameter]

    A --> E[HTTP 상태 코드]
    E --> E1[200: 성공]
    E --> E2[302: 다른 주소로 이동]
    E --> E3[400번대: 요청 문제]
    E --> E4[500번대: 서버 문제]
```

#### 1.1 클라이언트·서버 요청/응답

**웹 프로그램**: 클라이언트가 서버에 요청을 보내고 서버가 처리 결과를 응답하는 구조

> **쉬운 정의:** 웹 프로그램은 브라우저가 서버에 일을 부탁하면 서버가 처리 결과를 돌려주는 프로그램입니다.

```text
사용자
  ↓
클라이언트(브라우저)
  ↓ HTTP Request
서버
  ↓
Servlet
  ↔ Database
  ↓ HTTP Response
클라이언트 화면 표시
```

##### 1.1.1 클라이언트 역할

- 사용자의 입력 수집
- 서버에 HTTP 요청 전송
- 서버의 응답을 화면에 표시

##### 1.1.2 서버 역할

- 요청과 입력값 검증
- 로그인과 사용자 권한 확인
- 서비스 기능 실행
- 데이터베이스 조회 또는 수정
- 처리 결과 반환
- 중요 데이터와 시스템 보호

#### 무상태(stateless)

> **쉬운 정의:** HTTP는 바로 앞의 요청을 기억하지 못함

- **무상태(stateless)**: 각 요청을 서로 독립적으로 처리하는 HTTP의 성질
- 로그인 요청이 성공해도 다음 요청만으로는 보낸 사람을 알 수 없음
- 해결: 세션·쿠키·토큰으로 사용자 구분 (Week04 세션, Week13 JWT)

```text
POST /login                        → 로그인 성공
GET  /mypage                       → 서버는 보낸 사람을 모름
GET  /mypage  (Cookie: JSESSIONID) → 쿠키의 세션 ID로 사용자 확인
```

#### 요청이 서버에 도착하는 과정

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

### 2. HTTP 메시지

#### 2.1 HTTP

**HTTP(Hypertext Transfer Protocol)**: 브라우저와 서버가 요청과 응답을 주고받기 위한 통신 규칙

> **쉬운 정의:** HTTP는 브라우저와 서버가 서로 알아들을 수 있도록 정한 대화 규칙입니다.

**아주 간단한 예시**

```http
GET /members/1 HTTP/1.1
Host: example.com
```

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant S as 서버
    B->>S: HTTP Request
    S-->>B: HTTP Response
```

#### 2.2 HTTP 메시지와 HTTP 메서드

**HTTP 메시지**: 클라이언트와 서버가 주고받는 요청 또는 응답 데이터 전체

> **쉬운 정의:** HTTP 메시지는 브라우저와 서버가 주고받는 편지 한 통 전체라고 생각하면 됩니다.

**HTTP 메서드**: 서버에 요청할 동작의 종류를 나타내는 시작줄의 항목

> **쉬운 정의:** HTTP 메서드는 서버에 조회·등록·수정·삭제 중 어떤 일을 원하는지 알려주는 표시입니다.

```text
HTTP 메시지 = 봉투 전체
HTTP 메서드 = 봉투 앞면의 용건
```

HTTP 요청 예시

```http
POST /myapp/login.do HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded
Content-Length: 21

id=hong&password=1234
```

요청 메시지 구조

```text
시작줄: 요청 메서드 + 경로 + HTTP 버전
헤더: 요청의 부가 정보
빈 줄: 헤더와 바디의 경계
바디: 서버로 보낼 데이터
```

일반화한 요청 구성

```text
HTTP 요청
├── Method : GET, POST, PUT, PATCH, DELETE
├── URL    : /members
├── Header : 요청 부가 정보
└── Body   : 서버로 전달할 데이터
```

HTTP 응답 구성

```text
HTTP 응답
├── Status Code : 200, 404, 500
├── Header      : 응답 부가 정보
└── Body        : HTML, JSON 등의 결과
```

응답 예시

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8

<!doctype html>
<html>
<body>로그인 성공</body>
</html>
```

JSON 응답 예시

```json
{
  "success": true,
  "message": "로그인 성공"
}
```

#### 2.3 요청과 응답의 시작줄 비교

| 구분 | 요청 시작줄 | 응답 시작줄 |
| --- | --- | --- |
| 예시 | `GET /intro HTTP/1.1` | `HTTP/1.1 200 OK` |
| 첫 항목 | HTTP 메서드 | HTTP 버전 |
| 둘째 항목 | 요청 대상(경로) | 상태 코드 |
| 셋째 항목 | HTTP 버전 | 이유 문구 |
| HTTP 메서드 | 포함 | **없음** |

- 요청 메시지의 시작줄에는 HTTP 메서드 정보가 담겨 백엔드로 전달
- 응답 메시지에는 HTTP 메서드가 필요 없고 대신 **상태 코드(status)**가 핵심
- 클라이언트(브라우저·React)가 응답에서 가장 먼저 받는 부분이 시작줄 → 상태 코드로 처리 결과 판단

```text
HTTP 메시지 구성
1. 시작줄 (Start Line)
2. 헤더 (Headers)      : Host, Content-Type 등 부가 정보
3. 빈 줄              : 헤더와 바디 구분
4. 바디 (Body)        : HTML, JSON, 폼 데이터. 없을 수도 있음
```

> 기술 보정: 강의 중 "응답 시작줄에 클라이언트 URL 주소가 들어간다"는 설명은 부정확. HTTP/1.1 응답 시작줄은 HTTP 버전·상태 코드·이유 문구로 구성되며, redirect 대상 주소는 `Location` 헤더에 포함

#### 주요 HTTP 헤더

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

#### HTTPS

> **쉬운 정의:** 주고받는 내용을 암호로 바꿔서, 중간에서 가로채도 읽을 수 없게 만든 HTTP

- **HTTPS**: HTTP 통신을 TLS로 암호화한 방식
- 위 요청처럼 비밀번호가 본문에 그대로 담겨 전송 → HTTP에서는 중간 경로에서 내용이 그대로 노출
- 로그인·개인정보를 다루는 서비스에서는 필수

### 3. HTTP 상태 코드

#### 3.1 범위별 의미

> **쉬운 정의:** HTTP 상태 코드는 서버가 요청을 처리한 결과를 숫자로 알려주는 표시입니다. 예를 들어 `200`은 성공, `404`는 찾을 수 없음, `500`은 서버 오류입니다.

| 범위 | 의미 | 대표 코드 |
| --- | --- | --- |
| `1xx` | 정보성 응답 | `100 Continue` |
| `2xx` | 성공 | `200 OK`, `201 Created` |
| `3xx` | 리다이렉션 | `301 Moved Permanently`, `302 Found`, `307`, `308` |
| `4xx` | 클라이언트 측 요청 오류 | `400`, `401`, `403`, `404` |
| `5xx` | 서버 측 오류 | `500`, `503` |

#### 3.2 주요 코드

| 코드 | 의미 | 대표 상황 |
| --- | --- | --- |
| `200` | 요청 성공 | 화면·데이터 정상 응답 |
| `201` | 생성 성공 | REST API에서 새 자원 생성 |
| `302` | 다른 URL로 임시 이동 | redirect 응답 |
| `400` | 잘못된 요청 | 필수 값 누락, 형식 오류 |
| `401` | 인증 실패 | 로그인 필요 |
| `403` | 권한 없음 | 로그인했지만 접근 권한 부족 |
| `404` | 요청 자원 없음 | 없는 주소 요청 |
| `500` | 서버 내부 오류 | 서버 코드 예외 |

#### 3.3 클라이언트의 해석 (Week09)

- `200`: 요청한 처리가 성공
- `404`: 요청 실패. 클라이언트가 없는 주소를 요청한 경우
- `500`: 서버 문제로 요청한 처리를 수행하지 못함
- `302`: redirect 응답. 응답에 적힌 주소로 즉시 재요청

> 시험 핵심: `200` 성공 / `302` 리다이렉트 / `404` 자원 없음 / `500` 서버 오류
>
> 모든 `4xx`가 단순히 사용자의 잘못이라는 뜻은 아님. 요청 형식·인증·권한·자원 상태 등 요청 쪽 문제를 의미

#### 추가 상태 코드

| 코드 | 의미 | 사용 예 |
|---|---|---|
| `204` | 성공, 응답 본문 없음 | 삭제 |
| `409` | 충돌 | 이미 있는 아이디로 가입 |

### 4. 로그인 요청 예시

#### 4.1 로그인 HTTP 요청 예시

```http
POST /login
Content-Type: application/x-www-form-urlencoded

username=admin&password=1234
```

```text
1. 아이디와 비밀번호 입력
2. POST /login 요청
3. Servlet Container에서 LoginServlet 선택
4. LoginServlet에서 입력값 확인
5. DB에서 사용자 정보 조회
6. 로그인 성공 시 Session 생성
7. 메인 화면 또는 처리 결과 반환
```

간단한 로그인 Servlet 예시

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

        // 학습용 고정 조건
        // 실제 서비스에서는 DB 조회와 Password Hash 검증 필요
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

#### 로그인 예제의 한계

흐름 설명용 코드라서 실제 서비스와 다른 부분 존재

- **null 위험**: 파라미터가 없으면 `getParameter()`가 `null` 반환 → `username.equals(...)`에서 `NullPointerException`
  - 해결: 상수를 앞에 두는 `"admin".equals(username)` 방식 또는 null 검사
- **비밀번호 평문 비교**: 실제로는 BCrypt로 해시한 값과 비교 (Week06)
- **세션 고정**: 로그인 성공 직후 세션 ID 재발급 필요 (Week04)

```java
// 파라미터가 null이어도 예외 없이 false
boolean loginSuccess = "admin".equals(username) && "1234".equals(password);
```

#### 폼 방식과 API 방식의 응답 차이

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

---

## 2부 Java 기초 · Week02

### 5. 클래스와 객체

#### 5.1 클래스와 객체

> **쉬운 정의:** 클래스는 객체를 만들기 위한 설계도이고, 객체는 그 설계도로 실제 만들어 메모리에서 사용하는 대상입니다.

**아주 간단한 예시**

```java
class Person {
    String name;
}

Person person = new Person(); // Person 객체 생성
person.name = "홍길동";
```

```text
클래스 = 객체 생성을 위한 설계도
객체   = 클래스를 기반으로 실제 생성한 대상
객체   = 필드 + 메서드
```

클래스 예시

```java
class Person {

    String name;
    int age;

    void eat() {
    }
}
```

```mermaid
classDiagram
    class Person {
        String name
        int age
        void eat()
    }
```

```text
Person 클래스
├── 필드
│   ├── String name
│   └── int age
└── 메서드
    └── void eat()
```

객체 생성

```java
Person p1 = new Person();
Person p2 = new Person();
```

```text
Person       = 클래스이자 참조 변수의 타입
p1, p2       = 참조 변수
new Person() = 객체 생성 표현식
```

```mermaid
flowchart LR
    C[Person 클래스<br/>설계도]
    V1[p1<br/>참조 변수]
    V2[p2<br/>참조 변수]
    O1[Person 객체 1<br/>name·age·eat]
    O2[Person 객체 2<br/>name·age·eat]

    C -->|new| O1
    C -->|new| O2
    V1 -->|참조| O1
    V2 -->|참조| O2
```

- `p1`과 `p2`: 서로 다른 객체를 참조
- 같은 클래스에서 여러 객체 생성 가능

#### 컬렉션과 제네릭

> **쉬운 정의:** 컬렉션은 여러 객체를 담는 상자, 제네릭은 그 상자에 담을 타입을 `<>`로 정해 두는 문법

- **컬렉션(Collection)**: 여러 객체를 저장·조회하는 Java 표준 자료구조 모음
- **제네릭(Generic)**: 클래스나 메서드가 다룰 타입을 사용하는 시점에 지정하는 문법. 잘못된 타입을 컴파일 단계에서 차단

| 종류 | 특징 | 대표 구현체 | 예 |
|---|---|---|---|
| `List` | 순서 있음, 중복 허용 | `ArrayList` | 게시글 목록 |
| `Set` | 순서 없음, 중복 불가 | `HashSet` | 태그 목록 |
| `Map` | 키-값 쌍, 키 중복 불가 | `HashMap` | 아이디 → 회원 정보 |

**아주 간단한 핵심 예시**

```java
List<String> names = new ArrayList<>();
names.add("kim");
names.add(1);                  // 컴파일 오류: String만 저장 가능

Map<String, Integer> scores = new HashMap<>();
scores.put("kim", 90);
int score = scores.get("kim"); // 형 변환 없이 바로 사용
```

- Week06의 `ArrayList<UsersDTO>`, Week10의 `CrudRepository<ArticleEntity, Long>`도 같은 제네릭 문법

### 6. Java 패키지

#### 6.1 Java Package

**Package**: 관련 클래스와 Interface를 묶어 관리하는 이름 공간

> **쉬운 정의:** Package는 관련 있는 Java 파일을 한곳에 묶고 같은 이름의 클래스가 충돌하지 않게 구분하는 폴더 같은 이름입니다.

```java
package controller;

public class LoginServlet {
}
```

```text
controller
└── LoginServlet
```

Controller Package 이름 예시

```java
package controller;
```

```java
package com.example.controller;
```

Java 기본 Package 예시

```java
java.lang   // String, System, Math
java.io     // 파일 입출력
java.util   // List, Map, Scanner
java.sql    // 데이터베이스 연결
```

- `INSERT`, `SELECT`, `UPDATE`, `DELETE`: Package가 아닌 SQL 명령어
- `java.sql`: `Connection`, `Statement`, `PreparedStatement`, `ResultSet` 등의 JDBC 타입 제공

### 7. 객체지향의 세 가지 특징

#### 7.1 객체지향의 세 가지 특징

```text
상속   = 기존 클래스의 기능을 물려받는 구조
다형성 = 같은 타입·호출이 실제 객체에 따라 다르게 동작하는 특징
캡슐화 = 데이터와 기능을 묶고 외부의 직접 접근을 제한하는 특징
```

##### 7.1.1 상속

**상속(Inheritance)**: 기존 클래스의 필드와 메서드를 새로운 클래스에서 물려받는 구조

> **쉬운 정의:** 상속은 기존 클래스의 공통 기능을 새 클래스가 이어받아 다시 작성하지 않고 사용하는 방법입니다.

**아주 간단한 예시**

```java
class Person {
    void eat() { }
}

class Student extends Person { }

Student student = new Student();
student.eat(); // Person의 메서드 사용
```

```java
class Person {

    String name;
    int age;

    void eat() {
    }
}

class Student extends Person {

    String sn;
}
```

```mermaid
classDiagram
    direction TB

    class Person {
        String name
        int age
        void eat()
    }

    class Student {
        String sn
    }

    Person <|-- Student : extends
```

```text
Person
├── String name
├── int age
└── void eat()
        △
        │ extends
        │
Student
└── String sn
```

- `Person`: 부모 클래스
- `Student`: 자식 클래스
- `extends`: 상속 키워드
- `Student` 객체에서 `name`, `age`, `eat()`, `sn` 사용 가능

##### 7.1.2 다형성

**다형성(Polymorphism)**: 부모 타입 하나로 여러 자식 객체를 참조하고, 실제 객체에 따라 오버라이딩된 동작을 실행하는 특징

> **쉬운 정의:** 다형성은 같은 타입과 같은 호출을 사용해도 실제로 연결된 객체에 따라 다른 동작이 실행되는 성질입니다.

**아주 간단한 예시**

```java
Animal animal = new Dog();
animal.sound(); // Dog의 sound() 실행
```

```java
class Animal {

    void sound() {
        System.out.println("동물 소리");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("멍멍");
    }
}

class Cat extends Animal {

    @Override
    void sound() {
        System.out.println("야옹");
    }
}
```

```java
Animal animal1 = new Dog();
Animal animal2 = new Cat();

animal1.sound(); // 멍멍
animal2.sound(); // 야옹
```

```mermaid
flowchart TD
    A1[Animal 타입] -->|참조| D[Dog 객체]
    A2[Animal 타입] -->|참조| C[Cat 객체]
    D -->|오버라이딩 메서드| DS[sound → 멍멍]
    C -->|오버라이딩 메서드| CS[sound → 야옹]
```

다형성과 관련된 형변환

```text
다형성
├── 부모 타입으로 여러 자식 객체 참조
├── 실제 객체에 따른 오버라이딩 메서드 실행
└── 상속 관계의 형변환
    ├── 업캐스팅
    └── 다운캐스팅
```

##### 7.1.3 캡슐화

**캡슐화(Encapsulation)**: 객체의 내부 데이터를 숨기고 공개 메서드를 통해 접근을 제어하는 방식

> **쉬운 정의:** 캡슐화는 객체의 값을 함부로 바꾸지 못하게 숨기고 허용된 메서드로만 읽거나 변경하게 만드는 방식입니다.

**아주 간단한 예시**

```java
class Person {
    private String name;

    void setName(String name) {
        this.name = name;
    }
}
```

```java
class Person {

    private String name;
    private int age;

    public void setName(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```

```text
private = 외부 직접 접근 제한
getter  = 값 조회
setter  = 값 변경
```

```mermaid
flowchart LR
    A[외부 코드] -->|setter·값 변경| B[Person 객체]
    B -->|getter·값 반환| A
    A -.->|직접 접근 불가| C[private 필드]
    B -->|내부 관리| C
```

### 8. 업캐스팅과 다운캐스팅

#### 8.1 업캐스팅과 다운캐스팅

예제 구조

```java
class Person {

    String name;
    int age;

    void eat() {
    }
}

class Student extends Person {

    String sn;
}
```

##### 8.1.1 업캐스팅

**업캐스팅(Upcasting)**: 자식 객체를 부모 타입 변수로 참조하는 형변환

> **쉬운 정의:** 업캐스팅은 자식 객체를 더 넓은 부모 타입으로 바라보는 것입니다.

**아주 간단한 예시**

```java
Person person = new Student(); // Student를 Person 타입으로 참조
```

```java
Person s1 = new Student();
```

```text
참조 변수 타입 = Person
실제 객체       = Student
```

- 자동 형변환으로 `(Person)` 생략 가능
- 참조 변수 타입인 `Person`에 선언된 멤버까지 접근 가능
- 실제 객체의 `Student.sn`에는 `s1`을 통한 직접 접근 불가

```java
s1.name = "홍길동";
s1.age = 10;
s1.eat();

// 컴파일 오류
// s1.sn = "12345";
```

##### 8.1.2 다운캐스팅

**다운캐스팅(Downcasting)**: 부모 타입 참조를 자식 타입으로 명시적으로 변환하는 형변환

> **쉬운 정의:** 다운캐스팅은 부모 타입으로 보고 있던 객체를 다시 구체적인 자식 타입으로 바꾸는 것입니다.

**아주 간단한 예시**

```java
Person person = new Student();
Student student = (Student) person;
```

```java
Student s2 = (Student) s1;

s2.name = "홍길동";
s2.age = 10;
s2.eat();
s2.sn = "12345";
```

- 자동 변환 불가
- `(Student)`와 같은 명시적 형변환 필요
- 부모 타입이 항상 특정 자식 객체를 가리킨다는 보장이 없기 때문

컴파일 오류 예시

```java
Person s1 = new Student();

// 명시적 형변환 부재
Student s2 = s1;
```

상속·참조 구조

```mermaid
flowchart LR
    S1[s1<br/>Person 타입]
    S2[s2<br/>Student 타입]
    OBJ[Student 객체]

    S1 -->|업캐스팅 참조| OBJ
    S2 -->|다운캐스팅 후 참조| OBJ
    OBJ --> NAME[String name]
    OBJ --> AGE[int age]
    OBJ --> EAT[void eat]
    OBJ --> SN[String sn]
```

접근 범위

```mermaid
flowchart LR
    S1[s1<br/>Person 타입] -->|접근 가능| P[name·age·eat]
    S1 -.->|접근 불가| SN1[sn]
    S2[s2<br/>Student 타입] -->|접근 가능| ALL[name·age·eat·sn]
```

안전한 다운캐스팅

```java
Person person = new Student();

if (person instanceof Student) {
    Student student = (Student) person;
    student.sn = "12345";
}
```

실제 객체가 다른 경우의 실행 오류

```java
Person person = new Person();
Student student = (Student) person; // ClassCastException
```

### 9. 싱글톤 패턴

#### 9.1 Singleton Pattern

**Singleton**: 특정 클래스의 객체를 하나만 생성해 공동으로 사용하는 Pattern

> **쉬운 정의:** Singleton은 프로그램에서 객체를 딱 하나만 만들어 여러 곳이 함께 사용하도록 하는 방식입니다.

**아주 간단한 예시**

```java
Singleton a = Singleton.getInstance();
Singleton b = Singleton.getInstance();

System.out.println(a == b); // true
```

일반 클래스의 서로 다른 객체

```java
Person p1 = new Person();
Person p2 = new Person();

System.out.println(p1 == p2); // false
```

Singleton 클래스

```java
public class Singleton {

    private static final Singleton instance =
        new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return instance;
    }
}
```

사용 예시

```java
Singleton s1 = Singleton.getInstance();
Singleton s2 = Singleton.getInstance();

System.out.println(s1 == s2); // true
```

```mermaid
flowchart TD
    C[Singleton 클래스] -->|클래스 내부에서 한 번 생성| O[Singleton 객체 한 개]
    S1[s1] -->|참조| O
    S2[s2] -->|참조| O
    N[외부 new] -.->|private 생성자로 차단| C
```

구성 요소

```java
private static final Singleton instance =
    new Singleton();
```

- `static`: 클래스에 한 개 존재
- `final`: 다른 객체로 참조 변경 불가
- `private`: 외부 직접 접근 제한

```java
private Singleton() {
}
```

- 외부의 `new Singleton()` 차단

```java
public static Singleton getInstance() {
    return instance;
}
```

- 객체 생성 없이 호출 가능한 메서드
- 유일한 객체 반환

Servlet과 Singleton Pattern의 차이

- Servlet: Container가 일반적으로 등록당 한 인스턴스를 생성하고 관리
- Singleton Pattern: 개발자가 생성자와 `static` 멤버로 단일 객체 생성 규칙 구현
- 둘 다 객체 공유의 외형은 비슷하지만 생성·관리 주체와 구현 방식에서 차이

### 10. 오버로딩과 오버라이딩

#### 10.1 메서드 오버로딩

**오버로딩(Overloading)**: 같은 클래스 또는 상속 관계에서 같은 이름의 메서드를 서로 다른 매개변수 목록으로 여러 개 선언하는 기능

> **쉬운 정의:** 오버로딩은 같은 이름의 메서드를 입력값의 개수나 타입만 다르게 여러 개 만드는 것입니다.

**아주 간단한 예시**

```java
void print(String text) { }
void print(String text, int count) { }
```

구분 조건

```text
1. 매개변수 개수
2. 매개변수 타입
3. 매개변수 타입의 순서
```

판단 기준에서 제외되는 항목

- 반환 타입
- 매개변수 이름

가능한 선언

```java
class Person {

    void eat() {
    }

    void eat(int amount) {
    }

    void eat(int amount, int time) {
    }

    void eat(float amount, int time) {
    }

    void eat(int amount, float time) {
    }
}
```

```mermaid
flowchart TD
    E[eat] -->|매개변수 개수| E1[eat int]
    E -->|매개변수 개수| E2[eat int·int]
    E2 -->|매개변수 타입| E3[eat float·int]
    E3 -->|타입 순서| E4[eat int·float]
```

반환 타입만 다른 경우

```java
void eat() {
}

int eat() { // 컴파일 오류
    return 10;
}
```

두 메서드의 Signature

```text
eat()
eat()
```

매개변수 이름만 다른 경우

```java
void eat(int a, int b) {
}

void eat(int b, int a) { // 컴파일 오류
}
```

두 메서드의 Signature

```text
eat(int, int)
eat(int, int)
```

| 메서드 조합 | 가능 여부 | 이유 |
| --- | --- | --- |
| `eat()` | 가능 | 기본 메서드 |
| `eat(int)` | 가능 | 매개변수 개수 차이 |
| `eat(int, int)` | 가능 | 매개변수 개수 차이 |
| `eat(float, int)` | 가능 | 매개변수 타입 차이 |
| `eat(int, float)` | 가능 | 타입 순서 차이 |
| `void eat()`·`int eat()` | 불가능 | 반환 타입만 차이 |
| `eat(int a, int b)`·`eat(int b, int a)` | 불가능 | 매개변수 이름만 차이 |

#### 10.2 메서드 오버라이딩

**오버라이딩(Overriding)**: 부모 클래스에서 상속받은 메서드를 자식 클래스의 목적에 맞게 다시 정의하는 기능

> **쉬운 정의:** 오버라이딩은 부모에게 물려받은 메서드의 동작을 자식 클래스에 맞게 바꾸는 것입니다.

**아주 간단한 예시**

```java
class Animal {
    void sound() { }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("멍멍");
    }
}
```

```java
class Person {

    void eat() {
        System.out.println("사람이 먹는다");
    }
}

class Student extends Person {

    @Override
    void eat() {
        System.out.println("학생이 먹는다");
    }
}
```

```mermaid
flowchart TD
    P[Person<br/>void eat] -->|extends·상속| S[Student]
    S -->|Override·재정의| SE[void eat<br/>학생이 먹음]
```

실행 예시

```java
Person person = new Person();
Student student = new Student();

person.eat();  // 사람이 먹음
student.eat(); // 학생이 먹음
```

다형성과 오버라이딩

```java
Person person = new Student();

person.eat(); // 학생이 먹음
```

```text
참조 변수 타입 = Person
실제 객체       = Student
실행 메서드     = Student.eat()
```

오버라이딩 조건

```text
1. 부모·자식 상속 관계
2. 같은 메서드 이름
3. 같은 매개변수 개수
4. 같은 매개변수 타입과 순서
5. 같거나 호환 가능한 반환 타입
6. 부모보다 좁게 변경할 수 없는 접근 범위
```

`@Override`의 역할

- 부모 메서드의 재정의 의도 표시
- 메서드명이나 매개변수 오류를 컴파일 단계에서 확인
- 오버라이딩 메서드에 사용 권장

오버라이딩이 아닌 예시

```java
class Person {

    void eat() {
    }
}

class Student extends Person {

    void eat(int amount) {
    }
}
```

```text
Person  = eat()
Student = eat(int)
```

- 서로 다른 매개변수 목록
- 오버라이딩이 아닌 새로운 오버로드 메서드 추가

#### 10.3 오버로딩과 오버라이딩 비교

| 구분 | 오버로딩 | 오버라이딩 |
| --- | --- | --- |
| 영문 | Overloading | Overriding |
| 위치 | 같은 클래스 또는 상속 관계 | 부모·자식 클래스 |
| 상속 관계 | 불필요 | 필요 |
| 메서드 이름 | 동일 | 동일 |
| 매개변수 | 서로 달라야 함 | 동일해야 함 |
| 반환 타입 | 판단 기준 아님 | 같거나 호환 가능 |
| 목적 | 여러 입력 방식 제공 | 부모 기능을 자식 목적에 맞게 변경 |
| 관련 개념 | 편의성 | 다형성 |
| Annotation | 없음 | `@Override` 권장 |

```mermaid
flowchart LR
    A[같은 이름의 메서드] --> B{매개변수가 같은가}
    B -->|다름| C[오버로딩]
    B -->|같음| D{부모·자식 관계인가}
    D -->|예| E[오버라이딩]
    D -->|아니오| F[중복 선언<br/>컴파일 오류]
```

```text
오버로딩
→ 같은 메서드 이름
→ 서로 다른 매개변수 목록

오버라이딩
→ 부모·자식 상속 관계
→ 같은 메서드 형태
→ 자식 클래스에서 내용 재정의
```

#### `equals()`와 `hashCode()` 오버라이딩

> **쉬운 정의:** 두 객체의 내용이 같은지 판단하는 기준을 직접 정하는 메서드

- **`==`**: 두 참조 변수가 같은 객체를 가리키는지 비교 (주소 비교)
- **`equals()`**: 객체의 내용이 같은지 비교. `Object`의 기본 구현은 `==`와 동일 → 필요하면 오버라이딩
- **`hashCode()`**: `HashMap`·`HashSet`이 객체를 빠르게 찾을 때 쓰는 정수값
- 규칙: `equals()`로 같다고 판단한 두 객체는 `hashCode()`도 같아야 함 → 두 메서드를 함께 오버라이딩

```java
String a = new String("hi");
String b = new String("hi");
System.out.println(a == b);      // false: 서로 다른 객체
System.out.println(a.equals(b)); // true: 내용이 같음
```

### 11. 추상 클래스와 인터페이스

> Week08에서 처음 복습하고 Week09에서 JPA Repository 작성 전에 다시 정리한 내용. Java 문법이므로 이 위치에 통합

#### 11.1 추상 메서드

**추상 메서드(Abstract Method)**: 중괄호 본문 없이 선언만 있는 메서드

> **쉬운 정의:** 추상 메서드는 이름과 입력·출력 규칙만 정하고 실제 동작은 자식 클래스가 작성하도록 비워 둔 메서드입니다.

```java
abstract void eat();   // 본문 { } 자체가 없음
```

- `void eat() { }`: 본문이 비어 있는 일반 메서드 (추상 메서드 아님)
- `abstract void eat();`: 본문이 아예 없는 추상 메서드

#### 11.2 추상 메서드를 가질 수 있는 두 종류

> **쉬운 정의:** 추상 클래스와 인터페이스는 객체들이 반드시 지켜야 할 공통 규칙을 정할 때 사용합니다. 추상 클래스는 공통 코드도 가질 수 있고, 인터페이스는 주로 구현해야 할 역할을 약속합니다.

**아주 간단한 예시**

```java
interface Flyable {
    void fly();
}

class Bird implements Flyable {
    public void fly() {
        System.out.println("새가 난다");
    }
}
```

| 구분 | 추상 클래스 | 인터페이스 |
| --- | --- | --- |
| 선언 | `abstract class` | `interface` |
| 일반 메서드 포함 | 가능 | 원칙적으로 불가 (수업 기준) |
| 추상 메서드 없이 선언 | 가능 | 해당 없음 |
| `abstract` 키워드 | 필요 | 생략 가능 |
| 구성 | 필드, 생성자, 일반·추상 메서드 | 추상 메서드와 상수 |
| 상속 키워드 | `extends` | `implements` |
| 다중 상속 | 클래스 하나만 | 여러 인터페이스 구현 가능 |
| 직접 객체 생성 | 불가 | 불가 |

#### 11.3 객체를 직접 만들 수 없는 이유

- 본문이 없는 불완전한 메서드를 가진 설계도로는 객체를 찍어낼 수 없음
- 서브 클래스가 추상 메서드를 **반드시** 오버라이딩해 본문을 채운 뒤 그 서브 클래스로 객체 생성

```java
interface Person {
    void eat();               // public abstract 생략
}

class Student implements Person {
    @Override
    public void eat() {
        System.out.println("학생이 먹는다");
    }
}

Person p = new Student();     // ○
Person q = new Person();      // × 컴파일 오류
```

#### 11.4 왜 만드는가: 규격화

- 일반 상속의 오버라이딩: 서브 클래스의 **선택** 사항
- 추상 메서드의 오버라이딩: 서브 클래스의 **강제** 사항 (안 하면 컴파일 오류)
- 결과: `Person`을 구현한 클래스는 열어 보지 않아도 `eat()`이 반드시 존재
- 여러 서브 클래스를 같은 이름의 메서드로 통일 → 규격화
- Spring Framework에는 인터페이스·추상 클래스로 선언된 부분이 매우 많음

#### 11.5 인터페이스의 확장

```java
interface Person {
    void eat();
}

interface Police extends Person {     // 인터페이스가 인터페이스를 확장
    void arrest();
}

class MyPolice implements Police {
    @Override
    public void eat() { }

    @Override
    public void arrest() { }          // 두 메서드 모두 오버라이딩해야 객체 생성 가능
}
```

| 관계 | 키워드 |
| --- | --- |
| 클래스 → 클래스 | `extends` |
| 클래스 → 인터페이스 | `implements` |
| 인터페이스 → 인터페이스 | `extends` |

#### 11.6 Java 인터페이스의 정확한 구성 (기술 보정)

- 수업 기준: 인터페이스 = 추상 메서드 + 상수
- Java 8 이후: `default` 메서드, `static` 메서드 허용
- Java 9 이후: `private` 메서드 허용
- 인터페이스 메서드의 `public abstract`, 필드의 `public static final`은 생략 가능

### 12. static

**static**: 객체가 아니라 클래스에 소속되는 필드 또는 메서드를 지정하는 키워드

> **쉬운 정의:** `static`은 객체를 만들지 않아도 클래스 이름으로 바로 사용할 수 있게 만드는 키워드입니다.

**아주 간단한 예시**

```java
class Calculator {
    static int add(int a, int b) {
        return a + b;
    }
}

int result = Calculator.add(1, 2);
```

호출 방식

```java
클래스이름.static메서드();
```

JDBC 예시

```java
Class.forName("com.mysql.cj.jdbc.Driver");
DriverManager.getConnection(url, account, password);
```

인스턴스 메서드와 비교

```java
Connection con = DriverManager.getConnection(url, account, password);
PreparedStatement pstmt = con.prepareStatement(sql);

pstmt.setString(1, dto.getId());
pstmt.executeUpdate();
```

| 호출 | 구분 | 이유 |
| --- | --- | --- |
| `Class.forName()` | static 메서드 | `Class`라는 클래스 이름으로 호출 |
| `DriverManager.getConnection()` | static 메서드 | `DriverManager`라는 클래스 이름으로 호출 |
| `con.prepareStatement()` | 인스턴스 메서드 | `Connection` 객체를 통해 호출 |
| `pstmt.setString()` | 인스턴스 메서드 | `PreparedStatement` 객체를 통해 호출 |

수업 핵심

- `static` 메서드는 객체 생성 없이 클래스 이름으로 호출
- 공통 기능이나 객체 생성 전 필요한 기능에 활용
- 클래스 이름 뒤에 직접 호출되는 필드·메서드를 `static` 멤버로 판단

정확한 Java 관점

- `static` 멤버는 클래스 로딩과 초기화 과정에서 클래스 단위로 준비
- 모든 클래스의 모든 `static` 멤버가 무조건 `main()` 이전에 한꺼번에 로딩되는 구조는 아님
- 해당 클래스가 처음 적극적으로 사용되는 시점에 로딩과 초기화가 발생할 수 있는 구조

### 13. 트랜잭션

**트랜잭션(Transaction)**: 여러 데이터베이스 작업을 하나의 논리적 작업 단위로 묶는 기능

> **쉬운 정의:** 트랜잭션은 여러 DB 작업을 하나의 묶음으로 처리해 모두 성공시키거나 모두 취소하는 기능입니다.

**아주 간단한 예시**

```sql
START TRANSACTION;
UPDATE account SET money = money - 1000 WHERE id = 1;
UPDATE account SET money = money + 1000 WHERE id = 2;
COMMIT;
```

계좌 송금 예시

```text
1. A 계좌에서 10,000원 차감
2. B 계좌에 10,000원 추가
```

- 두 작업의 전체 성공 또는 전체 취소 필요
- 일부 작업만 반영되는 데이터 불일치 방지

```mermaid
flowchart TD
    A[트랜잭션 시작] --> B[A 계좌 10,000원 차감]
    B --> C[B 계좌 10,000원 추가]
    C --> D{모든 작업 성공 여부}
    D -->|성공| E[COMMIT<br/>최종 저장]
    D -->|실패| F[ROLLBACK<br/>전체 취소]
```

**COMMIT**: 트랜잭션에서 변경한 내용을 데이터베이스에 최종 저장

> **쉬운 정의:** `COMMIT`은 트랜잭션에서 수행한 변경을 확정해 DB에 남기는 명령입니다.

**ROLLBACK**: 트랜잭션에서 진행한 변경을 취소하고 이전 상태로 복구

> **쉬운 정의:** `ROLLBACK`은 트랜잭션에서 수행한 변경을 취소하고 시작 전 상태로 되돌리는 명령입니다.

#### ACID

> **쉬운 정의:** 트랜잭션이 믿을 수 있게 동작하려면 지켜야 하는 네 가지 성질

- **원자성(Atomicity)**: 전부 성공하거나 전부 취소. 송금에서 출금만 되고 입금이 안 되는 상황 방지
- **일관성(Consistency)**: 트랜잭션 전후로 데이터 규칙 유지 (잔액은 음수 불가 등)
- **격리성(Isolation)**: 동시에 실행되는 트랜잭션끼리 서로의 중간 결과를 보지 않음
- **지속성(Durability)**: COMMIT된 결과는 서버가 꺼져도 유지
- Spring에서는 `@Transactional`로 적용 (Week13)

---

## 3부 MVC와 Servlet · Week02~03

### 14. MVC 모델

#### 14.1 주요 구성 요소

**View**: 사용자 입력과 처리 결과를 표시하는 JSP 화면

> **쉬운 정의:** View는 사용자가 보고 입력하는 화면입니다.

**Controller**: 요청 수신, 파라미터 추출, 처리 흐름 제어를 담당하는 Servlet

> **쉬운 정의:** Controller는 요청을 받아 어떤 기능을 실행하고 어느 화면으로 보낼지 결정하는 교통정리 담당입니다.

**DTO(Data Transfer Object)**: 계층 사이에서 데이터를 운반하는 객체

> **쉬운 정의:** DTO는 화면·Controller·Service·DAO 사이에서 값을 한꺼번에 옮기는 데이터 상자입니다.

**아주 간단한 예시**

```java
class MemberDTO {
    String id;
    String name;
}

MemberDTO member = new MemberDTO();
member.id = "hong";
```

**DAO(Data Access Object)**: DB 연결과 SQL 실행을 담당하는 객체

> **쉬운 정의:** DAO는 데이터베이스에 접근해 SQL을 실행하는 일을 모아 둔 객체입니다.

**아주 간단한 예시**

```java
class MemberDAO {
    MemberDTO findById(String id) {
        // SELECT 실행
        return new MemberDTO();
    }
}
```

**DBMS(Database Management System)**: 데이터를 저장하고 관리하는 시스템

> **쉬운 정의:** DBMS는 데이터를 안전하게 저장하고 검색·수정·삭제할 수 있게 관리하는 프로그램입니다.

#### 14.2 MVC 역할 구분

| 구분 | 구성 요소 | 핵심 책임 |
| --- | --- | --- |
| Model | DTO | 데이터 한 건의 보관과 계층 간 전달 |
| Model | DAO | DB 연결, SQL 실행, 조회 결과의 DTO 변환 |
| View | JSP | 입력 화면과 처리 결과 출력 |
| Controller | Servlet | 요청 수신, 파라미터 처리, Model 호출, 응답 경로 선택 |

수업 기준 표현

```text
M = Model      → DB 연동 객체와 데이터 객체 → DTO + DAO
V = View       → 사용자 화면               → JSP
C = Controller → 요청 처리                 → Servlet
```

```mermaid
flowchart TD
    A[MVC 구조]

    A --> B[View]
    A --> C[Controller]
    A --> D[Model]

    B --> B1[JSP]
    B1 --> B2[사용자 입력 화면]
    B1 --> B3[처리 결과 출력]

    C --> C1[Servlet]
    C1 --> C2[HTTP 요청 수신]
    C1 --> C3[파라미터 추출]
    C1 --> C4[Model 호출]
    C1 --> C5[응답 경로 선택]

    D --> D1[DTO]
    D --> D2[Service]
    D --> D3[DAO]

    D1 --> D11[데이터 보관과 전달]
    D2 --> D21[비즈니스 로직 처리]
    D3 --> D31[DB 연결과 SQL 실행]
```

#### 14.3 Service를 포함한 MVC 확장 구조

Week02의 MVC 구조에서 Model에 포함된 세 요소

```text
DTO/VO  → 데이터를 담는 객체
DAO     → 데이터베이스 접근
Service → 비즈니스 로직 처리
```

```mermaid
flowchart LR
    A[브라우저] -->|HTTP 요청| B[Controller<br/>Servlet]
    B -->|처리 요청| C[Service]
    C -->|DB 작업 요청| D[DAO]
    D -->|SQL 실행| DB[(Database)]
    DB -->|조회 결과| D
    D -->|결과 반환| C
    C -->|처리 결과| B
    B -->|데이터 전달| E[View<br/>JSP]
    E -->|HTML 응답| A
```

```text
브라우저
→ Controller
→ Service
→ DAO
→ Database
→ DAO
→ Service
→ Controller
→ View
→ 브라우저
```

- 단순 수업 예제: Controller에서 DAO 직접 호출
- 규모가 커진 구조: Controller와 DAO 사이에 Service 배치
- Controller의 DB 직접 접근보다 Service·DAO를 통한 접근 권장

#### 14.4 Week07에서의 확장

- Week02의 MVC: Model·View·Controller 세 역할 분리
- Week06: Model 안에서 DTO·DAO 분리, Service 추가
- Week07: 이 구조를 **Presentation·Service·Data Access 3계층**으로 일반화 (45장)
- Spring MVC: `DispatcherServlet`이 Controller·View 연결을 대신 처리 (48장)

### 15. HTTP 메서드와 CRUD

#### 15.1 HTTP 메서드와 CRUD

**CRUD**: 데이터 처리의 네 가지 기본 작업

> **쉬운 정의:** CRUD는 데이터를 만들고(Create), 읽고(Read), 고치고(Update), 지우는(Delete) 네 가지 기본 작업입니다.

**아주 간단한 예시**

```sql
INSERT INTO member(name) VALUES ('홍길동'); -- Create
SELECT * FROM member;                        -- Read
UPDATE member SET name = '김철수' WHERE id=1; -- Update
DELETE FROM member WHERE id=1;               -- Delete
```

```text
C = Create · 생성
R = Read   · 조회
U = Update · 수정
D = Delete · 삭제
```

| CRUD | HTTP 메서드 | Servlet 메서드 | 주요 용도 |
| --- | --- | --- | --- |
| Create | `POST` | `doPost()` | 회원가입, 데이터 등록 |
| Read | `GET` | `doGet()` | 회원·목록 조회 |
| Update | `PUT` | `doPut()` | 자원 전체 수정 |
| Update | `PATCH` | 기본 `doPatch()` 없음 | 자원 일부 수정 |
| Delete | `DELETE` | `doDelete()` | 회원 탈퇴, 데이터 삭제 |

```mermaid
flowchart LR
    C[클라이언트] -->|GET · 조회| S[서버]
    C -->|POST · 생성·전송| S
    C -->|PUT · 전체 수정| S
    C -->|PATCH · 일부 수정| S
    C -->|DELETE · 삭제| S
```

- CRUD와 HTTP 메서드의 연결: REST 설계에서 주로 사용하는 규칙
- HTML `<form>`의 기본 지원 메서드: `GET`, `POST`
- `PUT`, `PATCH`, `DELETE`: JavaScript `fetch()` 또는 Framework 기능 활용
- `HttpServlet`의 기본 `doPatch()` 부재
- PATCH 처리: `service()`에서 별도 분기 또는 Framework의 Mapping 기능 활용

#### 15.2 GET과 POST 비교

| 구분 | GET | POST |
| --- | --- | --- |
| 주요 용도 | 데이터 조회 | 데이터 생성 또는 전송 |
| 데이터 위치 | 주로 URL Query String | 주로 Request Body |
| Servlet 메서드 | `doGet()` | `doPost()` |
| 주소창 노출 | Query String 노출 | Body는 주소창에 미노출 |
| 북마크 | 적합 | 일반적으로 부적합 |
| 새로고침 | 같은 조회 반복 | 폼 재전송 경고 가능 |
| 반복 요청 | 서버 상태 불변 권장 | 서버 상태 변경 가능 |

주의사항

- POST 자체에 암호화 기능 없음
- 아이디·비밀번호 보호를 위한 HTTPS 필요
- GET Query String에 비밀번호·주민번호 등 민감 정보 사용 금지
- GET 요청 바디는 서버·중간 장비의 지원 차이로 일반적인 웹 개발에서 사용 지양
- URL과 요청 바디의 최대 크기는 브라우저·서버·프록시 설정에 따라 차이
- 로그아웃은 로그인 상태를 변경하는 요청
- `GET /logout.do`보다 `POST /logout.do` 권장
- 로그인·로그아웃 등 상태 변경 요청에 CSRF 방어 필요

#### 15.3 GET 요청이 발생하는 세 가지 상황

| 상황 | HTTP 메서드 | 이유 |
| --- | --- | --- |
| 주소창에 URL 입력 후 Enter | GET | 브라우저 기본 요청 |
| `<a href>` 하이퍼링크 클릭 | GET | `<a>` 태그에는 `method` 속성이 없음 |
| redirect 응답 후 재요청 | GET (일반적) | 브라우저가 `Location` 주소로 새 요청 |

```html
<a href="/intro">대학 소개</a>            <!-- 항상 GET -->

<form action="/login" method="post">      <!-- form만 method 선택 가능 -->
    <input name="id">
    <button type="submit">로그인</button>
</form>
```

- 정리: `PUT`·`POST`·`DELETE`처럼 메서드를 특별히 지정할 수 없는 상황은 대부분 GET
- `302`·`303` 이후 재요청은 일반적으로 GET, `307`·`308`은 원래 메서드 유지

#### 15.4 Servlet 메서드와 Spring 매핑 어노테이션의 대응

| HTTP 메서드 | Servlet | Spring MVC |
| --- | --- | --- |
| `GET` | `doGet()` | `@GetMapping` |
| `POST` | `doPost()` | `@PostMapping` |
| `PUT` | `doPut()` | `@PutMapping` |
| `PATCH` | 기본 메서드 없음 | `@PatchMapping` |
| `DELETE` | `doDelete()` | `@DeleteMapping` |

#### 멱등성

> **쉬운 정의:** 같은 요청을 여러 번 보내도 결과가 한 번 보낸 것과 같은 성질

- **멱등성(idempotency)**: 동일한 요청을 반복해도 서버 상태가 처음 한 번 요청한 결과와 같게 유지되는 성질

| 메서드 | 멱등 | 이유 |
|---|---|---|
| GET | O | 조회만 하고 데이터를 바꾸지 않음 |
| PUT | O | 같은 값으로 여러 번 덮어써도 결과 동일 |
| DELETE | O | 이미 삭제된 뒤 다시 삭제해도 상태 동일 |
| POST | X | 보낼 때마다 새 데이터 생성 |

- 네트워크 오류로 응답을 받지 못했을 때: 멱등 요청은 다시 보내도 안전, POST는 중복 등록 위험

#### 데이터 변경에 GET을 쓰지 않는 이유

- GET은 조회용으로 약속된 메서드 → 브라우저 미리 불러오기, 검색엔진 크롤러, 메신저 링크 미리보기가 자동으로 GET 요청 전송
- `GET /delete?id=3` 같은 링크가 있으면 크롤러가 방문만 해도 데이터 삭제
- GET은 주소에 값이 담겨 브라우저 기록·서버 로그에 남음 → 비밀번호 같은 값 전송에 부적합
- 데이터 변경: POST·PUT·PATCH·DELETE 사용

### 16. URL과 파라미터

#### 16.1 URL 구조

예시

```text
https://search.daum.net/nate?thr=sbma&w=tot&q=점메추
```

구조

```text
https:// search.daum.net /nate ? thr=sbma & w=tot & q=점메추
└ Scheme ┘ └──── Host ────┘ └Path┘  └──── Query String ────┘
```

| 구분 | 예시 값 | 의미 |
| --- | --- | --- |
| Scheme | `https` | 암호화된 HTTP 연결 방식 |
| Host | `search.daum.net` | 요청을 받을 서버의 Domain |
| Path | `/nate` | 서버 내부 요청 경로 |
| Query 시작 | `?` | Query String 시작 표시 |
| Parameter | `thr=sbma` | 유입 경로 등의 값 |
| Parameter | `w=tot` | 검색 범위 등의 값 |
| Parameter | `q=점메추` | 검색어 등의 값 |
| 구분자 | `&` | 여러 Parameter 구분 |

Servlet의 Query Parameter 읽기

```java
String keyword = request.getParameter("q");
String searchType = request.getParameter("w");
```

```text
q=점메추
    ↓
request.getParameter("q")
    ↓
"점메추"
```

- HTTPS: 클라이언트와 서버 사이의 통신 내용 암호화
- 브라우저 기록과 서버 로그에 전체 URL이 남을 가능성
- Query String의 민감 정보 사용 금지

#### 16.2 URL과 URI

```text
http://localhost:8080/intro
└ 프로토콜 ┘└ 호스트 ┘└포트┘└ 경로 ┘
```

| 구분 | 강의 기준 | 정확한 정의 |
| --- | --- | --- |
| URL | 전체 주소 `http://localhost:8080/intro` | 자원의 위치·접근 방법을 나타내는 URI |
| URI | 경로 부분 `/intro` | 자원을 식별하는 식별자 전체 개념 |
| Path | (URI와 같은 의미로 사용) | `/intro` 같은 경로 부분 |

- 코드에서는 백엔드 서버 주소·포트를 생략하고 경로(요청 URI)만 작성: `href="/intro"`, `@GetMapping("/intro")`
- 시험에서는 강의 의도대로 "전체 주소 = URL, `/intro` = URI" 구분

#### 16.3 파라미터의 두 종류

**파라미터(Parameter)**: 클라이언트가 요청하면서 서버로 함께 넘기는 데이터

> **쉬운 정의:** 파라미터는 브라우저가 서버에 요청할 때 함께 보내는 입력값입니다.

##### 16.3.1 Query String

**Query String(쿼리 파라미터)**: `?` 뒤에 `키=값` 쌍을 `&`로 이어 붙여 보내는 방식

> **쉬운 정의:** Query String은 URL의 `?` 뒤에 `name=hong`처럼 이름과 값을 적어 보내는 방식입니다.

**아주 간단한 예시**

```text
GET /members?name=hong&page=1
```

```text
/login?id=hong&pw=1234
/search?query=spring&sort=date
```

- 키가 있으므로 값의 의미를 구분 가능 (`1234`가 아이디인지 비밀번호인지)
- 폼 전송의 `name=값`도 같은 키·값 구조
- 검색 사이트 주소창에서 `?` 뒤의 여러 쌍 확인 가능

##### 16.3.2 Path Variable

**Path Variable(경로 변수)**: 키 없이 **값만** URL 경로의 일부로 보내는 방식

> **쉬운 정의:** Path Variable은 `/members/10`처럼 필요한 값을 URL 경로 안에 직접 넣어 보내는 방식입니다.

**아주 간단한 예시**

```text
GET /members/10

// 10 = 조회할 회원의 id
```

상품 상세 페이지 예시

```text
product 테이블: product_id (PK) = 1, 2, 3, 4, 5, 6

목록에서 3번 상품 클릭
→ 서버에 "product_id가 3인 레코드를 SELECT 해 주세요" 요청
→ SELECT * FROM product WHERE product_id = 3
→ 재고·상세 설명까지 담은 상세 화면 응답
```

| 방식 | 요청 주소 |
| --- | --- |
| Query String | `/products?productId=3` |
| Path Variable | `/products/3` |

##### 16.3.3 비교

| 구분 | Query String | Path Variable |
| --- | --- | --- |
| 형태 | `?key=value&key2=value2` | `/resource/value` |
| 키 | 있음 | 없음 (위치로 의미 결정) |
| 주된 용도 | 검색·필터·정렬·폼 값 | 특정 자원 식별 (게시글 번호, 상품 번호) |
| Servlet 읽기 | `request.getParameter("key")` | URI 문자열 직접 분석 |
| Spring 읽기 (예고) | `@RequestParam` 또는 DTO | `@PathVariable` |

> 시험 답안: 파라미터의 종류는 **Query String**과 **Path Variable**

#### URL 인코딩

> **쉬운 정의:** URL에 그대로 쓸 수 없는 한글·공백·특수문자를 `%` + 16진수 형태로 바꿔 보내는 규칙

- **URL 인코딩(퍼센트 인코딩)**: URL에 허용되지 않는 문자를 UTF-8 바이트 단위의 `%XX` 형태로 변환하는 방식

```text
검색어: 스프링
전송:   /search?q=%EC%8A%A4%ED%94%84%EB%A7%81
```

- 브라우저가 자동으로 인코딩, 서버(Tomcat·Spring)가 자동으로 디코딩
- `&`, `=`, `?`처럼 URL에서 특별한 의미가 있는 문자를 값으로 보낼 때도 인코딩 필요

### 17. Servlet과 관련 기술

#### 17.1 Servlet

**Servlet**: 클라이언트의 HTTP 요청을 처리하고 HTTP 응답을 만드는 Java 서버 프로그램

> **쉬운 정의:** Servlet은 브라우저의 요청을 받아 Java 코드로 처리하고 응답을 만들어 주는 서버 프로그램입니다.

**아주 간단한 예시**

```java
@WebServlet("/hello")
public class HelloServlet extends HttpServlet {
    protected void doGet(
            HttpServletRequest request,
            HttpServletResponse response
    ) throws IOException {
        response.getWriter().print("Hello");
    }
}
```

```java
import jakarta.servlet.http.HttpServlet;

public class LoginServlet extends HttpServlet {
}
```

```text
HttpServlet
    △
    │ extends
    │
LoginServlet
```

주요 객체와 메서드

- `doGet()`: 화면 또는 데이터 조회 요청 처리
- `doPost()`: 로그인·회원가입·데이터 등록 등의 요청 처리
- `HttpServletRequest`: 들어온 HTTP 요청 정보를 표현하는 객체
- `HttpServletResponse`: 클라이언트에 보낼 HTTP 응답을 구성하는 객체
- `HttpSession`: 사용자별 상태를 여러 요청에 걸쳐 유지하는 객체

#### 17.2 JSP

**JSP(JavaServer Pages)**: HTML 중심으로 동적 화면을 작성하기 위한 서버 측 View 기술

> **쉬운 정의:** JSP는 서버의 데이터를 넣어 사용자마다 달라지는 HTML 화면을 만드는 기술입니다.

**아주 간단한 예시**

```jsp
<h1>${username}님, 환영합니다.</h1>
```

- 작성 시 HTML과 JSP 문법으로 구성
- 실행 시 Servlet Container에서 Servlet으로 변환
- 변환된 Servlet의 실행 결과로 HTML 생성
- 브라우저에는 JSP 원본이 아닌 생성된 HTML 전달

#### 17.3 Servlet API

**Servlet API**: Java 웹 프로그램의 Servlet·Request·Response·Session 등에 대한 표준 규칙

> **쉬운 정의:** Servlet API는 Java 웹 서버와 Servlet이 같은 방식으로 동작하도록 정한 공통 사용 규칙입니다.

#### 17.4 Tomcat

**Tomcat**: Servlet API를 구현하고 Servlet과 JSP를 실행하는 Servlet Container

> **쉬운 정의:** Tomcat은 브라우저 요청을 받고 알맞은 Servlet을 찾아 실행해 주는 대표적인 Servlet Container 프로그램입니다.

Tomcat의 역할

- 직접 작성한 Servlet 실행
- JSP를 Servlet으로 변환한 뒤 실행
- Spring MVC의 `DispatcherServlet` 실행
- Request·Response 객체 생성
- Session과 Servlet Lifecycle 관리

#### 17.5 Spring MVC

**Spring MVC**: Servlet 기반 웹 개발의 요청 분배·Controller 호출·View 연결을 편리하게 제공하는 Framework

> **쉬운 정의:** Spring MVC는 요청 주소를 Controller와 연결하고 처리 결과를 화면이나 데이터로 돌려주는 과정을 편하게 만들어 주는 구조입니다.

**아주 간단한 예시**

```java
@Controller
class HomeController {
    @GetMapping("/")
    String home() {
        return "home";
    }
}
```

- 모든 요청의 앞단에서 `DispatcherServlet` 활용
- 요청 URL과 HTTP 메서드에 맞는 Controller 탐색
- Controller 처리 결과를 View 또는 응답 본문으로 연결

#### 17.6 기술 관계

```mermaid
flowchart LR
    API[Servlet API<br/>표준과 규칙] -->|규칙 구현| TOMCAT[Tomcat<br/>Servlet Container]
    TOMCAT -->|실행| SERVLET[직접 작성한 Servlet<br/>요청 처리]
    TOMCAT -->|Servlet 변환 후 실행| JSP[JSP<br/>화면 작성]
    SPRING[Spring MVC] --> DISPATCHER[DispatcherServlet]
    TOMCAT -->|실행| DISPATCHER
    DISPATCHER --> CONTROLLER[Controller]
    CONTROLLER --> JSP
```

```text
Servlet API
└── Java 웹 기술의 표준 규칙

Tomcat
├── Servlet 객체 생성과 실행
├── JSP의 Servlet 변환과 실행
└── DispatcherServlet 실행

Spring MVC
└── DispatcherServlet을 통한 Controller 요청 분배
```

#### 17.7 Servlet과 JSP 요청 흐름

```mermaid
flowchart TD
    A[사용자] -->|로그인 클릭| B[웹 브라우저]
    B -->|POST /login| C[Tomcat<br/>Servlet Container]
    C --> D[LoginServlet]
    D -->|사용자 조회| E[(Database)]
    E -->|조회 결과| D
    D -->|데이터 전달| F[JSP]
    F -->|Servlet 변환| G[JSP Servlet]
    G -->|HTML 생성| C
    C -->|HTTP Response| B
    B --> H[화면 표시]
```

### 18. Servlet Container와 생명주기

#### 18.1 Servlet 클래스·객체·Container

> **쉬운 정의:** Servlet Container는 Servlet 객체를 대신 만들고, 요청 URL에 맞는 Servlet을 찾아 실행하며, 요청·응답과 생명주기를 관리하는 실행 관리자입니다.

| 구분 | 의미 | 예시 |
| --- | --- | --- |
| Servlet 클래스 | Servlet 객체의 설계도 | `LoginServlet.class` |
| Servlet 객체 | 실제 요청을 처리하는 인스턴스 | `LoginServlet` 객체 |
| Servlet Container | Servlet 객체와 요청 흐름을 관리하는 실행 환경 | Tomcat, Jetty, Undertow |

```mermaid
flowchart LR
    A[개발자] -->|Servlet 클래스 작성| B[Web Application]
    B -->|배포| C[Servlet Container<br/>Tomcat]
    C -->|객체 생성과 관리| D[Servlet 객체]
    E[클라이언트] -->|HTTP 요청| C
    C -->|URL Mapping| D
    D -->|HTTP 응답| E
```

개발자가 Servlet 객체를 직접 `new`로 생성할 필요가 없는 구조

#### 18.2 Servlet Container 주요 업무

```mermaid
flowchart TD
    A[Servlet 실행 환경]

    A --> B[Tomcat]
    B --> C[Servlet Container]

    C --> D[URL Mapping]
    D --> D1[요청 URL에 맞는 Servlet 선택]

    C --> E[Servlet Lifecycle]
    E --> E1[init: 최초 초기화]
    E --> E2[service: 요청 처리]
    E --> E3[destroy: 종료 처리]

    E2 --> F[HTTP 메서드별 분기]
    F --> F1[doGet]
    F --> F2[doPost]
    F --> F3[doPut]
    F --> F4[doDelete]

    C --> G[요청과 응답 객체]
    G --> G1[HttpServletRequest]
    G --> G2[HttpServletResponse]

    C --> H[Filter]
    H --> H1[Controller 실행 전후 공통 처리]

    C --> I[Session 관리]
    C --> J[여러 요청의 Thread 처리]
```

대표 구현체

- Tomcat
- Jetty
- Undertow

#### 18.3 Servlet 객체와 Singleton

- Servlet 선언 한 개당 객체 한 개의 일반적 생성
- 하나의 Servlet 객체를 여러 요청에서 공유
- Singleton과 유사한 동작
- 개발자가 직접 구현한 Singleton Pattern과 다른 개념
- 객체 생성과 관리 주체: Servlet Container
- 같은 Servlet 인스턴스에서 여러 Thread의 동시 요청 처리 가능

```mermaid
flowchart LR
    R1[요청 1] --> S[Servlet 객체 1개]
    R2[요청 2] --> S
    R3[요청 3] --> S
```

잘못된 요청 데이터 저장

```java
@WebServlet("/unsafe.do")
public class UnsafeServlet extends HttpServlet {

    // 여러 요청에서 공유되는 인스턴스 필드
    private String userId;

    @Override
    protected void doPost(
            HttpServletRequest request,
            HttpServletResponse response
    ) {
        userId = request.getParameter("userId");
    }
}
```

권장 저장 위치

- 메서드 지역변수
- `request` 영역
- 목적에 맞는 `session` 등 적절한 스코프

#### 18.4 Servlet Lifecycle

> **쉬운 정의:** Servlet 생명주기는 Servlet 객체가 생성되고 초기화된 뒤 요청을 처리하다가 서버 종료 시 사라지는 과정입니다.

| 메서드 | 역할 | 호출 시점 |
| --- | --- | --- |
| `init()` | Servlet 초기화 | 객체 생성 후 한 번 |
| `service()` | 요청 처리 | 요청마다 |
| `destroy()` | 자원 정리 | Servlet 제거 전 한 번 |

```mermaid
flowchart LR
    A[Servlet 클래스 로딩] --> B[Servlet 객체 생성]
    B --> C[init<br/>한 번]
    C --> D[service<br/>요청마다]
    D --> D
    D --> E[destroy<br/>한 번]
```

```text
최초 로딩
→ Servlet 객체 생성
→ init()

클라이언트 요청
→ service()
→ doGet() 또는 doPost()

서버 종료 또는 재배포
→ destroy()
```

- `init()`은 요청마다 실행되는 메서드가 아닌 초기화 메서드
- 첫 요청 시 지연 생성 또는 시작 시 미리 생성하도록 설정 가능한 Servlet

#### 18.5 service()와 HTTP별 처리 메서드

`HttpServlet.service()`에서 HTTP 메서드 확인 후 알맞은 메서드 호출

```text
GET     → doGet()
POST    → doPost()
PUT     → doPut()
DELETE  → doDelete()
HEAD    → doHead()
OPTIONS → doOptions()
TRACE   → doTrace()
```

- 일반적으로 `service()` 직접 재정의 불필요
- 필요한 `doGet()`·`doPost()` 등을 재정의

POST Lifecycle 예시

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant T as Tomcat
    participant S as Servlet 객체

    Note over T,S: 1. 최초 로딩
    T->>S: 2. Servlet 객체 생성
    T->>S: 3. init() 실행

    Note over C,S: 요청마다 반복
    C->>T: 4. POST /login.do 요청
    T->>S: 5. service(request, response) 호출
    S->>S: 6. doPost(request, response) 실행
    S-->>T: 7. 처리 결과 반환
    T-->>C: 8. HTTP Response 전송

    Note over T,S: 9. 서버 종료 또는 재배포
    T->>S: 10. destroy() 실행
```

#### 스레드와 스레드 풀

> **쉬운 정의:** 스레드는 프로그램 안의 일꾼 한 명, 스레드 풀은 미리 대기시켜 둔 일꾼 무리

- **스레드(Thread)**: 프로그램 안에서 독립적으로 실행되는 작업 흐름
- **스레드 풀(Thread Pool)**: 스레드를 미리 만들어 두고 요청이 올 때 빌려주는 방식
- Tomcat: 요청마다 스레드 풀에서 스레드 하나를 배정 → 여러 스레드가 같은 Servlet 객체의 `service()`를 동시에 실행
- **스레드 안전성(thread safety)**: 여러 스레드가 동시에 실행해도 결과가 올바르게 유지되는 성질
- Spring의 `@Controller`·`@Service`도 객체 하나를 공유하는 싱글톤 Bean → 요청 데이터를 필드에 저장하면 안 되는 원칙 동일 (Week08)

### 19. URL Mapping

#### 19.1 URL Mapping

**URL Mapping**: 외부 요청 URL과 요청을 처리할 Servlet의 연결 설정

> **쉬운 정의:** URL Mapping은 `/login` 같은 주소가 들어왔을 때 어떤 Servlet을 실행할지 연결해 두는 규칙입니다.

**아주 간단한 예시**

```java
@WebServlet("/login")
public class LoginServlet extends HttpServlet {
}
```

```text
/login.do  → LoginServlet
/logout.do → LogoutServlet
```

`login.do`의 의미

- 학습용 표현: Controller의 별명
- 정확한 표현: 외부에 공개된 URL Pattern
- 내부 클래스명·파일 경로와 외부 주소의 분리
- URL Mapping 자체는 보안 기능이 아닌 연결 설정
- 별도로 필요한 보안: 인증, 권한 검사, 입력 검증, Session 보호, HTTPS

##### 19.1.1 Annotation 방식

```java
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;

@WebServlet("/logout.do")
public class LogoutServlet extends HttpServlet {
}
```

##### 19.1.2 XML 방식

Servlet 클래스

```java
import jakarta.servlet.http.HttpServlet;

public class LogoutServlet extends HttpServlet {
}
```

`WEB-INF/web.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
                             https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">

    <servlet>
        <servlet-name>logoutServlet</servlet-name>
        <servlet-class>com.example.controller.LogoutServlet</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>logoutServlet</servlet-name>
        <url-pattern>/logout.do</url-pattern>
    </servlet-mapping>

</web-app>
```

```text
<servlet>
└── Servlet 이름과 클래스 연결

<servlet-mapping>
└── Servlet 이름과 URL 연결
```

| 구분 | Annotation | XML |
| --- | --- | --- |
| 작성 위치 | Servlet 클래스 | `WEB-INF/web.xml` |
| 주요 설정 | `@WebServlet` | `<servlet>`, `<servlet-mapping>` |
| 장점 | 간단하며 클래스에서 바로 확인 | 설정을 한 파일에서 통합 관리 |
| 주의점 | 설정의 클래스별 분산 가능성 | 많은 XML 작성량 |

- 동일 Servlet과 URL의 Annotation·XML 중복 등록 시 충돌 또는 배포 오류 가능성

##### 19.1.3 URL Mapping Pattern

| Pattern | 의미 | 요청 예시 |
| --- | --- | --- |
| `/logout.do` | 정확히 일치하는 URL | `/logout.do` |
| `/member/*` | 특정 경로 아래의 모든 URL | `/member/list` |
| `*.do` | 특정 확장자로 끝나는 URL | `/login.do` |
| `/` | 다른 Mapping과 일치하지 않는 기본 요청 | Default Servlet |

#### 19.2 Container의 요청 처리 순서

```mermaid
flowchart TD
    A[브라우저의 POST /login.do] --> B[Container의 URL Mapping 검색]
    B --> C{Servlet 인스턴스 존재 여부}
    C -- 없음 --> D[LoginController 인스턴스 생성]
    D --> E[init 호출]
    E --> F[service에 request·response 전달]
    C -- 있음 --> F
    F --> G{HTTP 메서드 확인}
    G -- POST --> H[doPost 호출]
    G -- GET --> I[doGet 호출]
    H --> J[처리 후 응답]
    I --> J
```

#### 19.3 HTML Form과 Servlet 연결

```html
<form action="${pageContext.request.contextPath}/login.do" method="post">
    <input type="text" name="userId">
    <input type="password" name="password">
    <button type="submit">로그인</button>
</form>
```

```java
@WebServlet("/login.do")
public class LoginServlet extends HttpServlet {

    @Override
    protected void doPost(
            HttpServletRequest request,
            HttpServletResponse response
    ) throws IOException {

        String userId = request.getParameter("userId");
        String password = request.getParameter("password");
    }
}
```

주의사항

- `@WebServlet("/login.do")`와 Form `action` 경로 일치
- URL의 대소문자 구분
- `Login.do`와 `login.do`는 서로 다른 경로
- `action="Login.do"`는 현재 페이지 기준 상대 경로
- JSP에서 `${pageContext.request.contextPath}` 사용 권장
- Context Path 변경 시에도 재사용 가능한 경로

Context Path가 `/myapp`인 경우

```text
POST /myapp/login.do
     └────┘└───────┘
 Context Path  Servlet Mapping
```

#### 19.4 Tomcat 버전과 Servlet Package

```text
Tomcat 10 이상 → jakarta.servlet.*
Tomcat 9 이하  → javax.servlet.*
```

- Tomcat 10.1 환경: `jakarta.servlet` 사용
- 한 프로젝트에서 `javax.servlet.*`와 `jakarta.servlet.*` 혼용 금지

Tomcat 10.1 Servlet Controller 예시

```java
package controller;

import java.io.IOException;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

@WebServlet("/login")
public class LoginServlet extends HttpServlet {

    @Override
    protected void doGet(
            HttpServletRequest request,
            HttpServletResponse response
    ) throws ServletException, IOException {

        request.getRequestDispatcher(
            "/WEB-INF/views/login.jsp"
        ).forward(request, response);
    }

    @Override
    protected void doPost(
            HttpServletRequest request,
            HttpServletResponse response
    ) throws ServletException, IOException {

        String id = request.getParameter("id");
        String password = request.getParameter("password");

        response.getWriter().println("login: " + id);
    }
}
```

```mermaid
flowchart LR
    A[controller Package] -->|Class 포함| B[LoginServlet]
    B -->|extends| C[HttpServlet]
    C -->|소속 Package| D[jakarta.servlet.http]
    E[GET 요청] -->|호출| F[doGet]
    G[POST 요청] -->|호출| H[doPost]
    F --> B
    H --> B
```

### 20. HttpServletRequest와 Filter

#### 20.1 HttpServletRequest

**HttpServletRequest**: 클라이언트에서 들어온 HTTP 요청 정보를 표현하고 request 영역을 제공하는 Java 객체

> **쉬운 정의:** `HttpServletRequest`는 브라우저가 보낸 주소·파라미터·헤더·세션 등의 요청 정보를 담은 객체입니다.

**아주 간단한 예시**

```java
String id = request.getParameter("id");
```

- 요청을 직접 전송하는 객체가 아닌 들어온 요청의 객체 표현
- HTTP 요청마다 Container에서 새로운 Request·Response 객체 준비
- 동기 요청의 응답 완료 시 Request 객체와 request 영역의 일반적 종료
- forward 시 같은 Request 객체를 다음 서버 자원에 전달

정보 조회 예시

```java
String method = request.getMethod();
String uri = request.getRequestURI();
String id = request.getParameter("id");
String userAgent = request.getHeader("User-Agent");
String clientIp = request.getRemoteAddr();
```

Parameter와 Attribute 비교

| 구분 | Parameter | Attribute |
| --- | --- | --- |
| 생성 주체 | 주로 클라이언트 | 주로 서버 코드 |
| 읽기 | `getParameter("id")` | `getAttribute("loginUser")` |
| 저장 | Form, Query String, 요청 Body | `setAttribute(name, value)` |
| 기본 값 형태 | 문자열 | 모든 Java 객체 |
| 대표 용도 | 사용자의 입력값 | Controller가 JSP에 전달할 처리 결과 |

#### 20.2 Servlet Filter

**Filter**: 요청이 Servlet에 도착하기 전과 응답이 클라이언트로 돌아가기 전에 공통 작업을 수행하는 객체

> **쉬운 정의:** Filter는 요청이 Controller에 들어가기 전이나 응답이 나가기 전에 로그인 확인·인코딩 같은 공통 작업을 처리하는 문지기입니다.

주요 용도

- 문자 Encoding 설정
- 로그인 확인
- 권한 검사
- 요청·응답 Logging
- 공통 Header 설정

```mermaid
flowchart LR
    C[클라이언트] -->|Request| F1[Encoding Filter]
    F1 --> F2[Authentication Filter]
    F2 --> S[Servlet]
    S -->|Response| F2
    F2 --> F1
    F1 --> C
```

```java
import jakarta.servlet.Filter;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.ServletRequest;
import jakarta.servlet.ServletResponse;
import jakarta.servlet.annotation.WebFilter;

import java.io.IOException;

@WebFilter("/*")
public class EncodingFilter implements Filter {

    @Override
    public void doFilter(
            ServletRequest request,
            ServletResponse response,
            FilterChain chain
    ) throws IOException, ServletException {

        request.setCharacterEncoding("UTF-8");
        response.setCharacterEncoding("UTF-8");

        chain.doFilter(request, response);
    }
}
```

- `chain.doFilter()`: 다음 Filter 또는 Servlet으로 요청 전달
- `chain.doFilter()` 미호출: 요청 흐름 중단
- 로그인하지 않은 사용자의 요청 차단 등에 활용

#### 20.3 Servlet 전체 요청 흐름

```mermaid
flowchart TD
    A[브라우저<br/>Form 제출] -->|POST /login.do| B[Servlet Container<br/>Tomcat]
    B --> C[Filter Chain]
    C -->|통과| D[URL Mapping 확인]
    D --> E[LoginServlet 객체]
    E --> F[service]
    F -->|POST 요청| G[doPost]
    G --> H[Service·DAO]
    H --> I[JSP forward 또는 redirect]
    I --> C
    C -->|HTTP Response| A
```

```text
브라우저
→ Tomcat
→ Filter
→ URL Mapping
→ Servlet 객체
→ service()
→ doGet() 또는 doPost()
→ Service·DAO
→ JSP 또는 Redirect
→ 브라우저
```

---

## 4부 JSP 스코프와 화면 이동 · Week04

### 21. 요청 바디와 JSP 실행 결과

#### 21.1 HTML Form과 요청 바디

> **쉬운 정의:** 요청 바디는 브라우저가 서버에 보내는 실제 데이터가 담기는 HTTP 메시지의 본문 부분입니다.

```jsp
<form action="${pageContext.request.contextPath}/login.do" method="post">
    <input type="text" name="id">
    <input type="password" name="password">
    <button type="submit">로그인</button>
</form>
```

처리 과정

```text
사용자의 폼 입력
→ 전송 버튼 클릭
→ 브라우저에서 입력값 직렬화
→ 직렬화된 값을 HTTP 요청 바디에 저장
→ /login.do로 전송
```

일반 폼의 바디 예시

```text
id=hong&password=1234
```

전송 대상

- `login.jsp` 문서 전체가 아닌 전송 가능한 폼 항목
- JSP 소스 코드가 아닌 `name` 속성과 사용자의 입력값
- `name`이 없는 폼 컨트롤은 일반적인 폼 전송 대상에서 제외

요청 바디 형식

| 형식 | 주요 용도 |
| --- | --- |
| `application/x-www-form-urlencoded` | 일반 HTML 폼 |
| `multipart/form-data` | 파일 업로드 폼 |
| `application/json` | JSON API |

#### 21.2 서버 응답과 JSP 실행 결과

```text
서버에서 JSP 실행
→ JSP 내부의 서버 코드 처리
→ 최종 HTML 생성
→ 생성된 HTML을 HTTP 응답 바디에 저장
→ 브라우저로 전송
→ 브라우저에서 HTML 렌더링
```

- 브라우저가 받는 내용: 서버에서 생성된 최종 HTML
- 브라우저로 전송하지 않는 내용: JSP 원본, Scriptlet, 서버 내부 Java 코드
- 정적 HTML 요청: 파일 내용을 응답 바디로 전송
- JSP 요청: 서버 실행 결과를 응답 바디로 전송
- 페이지 소스 보기: 생성된 HTML만 확인 가능

#### 바디 형식별 서버 수신 방법

| Content-Type | 주로 보내는 곳 | Servlet | Spring |
|---|---|---|---|
| `application/x-www-form-urlencoded` | HTML 폼 | `request.getParameter()` | `@RequestParam`, `@ModelAttribute` |
| `multipart/form-data` | 파일 업로드 폼 | `request.getPart()` | `MultipartFile` |
| `application/json` | JavaScript `fetch`, 앱 | 바디를 직접 읽어 변환 | `@RequestBody` |

- 서버가 처리할 수 없는 형식으로 보내면 `415 Unsupported Media Type`
- `@RequestBody`: Week09 폼 데이터 처리, 기말 프로젝트(React + Spring)에서 주로 사용

### 22. JSP 스코프

```mermaid
flowchart TD
    A[상태 저장과 화면 이동]

    A --> B[JSP Scope]
    B --> B1[page]
    B --> B2[request]
    B --> B3[session]
    B --> B4[application]

    B1 --> B11[현재 JSP에서만 사용]
    B2 --> B21[한 번의 요청 동안 사용]
    B3 --> B31[사용자별 로그인 정보 저장]
    B4 --> B41[웹 프로그램 전체에서 공유]

    A --> C[화면 이동]
    C --> C1[forward]
    C --> C2[redirect]

    C1 --> C11[같은 request 유지]
    C1 --> C12[주소창 URL 유지]

    C2 --> C21[새로운 요청 발생]
    C2 --> C22[주소창 URL 변경]

    A --> D[저장 기간]
    D --> D1[session: 로그인 중 임시 저장]
    D --> D2[Database: 영구 저장]
```

#### 22.1 스코프

**스코프(Scope)**: 서버 메모리에 저장한 속성값의 공유 범위와 수명

> **쉬운 정의:** 스코프는 서버에 저장한 값이 어디까지 공유되고 언제까지 유지되는지를 정하는 범위입니다.

- JSP의 네 영역은 영구 저장소가 아닌 메모리 속성 저장 공간
- 필요한 범위 중 가장 작은 영역 선택 권장
- 과도하게 넓은 영역 사용 시 메모리 낭비와 사용자 간 데이터 오염 가능성

공통 속성 메서드

```java
setAttribute(String name, Object value)
getAttribute(String name)
removeAttribute(String name)
```

공유 범위 크기

```text
page < request < session < application
```

개념도

```mermaid
flowchart TB
    APP[application<br/>웹 애플리케이션 전체]
    APP --> SA[session A<br/>브라우저 세션 A]
    APP --> SB[session B<br/>브라우저 세션 B]
    SA --> RA1[request A-1]
    SA --> RA2[request A-2]
    SB --> RB1[request B-1]
    RA1 --> PA1[page<br/>현재 JSP]
    RA1 --> PA2[page<br/>forward된 JSP의 별도 page 영역]
```

> [!NOTE]
> 위 그림은 실제 Java 객체의 포함 관계가 아닌 수명과 공유 범위의 개념도

#### 22.2 JSP 네 영역

| 영역 | JSP 내장 객체 | Java 타입 예시 | 수명과 공유 범위 | 대표 용도 |
| --- | --- | --- | --- | --- |
| page | `pageContext` | `PageContext` | 현재 JSP 실행 동안 | 페이지 내부 임시값 |
| request | `request` | `HttpServletRequest` | HTTP 요청 한 번 | Controller에서 JSP로 결과 전달 |
| session | `session` | `HttpSession` | 한 클라이언트의 Session | 로그인 사용자, 장바구니 |
| application | `application` | `ServletContext` | 웹 애플리케이션 실행 동안 | 공용 설정, 전체 공지 |

이름과 대소문자

- JSP 내장 객체 변수명: 소문자로 시작
- Java 타입명: 대문자로 시작
- PDF의 `javax.servlet.*`와 Tomcat 10 이상의 `jakarta.servlet.*` 구분
- 한 프로젝트에서 `javax`와 `jakarta` 혼용 금지

#### 22.3 page 영역

> **쉬운 정의:** `page` 영역은 현재 JSP 페이지 안에서만 사용할 수 있는 가장 좁은 저장 공간입니다.

```text
JSP 실행 시작
→ page 영역과 pageContext 사용
→ 현재 JSP 안에서 속성 공유
→ JSP 실행 종료
→ page 영역 소멸
```

```jsp
<%
pageContext.setAttribute("message", "현재 JSP에서만 사용");
String message =
    (String) pageContext.getAttribute("message");
%>
```

- 정적 Include `<%@ include %>`: 소스 통합으로 같은 JSP Page 처리 가능성
- 별도로 실행되는 자원으로 이동: 새로운 page 영역

#### 22.4 request 영역

> **쉬운 정의:** `request` 영역은 한 번의 요청을 처리하는 동안 Servlet과 JSP가 값을 함께 쓰는 저장 공간입니다.

**아주 간단한 예시**

```java
request.setAttribute("message", "로그인 성공");
request.getRequestDispatcher("main.jsp").forward(request, response);
```

```text
HTTP 요청 도착
→ request 영역 생성
→ Controller에서 속성 저장
→ forward로 같은 request를 JSP에 전달
→ JSP에서 속성 사용
→ 응답 완료
→ request 영역 소멸
```

```java
request.setAttribute("loginCheck", "ok");
request.getRequestDispatcher("/loginOk.jsp")
       .forward(request, response);
```

JSP의 속성 조회

```jsp
<%= request.getAttribute("loginCheck") %>
```

- forward: 같은 Request 사용으로 request 영역 유지
- redirect: 브라우저의 새 Request 발생으로 기존 request 영역 공유 불가

#### 22.5 session 영역

> **쉬운 정의:** `session` 영역은 같은 사용자가 여러 번 요청해도 로그인 정보처럼 계속 유지해야 하는 값을 저장하는 공간입니다.

**아주 간단한 예시**

```java
HttpSession session = request.getSession();
session.setAttribute("loginId", "hong");
```

```text
getSession() 호출
→ 기존 Session 확인 또는 새 Session 생성
→ 새 Session ID 발급
→ 브라우저가 Session ID를 Cookie로 보관
→ 다음 요청에 Session ID 전송
→ 서버에서 같은 session 영역 탐색
→ 로그인 상태·장바구니 등 사용자별 값 사용
→ Timeout 또는 invalidate()
→ session 영역 소멸
```

```java
HttpSession session = request.getSession();
session.setAttribute("loginUser", user);
```

Session 구분 기준

- IP 주소가 아닌 일반적으로 Session ID Cookie
- 같은 IP의 다른 브라우저·프로필: 별도 Cookie 저장소로 보통 별도 Session
- 같은 브라우저 프로필의 여러 Tab: 보통 같은 Session Cookie 공유
- 브라우저 종료: Session Cookie 소멸 가능성
- 브라우저 종료만으로 서버 Session의 즉시 삭제 보장 없음
- 서버 Session 종료: Timeout, `invalidate()`, 애플리케이션 종료 등

로그아웃

```java
request.getSession().invalidate();
```

#### 22.6 application 영역

> **쉬운 정의:** `application` 영역은 웹 애플리케이션 전체 사용자가 함께 사용하는 값을 서버 종료 전까지 저장하는 공간입니다.

```text
웹 애플리케이션 시작 또는 배포
→ ServletContext와 application 영역 생성
→ 모든 사용자·JSP·Servlet에서 속성 공유
→ 웹 애플리케이션 중지 또는 재배포
→ application 영역 소멸
```

```java
ServletContext application = request.getServletContext();
application.setAttribute("serviceNotice", "오늘 18시에 점검");
```

- `ServletContext` 개수: 서버 전체에 하나가 아닌 웹 애플리케이션마다 하나
- 모든 요청 Thread에서 공유
- 변경 가능한 객체 저장 시 동시성 문제 고려

#### 22.7 로그인 정보와 application 영역

잘못된 로그인 상태 저장

```java
ServletContext application = request.getServletContext();
application.setAttribute("loginCheck", "ok");
```

```mermaid
flowchart LR
    U1[사용자 A<br/>로그인 성공] --> C[LoginController]
    C --> APP[application.loginCheck = ok]
    APP --> U1V[사용자 A가 ok 조회]
    APP --> U2V[로그인하지 않은 사용자 B도 ok 조회]
```

문제점

- 사용자 A의 로그인 성공값을 사용자 B도 조회 가능
- 사용자별 로그인 상태 분리 실패
- 인증 상태 오염에 따른 보안 오류
- Container 크기나 개수 감소와 무관
- `ServletContext`에 속성 참조를 추가한 만큼 메모리 사용

저장 위치 선택

| 데이터 | 권장 위치 |
| --- | --- |
| 한 번의 요청에서 JSP로 전달할 성공·실패 결과 | request |
| 다음 요청까지 유지할 사용자별 로그인 상태 | session |
| 모든 사용자에게 동일한 공지·공용 설정 | application |
| 회원·주문·게시글 등 영구 데이터 | Database |

#### 22.8 메모리 저장과 영속 저장

**영속성(Persistence)**: 프로그램 또는 서버 종료 뒤에도 데이터가 유지되는 성질

> **쉬운 정의:** 영속성은 프로그램을 껐다 켜도 DB나 파일에 저장한 데이터가 사라지지 않는 성질입니다.

| 저장 위치 | 서버 재시작 이후 | 대표 용도 |
| --- | --- | --- |
| page·request 메모리 | 소멸 | 화면 처리용 임시 데이터 |
| session 메모리 | 일반적으로 소멸 가능 | 사용자별 임시 상태 |
| application 메모리 | 소멸 | 애플리케이션 공용 Cache·설정 |
| Database | 유지 | 회원, 주문, 게시글 |
| File | 유지 | 업로드 파일, Log, 설정 |

- JSP 네 스코프: 메모리 공유 범위이지 영구 저장소가 아닌 구조
- Session의 File·외부 저장소 보존: 별도 Session 영속화 설정 필요

#### 세션이 동작하는 원리

> **쉬운 정의:** 서버가 사용자마다 번호표(세션 ID)를 쿠키로 나눠 주고, 다음 요청에서 그 번호표로 사용자를 찾는 방식

- **쿠키(Cookie)**: 서버가 브라우저에 저장시키는 작은 데이터. 이후 같은 서버로 요청할 때 브라우저가 자동으로 함께 전송
- **세션 ID**: 서버가 세션마다 발급하는 식별 문자열. Tomcat에서는 `JSESSIONID` 쿠키로 전달

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant S as 서버
    B->>S: POST /login.do
    S->>S: 세션 생성 (ID = abc123)
    S-->>B: Set-Cookie: JSESSIONID=abc123
    B->>S: GET /mypage (Cookie: JSESSIONID=abc123)
    S->>S: abc123 세션에서 로그인 사용자 조회
    S-->>B: 마이페이지 응답
```

- `session.setAttribute()`로 저장한 값은 서버 메모리에 있고, 브라우저에는 세션 ID만 저장

#### 쿠키 보안 속성

| 속성 | 의미 |
|---|---|
| `HttpOnly` | JavaScript에서 쿠키 읽기 금지 → 스크립트 공격으로 세션 ID를 빼내는 것 방지 |
| `Secure` | HTTPS 연결에서만 쿠키 전송 |
| `SameSite` | 다른 사이트에서 시작된 요청에는 쿠키 전송 제한 → CSRF 공격 완화 |

#### 세션 고정 공격

> **쉬운 정의:** 공격자가 미리 알고 있는 세션 ID로 피해자를 로그인시킨 뒤, 같은 세션 ID로 피해자 행세를 하는 공격

- 대책: 로그인 성공 직후 세션 ID 새로 발급

```java
HttpSession session = request.getSession();
request.changeSessionId();                 // 로그인 성공 직후 세션 ID 교체 (Servlet 3.1 이상)
session.setAttribute("loginUser", userId);
```

- Spring Security는 로그인할 때 자동으로 세션 ID 교체

#### 서버가 여러 대일 때의 세션

- 세션은 그 세션을 만든 서버의 메모리에만 존재
- 서버 1에서 로그인 → 다음 요청이 서버 2로 전달되면 세션 없음 → 로그인이 풀린 것처럼 동작
- 해결 방식
  - **스티키 세션**: 같은 사용자의 요청을 항상 같은 서버로 전달
  - **세션 저장소 공유**: Redis 같은 외부 저장소에 세션 저장
  - **토큰 방식(JWT)**: 서버에 상태를 저장하지 않고 로그인 정보를 담은 토큰을 매 요청에 전송 (Week13)

### 23. forward와 redirect

#### 23.1 forward

**forward**: 서버 내부에서 현재 요청을 다른 서버 자원으로 전달하는 이동 방식

> **쉬운 정의:** `forward`는 브라우저가 다시 요청하지 않고 서버 내부에서 같은 요청을 다른 Servlet이나 JSP로 넘기는 방식입니다.

**아주 간단한 예시**

```java
request.getRequestDispatcher("result.jsp")
       .forward(request, response);
```

```java
request.setAttribute("loginError", "로그인 실패");
request.getRequestDispatcher("/loginFail.jsp")
       .forward(request, response);
```

```mermaid
sequenceDiagram
    autonumber
    actor Browser as 브라우저
    participant Controller as LoginController
    participant JSP as loginFail.jsp

    Browser->>Controller: POST /login.do
    Controller->>JSP: forward(request, response)
    Note over Controller,JSP: 서버 내부 이동·동일 Request
    JSP-->>Browser: 200 OK + 생성된 HTML
    Note over Browser: 주소창은 /login.do 유지
```

특징

- 브라우저 요청 횟수: 한 번
- 주소창 URL: 기존 요청 URL 유지
- 기존 request 영역 유지
- Controller 처리 결과를 JSP에 전달할 때 적합

#### 23.2 redirect

**redirect**: 서버가 새 주소를 안내하고 브라우저가 해당 주소로 다시 요청하는 이동 방식

> **쉬운 정의:** `redirect`는 서버가 새 주소를 알려주면 브라우저가 그 주소로 새로운 요청을 보내는 방식입니다.

**아주 간단한 예시**

```java
response.sendRedirect("/main");
```

```java
response.sendRedirect(
    request.getContextPath() + "/loginOk.jsp"
);
```

```mermaid
sequenceDiagram
    autonumber
    actor Browser as 브라우저
    participant Controller as LoginController
    participant JSP as loginOk.jsp

    Browser->>Controller: POST /login.do
    Controller-->>Browser: 302 Redirect<br/>Location: /myapp/loginOk.jsp
    Browser->>JSP: GET /myapp/loginOk.jsp
    JSP-->>Browser: 200 OK + 생성된 HTML
    Note over Browser: 주소창이 새 URL로 변경
```

특징

- HTTP 요청 횟수: 두 번
- 브라우저의 새 Request 생성
- 기존 request 영역 공유 불가
- 새 Request까지 값 유지 시 Session 또는 별도 저장 방식 필요
- 외부 Site 이동 가능
- 로그인·게시글 등록 등 POST 성공 후 화면 이동에 적합

**PRG(Post/Redirect/Get)**: POST 처리 후 redirect를 거쳐 새로운 GET 화면으로 이동하는 Pattern

> **쉬운 정의:** PRG는 POST 작업이 끝난 뒤 redirect로 GET 화면을 열어 새로고침에 의한 중복 등록을 막는 방식입니다.

- 새로고침에 따른 중복 POST 위험 감소
- 동일 등록 요청의 반복 실행 방지에 도움

#### 23.3 forward와 redirect 비교

| 구분 | forward | redirect |
| --- | --- | --- |
| 이동 주체 | 서버 | 브라우저 |
| HTTP 요청 횟수 | 한 번 | 두 번 |
| 주소창 변경 | 없음 | 있음 |
| request 영역 | 유지 | 미유지 |
| 외부 Site 이동 | 불가능 | 가능 |
| 처리 특성 | 새 HTTP 요청 없는 내부 이동 | 새 요청 한 번 추가 |
| 대표 용도 | Controller 결과를 JSP에 전달 | POST 성공 후 결과·목록 화면 이동 |
| 새로고침 위험 | POST 재전송 가능성 | PRG 적용 시 중복 POST 감소 |

선택 기준

- 현재 Request의 처리 결과를 JSP에 전달: forward
- 브라우저에서 새 URL 요청 필요: redirect

#### 23.4 Spring의 forward·redirect

```java
@GetMapping("/old")
public String oldPage() {
    return "redirect:/intro";   // 302 응답 → 브라우저가 GET /intro 재요청
}

@GetMapping("/old2")
public String oldPage2() {
    return "forward:/intro";    // 서버 내부에서 /intro 처리로 전달
}
```

- 일반 뷰 이름 반환(`return "intro";`)은 ViewResolver를 통한 서버 내부 화면 선택
- 실습 프로젝트의 글쓰기 처리: `return "redirect:/";` → PRG 패턴

#### 23.5 redirect의 실제 메시지 흐름

```mermaid
sequenceDiagram
    actor B as 브라우저·React
    participant S as 서버
    B->>S: A 요청
    Note over S: A 실행 중 redirect 문장 도달
    S-->>B: 302 Found + Location: B
    B->>S: GET B (재요청)
    S-->>B: 200 OK
```

- 서버가 redirect 코드를 만나는 즉시 `HttpServletResponse`로 응답: "B를 다시 요청하시오"
- 클라이언트가 응답 상태 코드 `302`를 확인하고 바로 재요청
- `302` 응답 메시지 = redirect 된 응답 메시지

### 24. 로그인 Form·Controller 예시

#### 24.1 로그인 Form·Controller 예시

`login.jsp`

```jsp
<%@ page contentType="text/html; charset=UTF-8" %>
<!doctype html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>로그인</title>
</head>
<body>
    <form action="${pageContext.request.contextPath}/login.do"
          method="post">
        <label>
            아이디
            <input type="text" name="id" required>
        </label>
        <label>
            비밀번호
            <input type="password" name="password" required>
        </label>
        <button type="submit">로그인</button>
    </form>
</body>
</html>
```

`LoginController.java`

```java
package controller;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

@WebServlet("/login.do")
public class LoginController extends HttpServlet {

    @Override
    protected void doPost(
            HttpServletRequest request,
            HttpServletResponse response
    ) throws ServletException, IOException {

        request.setCharacterEncoding("UTF-8");

        String id = request.getParameter("id");
        String password = request.getParameter("password");

        // 실습용 조건
        // 실제 서비스: DB 조회 + Password Hash 검증
        boolean loginSuccess =
            "hong".equals(id) && "1234".equals(password);

        if (loginSuccess) {
            HttpSession session = request.getSession();
            session.setAttribute("loginUser", id);

            response.sendRedirect(
                request.getContextPath() + "/loginOk.jsp"
            );
            return;
        }

        request.setAttribute(
            "loginError",
            "아이디 또는 비밀번호가 맞지 않아"
        );
        request.getRequestDispatcher("/loginFail.jsp")
               .forward(request, response);
    }
}
```

실무형 View 배치

```text
/WEB-INF/views/loginOk.jsp
/WEB-INF/views/loginFail.jsp
```

- `/WEB-INF` 아래 JSP에 대한 브라우저 직접 접근 차단
- redirect로 접근 불가
- Controller의 서버 내부 forward를 통한 접근
- JSP 처리 로직을 Controller로 옮길 때의 효과: 중복 로직 감소와 역할 분리 개선
- JSP 처리 로직 이동과 Container 크기 감소는 무관

### 25. Week04 헷갈리는 표현

#### 25.1 자주 헷갈리는 표현

| 헷갈리는 표현 | 정확한 표현 |
| --- | --- |
| HTTP 메시지와 POST의 동일시 | HTTP 메시지 전체와 시작줄의 POST는 서로 다른 범위 |
| JSP 원본의 브라우저 전송 | 서버에서 JSP 실행 후 생성된 HTML 전송 |
| POST Body에 문서 전체 저장 | Form 입력값 등 전송 데이터 저장 |
| `HttpServletRequest`를 요청 전송 객체로 이해 | 들어온 요청 정보 표현과 request 영역 제공 |
| `login.do`를 보안 장치로 이해 | 내부 구현과 외부 URL 분리용 Mapping |
| Controller를 직접 구현한 완전한 Singleton으로 이해 | Container가 보통 등록당 한 인스턴스를 생성해 Thread 간 공유 |
| 같은 IP를 같은 Session으로 이해 | 일반적으로 Session ID Cookie로 구분 |
| 브라우저 종료를 서버 Session 즉시 삭제로 이해 | Timeout·`invalidate()` 등으로 서버 Session 종료 |
| application에 사용자 로그인 결과 저장 | 사용자별 분리가 불가능하므로 session에 저장 |
| Scope를 영구 저장소로 이해 | 서버 메모리 속성의 공유 범위와 수명 |

---

## 5부 서비스 데이터 설계 · Week05

### 26. 프론트엔드·백엔드·데이터베이스

#### 26.1 프론트엔드·백엔드·데이터베이스

> **쉬운 정의:** 프론트엔드는 사용자가 보는 화면, 백엔드는 요청을 처리하는 서버 코드, 데이터베이스는 데이터를 오래 저장하는 공간입니다.

```mermaid
flowchart LR
    U[사용자] --> F[프론트엔드]
    F -->|HTTP 요청| B[백엔드]
    B -->|SQL 또는 ORM| D[(데이터베이스)]
    D -->|조회 결과| B
    B -->|HTML 또는 JSON| F
    F --> U
```

| 구성 요소 | 책임 | 대표 기술 |
| --- | --- | --- |
| 프론트엔드 | 화면 표시, 입력 수집, HTTP 요청 | HTML, CSS, JavaScript, React, Vue, JSP |
| 백엔드 | 요청 검증, 권한 확인, 비즈니스 로직, 응답 생성 | Java, Spring, Servlet |
| 데이터베이스 | 영속 데이터의 조회·등록·수정·삭제 | MySQL, PostgreSQL |

##### 26.1.1 프론트엔드

- 사용자 화면 표시
- 폼과 버튼을 통한 입력 수집
- 백엔드 API 호출
- HTML 또는 JSON 응답의 화면 반영

HTTP 요청 예시

```http
GET /api/users/1 HTTP/1.1
Host: example.com
```

##### 26.1.2 백엔드

- HTTP 요청 수신
- 입력값 형식 검사
- 인증·권한 검사
- 비즈니스 로직 실행
- DB·파일 저장소 접근
- HTTP 상태 코드와 응답 본문 생성

##### 26.1.3 데이터베이스

- 회원·주문·게시글 같은 영속 데이터 보관
- 백엔드의 SQL 또는 ORM 요청 처리
- 트랜잭션과 무결성 제약 조건 제공

권장 접근 방향

```text
프론트엔드 → 백엔드 → 데이터베이스
```

프론트엔드의 DB 직접 접근 문제

- DB 계정과 비밀번호 노출 위험
- 인증·권한 검사 우회 위험
- DB 구조와 화면 코드의 강한 결합
- 비즈니스 규칙의 일관된 적용 곤란

#### 프론트엔드와 백엔드 분리 시 CORS

> **쉬운 정의:** 브라우저는 다른 주소의 서버로 보내는 요청을 기본적으로 막고, 서버가 허용한 주소만 통과시킴

- **출처(Origin)**: 프로토콜 + 도메인 + 포트 조합 (예: `http://localhost:5173`)
- **CORS(Cross-Origin Resource Sharing)**: 다른 출처의 요청을 서버가 허용 목록으로 승인하는 방식
- React 개발 서버(`localhost:5173`)와 Spring(`localhost:8080`)은 포트가 달라 다른 출처 → 서버에서 허용 설정 필요
- 설정 방법: Week13 CORS

### 27. 이미지 저장 전략

#### 27.1 전체 선택지

1. DB의 BLOB Column에 이미지 Byte 저장
2. Backend Server의 Local Disk에 이미지 저장
3. Object Storage에 이미지 저장하고 DB에 Metadata 기록

#### 27.2 방식 비교

| 항목 | DB BLOB | 서버 디스크 | Object Storage |
| --- | --- | --- | --- |
| 실제 이미지 위치 | Database | Backend Server | S3 같은 전용 저장소 |
| DB 기록 | 이미지 Byte와 Metadata | File 경로 | Object Key와 Metadata |
| 구현 난이도 | 보통 | 낮음 | 보통 |
| 확장성 | 낮은 편 | 낮은 편 | 높은 편 |
| CDN 연결 | 불편 | 별도 구성 | 쉬운 편 |
| 주요 용도 | 소규모·강한 일관성 | 학습·단일 Server | 일반 운영 Service |

#### 27.3 DB BLOB

**BLOB(Binary Large Object)**: 이미지·영상·문서 같은 이진 데이터를 저장하기 위한 DB 자료형

> **쉬운 정의:** BLOB은 이미지나 파일의 실제 바이트 데이터를 DB 안에 직접 넣어 저장하는 자료형입니다.

- File 자체를 DB 행에 저장하는 방식
- Metadata와 Binary Data를 같은 Transaction 범위에서 관리하기 쉬운 특징
- DB 크기와 Backup 부담 증가 가능성
- 대규모 정적 File 전달과 CDN 활용에는 불리한 구조

테이블 예시

```sql
CREATE TABLE images (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    original_name VARCHAR(255) NOT NULL,
    content_type VARCHAR(100) NOT NULL,
    image_data LONGBLOB NOT NULL
);
```

조회 흐름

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

> [!NOTE]
> Week05 원본의 조회 흐름 Mermaid는 `actor Client as 클라이언트`에서 종료된 미완성 상태  
> 위 Diagram은 원본의 DB BLOB 조회 문맥을 보존하면서 정상 렌더링이 가능하도록 흐름을 보완한 형태

#### 27.4 서버 Local Disk

> **쉬운 정의:** 서버 Local Disk 저장은 파일 자체는 서버 디스크에 두고 DB에는 파일 경로나 이름만 기록하는 방식입니다.

- 업로드 File을 Backend Server의 특정 Directory에 저장
- DB에는 File 경로와 이름 등 Metadata 저장
- 구현이 단순해 학습·단일 Server 환경에 적합
- Server가 여러 대일 때 File 동기화 문제
- 배포·교체·장애 시 File 유실 위험
- 용량 확장과 Backup 정책의 별도 설계 필요

#### 27.5 Object Storage

> **쉬운 정의:** Object Storage는 이미지와 파일을 전용 저장 서비스에 올리고 DB에는 접근 주소나 식별자만 저장하는 방식입니다.

- S3 같은 전용 Object Storage에 File 저장
- DB에는 Object Key, URL, 원본 이름, Content-Type 등 Metadata 저장
- 다중 Server와 대규모 File 처리에 적합
- CDN 연결과 수평 확장에 유리
- 인증 URL, 접근 권한, 삭제 정책, 비용 관리 필요

#### Spring에서 파일 업로드 받기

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

#### 저장 파일 이름과 업로드 제한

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

## 6부 DB 연동: DTO·DAO·JDBC · Week06

### 28. DB 연동 전체 흐름

#### 28.1 Week06의 목표

- DTO를 이용한 계층 간 데이터 전달 구조
- DAO를 이용한 데이터베이스 코드 분리
- MySQL Connector/J 설치 위치
- JDBC의 네 단계
- `PreparedStatement`와 플레이스홀더
- `executeQuery()`와 `executeUpdate()` 구분
- `ResultSet`의 커서와 순회
- 회원가입·로그인 기능의 DB 연동
- 마이페이지·회원 탈퇴·회원 목록 기능 설계

#### 28.2 DTO·DAO·Controller·DB의 연계

회원가입처럼 데이터를 저장하는 흐름

```text
1. JSP에서 사용자 입력
2. Controller에서 request 파라미터 추출
3. Controller에서 DTO 생성과 값 저장
4. Controller에서 DAO 메서드 호출
5. DAO에서 DTO의 getter로 값 추출
6. DAO에서 PreparedStatement에 값 바인딩
7. DB에서 INSERT·UPDATE·DELETE 수행
8. DAO에서 영향받은 행 수 반환
9. Controller에서 성공·실패 응답 선택
```

로그인·회원조회처럼 데이터를 읽는 흐름

```text
1. Controller에서 조회 조건을 DTO 또는 매개변수로 구성
2. Controller에서 DAO 메서드 호출
3. DAO에서 SELECT 실행
4. DB에서 ResultSet 반환
5. DAO에서 ResultSet 한 행마다 DTO 생성
6. 단일 조회는 DTO 또는 null 반환
7. 다중 조회는 List<DTO> 반환
8. Controller에서 request 또는 session 영역에 결과 저장
9. JSP에서 결과 출력
```

#### 28.3 처리 흐름

```mermaid
flowchart LR
    U[사용자] -->|HTTP 요청| V[JSP View]
    V -->|GET 또는 POST| C[Servlet Controller]
    C -->|요청 데이터를 DTO에 저장| D[DTO]
    C -->|DTO 전달 및 메서드 호출| A[DAO]
    A -->|JDBC·SQL| DB[(MySQL)]
    DB -->|조회 결과| A
    A -->|DTO 또는 DTO 목록| C
    C -->|forward 또는 redirect| V
```

#### 28.4 데이터 이동 방향

회원가입·수정처럼 사용자의 데이터를 DB에 저장하는 경우

```text
View → Controller → DTO → DAO → Database
```

로그인·회원조회처럼 DB의 데이터를 화면에 전달하는 경우

```text
Database → DAO → DTO → Controller → View
```

#### 28.5 회원 기능 전체 구조

```mermaid
flowchart TD
    A[회원 기능]

    A --> B[회원가입]
    B --> B1[POST 요청]
    B1 --> B2[DTO 생성]
    B2 --> B3[DAO register 호출]
    B3 --> B4[INSERT 실행]

    A --> C[로그인과 로그아웃]
    C --> C1[SELECT로 회원 조회]
    C1 --> C2{회원이 존재하는가?}
    C2 -- 예 --> C3[DTO 반환]
    C3 --> C4[session에 로그인 정보 저장]
    C2 -- 아니오 --> C5[null 반환]
    C --> C6[로그아웃]
    C6 --> C7[session 무효화]

    A --> D[마이페이지]
    D --> D1[session에서 회원 ID 확인]
    D1 --> D2[회원 한 명 SELECT]
    D2 --> D3[DTO를 request에 저장]
    D3 --> D4[JSP에서 출력]

    A --> E[회원 탈퇴]
    E --> E1[POST 요청]
    E1 --> E2[DELETE 실행]
    E2 --> E3[session 무효화]
    E3 --> E4[메인 화면으로 redirect]

    A --> F[회원 목록]
    F --> F1[전체 회원 SELECT]
    F1 --> F2[ResultSet 반복]
    F2 --> F3[List DTO 생성]
    F3 --> F4[JSP에서 목록 출력]
```

### 29. DTO

#### 29.1 개념

**DTO**: 테이블 레코드 한 행에 해당하는 데이터를 담아 계층 사이에서 전달하는 객체

> **쉬운 정의:** DTO는 회원 한 명이나 게시글 한 개처럼 관련된 여러 값을 묶어 다른 계층으로 전달하는 객체입니다.

#### 29.2 필요한 이유

- 여러 값을 하나의 객체로 묶어서 전달
- Controller와 DAO 사이의 매개변수 단순화
- 데이터 구조의 명확한 표현
- Spring의 자동 데이터 바인딩과 매핑을 위한 기반

#### 29.3 작성 규칙

- 테이블마다 DTO 클래스 한 개 구성
- 테이블의 열 이름과 DTO 필드 이름의 일치 권장
- 테이블의 SQL 자료형과 Java 필드 자료형의 대응
- 모든 필드를 `private`으로 선언
- 각 필드에 대한 `public` getter와 setter 제공
- 필요할 때마다 새로운 DTO 객체 생성

#### 29.4 테이블과 DTO 대응

| DB 필드 | SQL 자료형 예시 | Java 자료형 예시 |
| --- | --- | --- |
| `id` | `VARCHAR` | `String` |
| `password` | `VARCHAR` | `String` |
| `name` | `VARCHAR` | `String` |
| `role` | `VARCHAR` | `String` |
| `age` | `INT` | `int` 또는 `Integer` |
| `created_at` | `DATETIME` | `LocalDateTime` 또는 `Timestamp` |

#### 29.5 UsersDTO 예시

```java
package model;

public class UsersDTO {

    private String id;
    private String password;
    private String name;
    private String role;

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getRole() {
        return role;
    }

    public void setRole(String role) {
        this.role = role;
    }
}
```

#### 29.6 캡슐화

**캡슐화**: 객체의 내부 데이터를 외부에서 직접 변경하지 못하도록 접근을 제한하는 설계 원칙

> **쉬운 정의:** 캡슐화는 필드를 `private`으로 숨기고 getter·setter 같은 정해진 통로로만 접근하게 하는 방식입니다.

직접 접근이 불가능한 코드

```java
dto.id = "user01";
```

setter와 getter를 이용한 접근

```java
dto.setId("user01");
String id = dto.getId();
```

#### 29.7 객체 생성 범위

수업 기준 정리

- Controller만 하나의 객체를 공유하는 구조로 설명
- DTO는 데이터 한 건마다 새로운 객체 생성
- DAO는 수업 예제에서 요청 처리 과정마다 새로운 객체 생성
- DTO와 DAO에 싱글톤 적용 없음

정확한 Servlet 관점

- Servlet 컨테이너가 URL 매핑별 Servlet 인스턴스를 일반적으로 한 개 생성
- 하나의 Servlet 인스턴스에서 여러 요청 스레드를 동시에 처리
- 직접 작성하는 GoF Singleton 패턴과는 구분되는 컨테이너 관리 객체
- 요청별 데이터를 Controller의 인스턴스 필드에 저장할 경우 동시성 문제 가능성
- 요청별 데이터는 `doGet()`·`doPost()`의 지역변수, request, session 등에 저장

```java
@WebServlet("/login")
public class LoginController extends HttpServlet {

    // 여러 요청이 공유할 수 있으므로 사용자별 데이터 저장 금지
    // private String currentUserId;

    @Override
    protected void doPost(
            HttpServletRequest request,
            HttpServletResponse response) {

        // 요청마다 독립적인 지역변수
        String id = request.getParameter("id");
    }
}
```

시험용 핵심 문장

> Controller는 Servlet 컨테이너가 관리하는 단일 인스턴스를 여러 요청에서 공유하며, DTO와 DAO는 수업 구조에서 필요한 만큼 생성하는 객체

### 30. 여러 레코드와 컬렉션

#### 30.1 고정 배열의 한계

```java
UsersDTO[] users = new UsersDTO[3];
```

- 생성 시 크기 확정
- 기존 배열의 길이 변경 불가
- 더 큰 공간이 필요할 경우 새 배열 생성과 데이터 복사 필요

#### 30.2 ArrayList

**ArrayList**: 원소 수에 따라 내부 저장 공간을 확장할 수 있는 `List` 구현체

> **쉬운 정의:** `ArrayList`는 데이터가 늘어나면 크기도 자동으로 늘어나는 순서가 있는 목록입니다.

**아주 간단한 예시**

```java
List<String> names = new ArrayList<>();
names.add("홍길동");
names.add("김철수");
```

```java
List<UsersDTO> users = new ArrayList<>();
```

- 데이터 개수에 따른 크기 확장
- `add()`, `get()`, `remove()`, `size()` 등의 메서드 제공
- 여러 조회 결과를 Controller에 전달하기 적합한 구조

#### 30.3 여러 레코드 변환

```java
List<UsersDTO> users = new ArrayList<>();

while (rs.next()) {
    UsersDTO dto = new UsersDTO();

    dto.setId(rs.getString("id"));
    dto.setPassword(rs.getString("password"));
    dto.setName(rs.getString("name"));
    dto.setRole(rs.getString("role"));

    users.add(dto);
}
```

#### 30.4 반환 구조

```text
ResultSet의 첫 번째 행  → UsersDTO 객체 1
ResultSet의 두 번째 행  → UsersDTO 객체 2
ResultSet의 세 번째 행  → UsersDTO 객체 3
                           ↓
                     List<UsersDTO>
```

### 31. 회원가입 요청 흐름

#### 31.1 View

```html
<form action="register" method="post">
    <input type="text" name="id">
    <input type="password" name="password">
    <input type="text" name="name">
    <button type="submit">회원가입</button>
</form>
```

#### 31.2 POST 요청

**POST**: 생성 또는 데이터 변경 요청에 주로 사용하는 HTTP 메서드

> **쉬운 정의:** `POST`는 회원가입이나 글쓰기처럼 서버에 데이터를 보내 새로 저장하거나 처리할 때 주로 사용합니다.

- 폼 데이터를 HTTP 요청 body에 포함
- URL 매핑값을 기준으로 Servlet Controller 선택
- `doPost()` 메서드에서 요청 처리

#### 31.3 Controller 매핑

```java
@WebServlet("/register")
public class RegisterController extends HttpServlet {

    @Override
    protected void doPost(
            HttpServletRequest request,
            HttpServletResponse response)
            throws ServletException, IOException {

        // 요청 처리
    }
}
```

#### 31.4 파라미터 추출과 DTO 구성

```java
String id = request.getParameter("id");
String password = request.getParameter("password");
String name = request.getParameter("name");

UsersDTO dto = new UsersDTO();
dto.setId(id);
dto.setPassword(password);
dto.setName(name);
dto.setRole("user");
```

#### 31.5 DAO 호출

```java
UsersDAO dao = new UsersDAO();
int result = dao.register(dto);
```

### 32. DAO

#### 32.1 개념

**DAO**: JDBC 코드와 SQL을 이용해 데이터베이스 접근을 전담하는 객체

> **쉬운 정의:** DAO는 Controller나 Service 대신 DB 연결·SQL 실행·결과 변환을 전담하는 객체입니다.

#### 32.2 필요한 이유

DAO가 없는 구조

```text
RegisterController ─ JDBC 코드
LoginController    ─ JDBC 코드
UpdateController   ─ JDBC 코드
DeleteController   ─ JDBC 코드
```

DAO를 적용한 구조

```text
RegisterController ─┐
LoginController    ─┼─→ UsersDAO ─→ MySQL
UpdateController   ─┤
DeleteController   ─┘
```

#### 32.3 장점

- JDBC 중복 코드 감소
- Controller의 요청 처리 책임과 DB 처리 책임 분리
- SQL 수정 위치의 일원화
- 기능별 메서드 구성
- 유지보수성과 테스트 편의성 향상

#### 32.4 테이블별 모델 구성

```text
users 테이블       → UsersDTO, UsersDAO
products 테이블    → ProductsDTO, ProductsDAO
orders 테이블      → OrdersDTO, OrdersDAO
boards 테이블      → BoardsDTO, BoardsDAO
comments 테이블    → CommentsDTO, CommentsDAO
```

#### 32.5 DTO와 DAO 비교

| 구분 | DTO | DAO |
| --- | --- | --- |
| 목적 | 데이터 보관과 전달 | DB 접근과 SQL 실행 |
| 주요 내용 | 필드, getter, setter | JDBC 코드, CRUD 메서드 |
| 데이터 방향 | 양방향 전달 | DB 입출력 처리 |
| 일반적 단위 | 테이블 한 행 | 테이블 한 개 |

### 33. JDBC와 Connector/J

#### 33.1 JDBC

**JDBC(Java Database Connectivity)**: Java 애플리케이션에서 DBMS에 연결하고 SQL을 실행하기 위한 표준 API

> **쉬운 정의:** JDBC는 Java 프로그램이 데이터베이스에 연결해 SQL을 보내고 결과를 받을 때 사용하는 표준 도구입니다.

**아주 간단한 예시**

```java
Connection conn = DriverManager.getConnection(
    url, user, password
);
```

#### 33.2 Connector/J

**MySQL Connector/J**: Java의 JDBC API와 MySQL 서버 사이의 통신을 담당하는 JDBC 드라이버

> **쉬운 정의:** Connector/J는 Java의 JDBC 명령을 MySQL이 이해할 수 있게 전달해 주는 연결 드라이버입니다.

#### 33.3 준비 절차

1. MySQL Community Downloads 접속
2. Connector/J 선택
3. Archives에서 DB 버전에 맞는 드라이버 선택
4. 운영체제 항목에서 `Platform Independent` 선택
5. ZIP 파일 다운로드와 압축 해제
6. Connector/J JAR 파일 확인
7. Servlet 프로젝트의 라이브러리 경로에 JAR 파일 배치

#### 33.4 Servlet 프로젝트 배치 경로

일반 Dynamic Web Project 구조

```text
WebContent/
└── WEB-INF/
    └── lib/
        └── mysql-connector-j-8.x.x.jar
```

Maven 표준 웹 구조

```text
src/
└── main/
    └── webapp/
        └── WEB-INF/
            └── lib/
```

#### 33.5 버전 관리

- MySQL 서버 버전과 Connector/J 호환성 확인
- DBMS 업그레이드 시 드라이버 버전 점검
- 여러 외부 라이브러리를 직접 관리할 때 발생하는 유지보수 부담
- Spring 프로젝트에서 Maven 또는 Gradle 활용

### 34. 예외 처리

#### 34.1 오류 유형

**Syntax Error**: Java 문법 위반으로 컴파일 단계에서 확인되는 오류

> **쉬운 정의:** Syntax Error는 괄호나 세미콜론처럼 Java 문법을 잘못 써서 실행 전에 발견되는 오류입니다.

**Runtime Error**: 문법상 문제는 없지만 실행 과정에서 발생하는 오류

> **쉬운 정의:** Runtime Error는 컴파일은 성공했지만 프로그램을 실행하는 도중 발생하는 오류입니다.

#### 34.2 JDBC의 대표적인 실행 오류

- DB 서버 중지
- 잘못된 서버 주소 또는 포트
- 존재하지 않는 데이터베이스명
- 잘못된 계정 또는 비밀번호
- Connector/J 누락
- 잘못된 SQL 문법
- 네트워크 연결 실패

#### 34.3 예외 객체

> **쉬운 정의:** 예외는 프로그램 실행 중 생긴 문제를 Java가 객체로 표현한 것입니다. 예외 처리를 하면 프로그램이 갑자기 종료되는 상황에 대응할 수 있습니다.

**아주 간단한 예시**

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("0으로 나눌 수 없습니다.");
}
```

- `ClassNotFoundException`: 지정한 드라이버 클래스를 찾지 못한 경우
- `SQLException`: DB 접속 또는 SQL 실행 과정의 문제

#### 34.4 throws

```java
public void connect() throws ClassNotFoundException, SQLException {
    // JDBC 코드
}
```

#### 34.5 try-catch

```java
try {
    Class.forName("com.mysql.cj.jdbc.Driver");
} catch (ClassNotFoundException e) {
    e.printStackTrace();
}
```

#### 34.6 여러 catch 블록

```java
try {
    // JDBC 코드
} catch (ClassNotFoundException e) {
    System.out.println("Connector/J 파일 확인 필요");
} catch (SQLException e) {
    System.out.println("DB 접속 정보 또는 SQL 확인 필요");
}
```

#### 34.7 다중 예외 처리

```java
try {
    // JDBC 코드
} catch (ClassNotFoundException | SQLException e) {
    e.printStackTrace();
}
```

#### 34.8 finally

**finally**: 예외 발생 여부와 관계없이 마지막에 수행할 코드를 배치하는 블록

> **쉬운 정의:** `finally`는 예외가 생기든 생기지 않든 마지막에 반드시 실행할 정리 코드를 넣는 블록입니다.

```java
try {
    // JDBC 처리
} catch (Exception e) {
    e.printStackTrace();
} finally {
    // JDBC 자원 해제
}
```

#### checked 예외와 unchecked 예외

> **쉬운 정의:** 컴파일러가 처리를 강제하는 예외(checked)와 강제하지 않는 예외(unchecked)

```mermaid
flowchart TD
    T["Throwable"] --> E["Error<br/>복구 불가 오류"]
    T --> EX["Exception"]
    EX --> C["SQLException, IOException<br/>checked"]
    EX --> R["RuntimeException"]
    R --> U["NullPointerException,<br/>IllegalArgumentException<br/>unchecked"]
```

| 구분 | checked | unchecked |
|---|---|---|
| 기준 | `Exception` 상속 (`RuntimeException` 제외) | `RuntimeException` 상속 |
| 처리 강제 | `try-catch` 또는 `throws` 필수 | 강제 없음 |
| 예 | `SQLException`, `IOException` | `NullPointerException`, `IllegalArgumentException` |

- JDBC의 `SQLException`이 checked라서 DAO 메서드마다 `try-catch`·`throws` 필요
- Spring은 DB 예외를 unchecked 예외(`DataAccessException`)로 바꿔 던짐 → 코드가 간결
- `@Transactional`은 기본적으로 unchecked 예외에서만 롤백 (Week13)

#### 예외를 처리하지 않고 넘기는 코드의 문제

```java
try {
    dao.register(dto);
} catch (SQLException e) {
    // 비어 있음: 실패했는데 다음 코드가 성공처럼 진행
}
```

- 실패 원인 기록이 남지 않음, 사용자에게는 성공 화면 표시
- 최소 처리: 로그 기록 + 실패 응답 또는 예외 다시 던지기

### 35. JDBC 4단계

> **쉬운 정의:** JDBC 작업은 보통 드라이버 준비 → DB 연결 → SQL 실행 → 사용한 자원 닫기 순서로 진행됩니다.

```mermaid
flowchart TD
    A[데이터베이스 연동]

    A --> B[JDBC]
    B --> B1[Java의 DB 연결 표준 API]

    A --> C[MySQL Connector J]
    C --> C1[Java와 MySQL을 연결하는 드라이버]

    A --> D[DAO]
    D --> D1[1. 드라이버 로딩]
    D1 --> D2[2. DB 연결]
    D2 --> D3[3. SQL 실행]
    D3 --> D4[4. 자원 해제]

    D3 --> E[PreparedStatement]
    E --> E1[SQL 미리 준비]
    E1 --> E2[물음표에 값 바인딩]
    E2 --> F{SQL 종류}

    F -- SELECT --> G[executeQuery]
    G --> H[ResultSet]

    H --> H1[한 행 조회]
    H1 --> H11[if rs.next]
    H11 --> H12[DTO 또는 null]

    H --> H2[여러 행 조회]
    H2 --> H21[while rs.next]
    H21 --> H22[List DTO]

    F -- INSERT UPDATE DELETE --> I[executeUpdate]
    I --> I1[영향받은 행 수]
```

#### 35.1 드라이버 로딩

```java
Class.forName("com.mysql.cj.jdbc.Driver");
```

**Class.forName()**: 문자열로 지정한 클래스를 JVM에 로딩하는 `static` 메서드

> **쉬운 정의:** `Class.forName()`은 사용할 JDBC 드라이버 클래스를 JVM이 읽어 준비하게 하는 메서드입니다.

> `static` 메서드의 의미와 호출 방식은 [12. static](#12-static) 참고

> [!TIP]
> JDBC 4 이후 환경에서는 서비스 제공자 메커니즘에 따른 드라이버 자동 로딩도 가능  
> 수업 예제에서는 JDBC의 동작 단계를 확인하기 위한 명시적 로딩 방식 사용

#### 35.2 DB 연결

DB 접속에 필요한 세 가지 정보

1. URL
2. 계정
3. 비밀번호

```java
String url = "jdbc:mysql://localhost:3306/spring";
String user = "root";
String password = "환경에 맞는 비밀번호";

Connection con = DriverManager.getConnection(
    url,
    user,
    password
);
```

URL 구성

```text
jdbc:mysql://서버주소:포트번호/데이터베이스명
```

로컬 MySQL 예시

```text
jdbc:mysql://localhost:3306/spring
```

원격 MySQL 예시

```text
jdbc:mysql://192.168.0.10:3306/spring
```

#### 35.3 SQL 실행

```java
String sql = "INSERT INTO users(id, password, name, role) VALUES(?, ?, ?, ?)";
PreparedStatement pstmt = con.prepareStatement(sql);
```

#### 35.4 자원 해제

생성의 역순으로 종료

```text
생성: Connection → PreparedStatement → ResultSet
종료: ResultSet → PreparedStatement → Connection
```

```java
finally {
    try {
        if (rs != null) {
            rs.close();
        }

        if (pstmt != null) {
            pstmt.close();
        }

        if (con != null) {
            con.close();
        }
    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

#### 35.5 지역변수의 범위

문제가 있는 구조

```java
try {
    Connection con = DriverManager.getConnection(url, user, password);
} finally {
    con.close();
}
```

- `con`의 사용 범위가 `try` 블록 내부로 제한
- `finally`에서 접근 불가

수업에서 사용한 구조

```java
Connection con = null;
PreparedStatement pstmt = null;
ResultSet rs = null;

try {
    con = DriverManager.getConnection(url, user, password);
} finally {
    // null 검사 후 close
}
```

#### 35.6 필드와 지역변수의 초기화 차이

| 종류 | 자동 초기화 | 예시 |
| --- | --- | --- |
| 인스턴스 필드 | 지원 | 참조형 `null`, `int` `0`, `boolean` `false` |
| 지역변수 | 미지원 | 사용 전 명시적 초기화 필요 |

#### 35.7 try-with-resources

> **쉬운 정의:** `try-with-resources`는 `Connection`이나 `ResultSet`처럼 사용 후 닫아야 하는 자원을 자동으로 닫아 주는 문법입니다.

현대 Java에서 권장되는 JDBC 자원 관리 방식

```java
String sql = "SELECT id, password, name, role FROM users";

try (
    Connection con = DriverManager.getConnection(url, user, password);
    PreparedStatement pstmt = con.prepareStatement(sql);
    ResultSet rs = pstmt.executeQuery()
) {
    while (rs.next()) {
        // 조회 결과 처리
    }
} catch (SQLException e) {
    e.printStackTrace();
}
```

- 블록 종료 시 `AutoCloseable` 자원의 자동 해제
- 중첩된 `try-finally` 감소
- 수업의 `finally + close()` 구조를 이해한 뒤 적용할 개선 방식

#### 커넥션 풀

> **쉬운 정의:** DB 연결을 미리 여러 개 만들어 두고, 요청이 올 때 빌려 썼다가 돌려받는 방식

- **커넥션 풀(Connection Pool)**: 생성해 둔 DB 연결을 재사용하는 저장소
- `DriverManager.getConnection()`으로 매번 연결 → 연결 생성 비용이 커서 요청이 많으면 느려짐
- 풀을 쓰면 `close()`가 연결을 끊지 않고 풀에 반납
- Spring Boot 기본 커넥션 풀: HikariCP (Week08 DataSource)

### 36. PreparedStatement

#### 36.1 개념

**PreparedStatement**: 플레이스홀더를 포함한 SQL을 미리 준비하고 값을 별도로 바인딩하는 JDBC 객체

> **쉬운 정의:** `PreparedStatement`는 SQL의 값 자리를 `?`로 비워 두고 실제 값을 안전하게 넣어 실행하는 객체입니다.

**아주 간단한 예시**

```java
String sql = "SELECT * FROM member WHERE id = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, "hong");
```

#### 36.2 생성

```java
String sql = "INSERT INTO users(id, password, name, role) VALUES(?, ?, ?, ?)";
PreparedStatement pstmt = con.prepareStatement(sql);
```

#### 36.3 플레이스홀더

**플레이스홀더**: 실행 시 실제 값으로 교체할 위치를 나타내는 `?` 기호

> **쉬운 정의:** 플레이스홀더는 SQL에서 나중에 값이 들어갈 빈자리 표시인 `?`입니다.

```sql
VALUES (?, ?, ?, ?)
```

#### 36.4 값 바인딩

플레이스홀더 번호는 `1`부터 시작

```java
pstmt.setString(1, dto.getId());
pstmt.setString(2, dto.getPassword());
pstmt.setString(3, dto.getName());
pstmt.setString(4, dto.getRole());
```

자료형별 메서드 예시

| Java·SQL 값 | 메서드 예시 |
| --- | --- |
| 문자열 | `setString()` |
| 정수 | `setInt()` |
| 실수 | `setDouble()` |
| 날짜 | `setDate()` |
| 바이너리 대용량 데이터 | `setBlob()` |

#### 36.5 getter 사용 이유

DAO 내부에 Controller의 지역변수 `id`, `password`가 존재하지 않는 구조

```java
pstmt.setString(1, dto.getId());
pstmt.setString(2, dto.getPassword());
```

- Controller에서 전달한 DTO 사용
- DTO의 `private` 필드에 getter로 접근
- Controller와 DAO 사이의 낮은 결합도 유지

#### 36.6 주의점

- 배열 인덱스와 달리 `0`이 아닌 `1`부터 시작
- 모든 플레이스홀더에 값 설정 필요
- 필드 자료형과 setter 메서드의 일치 필요
- SQL 문자열에 사용자 입력값을 직접 이어 붙이는 방식 지양

#### SQL 인젝션

> **쉬운 정의:** 입력칸에 SQL 조각을 넣어 개발자가 의도하지 않은 쿼리를 실행시키는 공격

- **SQL 인젝션(SQL Injection)**: 사용자 입력이 SQL 문법의 일부로 해석되어 쿼리 구조가 바뀌는 취약점

```java
// 문자열 이어 붙이기: 입력값이 SQL 문법이 됨
String sql = "SELECT * FROM users WHERE id='" + id + "' AND pw='" + pw + "'";
```

```text
아이디 입력:   admin
비밀번호 입력: ' OR '1'='1
완성된 SQL:   SELECT * FROM users WHERE id='admin' AND pw='' OR '1'='1'
결과:         '1'='1'이 항상 참 → 비밀번호 없이 조회 성공
```

- `PreparedStatement`: SQL 구조를 먼저 확정하고 `?`에 값만 넣음 → 입력값이 문법으로 해석되지 않음
- JPA `@Query`에서도 문자열을 이어 붙이면 같은 문제 → 파라미터 바인딩(`:title`) 사용

### 37. SQL 실행 메서드

#### 37.1 executeUpdate()

> **쉬운 정의:** `executeUpdate()`는 `INSERT`, `UPDATE`, `DELETE`처럼 데이터를 변경하는 SQL을 실행하고 영향을 받은 행 수를 반환합니다.

INSERT, UPDATE, DELETE 등에 사용

```java
int affectedRows = pstmt.executeUpdate();
```

반환값

- SQL의 영향을 받은 레코드 수
- 회원 한 명 추가 성공 시 일반적으로 `1`
- 조건과 일치하는 레코드가 없을 경우 `0`
- 여러 행 삭제 시 삭제된 행 수

#### 37.2 executeQuery()

> **쉬운 정의:** `executeQuery()`는 `SELECT`를 실행하고 조회 결과를 `ResultSet`으로 반환합니다.

SELECT에 사용

```java
ResultSet rs = pstmt.executeQuery();
```

반환값

- 조회 결과를 담은 `ResultSet`

#### 37.3 메서드 비교

| SQL | 실행 메서드 | 주요 반환값 |
| --- | --- | --- |
| `SELECT` | `executeQuery()` | `ResultSet` |
| `INSERT` | `executeUpdate()` | 추가된 행 수 |
| `UPDATE` | `executeUpdate()` | 변경된 행 수 |
| `DELETE` | `executeUpdate()` | 삭제된 행 수 |

#### SQL 기본 문법 보강

- **JOIN**: 여러 테이블을 공통 컬럼으로 연결해 조회

```sql
-- 게시글 제목과 작성자 이름을 함께 조회
SELECT a.title, u.name
FROM article a
JOIN users u ON a.user_id = u.id;
```

- **GROUP BY**: 같은 값끼리 묶어 집계 (`COUNT`, `SUM`, `AVG`)

```sql
-- 작성자별 게시글 수
SELECT user_id, COUNT(*) FROM article GROUP BY user_id;
```

#### 인덱스

> **쉬운 정의:** 책 뒤의 색인처럼, 원하는 행을 처음부터 끝까지 훑지 않고 바로 찾게 해 주는 자료구조

- `WHERE`·`JOIN`·`ORDER BY`에 자주 쓰는 컬럼에 생성
- 기본키(PK)와 `UNIQUE` 컬럼에는 자동 생성
- 단점: 저장 공간 사용, INSERT·UPDATE 때 인덱스도 함께 갱신 → 모든 컬럼에 만들지 않음

```sql
CREATE INDEX idx_article_title ON article(title);
```

- `LIKE '%검색어%'`처럼 앞에 `%`가 붙으면 인덱스 사용 불가 (Week12 검색)

#### 정규화

> **쉬운 정의:** 같은 데이터가 여러 곳에 중복 저장되지 않도록 테이블을 나누는 설계 방법

- 게시글마다 작성자 이름·이메일을 저장 → 이메일이 바뀌면 그 사람의 모든 게시글 수정 필요
- 작성자 정보는 `users` 테이블에 한 번만 저장, 게시글에는 `user_id`만 저장 → JOIN으로 함께 조회

### 38. ResultSet

#### 38.1 개념

**ResultSet**: SELECT 결과의 행과 열을 순회하며 읽기 위한 JDBC 객체

> **쉬운 정의:** `ResultSet`은 `SELECT`로 조회한 표 형태의 결과를 한 행씩 이동하며 읽는 객체입니다.

**아주 간단한 예시**

```java
ResultSet rs = pstmt.executeQuery();

while (rs.next()) {
    System.out.println(rs.getString("name"));
}
```

#### 38.2 초기 커서 위치

```text
→ 초기 커서
  첫 번째 레코드
  두 번째 레코드
  세 번째 레코드
```

- 최초 위치는 첫 번째 행의 바로 앞
- `next()` 호출 시 다음 행으로 이동
- 이동한 행이 존재할 경우 `true`
- 다음 행이 없을 경우 `false`

#### 38.3 한 행 조회

기본키 또는 유일한 조건을 이용한 조회

```java
if (rs.next()) {
    UsersDTO result = new UsersDTO();

    result.setId(rs.getString("id"));
    result.setPassword(rs.getString("password"));
    result.setName(rs.getString("name"));
    result.setRole(rs.getString("role"));
}
```

대표 사례

- 아이디로 회원 조회
- 아이디와 비밀번호를 이용한 로그인 조회
- 기본키를 이용한 상세 조회

#### 38.4 여러 행 조회

```java
List<UsersDTO> users = new ArrayList<>();

while (rs.next()) {
    UsersDTO dto = new UsersDTO();

    dto.setId(rs.getString("id"));
    dto.setPassword(rs.getString("password"));
    dto.setName(rs.getString("name"));
    dto.setRole(rs.getString("role"));

    users.add(dto);
}
```

대표 사례

- 전체 회원 목록
- 게시글 목록
- 상품 목록
- 검색 결과 목록

#### 38.5 if와 while의 선택

| 조회 조건 | 예상 행 수 | 처리 방식 |
| --- | ---: | --- |
| 기본키 조건 | 0 또는 1 | `if (rs.next())` |
| 유일한 로그인 조건 | 0 또는 1 | `if (rs.next())` |
| WHERE 없는 전체 조회 | 0 이상 | `while (rs.next())` |
| 일반 검색 조건 | 0 이상 | `while (rs.next())` |

### 39. Controller에서 DAO로 분리

#### 39.1 학습 단계

1. `RegisterController`에 JDBC 코드 직접 작성
2. 드라이버 로딩·DB 연결·SQL 실행·자원 해제 확인
3. 반복되는 JDBC 코드를 `UsersDAO`로 이동
4. Controller에서 DAO 객체 생성
5. DTO를 인자로 전달해 DAO 메서드 호출

#### 39.2 RegisterController

```java
String id = request.getParameter("id");
String password = request.getParameter("password");
String name = request.getParameter("name");

UsersDTO dto = new UsersDTO();
dto.setId(id);
dto.setPassword(password);
dto.setName(name);
dto.setRole("user");

UsersDAO dao = new UsersDAO();
int result = dao.register(dto);
```

#### 39.3 UsersDAO.register()

```java
package model;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.SQLException;

public class UsersDAO {

    public int register(UsersDTO dto) {
        Connection con = null;
        PreparedStatement pstmt = null;

        int result = 0;

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");

            con = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/spring",
                "root",
                "환경에 맞는 비밀번호"
            );

            String sql =
                "INSERT INTO users(id, password, name, role) " +
                "VALUES(?, ?, ?, ?)";

            pstmt = con.prepareStatement(sql);
            pstmt.setString(1, dto.getId());
            pstmt.setString(2, dto.getPassword());
            pstmt.setString(3, dto.getName());
            pstmt.setString(4, dto.getRole());

            result = pstmt.executeUpdate();

        } catch (ClassNotFoundException | SQLException e) {
            e.printStackTrace();
        } finally {
            try {
                if (pstmt != null) {
                    pstmt.close();
                }

                if (con != null) {
                    con.close();
                }
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }

        return result;
    }
}
```

#### 39.4 프레임워크와의 연결

JDBC 네 단계 중 여러 DAO에서 반복되는 부분

- 드라이버 로딩
- DB 연결
- 자원 해제

테이블과 기능에 따라 달라지는 부분

- SQL
- 플레이스홀더 값
- 조회 결과 매핑

Spring JDBC 또는 MyBatis 사용 시 기대할 수 있는 변화

- 반복적인 연결과 자원 관리 코드의 라이브러리 처리
- 개발자의 SQL·매핑·비즈니스 로직 집중
- 데이터 소스 설정을 통한 DB 접속 정보 관리

### 40. 로그인 구현

#### 40.1 처리 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant V as login.jsp
    participant C as LoginController
    participant D as UsersDAO
    participant DB as MySQL

    U->>V: 아이디·비밀번호 입력
    V->>C: POST /login
    C->>C: 입력값을 UsersDTO에 저장
    C->>D: login(dto)
    D->>DB: SELECT ... WHERE id=? AND password=?
    DB-->>D: ResultSet
    D-->>C: UsersDTO 또는 null
    C-->>V: 성공 또는 실패 처리
```

#### 40.2 로그인 SQL

```sql
SELECT id, password, name, role
FROM users
WHERE id = ? AND password = ?
```

#### 40.3 UsersDAO.login()

```java
public UsersDTO login(UsersDTO dto) {
    Connection con = null;
    PreparedStatement pstmt = null;
    ResultSet rs = null;

    UsersDTO result = null;

    try {
        Class.forName("com.mysql.cj.jdbc.Driver");

        con = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/spring",
            "root",
            "환경에 맞는 비밀번호"
        );

        String sql =
            "SELECT id, password, name, role " +
            "FROM users " +
            "WHERE id = ? AND password = ?";

        pstmt = con.prepareStatement(sql);
        pstmt.setString(1, dto.getId());
        pstmt.setString(2, dto.getPassword());

        rs = pstmt.executeQuery();

        if (rs.next()) {
            result = new UsersDTO();
            result.setId(rs.getString("id"));
            result.setPassword(rs.getString("password"));
            result.setName(rs.getString("name"));
            result.setRole(rs.getString("role"));
        }

    } catch (ClassNotFoundException | SQLException e) {
        e.printStackTrace();
    } finally {
        try {
            if (rs != null) {
                rs.close();
            }

            if (pstmt != null) {
                pstmt.close();
            }

            if (con != null) {
                con.close();
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    return result;
}
```

#### 40.4 반환값 의미

| 반환값 | 의미 |
| --- | --- |
| 회원 정보가 담긴 `UsersDTO` | 로그인 조건과 일치하는 레코드 존재 |
| `null` | 로그인 조건과 일치하는 레코드 부재 |

#### 40.5 LoginController

```java
String id = request.getParameter("id");
String password = request.getParameter("password");

UsersDTO dto = new UsersDTO();
dto.setId(id);
dto.setPassword(password);

UsersDAO dao = new UsersDAO();
UsersDTO result = dao.login(dto);

if (result != null) {
    HttpSession session = request.getSession();
    session.setAttribute("loginCheck", "OK");
    session.setAttribute("loginUser", result);

    response.sendRedirect("index.jsp");
} else {
    request.setAttribute(
        "loginError",
        "아이디 또는 비밀번호를 확인."
    );

    request.getRequestDispatcher("/login.jsp")
           .forward(request, response);
}
```

#### 40.6 예상 결과

로그인 성공

- DAO에서 회원 정보 DTO 반환
- 세션에 `loginCheck`와 `loginUser` 저장
- 메인 화면으로 이동

로그인 실패

- DAO에서 `null` 반환
- 오류 메시지를 request 영역에 저장
- 로그인 화면으로 forward

#### 비밀번호 해시 저장

> **쉬운 정의:** 비밀번호를 원래대로 되돌릴 수 없는 값으로 바꿔 저장하는 방식

- **해시(Hash)**: 입력을 고정 길이 값으로 바꾸는 단방향 변환. 결과값으로 원래 입력 복원 불가
- **BCrypt**: 비밀번호 저장용 해시 알고리즘. 같은 비밀번호도 매번 다른 결과(솔트 포함), 계산을 일부러 느리게 해서 무작위 대입 공격 방어
- 평문 저장의 문제: DB가 유출되면 모든 비밀번호 노출, 같은 비밀번호를 쓰는 다른 사이트까지 위험

```java
BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
String hash = encoder.encode("1234");      // 회원가입: 해시값을 DB에 저장
boolean ok = encoder.matches("1234", hash); // 로그인: 입력값과 저장된 해시 비교
```

- 로그인 흐름 변화: `WHERE id=? AND pw=?` → `WHERE id=?`로 조회 후 `matches()`로 비교
- `BCryptPasswordEncoder`: Spring Security 라이브러리의 클래스

#### 로그인 실패 메시지

- "아이디 없음"과 "비밀번호 틀림"을 구분해 알려 주면 가입된 아이디를 알아내는 데 악용
- 실무: "아이디 또는 비밀번호가 올바르지 않습니다."처럼 하나로 통일

### 41. 세션과 메뉴 처리

#### 41.1 세션 속성

> **쉬운 정의:** 세션은 서버가 같은 사용자를 구분하면서 로그인 정보 같은 값을 여러 요청에 걸쳐 유지하는 저장 공간입니다.

**아주 간단한 예시**

```java
session.setAttribute("loginUser", "hong");
String user = (String) session.getAttribute("loginUser");
```

```java
session.setAttribute("loginCheck", "OK");
session.setAttribute("loginUser", result);
```

| 속성명 | 값 | 용도 |
| --- | --- | --- |
| `loginCheck` | `"OK"` | 로그인 상태 확인 |
| `loginUser` | `UsersDTO` | 현재 로그인 회원 정보 확인 |

#### 41.2 top.jsp 메뉴 분기

```jsp
<%
String loginCheck =
    (String) session.getAttribute("loginCheck");

boolean loggedIn = "OK".equals(loginCheck);
%>

<% if (loggedIn) { %>
    <a href="logout">로그아웃</a>
    <a href="mypage">마이페이지</a>
<% } else { %>
    <a href="login.jsp">로그인</a>
    <a href="register.jsp">회원가입</a>
<% } %>
```

#### 41.3 null 안전 비교

권장 방식

```java
"OK".equals(loginCheck)
```

주의가 필요한 방식

```java
loginCheck.equals("OK")
```

- `loginCheck`가 `null`인 경우 `NullPointerException` 가능성
- 상수를 앞에 배치한 `equals()` 비교 권장

#### 41.4 로그아웃

```java
HttpSession session = request.getSession(false);

if (session != null) {
    session.invalidate();
}

response.sendRedirect("index.jsp");
```

- 별도 DB 작업이 없는 기능
- DAO 호출 불필요
- 세션 무효화 후 메인 화면 이동

### 42. 과제 요구사항

#### 42.1 공통 메뉴 변경

로그아웃 상태

- `로그인` 메뉴 표시
- `회원가입` 메뉴 표시

로그인 상태

- `로그아웃` 메뉴 표시
- `마이페이지` 메뉴 표시
- 조건에 따라 `회원 목록` 메뉴 표시

#### 42.2 마이페이지

화면 요구사항

- 현재 로그인 회원의 정보 표시
- `id` 읽기 전용 처리
- `password` 수정 가능
- `name` 수정 가능
- `role` 수정 가능
- 변경 버튼 제공
- 회원 탈퇴 버튼 제공

JSP 예시

```jsp
<input
    type="text"
    name="id"
    value="${sessionScope.loginUser.id}"
    readonly
>

<input
    type="password"
    name="password"
    value="${sessionScope.loginUser.password}"
>

<input
    type="text"
    name="name"
    value="${sessionScope.loginUser.name}"
>

<input
    type="text"
    name="role"
    value="${sessionScope.loginUser.role}"
>
```

수정 SQL

```sql
UPDATE users
SET password = ?, name = ?, role = ?
WHERE id = ?
```

필요 구성

- 마이페이지 JSP
- 마이페이지 조회 Controller
- 회원정보 수정 Controller
- `UsersDAO.update()`

#### 42.3 회원 탈퇴

탈퇴 버튼 예시

```html
<button type="button" onclick="deleteAccount()">
    회원 탈퇴
</button>

<script>
function deleteAccount() {
    if (confirm("탈퇴하시겠습니까?")) {
        location.href = "delete-account";
    }
}
</script>
```

탈퇴 SQL

```sql
DELETE FROM users
WHERE id = ?
```

처리 순서

1. 탈퇴 확인 메시지 표시
2. 로그인 회원의 아이디 확인
3. DAO의 삭제 메서드 호출
4. 영향을 받은 행 수 확인
5. 성공 시 세션 무효화
6. 메인 화면 이동

필요 구성

- 탈퇴 버튼
- 회원 탈퇴 Controller
- `UsersDAO.delete()`

#### 42.4 회원 목록

기본 요구사항

- 로그인 상태에서만 메뉴 표시
- WHERE 절 없는 SELECT 사용
- 조회 결과를 `List<UsersDTO>`에 저장
- 회원 목록 JSP에서 반복 출력

권한 확장 요구사항

- `role`이 `admin`인 회원에게만 메뉴 표시
- Controller에서도 관리자 권한 재검사
- JSP의 메뉴 숨김만으로 권한 검사를 끝내지 않는 구성

관리자 판별 예시

```jsp
<%@ page import="model.UsersDTO" %>

<%
UsersDTO loginUser =
    (UsersDTO) session.getAttribute("loginUser");

boolean admin =
    loginUser != null &&
    "admin".equals(loginUser.getRole());
%>

<% if (admin) { %>
    <a href="users">회원 목록</a>
<% } %>
```

회원 목록 SQL

```sql
SELECT id, password, name, role
FROM users
```

DAO 메서드 반환형

```java
public List<UsersDTO> findAll()
```

Controller 처리 예시

```java
UsersDAO dao = new UsersDAO();
List<UsersDTO> users = dao.findAll();

request.setAttribute("users", users);
request.getRequestDispatcher("/users.jsp")
       .forward(request, response);
```

필요 구성

- 회원 목록 메뉴
- 회원 목록 Controller
- 회원 목록 JSP
- `UsersDAO.findAll()`

#### 42.5 DAO 메서드 구성 예시

```java
public class UsersDAO {

    public int register(UsersDTO dto) {
        return 0;
    }

    public UsersDTO login(UsersDTO dto) {
        return null;
    }

    public UsersDTO findById(String id) {
        return null;
    }

    public int update(UsersDTO dto) {
        return 0;
    }

    public int delete(String id) {
        return 0;
    }

    public List<UsersDTO> findAll() {
        return new ArrayList<>();
    }
}
```

#### 42.6 강의 내용과 과제 확장 구분

강의에서 직접 다룬 중심 기능

- DTO 구성
- 회원가입용 INSERT
- Controller 내부 JDBC 작성
- JDBC 코드를 DAO로 분리
- 로그인용 SELECT
- 로그인 결과 DTO 반환
- `ResultSet`의 `if` 처리

과제로 확장하는 기능

- 로그인 상태별 메뉴 변경
- 마이페이지
- 회원정보 UPDATE
- 회원 탈퇴 DELETE
- 전체 회원 SELECT
- `List<UsersDTO>`와 `while (rs.next())`
- 관리자 권한 기반 회원 목록 메뉴

#### 마이페이지·탈퇴의 사용자 기준

- 수정·탈퇴 대상: 요청 파라미터가 아니라 세션의 로그인 사용자에서 가져옴
- 파라미터로 받으면 `id` 값만 바꿔 다른 사람 계정을 수정·삭제 가능

```java
// 세션에 저장된 로그인 사용자 기준으로 탈퇴 처리
UsersDTO loginUser = (UsersDTO) request.getSession().getAttribute("loginUser");
dao.delete(loginUser.getId());
```

- **IDOR(Insecure Direct Object Reference)**: 요청 값만 바꿔 다른 사용자의 데이터에 접근할 수 있는 취약점 (Week13 인증과 권한)

### 43. Servlet 프로젝트 구조

```text
project/
├── src/
│   ├── controller/
│   │   ├── RegisterController.java
│   │   ├── LoginController.java
│   │   ├── LogoutController.java
│   │   ├── MyPageController.java
│   │   ├── UpdateUserController.java
│   │   ├── DeleteAccountController.java
│   │   └── UsersController.java
│   └── model/
│       ├── UsersDTO.java
│       └── UsersDAO.java
└── WebContent/
    ├── index.jsp
    ├── login.jsp
    ├── register.jsp
    ├── mypage.jsp
    ├── users.jsp
    ├── top.jsp
    └── WEB-INF/
        └── lib/
            └── mysql-connector-j-8.x.x.jar
```

기능별 연결

```text
회원가입
├── register.jsp
├── RegisterController
└── UsersDAO.register()

로그인
├── login.jsp
├── LoginController
└── UsersDAO.login()

로그아웃
└── LogoutController

마이페이지
├── mypage.jsp
├── MyPageController
├── UpdateUserController
├── UsersDAO.findById()
└── UsersDAO.update()

회원 탈퇴
├── DeleteAccountController
└── UsersDAO.delete()

회원 목록
├── users.jsp
├── UsersController
└── UsersDAO.findAll()
```

### 44. 빌드 도구와 의존성

#### 44.1 빌드 관련 용어의 처음 등장 (Week02)

- Week02에서 Build·Library·Framework·Build Tool 개념 소개
- Week06에서 Maven·Gradle의 의존성 관리로 확장
- Week07~09에서 Spring Boot 프로젝트의 `build.gradle`로 실제 사용

#### 44.2 빌드

**빌드**: 소스 컴파일, 의존성 연결, 테스트, 패키징 등을 거쳐 실행 가능한 결과물을 만드는 과정

> **쉬운 정의:** 빌드는 작성한 소스 코드와 필요한 라이브러리를 모아 실행하거나 배포할 수 있는 결과물로 만드는 과정입니다.

```text
.java → .class
.java 파일들 → .jar 또는 .war
```

```mermaid
flowchart LR
    A[Java Source<br/>.java] -->|Compile| B[Bytecode<br/>.class]
    B -->|Packaging| C[실행·배포 File<br/>.jar]
    B -->|Web Packaging| D[Web 배포 File<br/>.war]
```

#### 44.3 Library

**Library**: 프로그램에서 필요한 기능을 개발자가 호출해 사용하는 코드 모음

> **쉬운 정의:** Library는 필요한 기능을 가져와 개발자 코드에서 직접 호출해 사용하는 도구 모음입니다.

예시

- Gson
- Lombok
- MySQL Connector/J

#### 44.4 Framework

**Framework**: 프로그램의 전체 구조와 실행 흐름을 제공하고, 정해진 지점에서 개발자의 코드를 호출하는 기반

> **쉬운 정의:** Framework는 프로그램의 기본 구조와 실행 순서를 잡아 두고 필요한 부분에 개발자가 코드를 채우게 하는 틀입니다.

예시

- Spring Framework
- Spring Boot

#### 44.5 Build Tool

**Build Tool**: Compile, Test, Packaging 등의 Build 과정과 Library Dependency를 관리하는 도구

> **쉬운 정의:** Build Tool은 컴파일·테스트·패키징과 라이브러리 다운로드를 자동으로 처리하는 도구입니다.

예시

- Maven
- Gradle

#### 44.6 개념 비교

| 구분 | 역할 | 예시 |
| --- | --- | --- |
| Build | Code Compile과 결과물 생성 과정 | `.class`, `.jar`, `.war` |
| Library | 필요한 기능을 가져와 사용 | Gson, Lombok, Connector/J |
| Framework | Application 구조와 실행 흐름 제공 | Spring, Spring Boot |
| Build Tool | Build와 Library Dependency 관리 | Maven, Gradle |

#### 44.7 Maven과 Gradle

| 도구 | 대표 설정 파일 | 특징 |
| --- | --- | --- |
| Maven | `pom.xml` | XML 기반 의존성·빌드 설정 |
| Gradle | `build.gradle` | Groovy 또는 Kotlin DSL 기반 설정 |

#### 44.8 역할

- 외부 라이브러리 자동 다운로드
- 라이브러리 버전 관리
- 의존 라이브러리 연결
- 프로젝트 빌드 자동화
- 직접 JAR 파일을 복사하는 작업의 감소

#### 44.9 Spring과의 연결

- Spring Framework 자체도 여러 라이브러리의 조합
- Maven 또는 Gradle 설정으로 JDBC 드라이버 추가
- 반복적인 JDBC 기반 기능을 프레임워크와 라이브러리에서 지원
- 개발자의 주요 관심사를 SQL과 비즈니스 로직에 집중

#### 44.10 수동 라이브러리 관리의 문제

Servlet 프로젝트의 수동 방식

```text
1. 라이브러리 제공 사이트 탐색
2. 프로젝트와 호환되는 버전 선택
3. ZIP 또는 JAR 다운로드
4. 압축 해제
5. JAR 파일을 WEB-INF/lib에 복사
6. 버전 변경 시 기존 JAR 제거와 새 JAR 교체
```

주요 문제

- 프로젝트마다 같은 JAR 파일의 반복 복사
- 라이브러리 버전 확인과 교체 부담
- 라이브러리가 의존하는 다른 라이브러리의 추가 탐색
- 서로 호환되지 않는 버전의 혼합 가능성
- 개발자 PC마다 다른 라이브러리 상태
- 저장소에 큰 JAR 파일이 함께 포함될 가능성
- 프로젝트 재현과 협업의 어려움

#### 44.11 의존성

**의존성(Dependency)**: 프로젝트가 컴파일되거나 실행되기 위해 필요한 외부 라이브러리

> **쉬운 정의:** 의존성은 내 프로젝트가 제대로 동작하기 위해 빌려 쓰는 외부 라이브러리입니다.

**아주 간단한 예시**

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
}
```

직접 의존성

```text
현재 프로젝트 → MySQL Connector/J
```

전이 의존성

```text
현재 프로젝트 → 라이브러리 A → 라이브러리 B
```

**전이 의존성(Transitive Dependency)**: 직접 선택한 라이브러리가 내부적으로 필요로 하는 또 다른 라이브러리

> **쉬운 정의:** 전이 의존성은 내가 추가한 라이브러리가 다시 필요로 해서 함께 설치되는 다른 라이브러리입니다.

Maven·Gradle의 처리

- 설정 파일에 직접 의존성 선언
- 원격 저장소에서 필요한 파일 검색
- 직접 의존성과 전이 의존성 다운로드
- 로컬 캐시에 저장
- 컴파일·테스트·실행 classpath에 연결
- 같은 프로젝트를 받은 다른 개발자 환경에서 의존성 재구성

#### 44.12 의존성 좌표

Maven 계열 저장소의 라이브러리 식별값

| 항목 | 의미 | MySQL 예시 |
| --- | --- | --- |
| `groupId` | 제작 조직 또는 그룹 | `com.mysql` |
| `artifactId` | 라이브러리 이름 | `mysql-connector-j` |
| `version` | 사용할 버전 | 프로젝트 환경에 맞는 버전 |

세 값을 합친 GAV 좌표

```text
com.mysql:mysql-connector-j:사용버전
```

#### 44.13 Maven

**Maven**: `pom.xml`에 프로젝트 정보, 의존성, 플러그인, 빌드 절차를 선언하는 빌드 도구

> **쉬운 정의:** Maven은 `pom.xml`에 필요한 라이브러리와 빌드 설정을 적어 프로젝트를 관리하는 도구입니다.

주요 특징

- XML 기반 설정
- 표준 디렉터리 구조와 생명주기 중심
- 정해진 관례에 따른 일관된 빌드
- 의존성의 `groupId`, `artifactId`, `version` 선언

MySQL Connector/J 선언 예시

```xml
<dependencies>
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version>프로젝트에서 사용할 버전</version>
    </dependency>
</dependencies>
```

대표 생명주기 단계

```text
validate → compile → test → package → verify → install → deploy
```

| 단계 | 역할 |
| --- | --- |
| `compile` | 소스 코드 컴파일 |
| `test` | 테스트 실행 |
| `package` | JAR 또는 WAR 생성 |
| `install` | 결과물을 로컬 Maven 저장소에 등록 |
| `deploy` | 결과물을 원격 저장소에 배포 |

대표 명령

```bash
mvn compile
mvn test
mvn package
```

#### 44.14 Gradle

**Gradle**: `build.gradle` 또는 `build.gradle.kts`에 의존성과 빌드 작업을 선언하는 빌드 도구

> **쉬운 정의:** Gradle은 `build.gradle` 파일에 필요한 라이브러리와 실행 작업을 적어 빌드를 자동화하는 도구입니다.

주요 특징

- Groovy DSL 또는 Kotlin DSL 기반 설정
- Task 그래프 기반 빌드
- 유연한 사용자 정의
- 증분 빌드와 빌드 캐시 지원
- Maven 저장소의 라이브러리 활용 가능

Groovy DSL 예시

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.mysql:mysql-connector-j:프로젝트에서-사용할-버전'
}
```

Kotlin DSL 예시

```kotlin
repositories {
    mavenCentral()
}

dependencies {
    implementation("com.mysql:mysql-connector-j:프로젝트에서-사용할-버전")
}
```

대표 명령

```bash
gradle build
gradle test
```

Gradle Wrapper 사용 예시

```bash
./gradlew build
./gradlew test
```

#### 44.15 Maven과 Gradle 비교

| 구분 | Maven | Gradle |
| --- | --- | --- |
| 기본 설정 파일 | `pom.xml` | `build.gradle`, `build.gradle.kts` |
| 설정 형식 | XML | Groovy DSL, Kotlin DSL |
| 빌드 모델 | 생명주기 중심 | Task 그래프 중심 |
| 장점 | 표준화, 명확한 관례, 예측 가능한 구조 | 유연성, 간결한 설정, 증분 빌드 |
| 공통 역할 | 의존성 관리, 컴파일, 테스트, 패키징, 배포 자동화 | 의존성 관리, 컴파일, 테스트, 패키징, 배포 자동화 |

도구 선택 기준

- 팀과 기존 프로젝트의 표준
- 빌드 설정의 복잡도
- 커스텀 빌드 작업 필요성
- 학습 환경과 조직의 운영 방식

수업의 핵심

- Maven과 Gradle 중 어느 하나만 정답이라는 의미가 아닌 선택 가능한 대표 빌드 도구
- Servlet 수동 JAR 관리와 달리 설정 파일을 통한 자동 의존성 관리
- 라이브러리명과 버전을 선언하면 다운로드·연결·버전 관리를 도구에서 담당

#### 44.16 빌드 도구의 처리 흐름

```mermaid
flowchart LR
    A[pom.xml 또는 build.gradle] --> B[의존성 좌표 해석]
    B --> C[원격 저장소 검색]
    C --> D[라이브러리와 전이 의존성 다운로드]
    D --> E[로컬 캐시 저장]
    E --> F[classpath 연결]
    F --> G[컴파일·테스트·패키징]
```

#### 44.17 시험 답안 형태

질문: Maven과 Gradle의 역할

> 프로젝트에 필요한 외부 라이브러리와 버전을 설정 파일에 선언하고, 해당 라이브러리와 전이 의존성을 자동으로 내려받아 classpath에 연결하며, 컴파일·테스트·패키징 등의 빌드 과정까지 자동화하는 도구

질문: Servlet의 수동 라이브러리 관리와 차이

> Servlet 실습의 수동 방식은 JAR 파일을 직접 다운로드해 `WEB-INF/lib`에 복사하고 버전도 직접 교체하는 방식이며, Maven·Gradle 방식은 설정 파일의 의존성 선언을 기준으로 다운로드와 버전 연결을 자동 처리하는 방식

질문: Maven과 Gradle의 대표 설정 파일

```text
Maven  → pom.xml
Gradle → build.gradle 또는 build.gradle.kts
```

질문: MySQL 버전 변경 시 처리

```text
수동 방식    → 새 Connector/J 다운로드와 JAR 직접 교체
Maven 방식   → pom.xml의 version 변경
Gradle 방식  → build.gradle의 의존성 version 변경
```

질문: Spring에서 빌드 도구가 중요한 이유

> Spring과 관련 라이브러리의 수가 많고 라이브러리 사이의 의존 관계도 존재하므로, 의존성 해석과 버전 관리, 빌드 재현을 Maven 또는 Gradle에 맡기기 위한 목적

#### 44.18 캐시 위치 주의

```text
Gradle 기본 캐시: ~/.gradle/caches
Maven 기본 저장소: ~/.m2/repository
```

Gradle이 항상 `.m2` 폴더에 라이브러리를 저장하는 것은 아님

#### 44.19 Spring Boot 프로젝트에서의 Gradle (Week07~09)

- 수업 표현: "라이브러리가 필요하면 Gradle한테 시키면 된다"
- 순서: `build.gradle`의 `dependencies`에 선언 추가 → Gradle 새로고침(Refresh) → Gradle이 다운로드·연결·빌드 처리
- JAR 직접 검색·다운로드 불필요

실습 프로젝트 `articleProjectC/build.gradle`의 의존성

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-h2console'
    implementation 'org.springframework.boot:spring-boot-micrometer-tracing-brave'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-mustache'
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    implementation 'io.micrometer:micrometer-tracing-bridge-brave'
    runtimeOnly 'com.h2database:h2'
    testImplementation 'org.springframework.boot:spring-boot-micrometer-tracing-test'
    testImplementation 'org.springframework.boot:spring-boot-starter-mustache-test'
    testImplementation 'org.springframework.boot:spring-boot-starter-webmvc-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
```

| 선언 키워드 | 의미 |
| --- | --- |
| `implementation` | 컴파일·실행 모두 필요 |
| `runtimeOnly` | 실행 시에만 필요 (예: H2 드라이버) |
| `compileOnly` | 컴파일 시에만 필요 (예: Lombok) |
| `annotationProcessor` | 컴파일 중 어노테이션 처리 (예: Lombok 코드 생성) |
| `testImplementation` | 테스트 코드에서만 필요 |

Lombok 추가 예시 (Week09, 실행 전)

```gradle
dependencies {
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
}
```

- Spring Boot 의존성 관리 플러그인이 버전을 관리하므로 버전 생략 가능
- 잘못 외우기 쉬운 표현: `Grade` (×) → `Gradle` (○), Gradle은 라이브러리가 아닌 빌드·의존성 관리 도구

---

## 7부 3계층과 Spring MVC · Week07

### 45. 엔터프라이즈 3계층

#### 45.1 개념

**엔터프라이즈급 시스템**: 기업의 대규모 업무를 처리하기 위해 여러 팀이 계층별로 나누어 개발·운영하는 시스템

> **쉬운 정의:** 엔터프라이즈급 시스템은 많은 사용자와 복잡한 업무를 안정적으로 처리하도록 역할을 여러 계층으로 나눈 대규모 시스템입니다.

#### 45.2 왜 계층을 나누는가

- 한 클래스가 요청 처리, 업무 판단, SQL 실행까지 모두 담당하면 코드가 복잡해짐
- 화면이나 데이터베이스 기술이 변경될 때 전체 코드를 함께 수정해야 함
- 여러 개발팀이 동시에 작업하기 어려움
- 각 계층의 책임을 분리하여 개발·테스트·유지보수를 쉽게 만들기 위한 구조

#### 45.3 전체 구조

```mermaid
flowchart TB
    User["사용자 / 클라이언트"]

    subgraph PL["1. Presentation Layer (표현 계층)"]
        DS["DispatcherServlet<br/>(요청을 받아 분배하는 프론트 컨트롤러)"]
        HM["Handler Mapping<br/>(요청을 처리할 컨트롤러 검색)"]
        C["Controller<br/>(요청 처리 컨트롤러)"]
        MV["ModelAndView<br/>(데이터와 화면 정보)"]
        VR["View Resolver<br/>(화면 파일 검색기)"]
        V["View<br/>(사용자에게 보여줄 화면)"]

        DS --> HM
        HM --> C
        C --> MV
        MV --> DS
        DS --> VR
        VR --> V
    end

    subgraph SL["2. Service Layer / Business Layer<br/>(서비스 계층 / 비즈니스 계층)"]
        SI["Service Interface<br/>(서비스 인터페이스)"]
        SIM["Service Implementation<br/>(비즈니스 로직 구현체)"]

        SI --> SIM
    end

    subgraph DAL["3. Data Access Layer / Repository Layer<br/>(데이터 접근 계층 / 저장소 계층)"]
        DI["DAO Interface<br/>(데이터 접근 객체 인터페이스)"]
        DIM["DAO Implementation<br/>(데이터 접근 객체 구현체)"]

        DI --> DIM
    end

    DB[("Database<br/>(데이터베이스)")]
    DOMAIN["Domain Object / Domain Model<br/>(도메인 객체 / 도메인 모델)"]
    DATA["VO / DTO / Entity<br/>(값 객체 / 데이터 전달 객체 / 엔티티)"]

    User -->|"HTTP 요청"| DS
    C --> SI
    SIM --> DI
    DIM -->|"SQL 실행"| DB

    DB -->|"조회 결과"| DIM
    V -->|"HTTP 응답"| User

    C <-.-> DATA
    SIM <-.-> DOMAIN
    DIM <-.-> DATA
```

```mermaid
flowchart TB
    CLIENT["클라이언트 / 브라우저"]

    PL["Presentation Layer<br/>요청 접수 · 응답"]
    SL["Service / Business Layer<br/>업무 규칙 · 처리 순서"]
    DAL["Data Access / Repository Layer<br/>DB 접근 · CRUD"]
    DB[("Database")]

    CLIENT -->|"HTTP 요청"| PL
    PL -->|"서비스 호출"| SL
    SL -->|"데이터 작업 요청"| DAL
    DAL -->|"SQL / ORM"| DB

    DB -->|"조회 결과"| DAL
    DAL -->|"DTO / Entity"| SL
    SL -->|"처리 결과"| PL
    PL -->|"HTTP 응답"| CLIENT
```

#### 45.4 실행 예시

사용자가 로그인을 요청한 상황

1. Presentation Layer가 아이디와 비밀번호 수신
2. Service Layer가 로그인 업무 규칙 수행
3. Data Access Layer가 데이터베이스에서 회원 조회
4. Service Layer가 로그인 성공 여부 판단
5. Presentation Layer가 성공 화면 또는 실패 결과 응답

#### 45.5 Presentation Layer

##### 45.5.1 개념

**Presentation Layer**: 클라이언트의 요청을 받고 시스템의 처리 결과를 응답하는 계층

> **쉬운 정의:** Presentation Layer는 사용자 요청을 가장 먼저 받고 처리 결과를 화면이나 데이터로 돌려주는 입구입니다.

##### 45.5.2 비유

은행의 `창구` 역할

- 고객의 요청 접수
- 담당 업무로 연결
- 처리 결과 전달

##### 45.5.3 핵심 역할

- URL과 HTTP Method에 맞는 Controller 연결
- 요청 데이터 수신
- Service 호출
- View에 전달할 데이터 저장
- HTML 또는 JSON 응답

##### 45.5.4 대표 구성요소

- `DispatcherServlet`
- `HandlerMapping`
- `Controller`
- `Model`
- `ViewResolver`
- `View`

##### 45.5.5 핵심 객체 표시

```java
@Controller
public class LoginController {
    // 요청을 처리할 메서드
}
```

##### 45.5.6 시험 답안

> Presentation Layer는 클라이언트의 요청을 받고 Controller에 연결하며 처리 결과를 응답하는 계층이다.

##### 45.5.7 주의점

- 대부분 웹으로 구현되지만 Presentation Layer가 반드시 웹이어야 하는 것은 아님
- Spring 전체가 Presentation Layer인 것은 아님
- Spring MVC는 Spring 시스템 중 Presentation Layer 구현에 사용되는 기술

#### 45.6 Service Layer

##### 45.6.1 개념

**Service Layer / Business Layer**: 시스템의 실제 업무 규칙과 처리 순서를 구현하는 계층

> **쉬운 정의:** Service Layer는 회원가입 조건이나 주문 처리 순서처럼 서비스의 실제 업무 규칙을 실행하는 계층입니다.

##### 45.6.2 왜 필요한가

Controller가 업무 규칙까지 직접 처리하면 다음 문제가 발생

- Controller 코드 증가
- 같은 업무 규칙을 여러 Controller에서 중복 작성
- 웹이 아닌 다른 방식으로 기능을 사용할 때 재사용하기 어려움
- 여러 DB 작업을 하나의 업무 단위로 관리하기 어려움

##### 45.6.3 로그인 예시

- 아이디와 비밀번호 검증
- 탈퇴·휴면·잠금 회원 확인
- 로그인 실패 횟수 증가
- 로그인 성공 기록 저장
- 여러 Repository 호출 순서 조정
- 트랜잭션 관리

##### 45.6.4 핵심 객체 표시

```java
@Service
public class LoginService {
    // 로그인 업무 규칙
}
```

##### 45.6.5 시험 답안

> Service Layer는 비즈니스 로직을 처리하고 여러 데이터 접근 작업의 순서와 트랜잭션을 관리하는 계층이다.

#### 45.7 Data Access Layer

##### 45.7.1 개념

**Data Access Layer / Repository Layer**: 데이터베이스 연결과 데이터의 조회·저장·수정·삭제를 담당하는 계층

> **쉬운 정의:** Data Access Layer는 DB에서 데이터를 읽고 저장·수정·삭제하는 일을 담당하는 계층입니다.

##### 45.7.2 핵심 역할

- DB 연결
- `SELECT`, `INSERT`, `UPDATE`, `DELETE` 수행
- 조회 결과를 DTO 또는 Entity로 변환
- Service Layer에 결과 반환

##### 45.7.3 Servlet과 Spring의 차이

```text
Servlet 방식
개발자가 DAO 클래스와 JDBC 코드를 직접 작성

Spring 방식
JPA, MyBatis, Spring JDBC 등을 이용하여 반복적인 DB 접근 코드 감소
```

##### 45.7.4 핵심 객체 표시

```java
@Repository
public class UserRepository {
    // 데이터베이스 접근
}
```

##### 45.7.5 시험 답안

> Data Access Layer는 DAO의 역할을 수행하며 데이터베이스 연동과 CRUD를 담당하는 계층이다.

#### 45.8 은행 비유 (Week08)

| 계층 | 은행의 역할 | 대표 구성 |
| --- | --- | --- |
| Presentation | 창구: 고객 요청 접수·결과 전달 | `@Controller`, `@RestController` |
| Service | 업무 부서: 잔액 확인·송금 가능 여부 판단 | `@Service` |
| Data Access | 기록 관리 부서: 고객 정보·거래 기록 저장 | `@Repository`, Repository 인터페이스 |

#### 45.9 Data Access 계층의 대표 기술

| 기술 | 특징 |
| --- | --- |
| JDBC | Java의 기본 DB 접근 API |
| Spring JDBC | JDBC 반복 코드 감소 |
| MyBatis | SQL 중심 데이터 매핑 프레임워크 |
| JPA | 객체·테이블 매핑 표준 명세 |
| Hibernate | JPA 구현체인 ORM 프레임워크 |
| Spring Data JPA | JPA 기반 Repository 개발 지원 |

- 실습 선택: **Spring Data JPA** (Week09부터 Entity·Repository 작성)

**DAO**: 데이터 접근 코드를 분리한 객체

> **쉬운 정의:** DAO는 Controller나 Service 대신 DB 연결·SQL 실행·결과 변환을 전담하는 객체입니다.

**Repository**: 저장소. 데이터 저장·조회를 컬렉션처럼 다루도록 추상화한 구성요소

> **쉬운 정의:** Repository는 데이터 저장 위치의 세부 코드를 감추고 저장·조회 기능을 쉽게 사용하게 해 주는 구성요소입니다.

- 두 개념은 유사한 역할이지만 완전히 같은 개념은 아님

#### 45.10 DataSource

**DataSource**: DB 연결 정보를 바탕으로 애플리케이션에 DB 연결(Connection)을 제공하는 객체

> **쉬운 정의:** DataSource는 DB 주소와 계정 정보를 관리하며 필요할 때 사용할 DB 연결을 제공하는 객체입니다.

필요한 연결 정보

- DB 주소(IP 또는 호스트명), 포트, 데이터베이스 이름
- 사용자 계정
- 비밀번호
- JDBC 드라이버와 URL

```properties
# MySQL 예시
spring.datasource.url=jdbc:mysql://localhost:3306/school
spring.datasource.username=root
spring.datasource.password=example

# H2 인메모리 예시
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
```

- Week06 JDBC의 `DriverManager.getConnection(url, user, password)` 세 정보와 같은 역할
- DataSource는 정보 문자열 자체가 아닌 연결을 제공하는 객체·인터페이스
- 실제 비밀번호·API 키는 GitHub에 커밋하지 않고 환경 변수 등으로 관리

#### 계층 간 의존 방향

- 호출 방향: Controller → Service → Repository(DAO) → DB, 한 방향만 허용
- 아래 계층은 위 계층을 모름: Repository가 Service를, Service가 Controller를 호출하지 않음
- Controller가 Repository를 직접 호출하면 비즈니스 규칙이 여러 Controller에 흩어짐
- 효과: DB 기술을 바꾸면 Repository만, 화면을 JSON API로 바꾸면 Controller만 수정

#### HikariCP

- Spring Boot가 기본으로 사용하는 커넥션 풀 구현체 (Week06 커넥션 풀)
- `spring-boot-starter-jdbc`·`spring-boot-starter-data-jpa`를 추가하면 DataSource로 자동 설정
- 주요 설정: `spring.datasource.hikari.maximum-pool-size` (기본값 10)

### 46. DTO·VO·Entity

#### 46.1 DTO

**DTO(Data Transfer Object)**: 계층 또는 객체 사이에서 전달할 데이터를 담는 객체

> **쉬운 정의:** DTO는 화면·Controller·Service·DAO 사이에서 값을 한꺼번에 옮기는 데이터 상자입니다.

```text
Controller → Service → Repository
            DTO 이동
```

#### 46.2 VO

**VO(Value Object)**: 하나의 값을 표현하는 객체

> **쉬운 정의:** VO는 금액·주소처럼 값 자체가 의미를 가지며 같은 값이면 같은 것으로 보는 객체입니다.

- 강의에서는 DTO와 비슷한 데이터 운반 객체로 설명
- 실무에서는 값의 불변성과 값 동등성을 강조하는 별도 개념으로 사용 가능

#### 46.3 Entity

**Entity**: 데이터베이스 테이블의 데이터와 연결되는 영속 객체

> **쉬운 정의:** Entity는 DB 테이블의 한 행과 연결되어 저장·조회에 사용되는 객체입니다.

**아주 간단한 예시**

```java
@Entity
class Member {
    @Id
    Long id;

    String name;
}
```

#### 46.4 구분

| 객체 | 중심 역할 |
| --- | --- |
| DTO | 데이터 전달 |
| VO | 값 표현 |
| Entity | DB 데이터와 매핑 |

#### 46.5 시험 기준

> DTO 또는 VO는 이동해야 할 데이터를 담아 계층 사이에 전달하는 객체이다.

#### 46.6 Week09에서 확인한 Entity

- JPA의 Entity는 DTO처럼 데이터를 운반하면서 테이블 구조 정보까지 가진 객체
- `@Entity` 클래스 구조를 기준으로 테이블 생성·INSERT 수행
- 상세 내용: [65. JPA Entity 작성](#65-jpa-entity-작성)

#### Entity를 응답에 그대로 쓰지 않는 이유

- **내부 필드 노출**: 비밀번호·내부 상태 컬럼까지 JSON으로 전송
- **순환 참조**: 서로를 참조하는 Entity를 JSON으로 바꾸면 무한 반복
- **강한 결합**: DB 컬럼을 바꾸면 API 응답 형식도 함께 바뀜
- 해결: 응답 전용 DTO로 변환해서 반환

### 47. Servlet MVC와 Spring MVC

#### 47.1 Servlet MVC

##### 47.1.1 개념

**Servlet MVC**: Servlet이 Controller 역할을 수행하고 JSP가 View 역할을 수행하는 웹 애플리케이션 구조

> **쉬운 정의:** Servlet MVC는 Servlet이 요청을 처리하고 JSP가 화면을 보여주도록 역할을 나눈 구조입니다.

##### 47.1.2 요청 처리 흐름

```mermaid
flowchart TB
    USER["사용자 / 브라우저"]
    TOMCAT["Servlet Container<br/>Tomcat"]
    FILTER["Filter<br/>인증 · 인코딩 · 로깅"]
    MAPPING["URL Mapping<br/>@WebServlet / web.xml"]
    SERVLET["Controller Servlet<br/>doGet() / doPost()"]
    SERVICE["Service"]
    DAO["DAO / JDBC"]
    DB[("Database")]
    JSP["JSP View"]

    USER -->|"/login.do 요청"| TOMCAT
    TOMCAT --> FILTER
    FILTER --> MAPPING
    MAPPING --> SERVLET
    SERVLET --> SERVICE
    SERVICE --> DAO
    DAO --> DB
    DB --> DAO
    DAO --> SERVICE
    SERVICE --> SERVLET
    SERVLET -->|"request.setAttribute()"| SERVLET
    SERVLET -->|"RequestDispatcher.forward()"| JSP
    JSP -->|"HTML 응답"| USER
```

##### 47.1.3 작은 예제

```java
@WebServlet("/login.do")
public class LoginController extends HttpServlet {

    @Override
    protected void doPost(
            HttpServletRequest request,
            HttpServletResponse response) throws Exception {

        String id = request.getParameter("id");

        request.setAttribute("userId", id);

        RequestDispatcher dispatcher =
                request.getRequestDispatcher("/Index.jsp");

        dispatcher.forward(request, response);
    }
}
```

##### 47.1.4 예상 결과

`POST /login.do` 요청 발생 시 `LoginController`의 `doPost()`가 실행되고, `userId`가 저장된 동일한 request를 `Index.jsp`가 사용

##### 47.1.5 그 결과가 나온 이유

1. `@WebServlet("/login.do")`가 URL을 Servlet에 매핑
2. POST 요청이므로 `doPost()` 실행
3. `request.getParameter("id")`가 요청값 추출
4. `request.setAttribute()`가 화면용 데이터 저장
5. `forward()`가 동일한 request를 JSP에 전달

##### 47.1.6 특징

- Controller 단위: Servlet 클래스·객체
- URL 매핑: `@WebServlet` 또는 `web.xml`
- 화면 이동: `RequestDispatcher.forward()`
- 요청 파라미터와 View 경로를 개발자가 직접 처리

#### 47.2 Servlet MVC와 Spring MVC 비교

| 구분 | Servlet MVC | Spring MVC |
| --- | --- | --- |
| 최초 요청 수신 | Servlet Container | `DispatcherServlet` |
| Controller 단위 | Servlet 클래스·객체 | Controller 메서드 |
| URL 매핑 | `@WebServlet`, `web.xml` | `@GetMapping`, `@PostMapping` 등 |
| Handler 검색 | Container의 URL 매핑 | `HandlerMapping` |
| View 이동 | `RequestDispatcher.forward()` | 논리적 View 이름 반환 |
| View 경로 결정 | 개발자가 직접 지정 | `ViewResolver` |
| 반복 처리 | 개발자가 직접 작성하는 부분이 많음 | Framework가 공통 처리 |
| 적합한 구조 | 비교적 단순한 웹 시스템 | 역할 분담이 많은 구조에 유리 |

##### 47.2.1 한 줄 흐름 비교

```text
Servlet MVC
요청 → URL Mapping → Controller Servlet → forward → JSP

Spring MVC
요청 → DispatcherServlet → HandlerMapping → Controller 메서드
     → ViewResolver → View
```

##### 47.2.2 가장 중요한 관계

Spring MVC도 Servlet 기술을 기반으로 동작

```text
Servlet API
└── DispatcherServlet
    └── Spring MVC 요청 처리
```

따라서 `Servlet과 Spring MVC는 완전히 관계없는 기술`이라는 설명은 부정확

### 48. Spring MVC 처리 흐름

#### 48.1 개념

**Spring MVC**: `DispatcherServlet`을 중심으로 요청을 Controller 메서드에 연결하고 View 또는 데이터를 응답하는 MVC 프레임워크

> **쉬운 정의:** Spring MVC는 요청 주소를 Controller와 연결하고 처리 결과를 화면이나 데이터로 돌려주는 과정을 편하게 만들어 주는 구조입니다.

#### 48.2 왜 필요한가

요청과 Controller가 많아지면 모든 매핑과 공통 처리를 각 Servlet에 직접 구현하기 어려움

- 모든 요청을 한곳에서 접수
- 적절한 Controller 메서드 검색
- View 경로 해석
- 공통 기능과 요청 처리 구조 표준화

#### 48.3 주요 구성요소

| 구성요소 | 역할 |
| --- | --- |
| `DispatcherServlet` | 모든 요청을 가장 먼저 받는 Front Controller |
| `HandlerMapping` | 요청을 처리할 Controller 메서드 검색 |
| `Controller` | Service를 호출하여 요청 처리 |
| `Model` | View에 전달할 데이터 저장 |
| `ModelAndView` | Model과 논리적 View 이름을 함께 보관 |
| `ViewResolver` | 논리적 View 이름을 실제 View 경로로 해석 |
| `View` | HTML 화면 렌더링 |

#### 48.4 `/login.do` 요청 처리 순서

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant DS as DispatcherServlet
    participant HM as HandlerMapping
    participant C as LoginController
    participant S as LoginService
    participant R as UserRepository
    participant DB as Database
    participant VR as ViewResolver
    participant V as View

    User->>DS: POST /login.do
    DS->>HM: 처리할 Handler 조회
    HM-->>DS: LoginController.login()
    DS->>C: login() 호출
    C->>S: 로그인 처리 요청
    S->>R: 사용자 조회
    R->>DB: SELECT 실행
    DB-->>R: 조회 결과
    R-->>S: 사용자 데이터
    S-->>C: 로그인 결과
    C-->>DS: "index" + Model
    DS->>VR: "index" 해석 요청
    VR-->>DS: 실제 View 경로
    DS->>V: Model을 이용한 렌더링
    V-->>User: HTML 응답
```

#### 48.5 번호로 암기

1. 클라이언트가 `/login.do` 요청
2. `DispatcherServlet`이 요청 접수
3. `HandlerMapping`이 Controller 메서드 검색
4. `DispatcherServlet`이 Controller 메서드 호출
5. Controller가 Service와 Repository를 이용하여 처리
6. Controller가 논리적 View 이름과 Model 반환
7. `ViewResolver`가 실제 View 경로 해석
8. View 렌더링 후 HTTP 응답

#### 48.6 작은 예제

```java
@Controller
public class LoginController {

    @PostMapping("/login.do")
    public String login(LoginDTO dto, Model model) {
        model.addAttribute("user", dto);
        return "index";
    }
}
```

#### 48.7 예상 결과

Controller가 반환한 `"index"`를 `ViewResolver`가 실제 View 경로로 해석

```text
논리적 View 이름: index

JSP 설정 예:      /WEB-INF/views/index.jsp
Mustache 설정 예: templates/index.mustache
```

#### 48.8 그 결과가 나온 이유

- Controller는 전체 파일 경로 대신 논리적 이름 `index` 반환
- `DispatcherServlet`이 반환값 수신
- `ViewResolver`가 prefix와 suffix 등을 적용하여 View 결정
- 선택된 View가 Model의 데이터를 이용해 HTML 렌더링

#### 48.9 주의점

- `ViewResolver`는 View 파일을 새로 생성하지 않음
- `index`라는 이름을 실제 View 경로로 해석
- Controller가 반드시 `String`만 반환하는 것은 아님
- `ModelAndView`, `ResponseEntity`, 객체 등도 반환 가능
- `@RestController` 또는 `@ResponseBody`로 JSON을 반환하면 일반적인 ViewResolver 과정 생략

#### 48.10 ViewResolver의 경로 완성 (Week08)

| 구성 | 값 |
| --- | --- |
| Prefix (접두어) | `classpath:/templates/` |
| View name (컨트롤러 반환값) | `index` |
| Suffix (접미어) | `.mustache` |
| 완성 경로 | `classpath:/templates/index.mustache` |

- 하위 폴더도 같은 규칙: `"articles/new"` → `templates/articles/new.mustache`
- 실제 처리에는 `HandlerAdapter` 등 추가 구성요소도 관여

#### 48.11 수업의 한 문장 정리 (Week09)

> 클라이언트의 요청은 DispatcherServlet이 HandlerMapping의 도움을 받아 컨트롤러로 매핑한다. 컨트롤러의 처리 결과로 ViewResolver가 뷰를 선택하고, 그 템플릿이 백엔드에서 실행되어 만든 HTML을 응답 메시지의 바디에 담아 보낸다.

### 49. Model과 ModelAndView

#### 49.1 String과 Model 방식

> **쉬운 정의:** `Model`은 Controller가 화면에 전달할 데이터를 담는 상자이고, 반환하는 `String`은 보여줄 View의 이름입니다.

**아주 간단한 예시**

```java
@GetMapping("/hello")
String hello(Model model) {
    model.addAttribute("name", "홍길동");
    return "hello";
}
```

```java
public String home(Model model) {
    model.addAttribute("message", "안녕하세요");
    return "index";
}
```

- `Model`: 화면에 전달할 데이터
- `"index"`: 논리적 View 이름

#### 49.2 ModelAndView 방식

> **쉬운 정의:** `ModelAndView`는 화면에 보낼 데이터와 View 이름을 객체 하나에 함께 담는 방식입니다.

```java
public ModelAndView home() {
    ModelAndView mv = new ModelAndView();
    mv.addObject("message", "안녕하세요");
    mv.setViewName("index");
    return mv;
}
```

- 하나의 객체에 데이터와 View 이름 저장
- 두 방식 모두 Spring MVC에서 사용 가능

### 50. Spring Framework와 Spring Boot

#### 50.1 Spring Framework

**Spring Framework**: 의존성 주입, MVC, 트랜잭션, 데이터 접근 등 엔터프라이즈 애플리케이션 구축 기능 제공

> **쉬운 정의:** Spring Framework는 객체 관리부터 웹 요청·DB·트랜잭션 처리까지 Java 서버 개발의 공통 기능을 제공하는 틀입니다.

#### 50.2 Spring Boot

**Spring Boot**: Spring 프로젝트의 초기 설정과 실행 환경을 자동화하는 도구

> **쉬운 정의:** Spring Boot는 복잡한 Spring 설정을 줄이고 내장 서버로 프로젝트를 바로 실행할 수 있게 도와주는 도구입니다.

#### 50.3 Spring Boot의 주요 특징

- 자동 설정
- Starter Dependency
- 내장 Tomcat
- 독립 실행 가능한 애플리케이션
- `application.properties` 또는 `application.yml`을 이용한 설정

#### 50.4 실무 보정

- Spring Boot가 XML 설정을 기술적으로 완전히 금지하는 것은 아님
- XML보다 Annotation, Java Config, 자동 설정을 주로 사용하는 방향
- Spring은 대규모 시스템에 강점이 있지만 작은 시스템에서도 사용 가능
- 시스템 규모만으로 Servlet 또는 Spring을 기계적으로 선택하지 않음

#### 50.5 Spring Framework와 Spring Boot 비교 (Week08)

| 구분 | Spring Framework | Spring Boot |
| --- | --- | --- |
| 초기 설정 | 상대적으로 복잡 | 자동 설정 제공 |
| 서버 | 별도 구성 가능 | 내장 Tomcat 사용 |
| 의존성 관리 | 개발자가 직접 구성 | Starter 제공 |
| 개발 속도 | 초기 설정 부담 | 빠른 시작 |
| 관계 | 기반 프레임워크 | Spring 기반 도구 |

- 비유: Spring Framework = 건물의 골조, Spring Boot = 전기·수도·기본 설비까지 갖춘 건물

#### 50.6 Servlet과 Spring Framework 비교 (Week08 시험 강조)

| 구분 | Servlet | Spring Framework |
| --- | --- | --- |
| 개념 | Java 웹 요청·응답 처리 기술 | 애플리케이션 개발 프레임워크 |
| 구조 | 개발자가 직접 설계 | 계층화와 DI 등 지원 |
| DB 접근 | JDBC·DAO 직접 구현 | JDBC, JPA 등과 통합 |
| 보안 | 별도 구현·통합 필요 | Spring Security 활용 가능 |
| 강점 | 단순하고 작은 시스템 | 복잡한 엔터프라이즈 시스템의 유지보수 |

- 강의 핵심: 작은 시스템은 Servlet만으로 가능, 큰 시스템은 Spring이 유지보수에 유리
- 정확한 이해: Servlet이 구식이라 성능이 떨어지는 것이 아니라, Spring MVC가 Servlet 위에서 편리한 추상화를 제공

---

## 8부 Spring Boot 프로젝트 · Week08

### 51. 프로젝트 생성

#### 51.1 Spring Initializr

**Spring Initializr**: Spring Boot 프로젝트의 초기 구조와 빌드 설정을 생성하는 도구 ([start.spring.io](https://start.spring.io/))

> **쉬운 정의:** Spring Initializr는 원하는 기능을 선택하면 Spring Boot 프로젝트의 기본 파일과 설정을 만들어 주는 웹 도구입니다.

| 항목 | 수업 선택 | 실습 프로젝트 확인값 |
| --- | --- | --- |
| Project | Gradle | Gradle (`build.gradle`) |
| Language | Java | Java |
| Spring Boot | 4.1.1 | `4.1.1` |
| Group | 학교 도메인 | `com.dongyang` |
| Artifact·Name | 프로젝트 이름 | `articleProjectC` |
| Package name | Group + Artifact | `com.dongyang.articleProjectC` |
| Packaging | Jar | Jar |
| Java | 17 (Week08 정리본) | Toolchain `21` |
| Configuration | Properties | `application.properties` |

- Week08 정리본의 "Group 확인 필요"·"4.1.1 인식 오류 가능성"은 실제 프로젝트 확인 결과 `com.dongyang`, `4.1.1`로 확정
- Java 버전은 실제 프로젝트 기준 21 (Spring Boot 4는 Java 17 이상 요구)

| 메타데이터 | 의미 |
| --- | --- |
| Group | 조직·도메인을 뒤집은 식별자 |
| Artifact | 빌드 결과물과 프로젝트의 기본 이름 |
| Package | 관련 Java 클래스를 묶는 논리적 단위 |
| JAR | 클래스와 리소스를 묶은 배포 파일 |

```bash
java -version
```

#### 51.2 선택한 의존성

| 의존성 | 역할 | 관련 계층 |
| --- | --- | --- |
| Spring Web (Boot 4: `starter-webmvc`) | HTTP 요청 처리, Spring MVC, 내장 Tomcat | Presentation |
| Spring Data JPA | Repository 기반 DB 접근 | Data Access |
| H2 Database | 개발·테스트용 경량 관계형 DB | Database |
| Mustache | 서버 HTML 템플릿 엔진 | View |

**H2 Database**: Java 기반 경량 관계형 데이터베이스

> **쉬운 정의:** H2 Database는 설치와 실행이 간단해 학습과 테스트에 자주 사용하는 가벼운 DB입니다.

- 메모리 모드: 서버 종료 시 데이터 소멸 → 실습·테스트에 적합
- 파일 기반 저장도 지원
- 중간 실습은 H2, 기말 프로젝트는 실제 DBMS 연결

#### 51.3 프로젝트 열기

1. 생성된 ZIP 압축 해제
2. IntelliJ IDEA에서 최상위 프로젝트 폴더를 `Open`
3. Gradle 동기화(의존성 다운로드) 완료까지 대기
4. 프로젝트는 이후 수업에서 계속 누적 사용 → 폴더 전체 보관

### 52. 프로젝트 폴더 구조

#### 52.1 기본 폴더 구조

```text
articleProjectC/
├── build.gradle
├── settings.gradle
├── gradlew
└── src/
    ├── main/
    │   ├── java/com/dongyang/articleProjectC/
    │   │   └── ArticleProjectCApplication.java
    │   └── resources/
    │       ├── static/
    │       ├── templates/
    │       └── application.properties
    └── test/
        └── java/
```

| 폴더 | 용도 |
| --- | --- |
| `src/main/java` | 실제 애플리케이션 Java 코드 |
| `src/main/resources` | 설정 파일과 리소스 |
| `static` | 가공 없이 그대로 제공하는 HTML·CSS·JS·이미지 |
| `templates` | 템플릿 엔진이 처리하는 Mustache 등 뷰 문서 |
| `src/test/java` | JUnit 테스트 코드 |

#### 52.2 static과 templates

| 구분 | static | templates |
| --- | --- | --- |
| 처리 | 파일을 그대로 전송 | 템플릿 엔진이 HTML 생성 후 전송 |
| 예시 | `logo.png`, `style.css`, 일반 `index.html` | `index.mustache`, `intro.mustache` |

- Thymeleaf 문법을 쓰는 `index.html`도 템플릿이면 `templates`에 배치

#### 52.3 JUnit

**JUnit**: Java 코드의 단위 테스트(Unit Test)를 작성하고 실행하는 테스트 프레임워크

> **쉬운 정의:** JUnit은 Java 메서드가 예상대로 동작하는지 자동으로 확인하는 테스트 도구입니다.

- 전체 프로그램이 완성되기 전에도 특정 메서드·기능을 독립적으로 검증
- 애플리케이션 코드(`main`)와 테스트 코드(`test`) 분리

```java
@Test
void additionTest() {
    int result = 2 + 3;
    assertEquals(5, result);   // 예상값 5와 실제 결과 비교
}
```

- 다른 계층과의 실제 연동 검증은 단위 테스트보다 통합 테스트에 해당
- 실습 프로젝트의 기본 테스트: `ArticleProjectCApplicationTests.contextLoads()` (`@SpringBootTest`로 애플리케이션 컨텍스트 로딩 확인)

#### Spring Boot 테스트 종류

| 종류 | 대상 | 특징 |
|---|---|---|
| 단위 테스트 | 클래스 하나 | Spring 없이 실행, 가장 빠름 |
| `@WebMvcTest` | Controller | 웹 계층 Bean만 로드 |
| `@DataJpaTest` | Repository | JPA 관련 Bean만 로드, 테스트 후 자동 롤백 |
| `@SpringBootTest` | 애플리케이션 전체 | 모든 Bean 로드, 가장 느림 |

### 53. 설정 파일

#### 53.1 설정 대상 구분 (시험 강조)

| 위치 | 설정 대상 | 대표 설정 |
| --- | --- | --- |
| `application.properties` | Spring Boot 애플리케이션 | 서버 포트, DataSource, 로그 수준 |
| `build.gradle` | Gradle 빌드 | 플러그인, 의존성, Java 버전 |
| IntelliJ `Settings` | IDE 자체 | JDK, Gradle 실행 방식, 플러그인 |

#### 53.2 서버 포트

```properties
spring.application.name=articleProjectC
server.port=8081
```

- `server.port` 미설정 시 기본 `8080`
- 외부 Tomcat은 `server.xml` 수정, Spring Boot는 `server.port` 한 줄로 변경
- 실습 프로젝트 확인값: `server.port` 없음 → `http://localhost:8080/`

#### 53.3 properties와 YAML

> **쉬운 정의:** `properties`와 YAML은 서버 포트·DB 주소처럼 애플리케이션 실행에 필요한 설정값을 기록하는 파일 형식입니다.

```properties
server.port=8081
spring.application.name=articleProjectC
```

```yaml
server:
  port: 8081
spring:
  application:
    name: articleProjectC
```

- 두 형식 모두 같은 설정 표현 가능, 실습은 Properties 사용

#### 53.4 빌드 문제 확인 위치

`Settings` → `Build, Execution, Deployment` → `Build Tools` → `Gradle`

- Gradle 실행 주체를 IntelliJ IDEA로 바꿔 볼 수 있음
- 모든 빌드 오류가 이 설정으로 해결되지는 않음

#### 53.5 CORS·CSRF·인증·인가

> **쉬운 정의:** CORS는 다른 출처의 요청 허용 규칙, CSRF는 사용자를 속여 요청을 보내게 하는 공격, 인증은 사용자 확인, 인가는 확인된 사용자의 권한 검사입니다.

| 개념 | 역할 |
| --- | --- |
| CORS | 브라우저의 교차 출처 요청 허용 정책 |
| CSRF | 로그인된 사용자의 권한을 악용한 위조 요청 공격 |
| 인증 | 요청자가 누구인지 확인 |
| 인가 | 요청자에게 해당 작업 권한이 있는지 확인 |

- React와 Spring 통신 보안에는 HTTPS, 인증·인가, CSRF 방어 등을 별도로 적용
- CORS 설정만으로 클라이언트 신원이 보장되지 않음

#### 프로필과 외부 설정

> **쉬운 정의:** 개발용·운영용 설정을 파일로 나눠 두고, 실행할 때 어떤 설정을 쓸지 고르는 기능

- **프로필(Profile)**: 실행 환경별 설정 묶음 (`dev`, `prod`)
- 파일 규칙: `application-{프로필}.yml`
- 비밀번호·API 키는 설정 파일에 직접 쓰지 않고 환경변수로 주입

```yaml
# application-prod.yml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

```bash
# prod 프로필로 실행
java -jar app.jar --spring.profiles.active=prod
```

#### 로그와 로그 레벨

> **쉬운 정의:** 로그 레벨은 기록의 중요도. 설정한 레벨 이상의 기록만 출력

- Spring Boot 기본 로깅: SLF4J(인터페이스) + Logback(구현체)
- 레벨: `TRACE` < `DEBUG` < `INFO` < `WARN` < `ERROR`
- `System.out.println()`과 차이: 레벨 구분, 파일 저장, 시간·클래스 정보 자동 기록

```java
@Slf4j // Lombok: log 객체 자동 생성
@Controller
public class ArticleController {
    // 글 저장 요청의 제목을 로그로 기록
    @PostMapping("/article/new")
    public String createArticle(ArticleDTO dto) {
        log.info("글 저장 요청: title={}", dto.getTitle());
        return "redirect:/";
    }
}
```

```properties
logging.level.root=INFO
# JPA가 실행하는 SQL 확인
logging.level.org.hibernate.SQL=DEBUG
```

#### CORS 허용 범위

- 허용 출처는 프론트엔드 주소만 지정: `allowedOrigins("http://localhost:5173")`
- `allowedOrigins("*")`: 모든 사이트의 요청 허용
- 쿠키·인증 정보를 함께 보내는 요청(`allowCredentials(true)`)에는 `*` 사용 불가
- 설정 코드: Week13 CORS

### 54. 템플릿 엔진

#### 54.1 서버 템플릿 기술 비교 (시험 강조: 성격이 다른 하나 고르기)

> **쉬운 정의:** 템플릿 엔진은 HTML 틀에 서버 데이터를 넣어 최종 HTML 화면을 만들어 주는 도구입니다.

| 기술 | 처리 위치 | 특징 |
| --- | --- | --- |
| 일반 HTML | 브라우저에서 해석 | 정적 문서 |
| JSP | 서버 | Java 기반 동적 HTML 생성 |
| Thymeleaf | 서버 | HTML 친화적 템플릿 엔진 |
| Mustache | 서버 | 문법이 단순한 템플릿 엔진 |

- 성격이 다른 하나: **일반 HTML**
- Mustache 선택 이유: 문법이 간단하고 수업 초점이 백엔드 처리 구조

#### 54.2 Mustache 기본 문법

> **쉬운 정의:** Mustache는 `{{변수}}`처럼 간단한 표시를 사용해 서버 데이터를 HTML에 넣는 템플릿 엔진입니다.

| 문법 | 의미 |
| --- | --- |
| `{{name}}` | 서버가 전달한 데이터 `name` 출력 |
| `{{>layouts/header}}` | 다른 템플릿 파일 포함 (Partial, Week09) |

- JSP·HTML 태그는 `< >`가 태그 역할, Mustache는 `{{ }}`가 태그 역할

#### 54.3 IntelliJ 설정

1. `src/main/resources/templates/`에 `.mustache` 파일 생성
2. 문법 강조가 안 되면 `Settings` → `Plugins` → Marketplace에서 Mustache 플러그인 설치
3. 필요 시 Gradle 새로고침 또는 IntelliJ 재시작

- 플러그인은 IDE 편집 기능일 뿐, 서버의 Mustache 의존성 추가와 무관

### 55. Spring Bean과 계층 어노테이션

#### 55.1 Spring Bean

**Spring Bean**: Spring 컨테이너(IoC 컨테이너)가 생성하고 생명주기를 관리하는 Java 객체

> **쉬운 정의:** Spring Bean은 개발자가 직접 `new`로 만들지 않고 Spring Container가 대신 만들어 관리하는 객체입니다.

**아주 간단한 예시**

```java
@Service
class MemberService {
}

// Spring이 MemberService 객체를 생성하고 관리
```

```java
Student student = new Student();   // 개발자가 직접 생성한 일반 객체
```

- 어노테이션이 붙은 클래스를 Spring이 컴포넌트 스캔으로 찾아 객체 생성·관리
- 비유: Bean = 직원, Spring Container = 직원 관리 시스템, 어노테이션 = 직원의 담당 업무 표시

#### 55.2 계층별 컴포넌트 어노테이션

| 어노테이션 | 의미 | 계층 |
| --- | --- | --- |
| `@Component` | 일반적인 Spring Bean | 공통 |
| `@Controller` | 요청 처리 컨트롤러 | Presentation |
| `@Service` | 비즈니스 로직 담당 | Service |
| `@Repository` | 데이터 접근 담당 | Data Access |

- `@Controller`·`@Service`·`@Repository`는 모두 `@Component`를 기반으로 한 특수화 어노테이션
- `@Component`만으로도 Bean 생성 가능하지만, 어느 계층에서 일하는 Bean인지 정확히 표시하는 편이 바람직
- `@Repository`는 데이터 접근 예외를 Spring 예외 체계로 변환하는 데도 관여
- Spring Data JPA의 Repository 인터페이스는 `@Repository`를 직접 붙이지 않아도 구현체 자동 등록

#### 55.3 실행 클래스

```java
@SpringBootApplication
public class ArticleProjectCApplication {

    public static void main(String[] args) {
        SpringApplication.run(ArticleProjectCApplication.class, args);
    }
}
```

- `@SpringBootApplication`: 자동 설정과 컴포넌트 스캔의 시작점
- 이 클래스가 있는 패키지 아래의 `controller`, `dto`, `entity` 등을 탐색

#### Bean 스코프

- **스코프(Scope)**: Bean 객체가 만들어지고 유지되는 범위

| 스코프 | 의미 |
|---|---|
| `singleton` (기본값) | 컨테이너에 객체 하나만 생성해 모든 요청이 공유 |
| `prototype` | 요청할 때마다 새 객체 생성 |
| `request` | HTTP 요청 하나마다 새 객체 |
| `session` | HTTP 세션마다 새 객체 |

- 기본값이 singleton → Controller·Service 필드에 요청별 값을 저장하면 사용자끼리 값이 섞임 (Week03 스레드)

#### 컴포넌트 스캔 범위

- `@SpringBootApplication`이 붙은 메인 클래스의 패키지와 그 하위 패키지만 스캔
- 예: 메인 클래스가 `com.example.article`이면 `com.example.article.controller`는 스캔, `com.example.other`는 제외
- 스캔 범위 밖의 클래스: `@Controller`를 붙여도 Bean으로 등록되지 않음 → 404 또는 주입 실패

### 56. @Controller와 @RestController

#### 56.1 비교

| 구분 | `@Controller` | `@RestController` |
| --- | --- | --- |
| 주된 용도 | 서버 렌더링 MVC | REST API |
| `String` 반환 | 뷰 이름으로 해석 | 응답 본문 데이터 |
| ViewResolver | 사용 | 일반적인 데이터 응답 시 미사용 |
| 응답 본문 | HTML | 주로 JSON |
| React 연동 | 가능 | 일반적으로 사용 |

#### 56.2 @Controller

> **쉬운 정의:** `@Controller`는 요청을 처리한 뒤 주로 보여줄 HTML View의 이름을 반환하는 Controller를 표시합니다.

**아주 간단한 예시**

```java
@Controller
class PageController {
    @GetMapping("/main")
    String main() {
        return "main"; // main.html
    }
}
```

```java
@Controller
public class MainController {

    @GetMapping("/")
    public String home() {
        return "index";      // 뷰 이름 → templates/index.mustache
    }
}
```

- 강의 설명: `@Controller` 클래스의 매핑 메서드는 반드시 `String` 반환
- 이유 설명: 반환 문자열을 DispatcherServlet이 받아 ViewResolver에 전달 → 접미어를 붙여 뷰 선택

#### 56.3 @RestController

> **쉬운 정의:** `@RestController`는 요청 처리 결과를 HTML View가 아니라 문자열이나 JSON 데이터로 바로 응답하는 Controller를 표시합니다.

**아주 간단한 예시**

```java
@RestController
class ApiController {
    @GetMapping("/api/hello")
    String hello() {
        return "hello";
    }
}
```

```java
@RestController
public class ApiController {

    @GetMapping("/api/hello")
    public String hello() {
        return "Hello";      // "Hello" 자체가 응답 본문
    }
}
```

- 반환 타입이 `String`이 아니어도 됨 (객체·컬렉션 → JSON)
- 풀스택 구조: 백엔드는 뷰를 만들지 않고 처리 결과를 응답 메시지에 바로 담아 응답
- 뷰 문서 대신 데이터로 응답하는 방식 = **REST API**
- React가 응답의 JSON을 받아 화면을 렌더링할 컴포넌트에 `props`로 전달
- 차이는 클래스 위에 붙인 어노테이션에 따라 Spring Web 라이브러리가 제공

#### 56.4 서버 렌더링 MVC와 REST API의 흐름

| 서버 렌더링 MVC | React + Spring REST API |
| --- | --- |
| 1. 사용자가 로그인 요청 | 1. React가 로그인 요청 |
| 2. Spring에서 로그인 처리 | 2. Spring에서 로그인 처리 |
| 3. 서버가 HTML 생성 | 3. Spring이 JSON 응답 |
| 4. 브라우저가 HTML 표시 | 4. React가 데이터로 화면 렌더링 |

```json
{
  "name": "Kim",
  "message": "로그인 성공"
}
```

#### 56.5 기술 보정

```java
@RestController = @Controller + @ResponseBody
```

- `@Controller` 메서드도 `ModelAndView`, `ResponseEntity`, `void` 등 다양한 반환 타입 가능
- `@Controller`를 붙여도 `org.springframework.web.servlet.mvc.Controller` 인터페이스를 구현하는 것은 아님
- JSON을 반환한다고 무조건 REST API인 것은 아님: 자원 중심 URI, HTTP 메서드 의미, 상태 코드, 무상태성 등을 함께 고려
- REST API가 반드시 JSON만 사용하는 것도 아님

### 57. 요청 매핑 어노테이션

#### 57.1 매핑 어노테이션

> **쉬운 정의:** 요청 매핑 어노테이션은 특정 URL과 HTTP 메서드를 실행할 Controller 메서드에 연결하는 표시입니다.

**아주 간단한 예시**

```java
@GetMapping("/articles")
String list() {
    return "articles/list";
}

@PostMapping("/articles")
String create() {
    return "redirect:/articles";
}
```

| 어노테이션 | HTTP 메서드 | CRUD |
| --- | --- | --- |
| `@GetMapping` | GET | Read |
| `@PostMapping` | POST | Create |
| `@PutMapping` | PUT | Update |
| `@PatchMapping` | PATCH | Update |
| `@DeleteMapping` | DELETE | Delete |

```java
@GetMapping("/intro")
public String intro() {
    return "intro";
}
```

- `@GetMapping`: GET 방식 요청
- `"/intro"`: 매핑될 요청 URI
- `intro()`: 실행할 메서드
- `"intro"`: 반환할 뷰 이름

#### 57.2 슬래시 규칙

- 매핑 경로·링크 주소 앞의 `/` 누락 시 오답 처리 (강의 기준)
- 실제 Spring은 일부 표기를 정규화하지만 `/intro`처럼 명시하는 편이 안전

#### 57.3 Servlet과 비교

```java
// Servlet: 클래스 단위 매핑
@WebServlet("/login")
public class LoginServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) { }
}

// Spring: 메서드 단위 매핑
@Controller
public class LoginController {
    @GetMapping("/login")
    public String loginForm() { return "login"; }
}
```

#### 57.4 같은 URI, 다른 메서드

```java
@GetMapping("/article/new")      // 글쓰기 화면 요청
public String newArticleForm() { ... }

@PostMapping("/article/new")     // 글쓰기 폼 제출
public String createArticle(ArticleDTO dto) { ... }
```

- HTTP 메서드가 다르면 같은 URI를 다른 메서드에 매핑 가능
- 같은 서블릿 안 `doGet()`·`doPost()` 구분과 같은 원리

### 58. 화면 이동 실습

#### 58.1 MainController

`controller/MainController.java`

```java
package com.dongyang.articleProjectC.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class MainController {

    @GetMapping("/")
    public String home(){
        return "index";
    }

    @GetMapping("/intro")
    public String in(){
        return "intro";
    }
}
```

- `@Controller`: 웹 요청 처리용 Bean 등록
- `@GetMapping("/")`: 루트 경로 GET 요청 → `home()` 실행 → `index.mustache`
- `@GetMapping("/intro")`: `/intro` → `in()` 실행 → `intro.mustache`
- 메서드 이름은 자유 (`in()`), 연결 기준은 매핑 어노테이션의 URI

#### 58.2 Week08 시점의 화면

Week08에서는 각 템플릿이 완전한 HTML 문서. Week09에서 header·footer로 분리 (60장)

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>홈</title>
</head>
<body>
    <nav>
        <a href="/">홈</a>
        <a href="/intro">대학 소개</a>
    </nav>
    <main>게시판 시스템에 오신 것을 환영합니다.</main>
</body>
</html>
```

#### 58.3 실행 절차

1. `ArticleProjectCApplication`의 `main()` 실행
2. 콘솔의 `Started ...` 메시지 확인
3. 브라우저에서 `http://localhost:8080/` 접속 (`server.port=8081` 설정 시 8081)
4. 소개 메뉴 클릭 → `/intro` 화면 확인
5. 홈 메뉴 클릭 → `/` 화면 확인

#### 58.4 페이지 이동 과정

```text
1. 사용자가 <a href="/intro"> 클릭
2. 브라우저가 GET /intro 요청
3. DispatcherServlet 요청 접수 → HandlerMapping이 MainController.in() 탐색
4. in() 실행 → "intro" 반환
5. ViewResolver가 templates/intro.mustache 선택
6. Mustache가 HTML 생성 → 응답 → 브라우저 표시
```

#### 58.5 문제 발생 시 확인 항목

- Java 버전과 Gradle 동기화 완료 여부
- Mustache 의존성 추가 여부
- 템플릿 파일의 위치(`templates`)와 확장자(`.mustache`)
- 매핑 경로의 `/` 누락
- 같은 포트를 쓰는 다른 프로세스 존재 여부

---

## 9부 게시판 글쓰기와 JPA · Week09

### 59. Bootstrap과 CDN

#### 59.1 CSS 프레임워크

**CSS 프레임워크**: 자주 쓰는 레이아웃·버튼·폼·내비게이션 스타일과 동작을 미리 만들어 둔 CSS·JavaScript 모음

> **쉬운 정의:** CSS 프레임워크는 버튼과 메뉴 같은 화면 모양을 처음부터 만들지 않고 준비된 스타일로 빠르게 꾸미게 해 주는 도구입니다.

| 이름 | 특징 |
| --- | --- |
| Tailwind CSS | 작은 유틸리티 클래스를 조합하는 방식 |
| Bootstrap | 완성된 컴포넌트를 복사해 바로 사용하는 방식 |
| MUI 등 | React 전용 컴포넌트 라이브러리 |

- 수업 선택: 사용법이 가장 단순한 **Bootstrap**
- 기말 프로젝트(React)에서는 MUI, Tailwind CSS, Bootstrap 중 자유 선택

#### 59.2 버전 선택

- 강의 시점의 최신 메이저 버전은 안정화 전 단계로 설명
- 바로 아래의 안정 버전 **5.3.x** 선택
- 실습 프로젝트의 실제 버전: `5.3.8`

> 소프트웨어는 갓 나온 최신 버전보다 검증이 끝난 안정 버전 선택이 일반적

#### 59.3 연결 방식

| 방식 | 내용 | 장점 | 단점 |
| --- | --- | --- | --- |
| 파일 다운로드 | CSS·JS 파일을 받아 `static/`에 두고 연결 | 오프라인 개발 가능 | 파일 관리·버전 교체 부담 |
| CDN | 인터넷 주소의 CSS·JS를 직접 연결 | 설치 없이 즉시 사용 | 네트워크 연결 필요 |

**CDN(Content Delivery Network)**: 여러 지역의 서버에 파일을 복제해 두고 가까운 서버에서 빠르게 전달하는 네트워크

> **쉬운 정의:** CDN은 CSS·JavaScript·이미지 파일을 여러 지역 서버에 두고 사용자와 가까운 곳에서 빠르게 전달하는 방식입니다.

- Spring 개발은 Gradle 빌드 과정에서 원래 네트워크가 필요하므로 CDN 방식 선택
- CSS: `<link>` 태그로 `<head>` 안에 연결
- JS: `<script>` 태그로 `</body>` 직전에 연결

```html
<!-- head 안: Bootstrap CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
      rel="stylesheet"
      integrity="sha384-..." crossorigin="anonymous">

<!-- body 끝: Bootstrap JS (Popper 포함 bundle) -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
        integrity="sha384-..." crossorigin="anonymous"></script>
```

- `integrity`: 받은 파일이 변조되지 않았는지 확인하는 해시값
- `bootstrap.bundle`: 드롭다운 위치 계산에 필요한 Popper 포함

#### 59.4 사이트 사용 순서

1. getbootstrap.com 접속
2. 오른쪽 상단 버전 메뉴에서 `5.3.x` 선택
3. `Get started` → `Include via CDN`의 HTML 예제 복사 (코드 블록 오른쪽 상단 복사 아이콘)
4. `templates/index.mustache`의 기존 내용을 지우고 붙여넣기
5. `<title>`에 이름·학번 작성
6. 오른쪽 메뉴 `Components` → `Navbar` 예제 복사 → `<body>` 시작 부분에 붙여넣기

> 예제 옆 번개 모양 아이콘: 해당 코드를 별도 편집 창에서 수정·실행해 보는 기능

#### 59.5 Navbar 구조

```html
<nav class="navbar navbar-expand-lg bg-body-tertiary">
  <div class="container-fluid">
    <a class="navbar-brand" href="/">이름 학번</a>            <!-- 로고 자리 -->
    <button class="navbar-toggler" ...>...</button>          <!-- 모바일 메뉴 버튼 -->
    <div class="collapse navbar-collapse" id="navbarSupportedContent">
      <ul class="navbar-nav me-auto mb-2 mb-lg-0">
        <li class="nav-item"> ... </li>                       <!-- 메인 메뉴 하나 -->
        <li class="nav-item dropdown">                        <!-- 드롭다운 메뉴 -->
          <a class="nav-link dropdown-toggle" ...>Message Board</a>
          <ul class="dropdown-menu">                          <!-- 서브 메뉴 -->
            <li><a class="dropdown-item" href="/article/new">Write</a></li>
            <li><hr class="dropdown-divider"></li>            <!-- 구분선 -->
          </ul>
        </li>
      </ul>
      <form class="d-flex" role="search"> ... </form>         <!-- 검색 폼 -->
    </div>
  </div>
</nav>
```

| 클래스 | 의미 |
| --- | --- |
| `navbar-brand` | 로고 영역. 클릭 시 첫 페이지 이동이 일반적 |
| `navbar-nav` > `nav-item` | 메인 메뉴. `<li>` 하나가 메뉴 하나 |
| `dropdown`, `dropdown-menu` | 클릭 시 펼쳐지는 서브 메뉴 (JavaScript 동작) |
| `dropdown-divider` | 서브 메뉴 사이 가로 구분선 |
| `navbar-expand-lg` | 넓은 화면에서 펼치고 좁은 화면에서 접힘 (미디어 쿼리) |
| `bg-body-tertiary` | 밝은 배경색 |
| `bg-dark` + `data-bs-theme="dark"` | 어두운 배경과 밝은 글자 |

- 메뉴 추가: `<li class="nav-item">...</li>` 블록 하나를 복사해 추가
- 강의 요구: 어두운 배경으로 변경 → 배경색 관련 클래스(`bg-*`) 교체
- 현재 프로젝트 상태: `bg-body-tertiary` 유지

### 60. 공통 레이아웃 분리

#### 60.1 개념

**레이아웃 분리(모듈화)**: 모든 페이지에 반복되는 header·footer를 별도 파일로 떼어 두고 각 페이지에서 포함시키는 방식

> **쉬운 정의:** 레이아웃 분리는 여러 화면에서 반복되는 header와 footer를 한 번만 작성해 함께 사용하는 방식입니다.

**Mustache Partial**: 다른 템플릿 파일의 내용을 현재 위치에 끼워 넣는 Mustache 문법

> **쉬운 정의:** Mustache Partial은 따로 만든 header나 footer 파일을 현재 화면에 불러와 넣는 기능입니다.

#### 60.2 필요한 이유

- 메뉴 수정 시 `header.mustache` 한 파일만 수정
- 이 header를 포함하는 모든 페이지에 자동 반영
- 각 페이지에는 고유한 본문만 남아 가독성 향상
- 유지보수 비용 감소

같은 목적의 기술 비교

| 기술 | 포함 방법 |
| --- | --- |
| JSP | `<%@ include file="header.jsp" %>` |
| React | `import Header from './Header'` 후 `<Header />` |
| Mustache | `{{>layouts/header}}` |

#### 60.3 웹 페이지의 세 영역

```text
┌──────────────────────────────┐
│ header  : 로고, 내비게이션 바    │ ← 모든 페이지 공통
├──────────────────────────────┤
│ main    : 페이지별 주요 콘텐츠    │ ← 페이지마다 다름
├──────────────────────────────┤
│ footer  : 저작권 표시           │ ← 모든 페이지 공통
└──────────────────────────────┘
```

- footer에 빠지면 안 되는 항목: 저작권 표시 (Copyright)

#### 60.4 분리 기준

| 파일 | 옮기는 범위 |
| --- | --- |
| `layouts/header.mustache` | `<!doctype html>`부터 `</nav>`까지 (CSS `<link>` 포함) |
| `layouts/footer.mustache` | 저작권 `<h3>`부터 `</html>`까지 (JS `<script>` 포함) |
| 각 페이지 | 페이지 고유 본문만 |

`templates/layouts/header.mustache` (요약)

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>이름 학번</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet" ...>
</head>

<body>
<nav class="navbar navbar-expand-lg bg-body-tertiary">
    ...
</nav>
```

`templates/layouts/footer.mustache`

```html
<h3>COPYRIGHT</h3>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" ...></script>
</body>
</html>
```

- header가 `<html>`·`<body>`를 열고 footer가 닫는 쌍 구조
- 두 파일 중 하나만 포함하면 HTML 구조가 깨짐

#### 60.5 Partial 문법

```mustache
{{>layouts/header}}

<h1>Hello, world!</h1>

{{>layouts/footer}}
```

- 열기: 중괄호 두 개 `{{` (IntelliJ가 닫는 `}}` 자동 생성)
- `>`: 포함(include) 표시
- 경로 기준: 뷰 문서 루트 `src/main/resources/templates/`
- 확장자 `.mustache` 생략
- 폴더명 정확히 작성: `layouts` (끝의 `s` 누락 주의)
- 강의 기준 표기: `{{>`와 경로 사이 공백 없이 작성

#### 60.6 각 페이지 적용

`index.mustache`

```mustache
{{>layouts/header}}

<h1>Hello, world!</h1>

{{>layouts/footer}}
```

`intro.mustache`

```mustache
{{>layouts/header}}

<h1>This university is...</h1>

{{>layouts/footer}}
```

#### 60.7 예상 결과

- `/`와 `/intro` 모두 같은 Navbar와 저작권 표시가 있는 화면
- 본문만 각각 `Hello, world!`, `This university is...`로 차이

#### 60.8 그 결과가 나온 이유

1. 컨트롤러가 뷰 이름 `index` 반환
2. ViewResolver가 `templates/index.mustache` 선택
3. Mustache 엔진이 `{{>layouts/header}}` 위치에 `templates/layouts/header.mustache` 내용 삽입
4. 본문 출력
5. `{{>layouts/footer}}` 위치에 footer 내용 삽입
6. 완성된 HTML 한 장이 응답 본문으로 전송

### 61. 게시판 컨트롤러와 글쓰기 폼

#### 61.1 링크 주소 지정

| 메뉴 | `href` | 실행 메서드 | 응답 뷰 |
| --- | --- | --- | --- |
| 로고 (이름 학번) | `/` | `MainController.home()` | `index.mustache` |
| Home | `/` | `MainController.home()` | `index.mustache` |
| 자기소개 (introduce) | `/intro` | `MainController.in()` | `intro.mustache` |
| 게시판 → 글쓰기 (Write) | `/article/new` | `ArticleController.newArticleForm()` | `articles/new.mustache` |

- `href`에는 뷰 파일명이 아닌 **요청 URI** 작성
- 로고 링크: `index` (×) → `/` (○)
- 이유: 요청은 DispatcherServlet → HandlerMapping → Controller → ViewResolver → View 순서로 처리되므로 브라우저가 알아야 할 값은 매핑된 URI
- 실제 요청 주소: `http://서버주소:포트/intro`, 코드에는 서버 주소 생략 후 URI만 작성
- 슬래시 `/` 누락 시 오답 처리 (강의 기준)

> GET 요청 발생 상황은 [15장](#15-http-메서드와-crud), 상태 코드는 [3장](#3-http-상태-코드), redirect 흐름은 [23장](#23-forward와-redirect)에 통합

#### 61.2 컨트롤러를 나누는 이유

- 질문: 서비스 3,000개의 컨트롤러 메서드를 `MainController` 하나에 모두 작성 가능 여부
- 답: 가능
- 문제: 수정할 메서드를 찾는 일 자체가 부담
- 해결: 같은 도메인(카테고리)의 요청 처리 메서드를 별도 클래스로 분리

| 클래스 | 담당 |
| --- | --- |
| `MainController` | 첫 화면, 소개 화면 등 기본 페이지 |
| `ArticleController` | 게시판 관련 요청 |

- 클래스 이름 끝의 `Controller`는 관례일 뿐 필수 아님

#### 61.3 ArticleController (GET)

```java
package com.dongyang.articleProjectC.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class ArticleController {

    @GetMapping("/article/new")
    public String newArticleForm() {
        return "articles/new";
    }
}
```

- `@Controller`: 이 클래스로 Presentation 계층의 Bean 생성
- `@GetMapping("/article/new")`: GET 방식 `/article/new` 요청과 연결
- 반환 타입 `String`: `@Controller`의 뷰 이름 반환 방식
- `"articles/new"`: `templates/articles/new.mustache`로 forward 하라는 의미
- `public`은 생략 가능하지만 수업에서는 명시

#### 61.4 이름 규칙

| 대상 | 이름 | 형태 |
| --- | --- | --- |
| 요청 URI | `/article/new` | 단수 `article` |
| 템플릿 하위 폴더 | `templates/articles/` | 복수 `articles` |
| 반환 뷰 이름 | `articles/new` | 폴더/파일명, 확장자 생략 |

- URI와 폴더명의 `s` 차이 혼동 주의

> 계층별 어노테이션은 [55장](#55-spring-bean과-계층-어노테이션), `@Controller`·`@RestController`는 [56장](#56-controller와-restcontroller)에 통합

#### 61.5 템플릿 생성

1. `templates`에서 New → Directory → `articles`
2. `articles`에서 New → File → `new.mustache`
3. header·footer Partial 복사
4. 사이에 `<h1>` 제목과 폼 작성

#### 61.6 Bootstrap 폼 수정

Bootstrap `Forms` → `Form controls`의 첫 번째 예제(Email address + Example textarea)를 가져와 수정

| 원본 | 수정 |
| --- | --- |
| `<label>Email address</label>` | `제목` |
| `<input type="email">` | `type="text"` |
| `placeholder="name@example.com"` | `placeholder="제목 입력"` |
| `<label>Example textarea</label>` | `내용` |
| (없음) | 입력 요소마다 `name` 속성 추가 |
| (없음) | `<form>`으로 전체 감싸기 |
| (없음) | 제출 버튼 추가 (`Components` → `Buttons`) |

#### 61.7 폼에 반드시 필요한 요소

| 요소 | 이유 |
| --- | --- |
| `<form action method>` | 데이터를 보낼 URI와 HTTP 메서드 지정 |
| 입력 요소의 `name` 속성 | 파라미터의 **키(이름)**. 없으면 전송되지 않음 |
| `type="submit"` 버튼 | 폼 제출 실행 |

#### 61.8 완성 코드

`templates/articles/new.mustache`

```mustache
{{> layouts/header }}

<h1>Message Board Writing</h1>
    <form action="/article/new" method="post">
    <div class="mb-3">
        <label for="exampleFormControlInput1" class="form-label">Title</label>
        <input type="text" name="title" class="form-control" id="exampleFormControlInput1" placeholder="Enter the title">
    </div>
    <div class="mb-3">
        <label for="exampleFormControlTextarea1" class="form-label">Contents</label>
        <textarea name="content" class="form-control" id="exampleFormControlTextarea1" rows="3"></textarea>
    </div>
        <button type="submit" class="btn btn-info">Submit</button>

    </form>

{{> layouts/footer }}
```

- 강의 예시: 제목 `게시판 글쓰기`, 버튼 글자 `완료`, 노란색 `btn-warning`
- 프로젝트: 영문 문구와 `btn-info` 사용 (버튼 색은 자유)
- `mb-3`: 아래쪽 여백 (margin-bottom)
- 화면이 붙어 보이면 컨테이너·여백 클래스 추가로 개선

#### 61.9 같은 URI, 다른 HTTP 메서드

| 요청 | 메서드 | 처리 |
| --- | --- | --- |
| 메뉴의 글쓰기 클릭 | `GET /article/new` | 글쓰기 화면 응답 |
| 폼의 제출 버튼 클릭 | `POST /article/new` | 입력 데이터 처리 |

- 이미 사용한 URI를 폼 `action`에 다시 사용 가능
- 이유: HTTP 메서드가 다르면 서로 다른 핸들러로 매핑
- Servlet의 같은 클래스 안 `doGet()`·`doPost()` 구분과 같은 원리

#### CSRF 토큰

> **쉬운 정의:** 폼이 우리 사이트에서 만들어진 것인지 확인하려고 폼 안에 넣어 두는 비밀값

- **CSRF(Cross-Site Request Forgery)**: 로그인한 사용자의 브라우저가 다른 사이트에서 몰래 만든 요청을 보내게 하는 공격
- Spring Security를 추가하면 CSRF 토큰이 없는 POST 요청 거부(`403`)

```html
<input type="hidden" name="_csrf" value="{{_csrf.token}}">
```

- Mustache에서 `_csrf`를 쓰려면 `spring.mustache.servlet.expose-request-attributes=true` 설정 필요
- 세션 쿠키 대신 JWT로 인증하는 REST API는 보통 CSRF 보호를 끔

### 62. 폼 데이터 바인딩

#### 62.1 Servlet 방식 (복습)

제목 `하이`, 내용 `첫 글입니다` 입력 후 제출 시

```text
POST /article/new
title=하이&content=첫 글입니다
```

```java
// 1단계: 파라미터 꺼내기
String title = request.getParameter("title");     // "하이"
String content = request.getParameter("content"); // "첫 글입니다"

// 2단계: DTO 객체 생성 후 setter로 값 저장
ArticleDTO dto = new ArticleDTO();
dto.setTitle(title);
dto.setContent(content);

// 3단계: DAO에 DTO를 넘기며 INSERT 요청
ArticleDAO dao = new ArticleDAO();
dao.insert(dto);
```

#### 62.2 Spring 방식

```java
@PostMapping("/article/new")
public String createArticle(ArticleDTO dto) {
    System.out.println("title" + dto.getTitle());
    System.out.println("content" + dto.getContent());
    return "redirect:/";
}
```

- 매개변수 자리에 `ArticleDTO` 타입 변수만 선언
- Spring이 컨트롤러 호출 전에 대신 수행하는 작업
  1. 요청 파라미터 읽기 (`getParameter`)
  2. `new ArticleDTO()`로 객체 생성
  3. 파라미터 이름과 같은 필드의 setter 호출
  4. 값이 채워진 객체를 `dto` 매개변수에 전달
- 코드가 없어도 동작이 사라진 것이 아니라 개발자 대신 Spring이 수행

**데이터 바인딩(Data Binding)**: 요청 파라미터 값을 객체의 필드에 자동으로 채워 넣는 기능

> **쉬운 정의:** 데이터 바인딩은 Form에서 보낸 값을 Spring이 이름이 맞는 DTO 필드에 자동으로 넣어 주는 기능입니다.

**아주 간단한 예시**

```java
@PostMapping("/articles")
String create(ArticleDTO dto) {
    System.out.println(dto.getTitle());
    return "redirect:/articles";
}
```

#### 62.3 바인딩 조건

```text
폼 name 속성      DTO 필드(setter)
name="title"   ↔  private String title  / setTitle()
name="content" ↔  private String content / setContent()
```

- 폼의 `name`과 DTO 필드 이름이 같아야 연결
- 폼 요소가 10개라면 10개 모두 일치 여부 확인
- 이름 불일치 시 해당 필드는 `null`

#### 62.4 실행 확인

1. 애플리케이션 실행
2. 게시판 → 글쓰기 클릭 → `new.mustache` 화면 확인
3. 제목·내용 입력 (강의에서는 인코딩 문제 가능성을 피하려고 영어 입력)
4. 제출 버튼 클릭
5. IntelliJ 실행 콘솔 확인

예상 결과 (실행 전)

```text
titlehello
contentmy first article
```

- `"title" + dto.getTitle()`은 구분 기호 없이 이어 붙임 → `"title: " + ...` 형태로 바꾸면 읽기 쉬움
- 콘솔에 `null` 출력 시 폼 `name`과 DTO 필드 이름 불일치 확인

#### 62.5 강의와 프로젝트의 반환값 차이

| 구분 | 반환 | 브라우저 결과 |
| --- | --- | --- |
| 강의 시점 | 뷰 문자열 미지정 | Whitelabel Error Page (정상, 콘솔 확인이 목적) |
| 프로젝트 | `"redirect:/"` | 첫 화면으로 재요청 → `index.mustache` |

- `redirect:/`: POST 처리 후 GET `/`로 다시 요청하게 하는 PRG(Post/Redirect/Get) 패턴

#### 62.6 전체 흐름

```mermaid
sequenceDiagram
    autonumber
    actor U as 사용자
    participant V as new.mustache
    participant DS as DispatcherServlet
    participant C as ArticleController
    participant DTO as ArticleDTO

    U->>DS: GET /article/new (글쓰기 메뉴)
    DS->>C: newArticleForm()
    C-->>DS: "articles/new"
    DS-->>U: 글쓰기 화면 HTML
    U->>DS: POST /article/new (title, content)
    DS->>DTO: new ArticleDTO() + setTitle() + setContent()
    DS->>C: createArticle(dto)
    C->>C: 콘솔 출력
    C-->>U: 302 redirect:/
    U->>DS: GET /
```

#### `@ModelAttribute`와 `@RequestBody`

> **쉬운 정의:** 폼으로 온 데이터는 `@ModelAttribute`, JSON으로 온 데이터는 `@RequestBody`로 받음

| 구분 | `@ModelAttribute` | `@RequestBody` |
|---|---|---|
| 요청 형식 | `application/x-www-form-urlencoded` (폼) | `application/json` |
| 바인딩 방식 | 파라미터 이름 → setter·생성자 | Jackson이 JSON → 객체 변환 |
| 어노테이션 생략 | DTO 매개변수에서 생략 가능 | 생략 불가 |
| 주 사용처 | Mustache·JSP 폼 | React·앱의 REST API |

```java
// React에서 JSON으로 보낸 글 저장 요청 (@RestController 안의 메서드)
@PostMapping("/api/article")
public ArticleDTO createArticle(@RequestBody ArticleDTO dto) {
    return dto;
}
```

- **Jackson**: Spring Boot에 포함된 JSON ↔ Java 객체 변환 라이브러리. `@RestController`가 반환한 객체를 JSON으로 바꾸는 것도 Jackson

#### 입력값 검증 (Bean Validation)

> **쉬운 정의:** DTO 필드에 규칙을 적어 두면 Spring이 요청을 받을 때 자동으로 검사하는 기능

- 의존성: `spring-boot-starter-validation`

| 어노테이션 | 검사 내용 |
|---|---|
| `@NotNull` | null 불가 |
| `@NotBlank` | null·빈 문자열·공백만 있는 문자열 불가 |
| `@Size(min, max)` | 문자열 길이 범위 |
| `@Email` | 이메일 형식 |
| `@Min`, `@Max` | 숫자 범위 |

```java
public class ArticleDTO {
    @NotBlank
    private String title;

    @Size(max = 1000)
    private String content;
}
```

```java
// @Valid가 있어야 검사 실행, 검사 결과는 BindingResult에 저장
@PostMapping("/article/new")
public String createArticle(@Valid ArticleDTO dto, BindingResult result) {
    // 검사에 실패하면 글쓰기 화면으로 복귀
    if (result.hasErrors()) {
        return "articles/new";
    }
    return "redirect:/";
}
```

- `@Valid`가 없으면 필드에 어노테이션이 있어도 검사하지 않음
- 입력칸의 `required` 속성은 브라우저 검사일 뿐 우회 가능 → 서버 검증 필요

### 63. DTO와 getter·setter·Lombok

#### 63.1 ArticleDTO

`dto/ArticleDTO.java`

```java
package com.dongyang.articleProjectC.dto;

public class ArticleDTO {

    private String title;
    private String content;

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getContent() {
        return content;
    }

    public void setContent(String content) {
        this.content = content;
    }

}
```

- 위치: 기본 패키지 아래 새 역할 `dto` 패키지
- 필드: `private` 선언 (캡슐화)
- 외부 접근: `public` getter·setter
- 클래스 이름의 `DTO`는 관례일 뿐 필수 아님

#### 63.2 IntelliJ의 getter·setter 생성

1. 클래스 중괄호 안에서 우클릭 → `Generate...` (macOS `⌘N`, Windows `Alt+Insert`)
2. `Getter and Setter` 선택
3. 필드 다중 선택
   - 연속 선택: 첫 항목 클릭 → `Shift` + 마지막 항목 클릭
   - 개별 선택: `Ctrl`(macOS `⌘`) + 클릭
4. `OK`

| Eclipse | IntelliJ |
| --- | --- |
| `Source` → `Generate Getters and Setters` | `Generate...` → `Getter and Setter` |
| 체크박스로 선택 | `Shift`·`Ctrl` 다중 선택 |

#### 63.3 Lombok

**Lombok**: 어노테이션만 붙이면 getter·setter·생성자·`toString()` 등을 컴파일 시점에 자동 생성하는 라이브러리

> **쉬운 정의:** Lombok은 반복해서 작성하는 getter·setter 같은 코드를 어노테이션 하나로 대신 생성해 주는 라이브러리입니다.

**아주 간단한 예시**

```java
@Getter
@Setter
class MemberDTO {
    private String name;
}
```

- 필요한 이유: getter·setter·생성자·`toString()` 작성이 매우 자주 반복
- 사용 순서: `build.gradle`의 `dependencies`에 선언만 추가 → Gradle이 다운로드·연결 (직접 JAR 다운로드 불필요)

```gradle
dependencies {
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
}
```

| 어노테이션 | 생성 내용 |
| --- | --- |
| `@Getter` | 모든 필드의 getter |
| `@Setter` | 모든 필드의 setter |
| `@NoArgsConstructor` | 매개변수 없는 생성자 |
| `@AllArgsConstructor` | 모든 필드를 받는 생성자 |
| `@ToString` | `toString()` |
| `@Data` | getter·setter·`toString()`·`equals()`·`hashCode()` 등 묶음 |

예시 (실행 전, 현재 프로젝트에는 Lombok 미적용)

```java
@Getter
@Setter
public class ArticleDTO {
    private String title;
    private String content;
}
```

- 지금은 원리 이해를 위해 IntelliJ 기능으로 직접 생성
- 이후 실습에서 Lombok으로 대체 예정
- IntelliJ에서 Lombok 플러그인과 Annotation Processing 활성화 필요할 수 있음

#### record로 만드는 DTO

- **record**: 값을 담는 용도의 불변 클래스를 짧게 선언하는 문법 (Java 16 이상)

```java
public record ArticleDTO(String title, String content) {}
// 생성자, title()·content(), equals(), hashCode(), toString() 자동 생성
```

- setter 없음 → 생성 후 값 변경 불가
- 값을 꺼내는 메서드 이름이 `getTitle()`이 아니라 `title()`
- 폼 바인딩·JSON 변환 모두 record 지원 (Spring Boot 3)

### 64. JPA 개요

#### 64.1 용어

**JPA(Jakarta Persistence API)**: Java 객체와 관계형 데이터베이스 테이블을 연결(매핑)하기 위한 표준 명세

> **쉬운 정의:** JPA는 Java 객체를 DB 테이블과 연결해 SQL을 직접 적는 작업을 줄이기 위한 표준 규칙입니다.

**아주 간단한 예시**

```java
Member member = new Member();
member.setName("홍길동");
memberRepository.save(member);
```

**Hibernate**: JPA 명세를 실제로 구현한 대표적인 ORM 프레임워크

> **쉬운 정의:** Hibernate는 JPA 규칙에 따라 객체를 실제 SQL과 DB 작업으로 바꿔 주는 대표 구현체입니다.

**Spring Data JPA**: JPA 기반 Repository 구현을 인터페이스 선언만으로 처리하게 해 주는 Spring 모듈

> **쉬운 정의:** Spring Data JPA는 Repository 인터페이스만 작성해도 기본 저장·조회·수정·삭제 기능을 사용할 수 있게 해 줍니다.

**아주 간단한 예시**

```java
interface MemberRepository
        extends CrudRepository<Member, Long> {
}
```

**ORM(Object-Relational Mapping)**: 객체와 테이블 사이의 변환을 자동 처리하는 기술

> **쉬운 정의:** ORM은 Java 객체와 DB 테이블의 모양 차이를 연결해 객체를 저장하면 알맞은 SQL이 실행되게 하는 기술입니다.

#### 64.2 핵심 구성요소와 Servlet 비유

| JPA | 역할 | Servlet 수업의 대응 |
| --- | --- | --- |
| Repository | DB 연결과 SQL 실행 담당 | DAO (JDBC 4단계: 드라이버 로딩 → 연결 → SQL 실행 → 해제) |
| Entity | Repository에 전달하는 데이터 객체 | DTO (+ 테이블 구조 정보) |

#### 64.3 DTO를 Entity로 바꾸는 이유

- 가장 편한 방법: 컨트롤러가 받은 DTO를 Repository에 그대로 전달
- 하지만 JPA Repository는 **Entity 타입만** 받도록 설계
- 비유: 신용카드만 받는 가게에 현금을 낼 수 없음 → 가게(JPA) 규칙에 맞춰 신용카드(Entity)로 바꿔서 지불

```text
ArticleDTO                ArticleEntity
┌──────────────┐  getter  ┌──────────────┐
│ title = 하이  │ ───────→ │ id = null    │
│ content = .. │ ───────→ │ title = 하이  │
└──────────────┘          │ content = .. │
                          └──────────────┘
                                 │
                                 ▼
                    Repository.save(entity) → INSERT
```

#### 64.4 저장까지의 전체 흐름

```mermaid
flowchart LR
    F[new.mustache<br/>폼 제출] -->|POST title·content| C[ArticleController]
    C -->|자동 바인딩| D[ArticleDTO]
    D -->|Entity로 변환| E[ArticleEntity]
    E -->|save| R[ArticleRepository]
    R -->|INSERT| DB[(H2 Database)]
```

- Week09 완료: 폼 → DTO 바인딩, Entity 클래스 작성
- 다음 주: DTO → Entity 변환, Repository 작성, DB 저장 확인

#### 64.5 JPA Repository와의 연결

Spring Data JPA가 제공하는 Repository 인터페이스

| 인터페이스 | 특징 |
| --- | --- |
| `CrudRepository<T, ID>` | 기본 CRUD 메서드 (`save`, `findById`, `findAll`, `deleteById` 등) |
| `JpaRepository<T, ID>` | CRUD + 페이징·정렬·일괄 처리 등 추가 |

- 둘 중 하나를 `extends` 하는 **새 인터페이스**를 선언
- 구현 클래스는 Spring Data JPA가 실행 시점에 자동 생성

다음 주 작성 예상 형태 (실행 전)

```java
public interface ArticleRepository
        extends CrudRepository<ArticleEntity, Long> {
}
```

- `ArticleEntity`: 다룰 Entity 타입
- `Long`: Entity의 `@Id` 필드 타입

### 65. JPA Entity 작성

#### 65.1 패키지 준비

기본 패키지 아래 역할별 패키지 미리 생성

```text
com.dongyang.articleProjectC
├── controller   # 컨트롤러 Bean
├── dto          # 계층 간 데이터 이동
├── entity       # JPA Entity
└── repository   # JPA Repository
```

#### 65.2 ArticleEntity

`entity/ArticleEntity.java`

```java
package com.dongyang.articleProjectC.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class ArticleEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column
    private String title;

    @Column
    private String content;
}
```

#### 65.3 어노테이션

> **쉬운 정의:** JPA 어노테이션은 어떤 클래스가 Entity인지, 어떤 필드가 기본키인지처럼 객체와 테이블을 연결하는 규칙을 표시합니다.

**아주 간단한 예시**

```java
@Entity
class Article {
    @Id
    @GeneratedValue
    Long id;
}
```

| 어노테이션 | 패키지 | 의미 |
| --- | --- | --- |
| `@Entity` | `jakarta.persistence` | 이 클래스가 DB 테이블과 연결되는 Entity임을 선언 |
| `@Id` | `jakarta.persistence` | 붙은 필드를 기본키(PK)로 지정 |
| `@GeneratedValue` | `jakarta.persistence` | PK 값 자동 생성 (`IDENTITY`: DB의 auto increment) |
| `@Column` | `jakarta.persistence` | 일반 컬럼으로 매핑 |

- `@Id`는 필드 이름과 무관: 필드가 `productId`여도 어노테이션은 `@Id`
- `@Column`은 생략해도 기본 매핑되지만 수업은 명시하는 정석 방식

#### 65.4 DTO와 Entity의 차이

| 구분 | DTO | Entity |
| --- | --- | --- |
| 목적 | 데이터 이동 | 데이터 이동 + 테이블 매핑 |
| 어노테이션 | 없음 | `@Entity`, `@Id` 등 |
| 테이블과의 관계 | 없음 | 구조가 곧 테이블 구조 |
| 테이블이 없을 때 | 해당 없음 | 설정에 따라 Entity 구조로 테이블 생성 |
| 테이블이 있을 때 | 해당 없음 | 데이터만 INSERT |

```mermaid
flowchart TD
    E[ArticleEntity<br/>id·title·content] -->|save 요청| R[Repository]
    R --> Q{같은 구조의 테이블 존재?}
    Q -->|없음| C[테이블 CREATE]
    C --> I[INSERT]
    Q -->|있음| I
```

#### 65.5 id 필드를 추가한 이유

- 테이블의 레코드를 유일하게 구별할 PK 필요
- `title`·`content`는 중복 가능 → PK 불가
- PK 전용 필드 `id` 추가
- 타입 `Long`: 8바이트 정수. 레코드가 늘어날 때마다 자동 증가할 값
- 결과: 3개 컬럼(`id`, `title`, `content`) 테이블

#### 65.6 자동 증가 동작

**auto increment**: INSERT 할 때마다 PK 값을 DB가 자동으로 1씩 증가시켜 부여하는 기능 (MySQL Workbench의 `AI` 체크박스)

> **쉬운 정의:** `auto increment`는 새 행을 저장할 때 DB가 겹치지 않는 번호를 자동으로 만들어 주는 기능입니다.

| 저장 순서 | Entity의 id | DB에 저장된 id | title |
| --- | --- | --- | --- |
| 1 | `null` | `1` | 하이 |
| 2 | `null` | `2` | 둘째 글 |
| 3 | `null` | `3` | 셋째 글 |

- 첫 번째 값은 `0`이 아닌 `1`
- Entity의 `id`는 비워 둔 채(`null`) 저장 → **직접 값을 넣지 않음**

#### 65.7 예상 테이블 구조

예상 결과 (실행 전, Spring Boot 기본 이름 규칙 기준)

```sql
CREATE TABLE article_entity (
    id      BIGINT AUTO_INCREMENT PRIMARY KEY,
    title   VARCHAR(255),
    content VARCHAR(255)
);
```

- 테이블 이름: Entity 클래스 이름 기반 (`ArticleEntity` → `article_entity`)
- 다른 이름 사용: `@Table(name = "board")` 같은 어노테이션 추가 (다음 주 예정)

#### Entity 작성 규칙

- **기본 생성자**: JPA가 조회 결과로 객체를 만들 때 필요 → `protected`로 두어 외부의 무분별한 생성 방지
- **setter 최소화**: 값 변경은 의미 있는 메서드로 표현 → 어디서 왜 바뀌는지 추적 가능
- **`@Data` 지양**: 모든 필드에 setter 생성, 연관관계가 있으면 `toString()`·`equals()`가 서로를 계속 호출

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

    public ArticleEntity(String title, String content) {
        this.title = title;
        this.content = content;
    }

    // 제목·내용 수정: setter 대신 의미 있는 메서드
    public void update(String title, String content) {
        this.title = title;
        this.content = content;
    }
}
```

### 66. 다음 수업과 시험 일정

#### 66.1 다음 수업

- `ArticleRepository` 인터페이스 작성
- DTO → Entity 변환 메서드 작성
- `save()`로 실제 DB 저장
- H2 Database에서 데이터 확인

#### 66.2 일정·공지

- 중간고사: 강의 기준 **다다음 주**, 수업 시간에 실시
- 출제 범위: 수업 시간에 다룬 내용 전체 (Servlet 리뷰 + Spring)
- 기말 프로젝트: 중간고사 직후 시작
  - **2인 1조** (1인·3인 불가)
  - React 프런트엔드 + Spring 백엔드 풀스택
  - CSS 라이브러리 자유 선택 (MUI, Tailwind CSS, Bootstrap 등)

---

## 10부 IoC·DI와 JPA Repository · Week10

> Week10 원문을 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호 1~12는 원문 번호이며 이 부 안에서만 유효
> 겹치는 주제의 앞선 정리 위치: `@Controller` 56장, 요청 매핑 57장, DTO 바인딩 62장, 파라미터 16장, 인터페이스 11장, 업캐스팅 8장, JPA 개요 64장, Entity 65장

- **프로젝트**: `articleProjectC` (Spring Boot, Gradle, Mustache, JPA, H2)
- **주제**: 게시글 작성 흐름, IoC·DI, JPA Entity·Repository, Lombok
- **표기 규칙**
  - **강의 시연**: 강의 중 강사가 직접 실행해 확인한 결과
  - **예상 결과 (실행 전)**: 설명을 위해 만든 예시이며 직접 실행하지 않은 결과

### 1. 전체 흐름

```text
브라우저 (글쓰기 클릭)
  → GET  /article/new  → 폼 화면 (articles/new.mustache)
  → 폼 제출
  → POST /article/new  → ArticleDTO 자동 생성
  → DTO → Entity 변환
  → Repository.save(entity)  → INSERT
  → H2 메모리 DB의 board 테이블
```

- **계층 분담**: Controller(요청 처리) → Repository(DB 접근)
- **직접 처리 vs 협업**: 컨트롤러가 혼자 응답할 수도 있으나, 대부분 서비스·데이터 접근 계층과 협업

### 2. @Controller와 @RestController

> **쉬운 정의:** 컨트롤러는 요청을 받아 처리하고, 어떤 화면(또는 데이터)을 돌려줄지 정하는 클래스

- **@Controller**: 메서드가 뷰 이름(String)을 반환하는 컨트롤러
- **@RestController**: 반환 타입 제한이 없고(void, String, 객체 모두 가능), ViewResolver를 거치지 않고 처리 결과를 바로 응답으로 전송하는 컨트롤러

**왜 나뉘는가**

- 화면(HTML)을 만들어 응답하는 방식과 데이터 자체를 응답하는 방식의 처리 경로가 다름

**@Controller 처리 순서**

1. 메서드가 뷰 이름 문자열 반환
2. DispatcherServlet이 문자열을 ViewResolver에 전달
3. ViewResolver가 템플릿 엔진 의존성에 맞는 확장자를 붙임 (JSP면 `.jsp`, Mustache면 `.mustache`)
4. 서버에서 템플릿 실행 → 동적 콘텐츠가 담긴 HTML 생성
5. HTML을 응답 메시지 바디에 담아 클라이언트로 전송

**아주 간단한 핵심 예시**

```java
@Controller
public class ArticleController {
    @GetMapping("/article/new")
    public String newArticleForm() {
        return "articles/new";   // → templates/articles/new.mustache 실행
    }
}
```

- **예상 결과 (실행 전)**: `/article/new` 접속 시 글쓰기 폼 HTML 표시
- **이유**: 반환된 `"articles/new"`에 ViewResolver가 `.mustache`를 붙여 템플릿을 실행하고, 결과 HTML이 응답 바디에 담김

**주의점**

- **뷰 이름 규칙**: `templates` 폴더가 루트이므로 앞 `/`는 써도 되고 생략해도 됨
- **HTTP 메시지 구조** (시험 출제 언급): 시작 줄 / 헤더 / 빈 줄 / 바디
- **@RestController**: 동작을 분리해서 이해할 것 (ViewResolver를 거치지 않는 점이 핵심)

### 3. 요청 매핑 (GET/POST)

> **쉬운 정의:** 어떤 주소로, 어떤 방식으로 들어온 요청을 어느 메서드가 처리할지 정해두는 표시

**아주 간단한 핵심 예시**

```java
@GetMapping("/article/new")     // 글쓰기 메뉴 클릭 (a 태그 = GET)
public String newArticleForm() { return "articles/new"; }

@PostMapping("/article/new")    // 완료 버튼 (form method="post")
public String createArticle(ArticleDTO dto) { ... }
```

- **예상 결과 (실행 전)**: 같은 주소라도 링크 클릭은 첫 메서드, 폼 제출은 둘째 메서드가 처리
- **이유**: URL뿐 아니라 HTTP 메서드(GET/POST)까지 함께 비교해 매핑 대상 결정

**주의점**

- **같은 URL 허용**: 전송 방식이 다르면 가능
- **같은 메서드명 허용**: 매개변수가 다른 오버로딩이므로 에러 아님 (강의에서 같은 이름을 쓴 이유)
- **요청 메시지 시작 줄**: 서버 주소(URL)와 HTTP 메서드가 필수
- **form 태그의 한계**: HTML에서는 사실상 GET/POST만 사용, REST API에서는 PUT·DELETE 등도 사용
- **URL 오답 처리**: URL 주소가 틀리면 부분 점수 없이 오답 (슬래시 위치 포함, 강의 중 강조)

### 4. DTO 자동 바인딩

> **쉬운 정의:** 폼에 입력한 값을 스프링이 객체에 대신 담아서 메서드에 넘겨주는 기능

**정확한 개념**

- 컨트롤러 메서드의 매개변수에 객체 타입을 쓰면, 요청 파라미터를 그 객체의 필드에 채워서 전달

**아주 간단한 핵심 예시**

```html
<input type="text" name="title">
<textarea name="content"></textarea>
```

```java
public String createArticle(ArticleDTO dto) { ... }
```

- **예상 결과 (실행 전)**: 제목 `Hello`, 내용 `World` 제출 시 `dto.getTitle()`은 `"Hello"`, `dto.getContent()`는 `"World"`
- **이유**: 파라미터 이름(`name` 속성)과 같은 이름의 필드에 Setter로 값 대입

**스프링이 하는 일**

1. 요청 파라미터 확인
2. `ArticleDTO` 객체 생성
3. Setter로 `title`, `content` 필드에 값 대입
4. 완성된 객체를 매개변수에 전달

**주의점**

- **서블릿과 비교**: 서블릿에서는 위 과정을 `request.getParameter()`로 직접 코딩
- **전제 조건**: DTO에 기본 생성자와 Setter 필요
- **이름 일치**: 폼의 `name`과 DTO 필드명이 다르면 값이 채워지지 않음

### 5. 스프링 컨테이너 특징

#### 5-1. 컨테이너와 빈

> **쉬운 정의:** 컨테이너는 객체를 만들고 없애는 일을 대신 맡아주는 관리자

- **서블릿 컨테이너**: 서블릿 객체를 싱글톤으로 생성 → 요청 매핑 → 오래 일이 없으면 메모리에서 제거 (라이프 사이클 관리)
- **스프링 컨테이너**: 스프링의 자바 객체인 **빈(Bean)**의 라이프 사이클 관리

#### 5-2. IoC

> **쉬운 정의:** 객체를 만드는 일을 개발자가 아니라 시스템이 대신 하는 방식

- **IoC (Inversion of Control, 제어의 역전)**: 개발자가 하던 객체 생성·관리를 컨테이너가 대신 수행

**왜 필요한가**

- 웹은 24시간 동작하므로 요청이 올 때마다 개발자가 `new`로 만들 수 없음
- 메모리가 한정적이어서 미리 다 만들어 둘 수 없으므로, 필요한 순간 시스템이 생성

**아주 간단한 핵심 예시**

```java
// 개발자가 직접 생성 (IoC 아님)
ArticleController c = new ArticleController();

// 스프링: 클래스에 표시만 해두면 컨테이너가 생성·관리
@Controller
public class ArticleController { }
```

- **예상 결과 (실행 전)**: 앱 시작 시 컨테이너가 `ArticleController` 객체를 만들어 빈으로 관리
- **이유**: 생성 시점과 주체가 개발자 코드에서 컨테이너로 이동

**주의점**

- **서블릿과 차이**: 서블릿 컨테이너도 객체는 대신 생성하지만, IoC 특징은 DI까지 해줄 때 성립

#### 5-3. DI

> **쉬운 정의:** 서로 관련 있는 객체를 컨테이너가 알아서 연결해주는 것

- **DI (Dependency Injection, 의존성 주입)**: 의존 관계에 있는 객체를 컨테이너가 찾아서 넣어주는 것
- **자동차 비유**: 서블릿은 본체·타이어 객체를 각각 만들어주는 데서 끝, 스프링은 타이어를 본체에 끼워 완성품까지 조립

**아주 간단한 핵심 예시**

```java
public class Car {
    private Tire tire;     // Car는 Tire에 의존
}
```

- **예상 결과 (실행 전)**: 컨테이너가 `Car`와 `Tire` 객체를 만들고 `Car`의 `tire`에 `Tire` 객체를 넣어줌
- **이유**: 관련성 있는 객체끼리 연결하는 작업까지 컨테이너가 담당

**정리**

- **서블릿 컨테이너**: 필요한 객체 생성
- **스프링 컨테이너**: 생성 + 객체 간 주입

#### 5-4. POJO와 경량

> **쉬운 정의:** 부모 클래스를 꼭 상속받지 않아도 되는 순수한 자바 클래스

- **POJO**: 특정 클래스를 상속받아야 한다는 전제 없이 그 클래스만으로 객체가 만들어지는 순수 자바 객체

**아주 간단한 핵심 예시**

```java
public class MyServlet extends HttpServlet { }   // 상속 필수 → 비POJO

@Controller
public class ArticleController { }                // 상속 없음 → POJO
```

- **서블릿 클래스**: `HttpServlet` 상속이 필수라 비POJO (부모의 의무를 같이 받아 무거움)
- **스프링 빈**: 컨트롤러 클래스에 `extends`가 없어 가벼움 (경량)
- **AOP**: 이번 강의에서는 다루지 않음

### 6. @Autowired

> **쉬운 정의:** 필요한 객체를 내가 만들지 않고 스프링이 찾아서 넣어달라는 표시

**아주 간단한 핵심 예시**

```java
@Autowired
private ArticleRepository articleRepository;
```

- **예상 결과 (실행 전)**: 컨트롤러 생성 시 `articleRepository`에 구현 객체가 들어가 `null`이 아님
- **이유**: DI 요청에 따라 컨테이너가 이 타입에 넣을 수 있는 객체를 찾아 주입

**동작 규칙**

- **후보가 메모리에 있음**: 그 객체를 끌어다 주입
- **후보 없음**: 컨테이너가 인터페이스를 구현한 객체를 생성해서 주입
- **후보 2개 이상**: 무엇을 넣을지 모호하므로 에러
- **하위 타입 허용**: 직속 구현체뿐 아니라 같은 계열의 하위 객체 모두 주입 가능

**확인 방법**

- `articleRepository.` 입력 시 쿼리 메서드가 자동완성되면 주입 정상

#### 생성자 주입

> **쉬운 정의:** 필요한 객체를 생성자의 매개변수로 받아 `final` 필드에 넣는 의존성 주입 방식

| 방식 | 형태 | 특징 |
|---|---|---|
| 필드 주입 | 필드에 `@Autowired` | 코드는 짧지만 `final` 불가, 테스트에서 가짜 객체 주입 어려움 |
| setter 주입 | setter에 `@Autowired` | 실행 중 다른 객체로 바뀔 수 있음 |
| 생성자 주입 | 생성자 매개변수로 받음 | `final` 가능, 주입 대상이 없으면 애플리케이션 시작 시점에 바로 오류, 권장 방식 |

```java
@Controller
public class ArticleController {
    private final ArticleRepository articleRepository;

    // 생성자가 하나면 @Autowired 생략 가능
    public ArticleController(ArticleRepository articleRepository) {
        this.articleRepository = articleRepository;
    }
}
```

```java
// Lombok: final 필드를 받는 생성자 자동 생성
@Controller
@RequiredArgsConstructor
public class ArticleController {
    private final ArticleRepository articleRepository;
}
```

### 7. JPA 핵심 객체

> **쉬운 정의:** SQL을 직접 쓰지 않고 자바 객체와 메서드로 DB를 다루게 해주는 도구

- **Repository**: DAO 역할 (DB 연동, 쿼리 실행)
- **Entity**: DTO 역할 (데이터 운반) + 테이블 매핑 구조
- **이 강의의 선택**: MyBatis, Hibernate, Spring JDBC 등 중 JPA 채택

#### 7-0. 모델 객체와 JDBC 맥락

- **서블릿의 모델 객체**: DAO와 DTO 두 종류 (서블릿에서는 MVC 중 모델 역할)
- **JPA 대응 관계**: Repository는 DAO에, Entity는 DTO에 해당
- **Repository의 역할**: JDBC 4단계 중 DB 연결이 된 상태에서 쿼리를 실행하는 단계를 메서드로 선언한 것

#### 7-1. Entity

> **쉬운 정의:** DB 테이블 한 개와 짝이 되는 자바 클래스

**정확한 개념**

- **Entity**: 테이블 구조를 정의하고 데이터를 운반하는 클래스
- 서블릿의 DTO와 달리 구조에 맞는 테이블이 없으면 이 구조로 테이블을 생성

| 구분 | DTO (서블릿 때) | Entity |
| --- | --- | --- |
| 목적 | 데이터 이동 | 테이블 매핑 + 데이터 이동 |
| 구성 | private 필드 + Getter/Setter | 필드 + Getter/Setter + 비즈니스 메서드 가능 |
| 테이블 | 무관 | 구조에 맞는 테이블이 없으면 이 구조로 생성 |

**아주 간단한 핵심 예시**

```java
@Entity
@Table(name = "board")
public class ArticleEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column
    private String title;
    @Column
    private String content;
}
```

- **예상 결과 (실행 전)**: `board` 테이블 생성, 컬럼은 `id`(정수, PK, 자동 증가), `title`·`content`(VARCHAR)
- **이유**: 어노테이션이 테이블 이름과 PK, 자동 증가, 컬럼 정보를 지정하고, 필드 타입이 컬럼 타입으로 변환

| 어노테이션 | 의미 |
| --- | --- |
| `@Entity` | JPA가 관리하는 Entity 클래스, 테이블 생성 기준 |
| `@Id` | 해당 필드를 PK로 선언 |
| `@GeneratedValue` | PK 자동 증가 (정수형일 때, Auto Increment) |
| `@Column` | 일반 컬럼 (현재는 생략 가능, 강의에서는 명시) |
| `@Table(name="board")` | 테이블 이름 지정 (생략 시 Entity 클래스 이름 기반) |

**주의점**

- **테이블 어노테이션 출처**: `jakarta.persistence`
- **필드 타입 → 컬럼 타입**: `String` → VARCHAR, `Long` → 정수형

#### 7-2. Lombok

> **쉬운 정의:** Getter, Setter, 생성자 같은 뻔한 코드를 어노테이션 한 줄로 대신 만들어주는 라이브러리

**Gradle 의존성 규칙**

- **위치**: Spring Boot·JDK 버전 정보는 상단 블록에 있고, 나머지 라이브러리는 `dependencies { }` 안에 작성
- **순서**: 의존성 순서는 무관
- **문장 확인**: 추가할 문장을 모르면 검색해서 복사

**적용 절차**

1. `build.gradle`의 `dependencies { }`에 추가
   ```gradle
   compileOnly 'org.projectlombok:lombok'
   annotationProcessor 'org.projectlombok:lombok'
   ```
2. Gradle 새로고침 (코끼리 아이콘 또는 Gradle 패널의 새로고침)
   - IntelliJ는 자동 저장이라 별도 저장 불필요
3. 의존성 트리에 lombok 표시 확인
4. 어노테이션이 인식되지 않으면 빌드 실패 상태로 판단

**아주 간단한 핵심 예시**

```java
@Getter @Setter
@NoArgsConstructor
@AllArgsConstructor
public class ArticleEntity { ... }
```

- **예상 결과 (실행 전)**: `getTitle()`, `setTitle()`, 기본 생성자, 전체 필드 생성자를 직접 쓰지 않아도 사용 가능
- **이유**: 컴파일 시점에 Lombok이 해당 메서드와 생성자를 자동 생성

| 어노테이션 | 생성 대상 |
| --- | --- |
| `@Getter` / `@Setter` | Getter / Setter |
| `@NoArgsConstructor` | 기본 생성자 (매개변수 없음) |
| `@AllArgsConstructor` | 모든 필드를 받는 생성자 |
| `@ToString` | 모든 필드를 문자열로 조합하는 `toString()` (디버깅용) |

**기본 생성자 규칙**

- 생성자를 하나도 선언하지 않으면 컴파일러가 기본 생성자를 자동 추가
- 생성자를 하나라도 선언하면 기본 생성자는 추가되지 않으므로 직접 선언 필요
- 스프링 클래스는 기본 생성자가 있어야 하므로 `@NoArgsConstructor` 사용 (IntelliJ의 Generate → Select None으로도 가능)

#### 7-3. Repository

> **쉬운 정의:** 인터페이스만 선언해두면 DB에 넣고 꺼내는 기능을 스프링이 만들어주는 DB 담당 객체

**아주 간단한 핵심 예시**

```java
public interface ArticleRepository extends CrudRepository<ArticleEntity, Long> {
    ArticleEntity findByTitle(String title);   // 직접 추가한 쿼리 메서드
}
```

- **예상 결과 (실행 전)**: 구현 클래스를 작성하지 않아도 `save`, `findById`, `findAll`, `findByTitle` 호출 가능
- **이유**: 스프링이 `@Autowired` 시점에 인터페이스의 구현 객체를 생성해 주입 (서블릿 방식이라면 구현 클래스를 직접 작성)

**정확한 개념**

- **제네릭 `<T, ID>`**: T = Entity 타입, ID = `@Id`(PK) 필드의 타입
  - 이 프로젝트: `<ArticleEntity, Long>`
- **대표 인터페이스 2종**
  - `CrudRepository`: JDBC 4단계 중 쿼리 단계의 간단한 CRUD 메서드 제공
  - `JpaRepository`: CRUD + 페이징, 정렬 등 복잡한 쿼리 메서드 제공 (실무에서 많이 사용, 강의는 CRUD부터 시작)
- **쿼리 메서드**: 쿼리문이 추상 메서드 형태로 선언된 것 (`CrudRepository` 안에 열몇 개)

| 메서드 | 쿼리 의미 |
| --- | --- |
| `save(entity)` | INSERT |
| 여러 개 저장 (`Iterable` 파라미터) | 목록을 한 번에 INSERT (녹취록 표현은 "세이브 올", 실제 메서드명은 `saveAll`) |
| `findById(id)` | `SELECT * FROM board WHERE id = ?` |
| `findAll()` | WHERE 절 없는 SELECT |
| `findByTitle(String)` | `SELECT * FROM board WHERE title = ?` |

- **여러 개 저장 예시**: Entity 10개를 목록으로 묶어 한 번 호출하면 되므로 `save`를 10번 호출할 필요가 없음
  - 파라미터가 `Iterable`이므로 `ArrayList` 등 자식 객체를 넘길 수 있음 (11장 업캐스팅 참고)

**쿼리 메서드 이름 패턴**

- `find`로 시작하면 SELECT, `delete`는 DELETE, `By` 뒤가 WHERE 조건 필드
- 패턴으로 표현할 수 없는 쿼리는 직접 쿼리문을 붙일 수 있음 (`@Query`, 강의에서는 이름 없이 언급)

**쿼리 메서드 예상 결과**

```java
articleRepository.findByTitle("Hello");
```

- **예상 결과 (실행 전)**: `title`이 `Hello`인 레코드를 `ArticleEntity`로 반환
- **이유**: 메서드 이름의 `findBy` + `Title`이 `SELECT ... WHERE title = ?`로 해석

**주의점**

- **DBMS 독립성**: MySQL, Oracle 등 연결된 DB에 맞는 쿼리로 JPA가 재정의하므로 개발자는 DBMS별 문법을 신경 쓰지 않아도 됨
- **구현 클래스 불필요**: 위 핵심 예시에서 설명한 대로 구현 객체는 스프링이 생성

#### 영속성 컨텍스트

> **쉬운 정의:** JPA가 트랜잭션 동안 Entity를 보관하며 변경 사항을 지켜보는 임시 저장소

- **영속성 컨텍스트(Persistence Context)**: Entity를 식별자(id) 기준으로 저장·관리하는 공간. `EntityManager`가 관리
- **1차 캐시**: 같은 트랜잭션 안에서 같은 id를 다시 조회하면 DB에 가지 않고 보관된 객체 반환
- **쓰기 지연**: INSERT·UPDATE SQL을 모아 두었다가 트랜잭션 커밋 시점에 DB로 전송
  - 예외: `GenerationType.IDENTITY`는 DB가 id를 만들어야 하므로 `save()` 시점에 바로 INSERT
- **변경 감지**: 보관 중인 Entity의 값이 바뀌면 커밋할 때 UPDATE 자동 실행 (Week12)

#### Entity 생명주기

| 상태 | 의미 | 예 |
|---|---|---|
| 비영속(new) | JPA와 무관한 일반 객체 | `new ArticleEntity(...)` 직후 |
| 영속(managed) | 영속성 컨텍스트가 관리 중 | `save()` 이후, `findById()`로 조회한 객체 |
| 준영속(detached) | 관리가 끝난 객체 | 트랜잭션 종료 후 |
| 삭제(removed) | 삭제 예정 | `delete()` 호출 후 |

- 준영속 객체는 값을 바꿔도 UPDATE가 실행되지 않음

### 8. 컨트롤러 구현 (DTO → Entity → save)

> **쉬운 정의:** 폼으로 받은 데이터를 DB 저장용 객체로 바꿔서 Repository에 맡기는 처리

**아주 간단한 핵심 예시**

```java
@PostMapping("/article/new")
public String createArticle(ArticleDTO dto) {
    // 1. dto -> Entity
    ArticleEntity an = dto.toEntity();
    // 2. repository.save()
    articleRepository.save(an);
    return "";
}
```

- **예상 결과 (실행 전)**: `board` 테이블에 새 레코드 1건 추가, 뷰 이름이 비어 있어 화면은 404
- **이유**: `save`가 INSERT를 수행하고, 반환할 뷰가 지정되지 않음

**설계 포인트**

- **DTO → Entity 변환 이유**: Repository는 Entity만 받으므로
- **id 처리**: 자동 증가 필드이므로 값을 줄 필요 없음 (`null` 전달)
- **컨트롤러 설계 원칙**: 요청 처리 단계만 간결하게 보이는 것이 좋음

**변환 방식 비교 (강의에서 세 가지로 설명)**

1. 컨트롤러에서 `new` + Setter
   ```java
   ArticleEntity an = new ArticleEntity();
   an.setTitle(dto.getTitle());
   an.setContent(dto.getContent());
   ```
2. DTO의 `toEntity()` 메서드 (현재 프로젝트 방식, 컨트롤러가 가장 깔끔)
   ```java
   // ArticleDTO
   public ArticleEntity toEntity() {
       return new ArticleEntity(null, title, content);
   }
   ```
3. Entity에 생성자를 추가해 호출
   - `new ArticleEntity(title, content)` 형태, 위 `toEntity()` 안에서 사용

**IntelliJ 생성자 추가**

- 오른쪽 클릭 → Generate → Constructor
- 필드를 Ctrl/Shift로 선택 (`id` 제외, `title`과 `content`만)
- OK 클릭 시 선택한 필드만 받는 생성자 추가
- 컴파일 에러는 매칭되는 생성자가 생기면 해소

### 9. H2 콘솔로 확인 (강의 시연)

> **쉬운 정의:** 메모리에 만들어지는 테스트용 DB를 브라우저에서 들여다보는 화면

**설정**: `application.properties`

```properties
spring.h2.console.enabled=true
```

**절차**

1. 앱 실행
2. 글쓰기 화면에서 제목·내용 입력 후 완료 버튼 클릭
3. 새 탭에서 `http://localhost:포트/h2-console` 접속
4. 부팅 로그에서 `jdbc:h2:mem:...`으로 시작하는 주소 복사 (따옴표 제외)
5. 콘솔의 JDBC URL에 붙여넣고 Connect
6. `BOARD` 테이블 클릭 → `SELECT * FROM BOARD` 실행
7. 입력한 레코드와 자동 증가된 `id` 확인

**강의 시연 결과**

- **Whitelabel Error Page(404)**: 반환할 뷰를 지정하지 않아서 발생하는 것이 정상 (데이터는 저장됨)
- **테이블 이름 `BOARD`**: `@Table(name="board")` 적용 결과
- **두 번째 글 추가**: 제목만 바꿔 다시 제출하면 `id`가 이어서 증가한 레코드 추가

**주의점**

- **JDBC URL이 매번 다름**: 메모리 DB 주소가 실행마다 랜덤 생성, 중간고사 이후 고정 예정
- **운영 시 변경**: 현재 H2는 테스트용, 프로젝트에서는 로컬 DB·클라우드 DB 의존성 추가 필요
  - 데이터 소스(아이디·패스워드 등)는 `application.properties`에 설정

#### `ddl-auto` 옵션

> **쉬운 정의:** 애플리케이션을 실행할 때 Entity를 보고 테이블을 어떻게 만들지 정하는 설정

| 값 | 동작 | 사용 환경 |
|---|---|---|
| `create` | 실행할 때 기존 테이블 삭제 후 새로 생성 | 학습·테스트 |
| `create-drop` | `create` + 종료할 때 테이블 삭제 | 테스트 (내장 DB 기본값) |
| `update` | Entity 변경분만 테이블에 반영 | 개발 |
| `validate` | Entity와 테이블이 일치하는지 확인만 | 운영 |
| `none` | 아무것도 하지 않음 | 운영 |

- H2 메모리 DB는 기본값이 `create-drop` → 서버를 재시작하면 데이터가 사라지는 이유
- 운영 DB에 `create`를 쓰면 실행할 때마다 기존 데이터 삭제

```properties
spring.jpa.hibernate.ddl-auto=update
```

### 10. 파라미터 전달 방식

> **쉬운 정의:** 클라이언트가 요청하면서 서버에 같이 보내는 데이터를 담는 두 가지 방법

| 구분 | 쿼리 스트링 | 패스 베리어블 |
| --- | --- | --- |
| 형태 | `/login?id=chang&pw=123` | `/articles/1` |
| 전달 내용 | 이름과 값의 쌍 | 값만 |
| 구분자 | `?` 이후, 파라미터 사이는 `&` | URL 경로의 일부 |

- **쿼리 스트링**: `<input name="id">`의 `name`이 파라미터 이름
- **패스 베리어블 해석**: 값(1)을 추출해 작업 대상 테이블의 PK 값으로 사용, 동작은 HTTP 메서드가 결정
  - `GET /articles/1` → PK 1 레코드 조회(SELECT)
  - `DELETE /articles/1` → PK 1 레코드 삭제(DELETE)
- **REST API**: 패스 베리어블 방식을 더 많이 사용
- **시험 범위**: 패스 베리어블 관련 어노테이션 실습은 제외, 쿼리 스트링은 서블릿 문제로 출제된 이력이 있음

### 11. 자바 복습 (인터페이스)

> **쉬운 정의:** 인터페이스는 "이런 메서드를 반드시 만들어야 한다"는 규격만 적어둔 설계도

- **추상 메서드**: `abstract` 키워드가 붙고 중괄호 몸체가 아예 없는 메서드
- **포함 가능한 클래스**: 추상 클래스, 인터페이스
- **추상 클래스 vs 인터페이스**
  - 추상 클래스: 일반 메서드 포함 가능, `extends`로 상속, `abstract` 키워드 필수
  - 인터페이스: 기본적으로 추상 메서드만 구성, `implements`로 구현, 메서드의 `abstract` 키워드 생략 가능
- **객체 생성**: 둘 다 직접 불가, 모든 추상 메서드를 오버라이딩한 자식 클래스로만 가능
- **추상 메서드를 두는 이유**: 자식 클래스의 메서드 구성을 규격화(통일)

**아주 간단한 핵심 예시** (인터페이스 상속, 강의 예제)

```java
interface B { void eat(); }
interface C extends B { void study(); }
class D implements C {
    public void study() { }
    public void eat() { }     // B의 추상 메서드도 구현해야 함
}
```

- **예상 결과 (실행 전)**: `eat()` 또는 `study()` 중 하나라도 빠지면 `D`는 컴파일 에러, 둘 다 있으면 `new D()` 가능
- **이유**: 인터페이스끼리의 `extends`는 상위 추상 메서드를 모두 물려받고, 일반 클래스는 전부 오버라이딩해야 완성
- **연결**: 이 때문에 `ArticleRepository`가 `CrudRepository`의 메서드를 물려받고 메서드를 더 추가 가능

#### 컬렉션 계층과 업캐스팅

> **쉬운 정의:** 업캐스팅은 부모 타입 자리에 자식 객체를 넣는 것

- **계층**: `Iterable` → `Collection` → `List` → `ArrayList` (위가 부모 인터페이스, 아래로 상속·구현)
- **업캐스팅**: 부모 타입 변수(파라미터)에 자식 객체를 대입하는 것
- **연결 개념**: 업캐스팅은 자바의 다형성 특징으로 이어지며, 자바가 유연하게 처리되는 근거

**아주 간단한 핵심 예시**

```java
Iterable<ArticleEntity> list = new ArrayList<>();   // 업캐스팅
```

- **예상 결과 (실행 전)**: 컴파일 정상, `saveAll(list)` 같은 `Iterable` 파라미터에 전달 가능
- **이유**: `ArrayList`는 `Iterable`의 자손이므로 부모 타입으로 받을 수 있음

**주의점**

- 인터페이스로 객체를 직접 만들 수 없으므로 실제로는 구현한 클래스의 객체가 전달됨

#### 함수형 인터페이스와 람다

> **쉬운 정의:** 메서드가 하나뿐인 인터페이스의 구현을 클래스 없이 `(매개변수) -> 실행문` 형태로 짧게 쓰는 문법

- **함수형 인터페이스**: 추상 메서드가 하나뿐인 인터페이스 (`Comparator`, `Runnable`)
- **람다식**: 함수형 인터페이스의 구현 객체를 식 하나로 만드는 문법

```java
// 익명 클래스 방식
Comparator<String> c1 = new Comparator<>() {
    public int compare(String a, String b) { return a.length() - b.length(); }
};

// 람다 방식: 같은 동작
Comparator<String> c2 = (a, b) -> a.length() - b.length();
```

#### 스트림

> **쉬운 정의:** 컬렉션의 데이터를 반복문 없이 "걸러서 → 바꿔서 → 모으는" 흐름으로 처리하는 방법

```java
// 제목에 "spring"이 들어간 글의 제목만 모으기
List<String> titles = articles.stream()
        .filter(a -> a.getTitle().contains("spring"))
        .map(ArticleEntity::getTitle)
        .toList();
```

| 메서드 | 역할 |
|---|---|
| `filter()` | 조건에 맞는 요소만 남김 |
| `map()` | 각 요소를 다른 값으로 변환 (Entity → DTO 등) |
| `toList()` | 결과를 List로 수집 (Java 16 이상) |

- `ArticleEntity::getTitle`: 메서드 참조, `a -> a.getTitle()`과 같은 의미
- Entity 목록을 DTO 목록으로 바꿀 때 자주 사용

### 12. 시험 대비 체크리스트

**출제 방식 (강의 중 언급)**

- 서블릿 파트와 스프링 파트 문제가 랜덤으로 섞여 출제
- 단답형 중심, 라이브러리 설명을 읽고 라이브러리명 쓰기 유형 포함
- 수업에서 다루지 않은 내용은 출제하지 않음 (자바도 수업에서 언급한 범위)
- 새로 배운 어노테이션은 전부 출제 가능

**스프링 어노테이션**

- `@Controller`, `@RestController`, `@GetMapping`, `@PostMapping`
- `@Autowired`
- `@Entity`, `@Id`, `@GeneratedValue`, `@Column`, `@Table`
- `@Getter`, `@Setter`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@ToString`

**개념 서술**

- IoC와 DI의 정의, `@Autowired`의 동작 과정
- 서블릿 컨테이너와 스프링 컨테이너의 차이
- POJO의 의미와 서블릿 클래스와의 차이
- Entity와 서블릿 DTO의 차이
- `CrudRepository`와 `JpaRepository`의 차이
- 쿼리 메서드 이름에서 쿼리문 유추 (예: `findByTitle`을 SQL로)
- HTTP 메시지 구조, @Controller 반환 시 처리 흐름

**서블릿 복습 (별도 출제)**

- 4개 영역(page, request, session, application)과 `setAttribute`
- redirect와 forward
- `@WebServlet` 매핑

---

## 11부 상세 페이지·검색·Redirect · Week12

> Week12 원문을 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호 1~7은 원문 번호이며 이 부 안에서만 유효
> 겹치는 주제의 앞선 정리 위치: 파라미터 16장, forward·redirect 23장, `save()` 10부 8장

- **강의 코드**: `articleProjectC` (Spring Boot + Mustache + JPA)
- **오늘 범위**: 파라미터 유형, 상세 글 보기, 검색 폼, 저장 후 리다이렉트, forward/redirect 비교
- **프로젝트 공지**: 기획서 제출 (마지막 절)

---

### 1. 한눈에 보는 오늘 내용

| 구분 | 내용 |
|---|---|
| 목표 | 글 저장 후 상세 페이지로 이동, 검색어를 컨트롤러로 전달 |
| 핵심 개념 | 쿼리 스트링, 패스 베리어블, `Model`, `redirect:` |
| 새로 만든 파일 | `articles/show.mustache` |
| 수정한 파일 | `ArticleController`, `MainController`, `layouts/header.mustache` |
| 사용한 어노테이션 | `@GetMapping`, `@PathVariable`, `@RequestParam` |

---

### 2. 파라미터 유형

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

#### REST API와 HTTP 메서드

- **API**: 요청한 데이터를 형식에 맞춰 응답으로 제공하는 인터페이스
- **풀스택 구조**: 백엔드는 데이터만 응답, 프론트 프로젝트가 받아서 UI 구성
- 같은 URL이라도 메서드에 따라 해석이 달라짐

| 메서드 | 같은 URL `/article/3457551` 요청의 의미 |
|---|---|
| GET | PK에 해당하는 레코드 조회 후 응답 |
| DELETE | PK에 해당하는 레코드 삭제 |
| PUT | PK에 해당하는 레코드를 요청 바디의 JSON 값으로 수정 |

#### PUT과 PATCH

- **PUT**: 자원 전체를 보낸 내용으로 교체. 보내지 않은 필드는 비워짐
- **PATCH**: 보낸 필드만 일부 수정

```text
기존 글: {"title": "제목", "content": "내용"}
PUT   {"title": "새 제목"} → {"title": "새 제목", "content": null}
PATCH {"title": "새 제목"} → {"title": "새 제목", "content": "내용"}
```

- HTML 폼은 GET·POST만 지원 → 폼에서 수정·삭제는 POST로 보내거나 JavaScript `fetch` 사용

---

### 3. 상세 글 보기 구현

#### 컨트롤러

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

#### Model 객체

- **`Model`**: 컨트롤러에서 뷰로 데이터를 옮기는 객체, 서블릿의 **request 영역**에 해당
- **import 주의**: `org.springframework.ui.Model` (lombok 등 같은 이름의 다른 클래스 선택 금지)
- **사용법**: 매개변수에 선언하면 스프링 컨테이너가 객체를 주입
- **`addAttribute(이름, 값)`**: 서블릿의 `request.setAttribute()`와 같은 역할
- **전달 비유**: 안방에서 거실로 짐을 들고 이동할 수 없으니 짐은 천장에 올려 두고, 이동 후 꺼내 쓰는 방식
- 값이 많을 때: List에 담아 `addAttribute`를 한 번만 호출

#### 뷰: `show.mustache`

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

#### 테스트 순서

- H2 DB라서 재부팅 시 데이터 초기화, 글을 먼저 2개 등록
- 주소 줄에 `/article/1` 직접 입력 → 첫 번째 레코드 표시 확인
- 메뉴에 연결하지 않았으므로 URL 직접 입력으로 요청

#### Optional과 없는 글 처리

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

#### 사용자 입력 출력과 XSS

> **쉬운 정의:** 사용자가 글에 넣은 `<script>` 코드가 다른 사람 화면에서 실행되는 공격

- **XSS(Cross-Site Scripting)**: 저장되거나 전달된 스크립트가 다른 사용자 브라우저에서 실행되는 취약점

| Mustache 문법 | 출력 방식 |
|---|---|
| `{{content}}` | HTML 특수문자를 글자로 바꿔 출력 (`<` → `&lt;`) |
| `{{{content}}}` | HTML을 그대로 출력 → 스크립트 실행 가능 |

- 사용자 입력은 `{{ }}`로 출력

---

### 4. 검색 폼

#### 헤더 (`layouts/header.mustache`)

```html
<form class="d-flex" role="search" action="/search" method="GET">
    <input name="mainSearch" class="form-control me-2" type="search" placeholder="Search"/>
    <button class="btn btn-outline-success" type="submit">Search</button>
</form>
```

- **`name`**: 파라미터의 키 이름이 되는 속성
- **`action` / `method`**: 서브밋 시 만들어질 요청의 URL과 전송 방식
- **전달되는 요청**: `/search?mainSearch=점심` (쿼리 스트링)

#### 컨트롤러 (`MainController`)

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

#### 쿼리 메서드

- 메서드 이름 규칙으로 SQL을 자동 생성하는 Spring Data JPA 기능

| 메서드 이름 | 만들어지는 조건 |
|---|---|
| `findByTitle(String title)` | `WHERE title = ?` |
| `findByTitleContaining(String keyword)` | `WHERE title LIKE %keyword%` |
| `findByTitleOrContent(String t, String c)` | `WHERE title = ? OR content = ?` |
| `findAllByOrderByIdDesc()` | `ORDER BY id DESC` |

- 이름 규칙으로 표현하기 어려운 조회: `@Query`로 JPQL 직접 작성

#### 페이징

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

### 5. 저장 후 상세 페이지로 이동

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

### 6. forward와 redirect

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

### 7. 수정·삭제와 변경 감지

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

## 12부 필터·인터셉터·AOP·REST · Week13

> Week13 원문을 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호 1~6은 원문 번호이며 이 부 안에서만 유효
> 겹치는 주제의 앞선 정리 위치: Filter 20장, 트랜잭션 13장, 3계층 45장, `@RestController` 56장

### 1. 컨테이너 2종

> **쉬운 정의:** 서블릿 컨테이너는 요청·응답을 받는 문지기, 스프링 컨테이너는 객체(빈)를 만들어 관리하는 창고

- **서블릿 컨테이너**: 서블릿 생명주기 관리, DispatcherServlet이 이 안에서 동작
- **스프링 컨테이너**: 빈 생성과 의존성 주입 관리
- 스프링 시스템에는 두 컨테이너 공존

---

### 2. 필터와 인터셉터

> **쉬운 정의:** 모든 요청에 공통으로 필요한 전처리를 한곳에 모아 둔 검문소

- 인코딩, 보안 같은 공통 전처리를 컨트롤러마다 구현하면 중복 발생
- 앞단에서 한 번만 처리하면 뒷단은 핵심 업무에 집중 가능
  - 비유: 은행 입구 경비원이 신분 확인 → 창구 직원은 생략
- 검문소를 끼우는 위치에 따라 이름 구분: 필터, 인터셉터

```mermaid
flowchart LR
  CL[클라이언트] --> FT[필터] --> DS[DispatcherServlet] --> IT[인터셉터] --> CT[컨트롤러]
```

| 구분 | 필터 | 인터셉터 |
|---|---|---|
| 위치 | 클라이언트 ↔ DispatcherServlet | DispatcherServlet ↔ 컨트롤러 |
| 소속 | 서블릿 컨테이너 | 스프링 MVC |
| 대표 작업 | 인코딩, CORS 등 보안 정책 | 로그, 트랜잭션, 예외 처리 (AOP 성격) |

#### 2-1. 인코딩

> **쉬운 정의:** 글자를 네트워크로 보내기 위해 바이트로 바꾸는 약속

- 송신·수신 인코딩이 일치해야 한글이 깨지지 않음
- 서블릿 방식: 컨트롤러마다 `request.setCharacterEncoding("UTF-8")` 선호출 필요
- 필터에서 한 번 설정하면 컨트롤러의 반복 호출 불필요
- **보충**: 한글은 UTF-8 기준 3바이트 (EUC-KR은 2바이트), 스프링 부트는 인코딩 필터를 기본 등록

#### 2-2. CORS

> **쉬운 정의:** 다른 주소에서 온 요청을 서버가 받아 줄지 정하는 규칙

- **오리진**: 프로토콜 + IP + 포트, 브라우저는 같은 오리진끼리만 데이터 공유 허용
- 프론트(React/Vite 기본 5173)와 백엔드(Spring 기본 8080)는 IP가 같아도 포트가 달라 다른 오리진
- 백엔드에 프론트 주소를 허용 오리진으로 등록해야 통신 가능 (대안: 프록시 중계)
- 보안 정책이므로 필터 단계의 대표 작업

**아주 간단한 핵심 예시**

```java
// 프론트 주소(localhost:5173)에서 오는 /api 요청 허용
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**").allowedOrigins("http://localhost:5173");
    }
}
```

- **예상 결과 (실행 전)**: 5173에서 보낸 `/api` 요청이 차단 없이 통과
- **주의**: 스프링 시큐리티 사용 시 시큐리티 설정에도 CORS 허용 필요

#### 2-3. 인터셉터로 로그인 확인

> **쉬운 정의:** 컨트롤러가 실행되기 직전에 로그인 여부를 확인하고, 로그인하지 않았으면 요청을 멈추는 장치

```java
public class LoginInterceptor implements HandlerInterceptor {
    // 컨트롤러 실행 전에 세션의 로그인 사용자 확인
    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler)
            throws IOException {
        // 로그인 사용자가 없으면 로그인 화면으로 보내고 요청 중단
        if (req.getSession().getAttribute("loginUser") == null) {
            res.sendRedirect("/login");
            return false;
        }
        return true;
    }
}
```

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    // /article/ 아래 경로에 로그인 확인 적용
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LoginInterceptor())
                .addPathPatterns("/article/**");
    }
}
```

- `preHandle()`이 `false`를 반환하면 컨트롤러가 실행되지 않음

---

### 3. AOP

> **쉬운 정의:** 반복되는 부가 작업을 따로 빼 두고, 필요한 순간에 시스템이 대신 끼워 넣게 하는 기법

- 업무 메서드는 핵심 기능과 부가 기능으로 구성
  - **핵심 기능**: 비즈니스 로직 (본 작업)
  - **부가 기능**: 생략할 수 없고 반복이 잦은 작업 (보안, 로깅, 트랜잭션)
- 부가 기능을 메서드마다 구현하면 중복 발생 → 분리해서 시스템이 대신 실행
  - **Advice**: 분리한 부가 기능 모듈
  - **Before / After**: 핵심 기능 실행 전 / 후
  - **적용 대상**: 메서드 이름 패턴(예: `loan*`)이나 어노테이션으로 일괄 지정
- OOP는 객체 중심, AOP는 관점(Aspect) 중심 설계
- 구현 라이브러리: Spring AOP, AspectJ

| 메서드 | 핵심 기능 | 부가 기능 |
|---|---|---|
| 대출 | 대출 처리 | 신분증 검사(전), 인사(후) |
| 출금 | 출금 처리 | 신분증 검사(전), 인사(후) |
| 동전 교환 | 동전 교환 | 인사(후) |

```mermaid
sequenceDiagram
  participant C as 클라이언트
  participant A as Aspect
  participant S as BankService
  C->>A: loan 호출
  A->>A: Before 신분증 검사
  A->>S: loan 실행 (핵심 기능)
  S-->>A: 처리 결과
  A->>A: After 인사
  A-->>C: 응답
```

**아주 간단한 핵심 예시**

```java
// 은행 서비스의 메서드 전후에 부가 기능을 끼워 넣는 Aspect
@Aspect
@Component
public class BankAspect {

    // loan으로 시작하는 메서드 실행 전에 신분증 검사
    @Before("execution(* com.example.bank.BankService.loan*(..))")
    public void checkId() {
        System.out.println("신분증 검사");
    }

    // BankService의 모든 메서드 실행 후 인사
    @After("execution(* com.example.bank.BankService.*(..))")
    public void greet() {
        System.out.println("안녕히 가세요");
    }
}
```

- **예상 결과 (실행 전)**: `loan` 계열 호출 시 `신분증 검사` → 대출 처리 → `안녕히 가세요`
- **주의**: `spring-boot-starter-aop` 의존성 필요

#### 3-1. 로깅

> **쉬운 정의:** 서버가 한 일을 파일에 남기는 기록

- `System.out.println`은 콘솔 일시 출력, 파일에는 남지 않음
- 로그 파일은 해킹 등 사고 시 침해 위치를 추적하는 근거
- 모든 메서드가 아닌 중요한 메서드에만 선택 적용

#### 3-2. 트랜잭션

> **쉬운 정의:** 여러 DB 작업을 "전부 성공하거나 전부 없던 일로" 묶는 단위

- 사례: 카드 결제 승인 후 주문 INSERT 직전에 장애 → 결제만 되고 주문 내역 없음
- **롤백**: 장애 시 앞서 처리한 작업을 취소하고 원상 복구
- **커밋**: 끝까지 성공해 확정
- 데이터를 변경하는 작업에만 필요, 시스템이 클수록 불필요한 적용은 부하 증가

| 작업 | 트랜잭션 | 이유 |
|---|---|---|
| INSERT | 필요 | 필드 11번째에서 실패하면 앞의 10개를 되돌려야 함 |
| DELETE | 필요 | 3건 중 2번째에서 실패하면 첫 삭제를 복원해야 함 |
| SELECT | 불필요 | 데이터 변경이 없어 실패 시 다시 읽으면 됨 |

- **보충**: 읽기 전용 메서드는 `@Transactional(readOnly = true)` 사용 가능

#### 3-3. 프록시와 `@Transactional` 동작 원리

> **쉬운 정의:** Spring이 서비스 객체를 감싼 대리 객체(프록시)를 만들어, 메서드 앞뒤에 트랜잭션 시작·커밋 코드를 끼워 넣는 방식

- **프록시(Proxy)**: 실제 객체 대신 호출을 받아 부가 기능을 실행한 뒤 실제 객체에 전달하는 객체
- 컨트롤러가 주입받는 서비스 객체는 실제 서비스가 아니라 프록시

```mermaid
sequenceDiagram
    participant C as 컨트롤러
    participant P as 서비스 프록시
    participant S as 실제 서비스
    C->>P: save() 호출
    P->>P: 트랜잭션 시작
    P->>S: save() 실행
    S-->>P: 결과 또는 예외
    P->>P: 성공이면 커밋, 예외면 롤백
    P-->>C: 결과 반환
```

#### 3-4. `@Transactional`이 적용되지 않는 경우

- **같은 클래스 안에서 호출**: `this.메서드()`는 프록시를 거치지 않아 트랜잭션 미적용

```java
@Service
public class ArticleService {
    public void outer() {
        inner(); // this.inner(): 프록시를 거치지 않음 → 트랜잭션 없음
    }

    @Transactional
    public void inner() { ... }
}
```

- **private 메서드**: 프록시가 가로챌 수 없음
- **checked 예외**: 기본 설정은 `RuntimeException`·`Error`에서만 롤백 → checked 예외도 롤백하려면 `@Transactional(rollbackFor = Exception.class)`
- **예외를 `catch`로 잡고 끝낸 경우**: 프록시가 예외를 보지 못해 커밋

#### 3-5. 전파와 격리

- **전파(Propagation)**: 트랜잭션 메서드가 다른 트랜잭션 메서드를 호출할 때의 규칙
  - `REQUIRED`(기본값): 진행 중인 트랜잭션이 있으면 합류, 없으면 새로 시작
  - `REQUIRES_NEW`: 항상 새 트랜잭션 시작 (예: 실패해도 남겨야 하는 로그 저장)
- **격리 수준(Isolation)**: 동시에 실행되는 트랜잭션끼리 서로의 변경을 얼마나 볼 수 있는지의 단계
  - 낮을수록 빠르지만 커밋되지 않은 데이터 읽기 같은 문제 발생 가능
  - 기본값: DB 설정을 따름 (MySQL InnoDB는 `REPEATABLE READ`)

---

### 4. 서비스 레이어

> **쉬운 정의:** 컨트롤러와 레파지토리 사이에서 업무 처리와 트랜잭션을 맡는 중간 층

- 기존 수업은 2계층(컨트롤러 + 레파지토리), 3계층은 중간에 서비스 층 추가
- **유지보수**: 컨트롤러 메서드 N개가 레파지토리에 직접 연결되면 DB 교체 시 N곳 수정, 서비스를 거치면 서비스 빈과 레파지토리 연결 1곳만 수정
- **AOP 적용 위치**
  - 레파지토리: 쿼리 메서드뿐이라 트랜잭션 적용에 부적합
  - 컨트롤러 전체: SELECT까지 적용되어 비효율
  - 서비스 빈: 목적별로 나눠 필요한 곳에만 적용 가능
- 결과: 쓰기용 빈과 읽기용 빈을 분리, 트랜잭션은 쓰기용에만 적용

```mermaid
flowchart LR
  C1["컨트롤러: INSERT"] --> SA["서비스 빈 A<br/>@Transactional 적용"]
  C3["컨트롤러: DELETE"] --> SA
  C2["컨트롤러: SELECT"] --> SB["서비스 빈 B<br/>트랜잭션 미적용"]
  SA --> R[레파지토리]
  SB --> R
  R --> DB[(DB)]
```

- 서비스 빈은 `@Service`, 주입 방향은 레파지토리 → 서비스 → 컨트롤러
- `@Transactional`은 메서드 단위, 클래스에 붙이면 클래스 내 모든 메서드에 적용
- 패키지 구성: 수업은 역할별(controller/service/repository), 실무는 도메인·기능별 분류가 일반적

**아주 간단한 핵심 예시**

```java
// 레파지토리를 주입받아 글 저장 업무를 처리하는 서비스 빈
@Service
public class ArticleService {
    private final ArticleRepository repository;

    // 생성자 주입으로 레파지토리 연결
    public ArticleService(ArticleRepository repository) {
        this.repository = repository;
    }

    // 저장 도중 예외가 발생하면 롤백
    @Transactional
    public Article create(Article article) {
        return repository.save(article);
    }
}
```

- **예상 결과 (실행 전)**: `create` 중 예외 발생 시 저장 취소, 정상 종료 시 커밋
- **주의**: 컨트롤러는 레파지토리가 아닌 `ArticleService`를 주입받아 호출

---

### 5. REST 컨트롤러

> **쉬운 정의:** 화면이 아닌 데이터를 응답으로 돌려주는 컨트롤러

- 풀스택 구조에서 프론트는 서버가 준 데이터로 UI를 직접 구성
- `@Controller`: 뷰 이름(String) 반환 → 뷰 리졸버 → 화면 생성
- `@RestController`: 반환 타입 제한 없음, 반환값을 응답 메시지 바디에 탑재
- HTTP 메시지 구조: 시작 줄(상태 코드 포함) → 헤더 → 빈 줄 → 바디

> **쉬운 정의 (`ResponseEntity`):** 응답의 상태 코드·헤더·바디를 직접 채워 보내는 응답 상자

**아주 간단한 핵심 예시**

```java
// 글 상세 조회: 상태 코드 200과 바디를 직접 구성해 응답
@GetMapping("/api/articles/{id}")
public ResponseEntity<Article> show(@PathVariable Long id) {
    Article article = articleService.show(id);
    return ResponseEntity.status(HttpStatus.OK).body(article);
}
```

- **예상 결과 (실행 전)**: 상태 코드 200, 바디에 글 데이터(JSON)

#### REST URI 설계 규칙

- URI는 자원(명사), 행위는 HTTP 메서드로 표현
- 자원 이름은 복수형 사용이 일반적

| 동작 | 메서드 + URI | 성공 응답 |
|---|---|---|
| 목록 조회 | `GET /api/articles` | `200` |
| 단건 조회 | `GET /api/articles/1` | `200` (없으면 `404`) |
| 생성 | `POST /api/articles` | `201` |
| 수정 | `PATCH /api/articles/1` | `200` |
| 삭제 | `DELETE /api/articles/1` | `204` |

- 피해야 할 형태: `/api/deleteArticle?id=1`처럼 동사가 들어간 URI

```java
// 생성 성공: 201과 생성된 글 반환
@PostMapping("/api/articles")
public ResponseEntity<Article> create(@RequestBody ArticleDTO dto) {
    Article created = articleService.create(dto);
    return ResponseEntity.status(HttpStatus.CREATED).body(created);
}
```

---

### 6. 인증과 권한 (다음 주 주제)

> **쉬운 정의:** 인증은 "누구인지 확인", 권한은 "무엇을 할 수 있는지 구분"

- **인증**: 허가된 사용자인지 확인
- **권한**: 허가된 사용자 중 역할(관리자, 일반 회원)에 따라 가능한 행동 구분
- 인증 통과 후 권한 판단 순서

#### 세션 방식과 JWT 방식

> **쉬운 정의:** 세션은 서버가 출입 명부를 들고 있는 방식, JWT는 사용자가 위조할 수 없는 출입증을 들고 다니는 방식

- **JWT(JSON Web Token)**: 사용자 정보와 서명을 담은 토큰. 서버는 서명만 검증하고 상태를 저장하지 않음

| 구분 | 세션 방식 | JWT 방식 |
|---|---|---|
| 로그인 정보 저장 | 서버 메모리·저장소 | 토큰 안 (클라이언트 보관) |
| 요청 시 전송 | `Cookie: JSESSIONID=...` | `Authorization: Bearer 토큰` |
| 서버 여러 대 | 세션 공유 필요 | 서명 키만 공유하면 됨 |
| 강제 로그아웃 | 세션 삭제로 즉시 가능 | 토큰 만료 전까지 어려움 |
| 주 사용처 | Mustache·JSP 서버 렌더링 | React·앱 + REST API |

#### 인증·권한 실패 응답

- 인증 실패(로그인 안 함·토큰 없음): `401 Unauthorized`
- 권한 부족(일반 회원이 관리자 기능 요청): `403 Forbidden`

#### 본인 데이터 확인

- 로그인 여부만 확인하고 "본인 소유인지"를 확인하지 않으면 다른 사람의 글·계정 수정 가능
- **IDOR(Insecure Direct Object Reference)**: 요청의 id 값만 바꿔 다른 사용자의 데이터에 접근하는 취약점
- 수정·삭제 전: 로그인 사용자 id와 글 작성자 id 비교

---

## 13부 실습 프로젝트 구조 · Week07~09

### 67. 주차별 프로젝트 변화

#### 67.1 Week07: 프로젝트 생성 이전

- 이론 주차: 3계층, Servlet MVC와 Spring MVC, Gradle의 역할
- 실습 프로젝트 없음. Week08의 프로젝트 구조를 이해하기 위한 배경 지식

```text
Week07에서 배운 역할 → Week08~09 프로젝트의 위치
Presentation (Controller)  → controller/
Service                    → (아직 없음)
Data Access (Repository)   → entity/, repository/  (Week09~)
View                       → resources/templates/
Gradle                     → build.gradle
```

#### 67.2 Week08: 프로젝트 생성과 첫 화면

```text
articleProjectC/
├── build.gradle
├── settings.gradle
└── src/
    ├── main/
    │   ├── java/com/dongyang/articleProjectC/
    │   │   ├── ArticleProjectCApplication.java
    │   │   └── controller/
    │   │       └── MainController.java          # "/" → index, "/intro" → intro
    │   └── resources/
    │       ├── application.properties
    │       ├── static/
    │       └── templates/
    │           ├── index.mustache               # 완전한 HTML 문서
    │           └── intro.mustache               # 완전한 HTML 문서
    └── test/java/com/dongyang/articleProjectC/
        └── ArticleProjectCApplicationTests.java
```

#### 67.3 Week09: 레이아웃 분리·게시판·Entity

```text
articleProjectC/
├── build.gradle
├── settings.gradle
└── src/
    ├── main/
    │   ├── java/com/dongyang/articleProjectC/
    │   │   ├── ArticleProjectCApplication.java
    │   │   ├── controller/
    │   │   │   ├── MainController.java
    │   │   │   └── ArticleController.java       # + GET·POST /article/new
    │   │   ├── dto/
    │   │   │   └── ArticleDTO.java              # + title, content
    │   │   ├── entity/
    │   │   │   └── ArticleEntity.java           # + id, title, content
    │   │   └── repository/                      # + 빈 패키지 (Week10 예정)
    │   └── resources/
    │       ├── application.properties
    │       ├── static/
    │       └── templates/
    │           ├── index.mustache               # Partial 포함 구조로 변경
    │           ├── intro.mustache               # Partial 포함 구조로 변경
    │           ├── layouts/
    │           │   ├── header.mustache          # + Bootstrap CSS + Navbar
    │           │   └── footer.mustache          # + 저작권 + Bootstrap JS
    │           └── articles/
    │               └── new.mustache             # + 글쓰기 폼
    └── test/java/com/dongyang/articleProjectC/
        └── ArticleProjectCApplicationTests.java
```

#### 67.4 요청과 파일의 연결

| 요청 | 컨트롤러 메서드 | 반환 | 화면·결과 |
| --- | --- | --- | --- |
| `GET /` | `MainController.home()` | `"index"` | `templates/index.mustache` |
| `GET /intro` | `MainController.in()` | `"intro"` | `templates/intro.mustache` |
| `GET /article/new` | `ArticleController.newArticleForm()` | `"articles/new"` | `templates/articles/new.mustache` |
| `POST /article/new` | `ArticleController.createArticle(dto)` | `"redirect:/"` | 콘솔 출력 후 `GET /` 재요청 |

### 68. articleProjectC 전체 트리

#### 68.1 전체 트리

`build/`, `.gradle/`, `.idea/` 등 빌드 결과물과 IDE 설정 폴더는 제외

```text
articleProjectC/
├── build.gradle                         # Gradle 빌드·의존성 설정
├── settings.gradle                      # 프로젝트 이름: articleProjectC
├── gradlew, gradlew.bat                 # Gradle Wrapper 실행 스크립트
├── gradle/wrapper/                      # Wrapper JAR·버전 설정
├── HELP.md                              # Spring Initializr 안내 문서
└── src/
    ├── main/
    │   ├── java/com/dongyang/articleProjectC/
    │   │   ├── ArticleProjectCApplication.java   # main() 실행 클래스
    │   │   ├── controller/
    │   │   │   ├── MainController.java          # "/", "/intro"        (Week08)
    │   │   │   └── ArticleController.java       # "/article/new"       (Week09)
    │   │   ├── dto/
    │   │   │   └── ArticleDTO.java              # 폼 데이터 운반 객체  (Week09)
    │   │   ├── entity/
    │   │   │   └── ArticleEntity.java           # DB 테이블 매핑 객체  (Week09)
    │   │   └── repository/                      # 빈 패키지, 다음 주 작성
    │   └── resources/
    │       ├── application.properties           # 애플리케이션 설정
    │       ├── static/                          # 정적 파일 (현재 비어 있음)
    │       └── templates/                       # Mustache 뷰 문서 루트
    │           ├── index.mustache               # "/" 화면
    │           ├── intro.mustache               # "/intro" 화면
    │           ├── layouts/
    │           │   ├── header.mustache          # 공통 머리말 + Navbar
    │           │   └── footer.mustache          # 공통 꼬리말 + Bootstrap JS
    │           └── articles/
    │               └── new.mustache             # 글쓰기 화면
    └── test/java/com/dongyang/articleProjectC/
        └── ArticleProjectCApplicationTests.java # 컨텍스트 로딩 테스트
```

#### 68.2 패키지와 계층의 대응

| 패키지·폴더 | 역할 | 계층 | 대표 어노테이션 |
| --- | --- | --- | --- |
| `controller` | 요청 수신, 뷰 이름 반환 | Presentation | `@Controller` |
| `dto` | 폼 데이터를 Controller로 운반 | 계층 간 전달 | 없음 |
| `entity` | DB 테이블 구조와 매핑 | Data Access | `@Entity` |
| `repository` | DB 저장·조회 (다음 주) | Data Access | Spring Data JPA 인터페이스 |
| `templates` | 서버에서 HTML을 생성하는 뷰 | View | Mustache 문법 |
| `static` | 가공 없이 전달되는 CSS·JS·이미지 | View | 없음 |

- 수업 규모가 작아 **역할별** 패키지 구성 (`controller`, `dto`, `entity`, `repository`)
- 실제 프로젝트의 기본 원칙은 **도메인(기능)별** 패키지 구성 (예: `article/`, `member/` 아래에 각각 controller·dto·entity)

#### 68.3 프로젝트 설정 확인값

`build.gradle`과 `application.properties`에서 직접 확인한 값

| 항목 | 값 |
| --- | --- |
| Spring Boot | `4.1.1` |
| Java Toolchain | `21` |
| Group | `com.dongyang` |
| 기본 패키지 | `com.dongyang.articleProjectC` |
| 주요 의존성 | `spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`, `spring-boot-starter-mustache`, `spring-boot-h2console`, `h2` |
| `application.properties` | `spring.application.name=articleProjectC` 한 줄 |
| 서버 포트 | `server.port` 미설정 → 기본 `8080` |

- Spring Boot 4부터 웹 MVC 스타터 이름이 `spring-boot-starter-web`에서 `spring-boot-starter-webmvc`로 변경
- Week08 정리본의 `server.port=8081`은 현재 프로젝트에 없는 설정 → 접속 주소 `http://localhost:8080/`
- 8081 포트가 필요하면 `application.properties`에 `server.port=8081` 추가

---

## 14부 시험 대비

### 69. 출제 강조 총정리

#### 69.1 교수님이 출제를 언급하거나 반복 강조한 내용

| 중요도 | 주제 | 핵심 답 | 위치 |
| --- | --- | --- | --- |
| 최상 | Servlet과 Spring 차이 | 구조, 규모, 유지보수 | 50장 |
| 최상 | 3계층 | Presentation, Service, Data Access | 45장 |
| 최상 | Data Access 기술 | JDBC, MyBatis, Hibernate, JPA | 45장 |
| 최상 | DataSource | DB 연결 정보와 연결 제공 | 45장 |
| 최상 | Spring MVC 구성요소 | DispatcherServlet, HandlerMapping, ViewResolver | 48장 |
| 최상 | HTTP 메시지 구조 | 시작줄, 헤더, 빈 줄, 바디 | 2장 |
| 최상 | 상태 코드 | 2xx, 3xx, 4xx, 5xx | 3장 |
| 최상 | `@Controller`와 `@RestController` | 뷰 반환과 데이터 반환 | 56장 |
| 최상 | GET 매핑과 슬래시 | `@GetMapping("/경로")` | 57장 |
| 최상 | GET 요청 발생 상황 | 주소창, `<a>` 링크, redirect 재요청 | 15장 |
| 최상 | 파라미터 종류 | Query String, Path Variable | 16장 |
| 최상 | JDBC 4단계 | 드라이버 로딩, 연결, SQL 실행, 해제 | 35장 |
| 높음 | getter·setter·Lombok | IntelliJ `Generate`, Lombok 의존성 | 63장 |
| 높음 | 추상 클래스와 인터페이스 | 추상 메서드, 강제 오버라이딩, 규격화 | 11장 |
| 높음 | DTO 자동 바인딩 | 폼 `name` = DTO 필드 이름 | 62장 |
| 높음 | JPA 핵심 요소 | Entity, Repository | 64장 |
| 높음 | Entity 어노테이션 | `@Entity`, `@Id`, `@GeneratedValue`, `@Column` | 65장 |
| 높음 | HTML과 템플릿 엔진 | 정적 HTML vs JSP·Thymeleaf·Mustache | 54장 |
| 높음 | static과 templates | 정적 파일 vs 서버 템플릿 | 52장 |
| 높음 | 설정 파일 구분 | properties, Gradle, IDE Settings | 53장 |
| 높음 | Bean 어노테이션 | Component, Controller, Service, Repository | 55장 |
| 높음 | forward와 redirect | 서버 내부 전달 vs 재요청 | 23장 |
| 높음 | Maven·Gradle 역할 | 의존성 선언·자동 다운로드·빌드 | 44장 |
| 보통 | URL과 URI | 전체 주소와 경로 | 16장 |
| 보통 | JSP 4개 영역 | page < request < session < application | 22장 |

- 중요도는 녹취에서의 반복·강조 정도 기준이며 실제 배점 공개 정보는 아님
- 시험은 수업 시간에 실시, 수업에서 다룬 내용 전체가 범위

### 70. 헷갈리는 개념 비교

| 개념 A | 개념 B | 결정적 차이 |
| --- | --- | --- |
| HTTP 메시지 | HTTP 메서드 | 요청·응답 전체 / 시작줄의 용건 |
| 요청 시작줄 | 응답 시작줄 | 메서드 포함 / 상태 코드 포함 |
| GET | POST | 조회 / 데이터 제출·생성 |
| PUT | PATCH | 전체 교체 / 부분 수정 |
| Query String | Path Variable | 키=값 / 값만 경로에 |
| Parameter | Attribute | 클라이언트 입력값 / 서버가 저장한 객체 |
| forward | redirect | 서버 내부 전달 / 브라우저 재요청 |
| request 영역 | session 영역 | 요청 한 번 / 사용자별 여러 요청 |
| 오버로딩 | 오버라이딩 | 매개변수 다름 / 부모 메서드 재정의 |
| 추상 클래스 | 인터페이스 | `extends`, 일반 메서드 가능 / `implements`, 추상 메서드 중심 |
| DTO | DAO | 데이터 운반 / DB 접근 |
| DTO | Entity | 데이터 운반 / 운반 + 테이블 매핑 |
| DAO | Repository | 직접 작성한 JDBC 객체 / JPA 저장소 인터페이스 |
| `executeQuery()` | `executeUpdate()` | SELECT → `ResultSet` / INSERT·UPDATE·DELETE → 행 수 |
| Library | Framework | 개발자가 호출 / 프레임워크가 개발자 코드 호출 |
| Maven | Gradle | `pom.xml`, XML / `build.gradle`, DSL |
| Servlet | Spring MVC | 웹 처리 기반 기술 / 그 위의 MVC 프레임워크 |
| Spring | Spring Boot | 프레임워크 / 자동 설정·실행 편의 도구 |
| Controller | Service | 요청 처리 / 비즈니스 로직 |
| Service | Repository | 업무 규칙 / 데이터 접근 |
| `@Controller` | `@RestController` | 뷰 이름 해석 / 응답 본문 반환 |
| DispatcherServlet | HandlerMapping | 요청 처리 총괄 / 처리 메서드 탐색 |
| HandlerMapping | ViewResolver | 컨트롤러 탐색 / 뷰 해석 |
| static | templates | 정적 파일 / 템플릿 처리 |
| `build.gradle` | `application.properties` | 빌드 관리 / 애플리케이션 설정 |
| JPA | Hibernate | ORM 명세 / 구현체 |
| CORS | CSRF | 교차 출처 정책 / 요청 위조 공격 |
| URI `/article/new` | 폴더 `templates/articles` | 단수 / 복수 |

### 71. 기술 보정 모음

| 잘못 외우기 쉬운 표현 | 정확한 표현 | 관련 주차 |
| --- | --- | --- |
| 응답 시작줄에 HTTP 메서드·클라이언트 주소 포함 | HTTP 버전·상태 코드·이유 문구 | Week01, 08, 09 |
| 모든 redirect는 GET 재요청 | `302`·`303`은 일반적으로 GET, `307`·`308`은 메서드 유지 | Week08, 09 |
| `login.do`는 보안 장치 | 내부 구현과 외부 URL을 분리하는 매핑 | Week03 |
| Controller는 직접 만든 Singleton | Container가 등록당 한 인스턴스를 만들어 스레드 간 공유 | Week03 |
| 같은 IP면 같은 Session | 일반적으로 Session ID Cookie로 구분 | Week04 |
| application에 로그인 결과 저장 | 사용자별 분리가 필요하므로 session | Week04 |
| Gradle 라이브러리는 항상 `.m2`에 저장 | Gradle 기본 캐시는 `~/.gradle/caches` | Week07 |
| Gradle은 라이브러리 | 빌드·의존성 관리 도구 | Week07 |
| ViewResolver가 `index.jsp`를 생성 | 논리적 이름을 실제 뷰 경로로 해석 | Week07 |
| Spring MVC는 Servlet과 무관 | `DispatcherServlet` 자체가 Servlet | Week07, 08 |
| Servlet은 구식이라 성능이 낮음 | Spring MVC가 Servlet 위에서 추상화 제공 | Week08 |
| Spring Boot는 XML 사용 불가 | 자동 설정·어노테이션 위주, XML도 기술적으로 가능 | Week07 |
| Presentation Layer는 무조건 웹 | 대부분 웹이지만 필수는 아님 | Week07 |
| `@Controller` 메서드는 반드시 `String` 반환 | `ModelAndView`, `ResponseEntity`, `void` 등 가능 | Week07, 08, 09 |
| `@Controller` = `Controller` 인터페이스 구현 | 어노테이션 기반 핸들러 메서드 탐색 | Week08 |
| JSON을 반환하면 REST API | 자원 중심 URI·메서드 의미·상태 코드 등 원칙 포함 | Week08, 09 |
| 인터페이스는 추상 메서드만 보유 | Java 8+ `default`·`static`, Java 9+ `private` 메서드 허용 | Week08, 09 |
| DataSource = 세 정보를 합친 문자열 | 연결 정보로 Connection을 제공하는 객체·인터페이스 | Week08 |
| 스프링 컨테이너가 DTO에 값 주입 | HandlerAdapter의 인자 처리기와 `WebDataBinder`가 생성·바인딩 | Week09 |
| Entity가 테이블을 생성 | Hibernate가 `ddl-auto` 설정에 따라 DDL 실행 (내장 H2 기본 `create-drop`) | Week09 |
| 테이블 이름 = Entity 클래스 이름 | 기본 규칙에서 `ArticleEntity` → `article_entity` | Week09 |
| `@GeneratedValue` = auto increment | `IDENTITY` 전략일 때 auto increment 사용 | Week09 |
| Spring Boot 프로젝트 포트 8081 | `server.port` 설정 시에만 8081, 현재 프로젝트는 기본 8080 | Week08 |

### 72. JDBC·Java 핵심 용어

#### 72.1 용어

- **DTO**: 계층 사이의 데이터 전달 객체
- **DAO**: DB 접근 전담 객체
- **JDBC**: Java와 DBMS의 연결·SQL 실행 API
- **DBMS**: 데이터베이스 관리 시스템
- **Connector/J**: MySQL용 JDBC 드라이버
- **PreparedStatement**: 미리 준비한 SQL과 값 바인딩을 지원하는 객체
- **ResultSet**: SELECT 결과를 순회하는 객체
- **DataSource**: DB 연결 정보와 연결 획득을 추상화한 객체
- **Maven·Gradle**: 의존성과 빌드를 관리하는 도구

#### 72.2 JDBC 네 단계

1. 드라이버 로딩
2. DB 연결
3. SQL 실행
4. 자원 해제

#### 72.3 메서드와 반환형

| 코드 | 의미 | 반환형 |
| --- | --- | --- |
| `Class.forName(...)` | 드라이버 클래스 로딩 | `Class<?>` |
| `DriverManager.getConnection(...)` | DB 연결 | `Connection` |
| `con.prepareStatement(sql)` | SQL 실행 객체 준비 | `PreparedStatement` |
| `pstmt.executeQuery()` | SELECT 실행 | `ResultSet` |
| `pstmt.executeUpdate()` | INSERT·UPDATE·DELETE 실행 | `int` |
| `rs.next()` | 다음 행으로 커서 이동 | `boolean` |

#### 72.4 Java 개념

**메서드 오버로딩**: 같은 이름과 서로 다른 매개변수 목록을 가진 여러 메서드 선언

> **쉬운 정의:** 메서드 오버로딩은 같은 이름을 사용하되 매개변수 구성이 다른 메서드를 여러 개 만드는 것입니다.

**메서드 오버라이딩**: 부모 클래스의 메서드를 자식 클래스에서 재정의

> **쉬운 정의:** 메서드 오버라이딩은 부모에게 받은 메서드를 자식 클래스에서 다시 작성하는 것입니다.

**static**: 객체 생성 없이 클래스 이름으로 접근 가능한 클래스 소속 멤버

> **쉬운 정의:** `static`은 객체를 만들지 않아도 클래스 이름으로 바로 사용할 수 있게 만드는 키워드입니다.

**지역변수**: 선언된 블록 내부에서만 사용할 수 있는 변수

> **쉬운 정의:** 지역변수는 선언된 메서드나 블록 안에서만 사용할 수 있는 변수입니다.

**캡슐화**: 필드 접근을 제한하고 공개 메서드로 제어하는 객체 설계 원칙

> **쉬운 정의:** 캡슐화는 필드를 `private`으로 숨기고 getter·setter 같은 정해진 통로로만 접근하게 하는 방식입니다.

#### 72.5 자주 발생하는 실수

- Connector/J JAR 파일의 잘못된 위치
- 실제 MySQL 버전과 맞지 않는 드라이버
- 잘못된 DB URL, 포트, 스키마명
- 잘못된 계정 또는 비밀번호
- `java.sql` import 누락
- 오버로딩된 메서드 중 잘못된 항목 선택
- 플레이스홀더 번호를 `0`부터 지정
- 플레이스홀더 일부 누락
- SQL 자료형과 setter 불일치
- SELECT에 `executeUpdate()` 사용
- INSERT·UPDATE·DELETE에 `executeQuery()` 사용
- `ResultSet`에서 `next()` 호출 전 데이터 접근
- 전체 조회에 `if`만 사용
- 단일 조회에 불필요한 전체 순회
- `try` 내부 변수에 `finally`에서 접근
- `null` 확인 없는 `close()` 호출
- `loginCheck.equals("OK")` 형태의 null 위험 비교
- JSP 메뉴 숨김만으로 관리자 권한 검사 완료 처리

### 73. 최종 암기 흐름

```text
[HTTP]
요청 시작줄 = 메서드 + URI + 버전 / 응답 시작줄 = 버전 + 상태 코드 + 이유 문구
메시지 = 시작줄 → 헤더 → 빈 줄 → 바디
200 성공 / 302 이동 / 404 없음 / 500 서버 오류
GET 발생 = 주소창 · <a> 링크 · redirect 재요청
파라미터 = Query String(?key=value) · Path Variable(/3)

[Servlet MVC]
요청 → Tomcat → Filter → @WebServlet → service() → doGet/doPost
     → DAO → request.setAttribute() → forward() → JSP

[JDBC 4단계]
드라이버 로딩 → DB 연결 → SQL 실행 → 자원 해제
SELECT → executeQuery() → ResultSet / INSERT·UPDATE·DELETE → executeUpdate() → int

[3계층]
Presentation → Service → Data Access → Database

[Spring MVC]
요청 → DispatcherServlet → HandlerMapping → Controller 메서드
     → Service → Repository → 논리적 뷰 이름
     → ViewResolver(prefix + 이름 + suffix) → View → 응답

[Gradle]
build.gradle → 의존성 확인 → 다운로드 → 컴파일 → 테스트 → 패키징

[실습 프로젝트]
GET  /             → home()           → "index"        → index.mustache
GET  /intro        → in()             → "intro"        → intro.mustache
GET  /article/new  → newArticleForm() → "articles/new" → articles/new.mustache
POST /article/new  → createArticle(ArticleDTO) → "redirect:/"
Partial = {{>layouts/header}} ... {{>layouts/footer}}

[JPA]
Repository ≈ DAO, Entity ≈ DTO + 테이블 매핑
@Entity · @Id · @GeneratedValue(IDENTITY) · @Column
```

### 74. 예상 문제

#### 74.1 객관식

1. Spring 3계층에 포함되지 않는 것은? ① Presentation ② Service ③ Data Access ④ Compilation
2. 요청을 처음 받아 처리 흐름을 총괄하는 구성요소는? ① ViewResolver ② DispatcherServlet ③ Repository ④ DataSource
3. HandlerMapping의 역할은? ① DB 연결 ② 템플릿 확장자 변경 ③ 요청을 처리할 컨트롤러 메서드 탐색 ④ 브라우저 렌더링
4. Data Access 계층과 가장 관련이 적은 기술은? ① MyBatis ② Hibernate ③ Spring Data JPA ④ Mustache
5. 서버 측 템플릿 기술이 아닌 것은? ① 일반 HTML ② JSP ③ Thymeleaf ④ Mustache
6. 상태 코드 404의 의미는? ① 성공 ② 리다이렉트 ③ 요청 자원 없음 ④ 서버 내부 오류
7. 서버 포트 설정 구문은? ① `port.server=8081` ② `server.port=8081` ③ `spring.port:8081` ④ `gradle.port=8081`
8. `@GetMapping("/intro")`가 처리하는 요청은? ① POST /intro ② GET /intro ③ DELETE /intro ④ GET /index
9. `@Controller` 메서드의 `return "index"`의 의미는? ① 응답 본문 ② 테이블 이름 ③ 뷰 이름 ④ 포트 이름
10. Bean 등록 어노테이션이 아닌 것은? ① `@Component` ② `@Service` ③ `@Repository` ④ `@GetMapping`
11. `<a>` 태그 클릭으로 만들어지는 요청의 메서드는? ① GET ② POST ③ PUT ④ DELETE
12. JDBC에서 SELECT 실행 메서드는? ① `executeUpdate()` ② `executeQuery()` ③ `prepareStatement()` ④ `next()`

<details>
<summary>정답</summary>

1 ④, 2 ②, 3 ③, 4 ④, 5 ①, 6 ③, 7 ②, 8 ②, 9 ③, 10 ④, 11 ①, 12 ②

</details>

#### 74.2 OX

1. Spring Boot는 내장 웹 서버를 사용할 수 있다.
2. Spring Bean은 개발자가 `new`로 만든 모든 객체를 의미한다.
3. `@RestController`는 반환 데이터를 응답 본문에 작성한다.
4. HTTP 응답 시작줄에는 HTTP 메서드가 들어간다.
5. forward는 주소창의 URL이 바뀐다.
6. 인터페이스를 이용해 직접 객체를 생성할 수 없다.
7. Entity의 `@GeneratedValue` 필드에는 저장 전에 값을 직접 넣는다.

<details>
<summary>정답</summary>

1 O, 2 X, 3 O, 4 X, 5 X (redirect가 변경), 6 O, 7 X

</details>

#### 74.3 서술·코드

1. 3계층의 이름과 역할을 쓰시오.
2. Redirect와 Forward의 차이를 재요청 여부와 주소창 변화 기준으로 쓰시오.
3. Maven·Gradle의 역할을 Servlet의 수동 JAR 관리와 비교해 쓰시오.
4. 다음 코드를 실행했을 때 클라이언트가 받는 응답을 쓰시오.

```java
@RestController
public class TestController {
    @GetMapping("/test")
    public String test() {
        return "hello";
    }
}
```

5. Spring에서 폼 데이터를 DTO 매개변수로 받을 때 Spring이 대신 수행하는 일을 순서대로 쓰시오.

<details>
<summary>모범 답안</summary>

1. Presentation: 요청 수신·응답, Service: 비즈니스 로직·트랜잭션, Data Access: DB 연동·CRUD
2. Redirect는 브라우저가 새 주소로 재요청하므로 요청이 두 번이고 주소창이 바뀜. Forward는 서버 내부 전달이므로 요청이 한 번이고 주소창이 유지됨
3. 수동 방식은 JAR를 직접 내려받아 `WEB-INF/lib`에 복사·교체. Maven·Gradle은 설정 파일의 의존성 선언만으로 다운로드·전이 의존성·버전·빌드를 자동 처리
4. 뷰가 아닌 문자열 `hello`가 HTTP 응답 본문으로 전달
5. 요청 파라미터 읽기 → DTO 객체 생성 → 이름이 같은 필드의 setter 호출 → 값이 채워진 객체를 매개변수로 전달

</details>

#### 74.4 단답

1. 사용자가 브라우저 주소창에 URL을 입력해 만든 요청의 HTTP 메서드는?
2. `<a>` 태그로 만든 요청이 항상 GET인 이유는?
3. 파라미터의 두 종류는?
4. `/products/3`에서 `3`처럼 키 없이 값만 경로에 붙는 파라미터 방식은?
5. Spring에서 폼 데이터를 DTO로 자동으로 받기 위해 맞춰야 하는 것은?
6. JPA에서 DAO 역할에 해당하는 구성요소와 DTO 역할에 해당하는 구성요소는?
7. 추상 메서드를 포함할 수 있는 클래스의 두 종류는?
8. PK로 지정할 필드에 붙이는 어노테이션은?
9. `@GeneratedValue(strategy = GenerationType.IDENTITY)`로 처음 저장한 레코드의 `id` 값은?
10. Mustache에서 `templates/layouts/footer.mustache`를 포함하는 문법은?

<details>
<summary>정답</summary>

1. GET
2. `<a>` 태그에는 `<form>`과 달리 `method` 속성이 없기 때문
3. Query String, Path Variable
4. Path Variable
5. 폼 입력 요소의 `name` 속성과 DTO의 필드(setter) 이름
6. Repository, Entity
7. 추상 클래스, 인터페이스
8. `@Id`
9. `1`
10. `{{>layouts/footer}}`

</details>

#### 74.5 코드 빈칸

```java
@__________
public class ArticleController {

    @__________("/article/new")
    public String newArticleForm() {
        return "__________";
    }

    @__________("/article/new")
    public String createArticle(__________ dto) {
        return "redirect:/";
    }
}
```

<details>
<summary>정답</summary>

`Controller`, `GetMapping`, `articles/new`, `PostMapping`, `ArticleDTO`

</details>

```java
@__________
public class ArticleEntity {

    @__________
    @__________(strategy = GenerationType.IDENTITY)
    private Long id;

    @__________
    private String title;
}
```

<details>
<summary>정답</summary>

`Entity`, `Id`, `GeneratedValue`, `Column`

</details>

### 75. 최종 체크리스트

#### 75.1 DTO

- [ ] 테이블 필드와 DTO 필드 이름 확인
- [ ] SQL 자료형과 Java 자료형 대응 확인
- [ ] 모든 필드의 `private` 선언 확인
- [ ] getter와 setter 확인

#### 75.2 JDBC 환경

- [ ] MySQL 서버 실행 확인
- [ ] Connector/J 설치 확인
- [ ] `WEB-INF/lib` 위치 확인
- [ ] DB URL 확인
- [ ] 계정과 비밀번호 확인

#### 75.3 DAO

- [ ] `register()` 구현
- [ ] `login()` 구현
- [ ] `findById()` 구현
- [ ] `update()` 구현
- [ ] `delete()` 구현
- [ ] `findAll()` 구현
- [ ] JDBC 자원 해제 확인

#### 75.4 Controller

- [ ] `request.getParameter()` 이름 확인
- [ ] DTO 생성과 값 설정 확인
- [ ] DAO 호출 확인
- [ ] 성공·실패 분기 확인
- [ ] forward와 redirect 선택 확인

#### 75.5 세션

- [ ] 로그인 성공 시 `loginCheck` 저장
- [ ] 로그인 성공 시 `loginUser` 저장
- [ ] 로그아웃 시 세션 무효화
- [ ] 회원 탈퇴 성공 시 세션 무효화
- [ ] `"OK".equals(loginCheck)` 비교 사용

#### 75.6 화면

- [ ] 로그아웃 상태의 로그인·회원가입 메뉴
- [ ] 로그인 상태의 로그아웃·마이페이지 메뉴
- [ ] 마이페이지 기존 값 출력
- [ ] 아이디 읽기 전용 처리
- [ ] 회원정보 수정 버튼
- [ ] 회원 탈퇴 확인 메시지
- [ ] 회원 목록 반복 출력
- [ ] 관리자 메뉴 표시 조건

#### 75.7 제출 전

- [ ] 회원가입 실행 확인
- [ ] 로그인 성공·실패 확인
- [ ] 로그아웃 확인
- [ ] 회원정보 수정 확인
- [ ] 회원 탈퇴 확인
- [ ] 회원 목록 확인
- [ ] 콘솔 예외 확인
- [ ] 코드 흐름 직접 설명 연습

#### 75.8 Spring 프로젝트

- [ ] 3계층 이름과 각 역할 설명
- [ ] DataSource에 필요한 정보 설명
- [ ] Spring MVC 요청 처리 순서 설명
- [ ] ViewResolver의 prefix·suffix 경로 완성 설명
- [ ] `@Controller`와 `@RestController` 비교
- [ ] `@Component`, `@Service`, `@Repository`, `@Controller` 설명
- [ ] `static`과 `templates` 폴더 용도 구분
- [ ] `build.gradle`, `application.properties`, IDE 설정의 대상 구분
- [ ] `/`, `/intro`, `/article/new` 요청의 처리 흐름 설명
- [ ] header·footer Partial 분리 확인
- [ ] 폼 `name`과 DTO 필드 이름 일치 확인
- [ ] POST 제출 후 콘솔의 DTO 값 확인
- [ ] `ArticleEntity`의 어노테이션 4개 설명
- [ ] 추상 클래스와 인터페이스 차이 설명

### 76. 한눈에 보는 핵심

```text
DTO  = 데이터 운반
DAO  = 데이터베이스 접근
JDBC = Java와 DB의 연결 기술

SELECT                 → executeQuery()  → ResultSet
INSERT·UPDATE·DELETE   → executeUpdate() → 영향받은 행 수

단일 레코드 조회       → if (rs.next())
여러 레코드 조회       → while (rs.next())

회원가입               → Controller → DTO → DAO → INSERT
로그인                 → Controller → DTO → DAO → SELECT → DTO 또는 null
회원 목록              → DAO → List<DTO> → Controller → JSP
```

> [!IMPORTANT]
> 코드 생성 자체보다 각 객체의 책임, 데이터 이동 방향, SQL 실행 방식, 반환값의 의미를 직접 설명할 수 있는 수준의 이해가 핵심

```text
Spring 요청       = DispatcherServlet → HandlerMapping → Controller → ViewResolver → View
@Controller       = 뷰 이름 반환       / @RestController = 데이터(JSON) 반환
폼 → DTO          = name 속성과 필드 이름이 같으면 자동 바인딩
DTO → Entity      = Repository가 Entity만 받기 때문에 변환
Entity            = @Entity + @Id + @GeneratedValue + @Column
```

### 77. Spring 심화 확인 질문 모음

> 15~27부 각 부 끝의 확인 질문을 한곳에 모은 복습용 목록, 자세한 설명은 해당 부 참고

| 부 | 질문 |
| --- | --- |
| 15부 JPA | 게시글 10개 목록에서 각 글의 댓글 수를 `article.getComments().size()`로 출력하면 SQL은 몇 번 실행되는지? |
| 16부 Security | 로그인하지 않은 사용자와 `USER` 권한 사용자가 `hasRole("ADMIN")` 경로를 요청하면 각각 어떤 응답인지? |
| 17부 테스트 | `@SpringBootTest` + `@Transactional` 테스트에서 저장한 데이터는 테스트가 끝난 뒤 DB에 남는지? |
| 18부 MVC | `@RestController`가 반환한 객체를 JSON으로 바꾸는 구성요소는? ViewResolver를 거치는지? |
| 19부 트랜잭션 | `REQUIRES_NEW`로 로그를 저장한 뒤 바깥 트랜잭션이 `RuntimeException`으로 실패하면 로그와 글은? |
| 20부 Core | `PaymentService` 구현체 2개가 모두 Bean이고 `@Primary`·`@Qualifier`가 없을 때 생성자 주입 결과는? |
| 21부 Boot | `spring.datasource.url`을 설정하고 `@Bean DataSource`도 직접 등록하면 어느 것이 쓰이는지? |
| 22부 AOP | `@Around`에서 `proceed()`를 호출하지 않고 `null`을 반환하면? |
| 23부 부가 기능 | 환영 메일을 `@EventListener`로 보낸 뒤 가입 트랜잭션이 롤백되면? |
| 24부 페이징 | 글 25개, `PageRequest.of(2, 10)`의 `getContent().size()`, `getTotalPages()`, `hasNext()`는? |
| 25부 동적 쿼리 | QueryDSL `where(keyword(null), createdFrom(11월 1일), createdTo(null))`의 조건은? |
| 26부 로깅 | `logging.level.root: info`일 때 `log.debug(...)`는 출력되는지? |
| 27부 API 문서화 | Swagger UI 접속 시 로그인 페이지로 이동하는 원인과 해결은? |

<details>
<summary>정답 보기</summary>

- **15부 JPA**: 11번 (목록 1번 + 글마다 댓글 1번) → N+1 문제, fetch join·`@EntityGraph`·batch size로 해결
- **16부 Security**: 비로그인: 로그인 페이지로 `302` 이동 (API는 `401`), USER: `403` 접근 거부
- **17부 테스트**: 남지 않음 → 테스트의 `@Transactional`은 끝날 때 기본으로 롤백
- **18부 MVC**: `HttpMessageConverter`(Jackson), ViewResolver는 거치지 않음
- **19부 트랜잭션**: 로그는 남음(별도 commit), 글은 롤백
- **20부 Core**: 시작 시 `NoUniqueBeanDefinitionException`
- **21부 Boot**: 직접 등록한 Bean → 자동 설정은 `@ConditionalOnMissingBean`으로 건너뜀
- **22부 AOP**: 실제 메서드가 실행되지 않고 호출한 쪽은 `null`을 받음
- **23부 부가 기능**: 메일은 이미 발송됨 → `@TransactionalEventListener(AFTER_COMMIT)`로 변경
- **24부 페이징**: 5, 3, `false` → 페이지 번호는 0부터
- **25부 동적 쿼리**: `created_at >= '2026-11-01 00:00:00'` 하나 → `null` 조건은 무시
- **26부 로깅**: 출력되지 않음 → 패키지 레벨을 `debug`로 낮춰야 출력
- **27부 API 문서화**: Security가 문서 경로도 인증 대상으로 처리 → `/swagger-ui/**`, `/v3/api-docs/**` `permitAll()`

</details>

---

## 15부 Spring Data JPA 심화 · Spring 심화 Week01

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week09 Entity 작성, Week10 Repository·영속성 컨텍스트, Week12 변경 감지·페이징
- **예제 기준**: 수업의 `articleProjectC` 게시판에 회원(`MemberEntity`)과 댓글(`CommentEntity`)을 추가한 구조
- **Repository 변경**: 수업의 `CrudRepository` 대신 페이징·`@EntityGraph` 예제를 위해 `JpaRepository` 사용
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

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

### 2. 연관관계 매핑

#### 2.1 연관관계가 필요한 이유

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

#### 2.2 `@ManyToOne`: 다대일 단방향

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

#### 2.3 `@OneToMany`와 양방향 연관관계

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

#### 2.4 연관관계의 주인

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

### 3. 로딩 전략과 N+1 문제

#### 3.1 지연 로딩과 즉시 로딩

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

#### 3.2 N+1 문제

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

#### 3.3 fetch join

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

#### 3.4 `@EntityGraph`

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

### 4. 영속성 전이와 고아 객체

#### 4.1 `cascade`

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

#### 4.2 `orphanRemoval`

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

### 5. JPQL과 `@Query`

#### 5.1 JPQL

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

#### 5.2 `@Query`와 파라미터 바인딩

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

#### 5.3 DTO 프로젝션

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

#### 5.4 `@Modifying` 벌크 연산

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

### 6. JPA Auditing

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

### 7. OSIV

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

### 8. 핵심 정리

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

### 확인 질문

댓글 10개를 `findAll()`로 조회한 뒤 반복문에서 각 댓글의 게시글 제목을 출력함. 댓글 10개가 모두 서로 다른 게시글에 달려 있고 `@ManyToOne(fetch = FetchType.LAZY)`일 때, 실행되는 SQL 수와 이를 1번으로 줄이는 방법 두 가지는?

<details>
<summary>정답 보기</summary>

- SQL 수: 11번 (댓글 목록 1번 + 게시글 10번, N+1 문제)
- 방법 1: `@Query("SELECT c FROM CommentEntity c JOIN FETCH c.article")` fetch join
- 방법 2: `@EntityGraph(attributePaths = "article")`
- 참고: `default_batch_fetch_size` 설정은 1 + 1 = 2번으로 줄이는 방법

</details>

---

## 16부 Spring Security · Spring 심화 Week02

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week04 세션·쿠키, Week06 BCrypt, Week13 필터·인터셉터·인증과 권한
- **예제 기준**: `articleProjectC` 게시판에 회원(`MemberEntity`) 로그인 추가, Spring Boot 3 · Spring Security 6
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 구조 | 필터 체인, `SecurityFilterChain` 설정 |
| 인증 흐름 | `AuthenticationManager` → `UserDetailsService` → `PasswordEncoder` → `SecurityContext` |
| 인가 | URL별 권한, `hasRole`, `@PreAuthorize`, 401과 403 |
| 로그인 방식 | 세션 로그인(`formLogin`), JWT 필터, OAuth2 소셜 로그인 |
| 보안 설정 | CSRF, CORS |

- **인증(Authentication)**: 요청한 사용자가 누구인지 확인
- **인가(Authorization)**: 확인된 사용자가 이 작업을 해도 되는지 판단

---

### 2. Spring Security 구조

#### 2.1 필터 체인

> **쉬운 정의:** 요청이 컨트롤러에 도착하기 전에 여러 보안 검문소(필터)를 차례로 통과시키는 구조

**Spring Security**: 서블릿 필터를 이용해 인증·인가·보안 공격 방어를 처리하는 Spring 프레임워크

**`SecurityFilterChain`**: 보안 필터들을 순서대로 묶은 목록. 요청 URL에 맞는 체인 하나가 선택되어 실행

**작동 원리**

```mermaid
flowchart LR
    C["클라이언트"] --> F["서블릿 필터<br/>DelegatingFilterProxy"]
    F --> P["FilterChainProxy"]
    P --> S["SecurityFilterChain"]
    S --> F1["인증 필터<br/>(로그인 처리)"]
    F1 --> F2["예외 처리 필터"]
    F2 --> F3["인가 필터<br/>(권한 확인)"]
    F3 --> D["DispatcherServlet"]
    D --> CT["컨트롤러"]
```

- **`DelegatingFilterProxy`**: 서블릿 컨테이너의 필터와 Spring Bean인 보안 필터를 연결하는 다리
- **`FilterChainProxy`**: 요청에 맞는 `SecurityFilterChain`을 골라 실행
- 수업 노트 Week13의 필터 위치(클라이언트 ↔ DispatcherServlet)에서 동작 → 인증되지 않은 요청은 컨트롤러까지 가지 못함

| 필터 | 역할 |
|---|---|
| `UsernamePasswordAuthenticationFilter` | 폼 로그인 요청(`POST /login`)의 아이디·비밀번호로 인증 |
| `SecurityContextHolderFilter` | 세션 등에 저장된 인증 정보를 요청마다 불러옴 |
| `ExceptionTranslationFilter` | 인증·인가 예외를 401·403 응답이나 로그인 페이지 이동으로 변환 |
| `AuthorizationFilter` | URL별 접근 권한 확인 |

#### 2.2 의존성만 추가했을 때

```gradle
implementation 'org.springframework.boot:spring-boot-starter-security'
```

**예상 결과 (실행 전)**

- 모든 URL이 로그인 필요 상태로 바뀜 → `/`에 접속해도 `/login` 기본 로그인 화면으로 이동
- 실행 로그에 임시 비밀번호 출력: `Using generated security password: 8f3c...`
- 아이디 `user` + 임시 비밀번호로 로그인 가능

**그 결과가 나온 이유**

- Spring Boot 자동 설정이 "모든 요청 인증 필요 + 기본 로그인 폼 + 메모리 사용자 1명" 설정을 등록
- 직접 `SecurityFilterChain` Bean을 만들면 이 기본 설정은 사라짐

#### 2.3 `SecurityFilterChain` 설정

> **쉬운 정의:** "어떤 주소는 누구나, 어떤 주소는 로그인한 사람만, 어떤 주소는 관리자만" 같은 규칙을 코드로 적는 곳

**아주 간단한 핵심 예시**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    // 요청별 접근 규칙과 로그인·로그아웃 방식 설정
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/signup", "/css/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .formLogin(form -> form
                .loginPage("/login")         // 직접 만든 로그인 화면
                .defaultSuccessUrl("/"))     // 로그인 성공 후 이동
            .logout(logout -> logout
                .logoutSuccessUrl("/"));
        return http.build();
    }

    // 비밀번호 해시 도구를 Bean으로 등록
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

**예상 결과 (실행 전)**

| 요청 | 로그인 안 함 | 일반 회원(`USER`) | 관리자(`ADMIN`) |
|---|---|---|---|
| `GET /` | 통과 | 통과 | 통과 |
| `GET /article/new` | `/login`으로 이동 | 통과 | 통과 |
| `GET /admin/members` | `/login`으로 이동 | `403` | 통과 |

**그 결과가 나온 이유**

- 규칙은 **위에서부터 차례로** 비교, 처음 일치한 규칙 적용
- `/article/new`는 앞의 두 규칙과 맞지 않아 마지막 `anyRequest().authenticated()` 적용

**주의점**

- `anyRequest()`는 반드시 마지막에 작성. 앞에 두면 뒤의 규칙이 모두 무시되어 시작 시 오류
- `permitAll()` 경로에 정적 파일(`/css/**`, `/js/**`)과 오류 페이지(`/error`)를 빠뜨리면 화면이 깨지거나 오류 응답이 로그인 페이지로 바뀜

---

### 3. 인증 흐름

#### 3.1 전체 흐름

> **쉬운 정의:** 입력한 아이디로 회원을 찾고, 비밀번호 해시를 비교해서 맞으면 "로그인한 사용자" 정보를 보관하는 과정

```mermaid
sequenceDiagram
    participant F as 인증 필터
    participant M as AuthenticationManager
    participant P as AuthenticationProvider
    participant U as UserDetailsService
    participant E as PasswordEncoder
    participant C as SecurityContext
    F->>M: 아이디·비밀번호 전달
    M->>P: 인증 위임
    P->>U: loadUserByUsername(아이디)
    U-->>P: UserDetails (해시된 비밀번호, 권한)
    P->>E: matches(입력 비밀번호, 해시)
    E-->>P: true
    P-->>M: 인증 완료 Authentication
    M-->>F: Authentication
    F->>C: 저장 (세션 방식이면 세션에도 저장)
```

| 구성요소 | 역할 |
|---|---|
| `AuthenticationManager` | 인증 요청을 받아 알맞은 Provider에 맡기는 관리자 |
| `AuthenticationProvider` | 실제 인증 수행 (기본: `DaoAuthenticationProvider`) |
| `UserDetailsService` | 아이디로 회원 정보를 DB에서 조회 (직접 구현) |
| `PasswordEncoder` | 입력 비밀번호와 저장된 해시 비교 |
| `SecurityContext` | 인증된 사용자 정보(`Authentication`) 보관 |

#### 3.2 `UserDetailsService` 구현

**`UserDetailsService`**: 로그인 아이디로 사용자 정보를 찾아 `UserDetails`로 돌려주는 인터페이스

**`UserDetails`**: Spring Security가 이해하는 사용자 정보 형식 (아이디, 비밀번호, 권한, 계정 상태)

**아주 간단한 핵심 예시**

```java
@Service
@RequiredArgsConstructor
public class MemberDetailsService implements UserDetailsService {
    private final MemberRepository memberRepository;

    // 로그인 아이디로 회원을 찾아 Spring Security용 사용자 정보로 변환
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        MemberEntity member = memberRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException(username));

        return User.builder()
                .username(member.getUsername())
                .password(member.getPassword())  // BCrypt 해시값
                .roles(member.getRole())         // "USER" → 권한 "ROLE_USER"
                .build();
    }
}
```

**예상 결과 (실행 전)**: `kim` / `1234`로 로그인 → `MemberDetailsService`가 `kim` 회원 조회 → 해시 비교 성공 → `/`로 이동

**그 결과가 나온 이유**

- `UserDetailsService` Bean이 하나 있으면 Spring Security가 자동으로 인증에 사용
- `PasswordEncoder` Bean(`BCryptPasswordEncoder`)으로 비밀번호 비교

**주의점**

- 회원가입 때 `passwordEncoder.encode()`로 해시한 값을 저장해야 로그인 가능 (평문 저장 시 항상 실패)
- 아이디가 없을 때와 비밀번호가 틀릴 때 모두 같은 "로그인 실패"로 처리됨 → 가입 여부 노출 방지 (수업 노트 Week06)

#### 3.3 회원가입 시 비밀번호 해시

```java
@Service
@RequiredArgsConstructor
public class MemberService {
    private final MemberRepository memberRepository;
    private final PasswordEncoder passwordEncoder;

    // 비밀번호를 해시해서 회원 저장
    @Transactional
    public Long join(String username, String rawPassword) {
        String hash = passwordEncoder.encode(rawPassword);
        return memberRepository.save(new MemberEntity(username, hash, "USER")).getId();
    }
}
```

#### 3.4 로그인 사용자 꺼내기

> **쉬운 정의:** 지금 요청을 보낸 사람이 누구인지 컨트롤러나 서비스에서 확인하는 방법

**`SecurityContextHolder`**: 현재 요청의 `SecurityContext`를 보관하는 저장소. 요청을 처리하는 스레드마다 따로 보관

```java
// 방법 1: 컨트롤러 매개변수로 받기
@GetMapping("/mypage")
public String mypage(@AuthenticationPrincipal UserDetails user, Model model) {
    model.addAttribute("username", user.getUsername());
    return "members/mypage";
}
```

```java
// 방법 2: 어디서든 직접 꺼내기
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String username = auth.getName();
```

- 세션 방식: 로그인 성공 시 `SecurityContext`를 세션에 저장 → 다음 요청에서 필터가 세션에서 다시 꺼냄
- 수업 노트 Week06의 `session.getAttribute("loginUser")`를 Spring Security가 대신 처리하는 구조

---

### 4. 인가

#### 4.1 URL별 권한

> **쉬운 정의:** 주소마다 "누가 들어올 수 있는지"를 정하는 것

| 메서드 | 의미 |
|---|---|
| `permitAll()` | 누구나 허용 |
| `authenticated()` | 로그인한 사용자만 |
| `hasRole("ADMIN")` | 권한 `ROLE_ADMIN`을 가진 사용자만 |
| `hasAuthority("ROLE_ADMIN")` | 권한 이름을 그대로 비교 |
| `hasAnyRole("ADMIN", "MANAGER")` | 둘 중 하나라도 있으면 허용 |
| `denyAll()` | 모두 거부 |

- `hasRole("ADMIN")`은 내부에서 `ROLE_`을 붙여 `ROLE_ADMIN`과 비교
- `User.builder().roles("ADMIN")`도 `ROLE_ADMIN` 권한을 만듦 → 둘을 함께 쓰면 접두어가 자동으로 맞음

#### 4.2 `@PreAuthorize`: 메서드 단위 권한

> **쉬운 정의:** 주소가 아니라 메서드 앞에 "이 메서드는 관리자만 실행 가능" 같은 조건을 붙이는 방법

```java
@Configuration
@EnableMethodSecurity  // @PreAuthorize 사용 설정
public class MethodSecurityConfig { }
```

```java
@Service
public class AdminService {
    // 관리자만 회원 강제 탈퇴 가능
    @PreAuthorize("hasRole('ADMIN')")
    public void banMember(Long memberId) { ... }
}
```

**본인 데이터 확인**: URL 권한만으로는 "본인 글인지"를 판단할 수 없음 → 서비스에서 직접 비교

```java
// 글 수정: 작성자 본인만 가능
@Transactional
public void update(Long articleId, String username, String title, String content) {
    ArticleEntity article = articleRepository.findById(articleId).orElseThrow();

    // 로그인 사용자와 작성자가 다르면 거부 → 403
    if (!article.getMember().getUsername().equals(username)) {
        throw new AccessDeniedException("본인 글만 수정 가능");
    }
    article.update(title, content);
}
```

- 수업 노트 Week13의 IDOR 대비 방법을 Spring Security 예외로 구현한 형태

#### 4.3 401과 403

| 상황 | 처리 구성요소 | 폼 로그인 | REST API |
|---|---|---|---|
| 로그인 안 함 | `AuthenticationEntryPoint` | 로그인 페이지로 `302` 이동 | `401 Unauthorized` |
| 로그인했지만 권한 없음 | `AccessDeniedHandler` | `403` 오류 페이지 | `403 Forbidden` |

- REST API에서는 로그인 페이지 이동 대신 `401` JSON 응답이 필요 → `exceptionHandling()`에서 두 구성요소를 직접 등록

---

### 5. 로그인 방식

#### 5.1 세션 로그인 (`formLogin`)

> **쉬운 정의:** 로그인에 성공하면 서버가 세션에 사용자 정보를 저장하고, 브라우저는 `JSESSIONID` 쿠키로 자신을 증명하는 방식

- 2.3의 `formLogin()` 설정이 이 방식
- `POST /login` 처리는 `UsernamePasswordAuthenticationFilter`가 담당 → 로그인 컨트롤러를 직접 만들 필요 없음
- 로그인 성공 시 세션 ID 자동 교체 → 세션 고정 공격 방어 (수업 노트 Week04)
- 적합한 경우: Mustache·JSP 같은 서버 렌더링 화면

#### 5.2 JWT 로그인

> **쉬운 정의:** 로그인에 성공하면 서버가 위조할 수 없는 출입증(토큰)을 발급하고, 클라이언트가 매 요청마다 그 출입증을 보여 주는 방식

**JWT(JSON Web Token)**: 사용자 정보와 서명을 `헤더.페이로드.서명` 세 부분으로 담은 토큰

```text
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJraW0iLCJyb2xlIjoiVVNFUiJ9.k3J...
└─ 헤더(알고리즘) ──┘ └──── 페이로드(아이디, 권한, 만료) ────┘ └ 서명
```

**작동 원리**

```mermaid
sequenceDiagram
    participant R as React
    participant L as 로그인 API
    participant J as JWT 필터
    participant A as 게시글 API
    R->>L: POST /api/login (아이디, 비밀번호)
    L-->>R: 토큰 발급
    R->>J: GET /api/articles (Authorization: Bearer 토큰)
    J->>J: 서명·만료 검증 → SecurityContext에 사용자 저장
    J->>A: 요청 전달
    A-->>R: 게시글 목록
```

**JWT 필터 예시**: 토큰 생성·검증은 `JwtProvider`가 담당한다고 가정 (jjwt 같은 라이브러리 사용)

```java
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    private final JwtProvider jwtProvider;
    private final UserDetailsService userDetailsService;

    // 요청마다 Authorization 헤더의 토큰을 검증해 로그인 사용자로 등록
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String header = request.getHeader("Authorization");

        // "Bearer "로 시작하는 유효한 토큰이 있을 때만 인증 정보 등록
        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);
            if (jwtProvider.isValid(token)) {
                UserDetails user = userDetailsService.loadUserByUsername(jwtProvider.getUsername(token));
                Authentication auth = new UsernamePasswordAuthenticationToken(
                        user, null, user.getAuthorities());
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        }
        chain.doFilter(request, response);  // 다음 필터로 진행
    }
}
```

```java
// JWT 방식 SecurityFilterChain: 세션·폼 로그인·CSRF 끄고 JWT 필터 추가
@Bean
public SecurityFilterChain apiFilterChain(HttpSecurity http, JwtAuthenticationFilter jwtFilter)
        throws Exception {
    http
        .csrf(csrf -> csrf.disable())
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .formLogin(form -> form.disable())
        .httpBasic(basic -> basic.disable())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/login", "/api/signup").permitAll()
            .anyRequest().authenticated())
        .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);
    return http.build();
}
```

**예상 결과 (실행 전)**

- 토큰 없이 `GET /api/articles` → `401` (또는 `403`, 진입점 설정에 따라 다름)
- 올바른 토큰과 함께 요청 → 게시글 목록 응답

**그 결과가 나온 이유**

- `STATELESS` → 세션을 만들지 않으므로 매 요청마다 JWT 필터가 인증 정보를 새로 등록해야 함
- `addFilterBefore(...)` → 폼 로그인 필터 위치보다 앞에서 토큰 검사

**주의점**

- 페이로드는 암호화가 아니라 Base64URL 인코딩 → 누구나 내용을 읽을 수 있음, 비밀번호 같은 값 저장 금지
- 토큰은 서버에서 강제로 무효화하기 어려움 → 접근 토큰(Access Token)은 짧게(예: 30분), 재발급용 리프레시 토큰(Refresh Token)을 따로 운영
- 토큰 보관 위치: `localStorage`는 XSS 공격에 노출, `HttpOnly` 쿠키는 스크립트에서 읽을 수 없지만 CSRF 대비 필요
- 서명 키는 충분히 길게 만들고 환경변수로 관리 (수업 노트 Week08)

#### 5.3 OAuth2 소셜 로그인

> **쉬운 정의:** 우리 서비스가 비밀번호를 받지 않고, 구글·카카오 같은 외부 서비스가 "이 사람이 맞다"고 확인해 준 결과로 로그인하는 방식

**OAuth2**: 사용자의 비밀번호를 넘기지 않고, 외부 서비스가 발급한 권한(토큰)으로 사용자 정보에 접근하는 표준 인증·인가 규약

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant S as 우리 서버
    participant G as 구글
    B->>S: "구글로 로그인" 클릭
    S-->>B: 구글 로그인 페이지로 이동
    B->>G: 로그인 + 정보 제공 동의
    G-->>B: 인가 코드와 함께 우리 서버로 이동
    B->>S: 인가 코드 전달
    S->>G: 인가 코드 → 액세스 토큰 교환
    S->>G: 토큰으로 사용자 정보(이메일, 이름) 조회
    S-->>B: 로그인 완료 (회원 저장·세션 생성)
```

```yaml
# application.yml: 클라이언트 ID·비밀값은 환경변수로
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: profile, email
```

```java
http.oauth2Login(oauth -> oauth.defaultSuccessUrl("/"));
```

- 의존성: `spring-boot-starter-oauth2-client`
- 처음 로그인한 사용자를 회원 테이블에 저장하려면 `OAuth2UserService`를 구현해 사용자 정보를 받아 처리
- 카카오·네이버는 기본 제공되지 않아 `provider` 설정(인증 주소, 사용자 정보 주소)을 직접 추가

---

### 6. CSRF·CORS 설정

#### 6.1 CSRF

- 기본값: CSRF 보호 켜짐 → POST·PUT·DELETE 요청에 CSRF 토큰 필요 (수업 노트 Week09)
- 세션 로그인 + 서버 렌더링 폼: 켜 둔 상태로 폼에 토큰 포함
- JWT + REST API: 쿠키 기반 세션을 쓰지 않으므로 `csrf.disable()`이 일반적

| 로그인 방식 | CSRF |
|---|---|
| 세션 + Mustache 폼 | 켜기 |
| JWT를 `Authorization` 헤더로 전송 | 끄기 |
| JWT를 쿠키로 전송 | 켜기 (쿠키는 자동 전송되므로 위조 요청 가능) |

#### 6.2 CORS

> **쉬운 정의:** Spring Security를 쓰면 CORS 허용 설정도 보안 필터 쪽에 등록해야 브라우저의 사전 요청이 통과함

```java
// SecurityFilterChain 안
http.cors(Customizer.withDefaults());
```

```java
// 허용할 프론트엔드 주소·메서드·헤더 설정
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("http://localhost:5173"));
    config.setAllowedMethods(List.of("GET", "POST", "PATCH", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    config.setAllowCredentials(true);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

**주의점**

- 브라우저는 실제 요청 전에 `OPTIONS` 사전 요청(Preflight)을 보냄 → Security에 CORS 설정이 없으면 이 요청이 인증 실패로 막혀 CORS 오류 발생
- 수업 노트 Week13의 `WebMvcConfigurer` CORS 설정만으로는 Security 필터를 먼저 통과하지 못함

---

### 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 구조 | 보안은 DispatcherServlet 앞의 필터 체인에서 처리 |
| 설정 | `SecurityFilterChain` Bean, 규칙은 위에서부터, `anyRequest()`는 마지막 |
| 인증 | `UserDetailsService`로 회원 조회 + `PasswordEncoder`로 해시 비교 |
| 로그인 사용자 | `@AuthenticationPrincipal` 또는 `SecurityContextHolder` |
| 인가 | `hasRole("ADMIN")` = `ROLE_ADMIN`, 본인 확인은 서비스에서 직접 |
| 401·403 | 로그인 안 함 = 401, 권한 없음 = 403 |
| JWT | `STATELESS` + `OncePerRequestFilter`, 페이로드는 암호화 아님 |
| CSRF·CORS | 세션 폼은 CSRF 켜기, Security 쪽에 CORS 등록 |

---

### 확인 질문

2.3의 설정에서 ① 로그인하지 않은 사용자와 ② 권한이 `USER`인 회원이 각각 `GET /admin/members`를 요청하면 어떤 결과가 나오는지?

<details>
<summary>정답 보기</summary>

- ① 로그인 안 함: 인증 필요 → `formLogin` 설정에 따라 `/login`으로 `302` 이동
- ② `USER` 회원: 인증은 됐지만 `ROLE_ADMIN` 권한 없음 → `403 Forbidden`

</details>

---

## 17부 테스트 · Spring 심화 Week03

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week08 `main`과 `test` 폴더·JUnit, Week08 보충 테스트 종류
- **예제 기준**: `articleProjectC`의 `ArticleService`·`ArticleController`·`ArticleRepository`
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 기본 도구 | JUnit5, AssertJ |
| 단위 테스트 | Mockito(`@Mock`, `@InjectMocks`), Spring 없이 서비스만 검증 |
| 계층별 테스트 | `@WebMvcTest` + MockMvc, `@DataJpaTest` |
| 통합 테스트 | `@SpringBootTest`, 테스트 `@Transactional` 자동 롤백 |

---

### 2. 테스트가 필요한 이유

> **쉬운 정의:** 내가 만든 코드가 의도대로 동작하는지 코드로 자동 확인하는 것

**테스트 코드**: 실제 코드를 호출하고 결과가 기대값과 같은지 검사하는 코드

**왜 필요한가**

- 매번 서버를 켜고 브라우저로 눌러 보는 확인은 느리고 빠뜨리기 쉬움
- 기능을 고친 뒤 다른 기능이 망가졌는지(회귀 버그) 몇 초 만에 확인
- 테스트가 곧 "이 메서드는 이렇게 동작해야 함"을 보여 주는 문서

**테스트 피라미드**

```mermaid
flowchart TB
    E2E["통합 테스트 (@SpringBootTest)<br/>적게: 느리지만 전체 흐름 확인"]
    SLICE["계층 테스트 (@WebMvcTest, @DataJpaTest)<br/>중간"]
    UNIT["단위 테스트 (JUnit + Mockito)<br/>많이: 빠르고 원인 찾기 쉬움"]
    E2E --- SLICE --- UNIT
```

**given-when-then 구조**: 테스트를 준비·실행·검증 세 부분으로 나누는 작성 방식

```java
// given: 준비 / when: 실행 / then: 검증
```

---

### 3. JUnit5 기본

> **쉬운 정의:** 메서드에 `@Test`를 붙이면 그 메서드를 테스트로 실행해 주는 Java 테스트 도구

**JUnit5**: Java 표준 테스트 프레임워크. `spring-boot-starter-test`에 포함

| 어노테이션 | 역할 |
|---|---|
| `@Test` | 테스트 메서드 지정 |
| `@DisplayName("...")` | 실행 결과에 보일 테스트 이름 |
| `@BeforeEach` | 각 테스트 실행 전마다 실행 |
| `@AfterEach` | 각 테스트 실행 후마다 실행 |
| `@Disabled` | 테스트 잠시 제외 |

**아주 간단한 핵심 예시**: 수업 노트 Week09 보충의 `ArticleEntity.update()` 검증

```java
class ArticleEntityTest {

    // 제목·내용 수정 메서드가 두 필드를 모두 바꾸는지 확인
    @Test
    @DisplayName("update()는 제목과 내용을 변경")
    void update() {
        // given
        ArticleEntity article = new ArticleEntity("옛 제목", "옛 내용");

        // when
        article.update("새 제목", "새 내용");

        // then
        assertThat(article.getTitle()).isEqualTo("새 제목");
        assertThat(article.getContent()).isEqualTo("새 내용");
    }
}
```

**예상 결과 (실행 전)**: IntelliJ 실행 결과 창에 `update()는 제목과 내용을 변경` ✔ 표시

**그 결과가 나온 이유**

- Spring을 띄우지 않는 순수 Java 객체 테스트 → 수 밀리초 안에 끝남
- `assertThat(...)`의 기대값과 실제값이 같으면 통과, 다르면 실패 메시지 출력

**주의점**

- 테스트 클래스는 `src/test/java`의 같은 패키지에 작성
- 테스트끼리 순서에 의존하지 않게 작성 → 실행 순서는 보장되지 않음

---

### 4. AssertJ

> **쉬운 정의:** "실제값이 기대값과 같은가"를 영어 문장처럼 이어서 쓰는 검증 도구

**AssertJ**: `assertThat(실제값).검증메서드(기대값)` 형태로 결과를 검사하는 라이브러리

| 검증 | 예 |
|---|---|
| 같은 값 | `assertThat(title).isEqualTo("제목")` |
| null 여부 | `assertThat(article).isNotNull()` |
| 크기 | `assertThat(list).hasSize(3)` |
| 포함 | `assertThat(title).contains("spring")` |
| 필드 추출 | `assertThat(list).extracting("title").containsExactly("A", "B")` |
| 예외 발생 | `assertThatThrownBy(() -> service.show(99L)).isInstanceOf(IllegalArgumentException.class)` |

- import: `import static org.assertj.core.api.Assertions.*;`
- JUnit의 `assertEquals(기대값, 실제값)`보다 순서를 헷갈릴 일이 적고 실패 메시지가 자세함

---

### 5. Mockito로 서비스 단위 테스트

> **쉬운 정의:** 진짜 Repository 대신 "이렇게 물어보면 이렇게 답해"라고 정해 둔 가짜 객체를 넣어 서비스만 따로 시험하는 방법

**Mock 객체**: 실제 객체 대신 정해 둔 값을 돌려주도록 만든 가짜 객체

**Mockito**: Mock 객체를 만들고 동작을 지정·검증하는 라이브러리

**왜 필요한가**

- 서비스 테스트에 실제 DB를 쓰면 느리고, DB 상태에 따라 결과가 달라짐
- 서비스의 판단 로직(없는 글이면 예외 등)만 빠르게 검증

**테스트 대상 서비스**

```java
@Service
@RequiredArgsConstructor
public class ArticleService {
    private final ArticleRepository articleRepository;

    // id로 글 조회, 없으면 예외
    public ArticleEntity show(Long id) {
        return articleRepository.findById(id)
                .orElseThrow(() -> new IllegalArgumentException("글 없음: " + id));
    }
}
```

**아주 간단한 핵심 예시**

```java
@ExtendWith(MockitoExtension.class)
class ArticleServiceTest {

    @Mock
    ArticleRepository articleRepository;   // 가짜 Repository

    @InjectMocks
    ArticleService articleService;         // 가짜를 주입받은 실제 서비스

    // 글이 있으면 그 글을 반환
    @Test
    void show_found() {
        given(articleRepository.findById(1L))
                .willReturn(Optional.of(new ArticleEntity("제목", "내용")));

        ArticleEntity result = articleService.show(1L);

        assertThat(result.getTitle()).isEqualTo("제목");
        verify(articleRepository).findById(1L);  // 실제로 1번 호출했는지 확인
    }

    // 글이 없으면 예외
    @Test
    void show_notFound() {
        given(articleRepository.findById(99L)).willReturn(Optional.empty());

        assertThatThrownBy(() -> articleService.show(99L))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("99");
    }
}
```

**예상 결과 (실행 전)**: 두 테스트 모두 통과, DB 연결 없이 1초 이내 종료

**그 결과가 나온 이유**

- `@Mock` → `ArticleRepository` 가짜 객체 생성, 정해 두지 않은 호출은 기본값(`null`, 빈 `Optional`) 반환
- `given(...).willReturn(...)` → `findById(1L)` 호출 시 돌려줄 값 지정
- `@InjectMocks` → 생성자 주입으로 가짜 Repository를 받은 `ArticleService` 생성

| 구분 | `@Mock` | `@MockitoBean` |
|---|---|---|
| 사용 위치 | Spring 없는 단위 테스트 | Spring 컨텍스트를 띄우는 테스트 (`@WebMvcTest` 등) |
| 하는 일 | 가짜 객체 생성 | 가짜 객체를 **Spring Bean으로 등록**해 기존 Bean 대체 |
| 비고 | Mockito 기능 | Spring Boot 3.4부터 `@MockBean` 대신 사용 |

**주의점**

- import: `import static org.mockito.BDDMockito.*;` (`given`), `import static org.mockito.Mockito.*;` (`verify`)
- Mock으로 모든 것을 가짜로 만들면 실제 연동 오류(쿼리 오타 등)는 찾지 못함 → Repository는 `@DataJpaTest`로 따로 검증

---

### 6. `@WebMvcTest` + MockMvc

> **쉬운 정의:** 서버를 실제로 띄우지 않고, 가짜 HTTP 요청을 컨트롤러에 보내 응답 코드와 JSON을 확인하는 방법

**`@WebMvcTest`**: 컨트롤러·필터·`@ControllerAdvice` 같은 웹 계층 Bean만 띄우는 테스트

**MockMvc**: 가짜 HTTP 요청을 만들어 DispatcherServlet에 전달하고 응답을 검사하는 도구

**테스트 대상 컨트롤러**

```java
@RestController
@RequiredArgsConstructor
public class ArticleApiController {
    private final ArticleService articleService;

    // 글 상세 조회 API
    @GetMapping("/api/articles/{id}")
    public ArticleResponse show(@PathVariable Long id) {
        return ArticleResponse.from(articleService.show(id));
    }
}
```

**아주 간단한 핵심 예시**

```java
@WebMvcTest(ArticleApiController.class)
class ArticleApiControllerTest {

    @Autowired
    MockMvc mockMvc;

    @MockitoBean
    ArticleService articleService;  // 서비스는 가짜 Bean으로 대체

    // GET /api/articles/1 → 200과 글 제목 JSON
    @Test
    void show() throws Exception {
        given(articleService.show(1L)).willReturn(new ArticleEntity("제목", "내용"));

        mockMvc.perform(get("/api/articles/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("제목"));
    }
}
```

**예상 결과 (실행 전)**: 테스트 통과, 응답 `200` + `{"title":"제목", ...}`

**그 결과가 나온 이유**

- `@WebMvcTest(ArticleApiController.class)` → 이 컨트롤러와 MVC 구성요소만 로드, 서비스·Repository는 로드하지 않음
- 서비스가 없으면 주입 실패 → `@MockitoBean`으로 가짜 서비스 Bean 등록
- `jsonPath("$.title")` → 응답 JSON의 `title` 필드 값 검사

**POST 요청과 검증 실패 테스트**

```java
// 제목이 비어 있으면 400
@Test
void create_invalid() throws Exception {
    String json = """
            {"title": "", "content": "내용"}
            """;

    mockMvc.perform(post("/api/articles")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(json))
            .andExpect(status().isBadRequest());
}
```

**주의점**

- Spring Security가 있으면 `@WebMvcTest`에도 보안 필터가 적용 → 인증이 필요한 URL은 `@WithMockUser`를 붙여 로그인 사용자로 실행
- POST 테스트에서 CSRF가 켜져 있으면 `.with(csrf())` 추가 필요
- import: `MockMvcRequestBuilders.*`, `MockMvcResultMatchers.*` (static)

---

### 7. `@DataJpaTest`

> **쉬운 정의:** JPA 관련 Bean만 띄워서 Repository의 저장·조회 쿼리가 맞는지 실제 DB(보통 메모리 DB)로 확인하는 테스트

**`@DataJpaTest`**: Entity·Repository·DataSource 등 JPA 구성요소만 로드하고, 각 테스트를 트랜잭션 안에서 실행한 뒤 롤백하는 테스트

**아주 간단한 핵심 예시**

```java
@DataJpaTest
class ArticleRepositoryTest {

    @Autowired
    ArticleRepository articleRepository;

    // 제목 검색 쿼리 메서드가 포함 검색으로 동작하는지 확인
    @Test
    void findByTitleContaining() {
        articleRepository.save(new ArticleEntity("spring 입문", "내용"));
        articleRepository.save(new ArticleEntity("java 기초", "내용"));

        List<ArticleEntity> result = articleRepository.findByTitleContaining("spring");

        assertThat(result).hasSize(1);
        assertThat(result.get(0).getTitle()).isEqualTo("spring 입문");
    }
}
```

**예상 결과 (실행 전)**: 테스트 통과, 실행 로그에 `INSERT` 2번과 `SELECT ... WHERE title LIKE ?` 출력

**그 결과가 나온 이유**

- 기본 설정: 메모리 DB(H2)로 DataSource 교체 → 실제 운영 DB를 건드리지 않음
- 테스트가 끝나면 롤백 → 저장한 두 글은 다음 테스트에 남지 않음

**주의점**

- 쿼리 메서드 이름 오타, JPQL 문법 오류, fetch join 결과 같은 **DB와 맞물리는 부분**을 검증하는 용도
- 운영 DB가 MySQL이면 H2와 문법 차이로 결과가 다를 수 있음 → 필요하면 Testcontainers로 실제 MySQL 사용

---

### 8. `@SpringBootTest`와 테스트 롤백

#### 8.1 `@SpringBootTest`

> **쉬운 정의:** 애플리케이션 전체를 실제처럼 띄워서 컨트롤러부터 DB까지 한 번에 확인하는 테스트

**`@SpringBootTest`**: 모든 Bean을 로드하는 통합 테스트

```java
@SpringBootTest
@Transactional
class ArticleServiceIntegrationTest {

    @Autowired ArticleService articleService;
    @Autowired ArticleRepository articleRepository;

    // 서비스로 저장한 글을 Repository로 다시 조회
    @Test
    void createAndFind() {
        Long id = articleService.create("제목", "내용");

        ArticleEntity found = articleRepository.findById(id).orElseThrow();
        assertThat(found.getTitle()).isEqualTo("제목");
    }
}
```

#### 8.2 테스트의 `@Transactional`이 롤백되는 원리

> **쉬운 정의:** 테스트 메서드에 붙은 `@Transactional`은 커밋 대신 항상 롤백하도록 정해져 있음

**작동 원리**

```mermaid
sequenceDiagram
    participant T as 테스트 프레임워크
    participant M as 테스트 메서드
    participant DB as DB
    T->>DB: 트랜잭션 시작
    T->>M: 테스트 실행 (INSERT 등)
    M-->>T: 테스트 종료
    T->>DB: 롤백 (커밋하지 않음)
```

- Spring 테스트 프레임워크가 테스트마다 트랜잭션을 시작하고, 끝나면 롤백
- 서비스 메서드의 `@Transactional`은 테스트 트랜잭션에 합류(`REQUIRED`) → 함께 롤백
- 커밋이 필요한 테스트: 메서드에 `@Commit` 또는 `@Rollback(false)`

**주의점**

- `@SpringBootTest(webEnvironment = RANDOM_PORT)`로 실제 HTTP 요청을 보내면 서버가 다른 스레드에서 처리 → 테스트 트랜잭션과 무관하게 **커밋됨** → 데이터가 남음
- 롤백되는 테스트는 `flush`가 일어나지 않아 UPDATE SQL 오류를 놓칠 수 있음 → 필요하면 `entityManager.flush()` 호출
- `@SpringBootTest`는 느림 → 대부분은 단위·계층 테스트로, 핵심 흐름만 통합 테스트로 작성

---

### 9. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 구조 | given-when-then, 단위 테스트를 가장 많이 |
| AssertJ | `assertThat(실제).isEqualTo(기대)`, 예외는 `assertThatThrownBy` |
| Mockito | `@Mock` + `@InjectMocks` + `given().willReturn()` + `verify()` |
| `@MockitoBean` | Spring 컨텍스트 안의 Bean을 가짜로 교체 (Boot 3.4+) |
| `@WebMvcTest` | 웹 계층만, MockMvc로 상태 코드·JSON 검사 |
| `@DataJpaTest` | JPA만, 메모리 DB + 자동 롤백 |
| `@SpringBootTest` | 전체 로드, 느림, 테스트 `@Transactional`은 롤백 |

---

### 확인 질문

`@SpringBootTest` + `@Transactional`이 붙은 테스트 클래스에서 첫 번째 테스트가 글 1개를 저장함. 두 번째 테스트에서 `articleRepository.count()`를 호출하면 첫 번째 테스트의 글이 포함되는지와 그 이유는?

<details>
<summary>정답 보기</summary>

- 포함되지 않음
- 테스트 메서드의 `@Transactional`은 테스트가 끝날 때 커밋하지 않고 롤백 → 첫 번째 테스트의 INSERT가 취소됨
- 예외: `RANDOM_PORT`로 실제 HTTP 요청을 보내 저장했다면 서버 스레드에서 커밋되어 남음

</details>

---

## 18부 Spring MVC 심화 · Spring 심화 Week04

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week07 Spring MVC 처리 흐름, Week09 폼 바인딩·Bean Validation, Week13 REST 컨트롤러·`ResponseEntity`, 튜터 4차시 전역 예외 처리
- **예제 기준**: `articleProjectC` 게시글 REST API (`/api/articles`)
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 요청 처리 흐름 | HandlerMapping → HandlerAdapter → ArgumentResolver → HttpMessageConverter → ViewResolver |
| 예외 처리 | `@ResponseStatus`, `@ExceptionHandler`, `@RestControllerAdvice` |
| 검증 심화 | 검증 실패 응답, 커스텀 검증 어노테이션, 검증 그룹 |
| 응답 다루기 | `ResponseEntity` 헤더, 파일 다운로드 |

---

### 2. 요청 처리 전체 흐름

#### 2.1 구성요소와 순서

> **쉬운 정의:** 요청 하나가 들어오면 "누가 처리할지 찾고 → 매개변수를 만들어 호출하고 → 결과를 화면이나 JSON으로 바꾸는" 과정

**작동 원리**

```mermaid
flowchart TD
    R["HTTP 요청"] --> DS["DispatcherServlet"]
    DS --> HM["HandlerMapping<br/>처리할 컨트롤러 메서드 찾기"]
    HM --> HA["HandlerAdapter<br/>메서드 호출 담당"]
    HA --> AR["ArgumentResolver<br/>매개변수 값 만들기"]
    AR --> C["컨트롤러 메서드 실행"]
    C --> Q{"반환 방식"}
    Q -->|"뷰 이름 (@Controller)"| VR["ViewResolver<br/>템플릿 찾기"] --> V["Mustache 렌더링 → HTML"]
    Q -->|"객체 (@RestController)"| MC["HttpMessageConverter<br/>객체 → JSON"]
```

| 구성요소 | 역할 | 수업에서 본 예 |
|---|---|---|
| `HandlerMapping` | URL·HTTP 메서드로 실행할 메서드 결정 | `@GetMapping("/article/{id}")` |
| `HandlerAdapter` | 찾은 메서드를 실제로 호출 | (자동) |
| `ArgumentResolver` | 매개변수에 넣을 값 생성 | `@PathVariable`, DTO 바인딩, `Model` |
| `HttpMessageConverter` | 요청 바디 ↔ 객체 변환 | `@RequestBody`, `@RestController` 반환값 |
| `ViewResolver` | 뷰 이름 → 템플릿 파일 | `"articles/show"` → `show.mustache` |

- 수업 노트 Week07은 HandlerMapping·ViewResolver까지, 이 절은 그 사이의 매개변수·JSON 변환 단계를 추가

#### 2.2 ArgumentResolver

> **쉬운 정의:** 컨트롤러 매개변수를 보고 "이 자리에는 이 값이 들어가야 해"를 판단해 채워 주는 구성요소

**`HandlerMethodArgumentResolver`**: 컨트롤러 메서드의 매개변수 값을 만들어 주는 인터페이스

| 매개변수 | 값을 만드는 방법 |
|---|---|
| `@RequestParam String q` | 쿼리 스트링·폼 파라미터 |
| `@PathVariable Long id` | URL 경로 값 |
| `ArticleDTO dto` (`@ModelAttribute`) | 파라미터 이름 → 객체 필드 |
| `@RequestBody ArticleDTO dto` | HttpMessageConverter로 JSON → 객체 |
| `Model`, `HttpServletRequest` | Spring이 가진 객체 그대로 |
| `@AuthenticationPrincipal UserDetails user` | Spring Security의 로그인 사용자 |

**커스텀 ArgumentResolver**: 세션의 로그인 회원을 매개변수로 바로 받기

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface LoginMember { }
```

```java
public class LoginMemberArgumentResolver implements HandlerMethodArgumentResolver {

    // @LoginMember가 붙은 MemberEntity 매개변수만 처리
    @Override
    public boolean supportsParameter(MethodParameter parameter) {
        return parameter.hasParameterAnnotation(LoginMember.class)
                && parameter.getParameterType().equals(MemberEntity.class);
    }

    // 세션에서 로그인 회원을 꺼내 매개변수 값으로 사용
    @Override
    public Object resolveArgument(MethodParameter parameter, ModelAndViewContainer mav,
                                  NativeWebRequest webRequest, WebDataBinderFactory binder) {
        HttpServletRequest request = (HttpServletRequest) webRequest.getNativeRequest();
        HttpSession session = request.getSession(false);
        return session == null ? null : session.getAttribute("loginUser");
    }
}
```

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    // 커스텀 ArgumentResolver 등록
    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
        resolvers.add(new LoginMemberArgumentResolver());
    }
}
```

```java
// 사용: 매번 session.getAttribute()를 쓰지 않아도 됨
@GetMapping("/mypage")
public String mypage(@LoginMember MemberEntity member, Model model) { ... }
```

#### 2.3 HttpMessageConverter

> **쉬운 정의:** HTTP 바디의 글자(JSON 등)와 Java 객체를 서로 바꿔 주는 번역기

**`HttpMessageConverter`**: 요청 바디를 객체로 읽고, 반환 객체를 응답 바디로 쓰는 변환기

| 변환기 | 담당 형식 |
|---|---|
| `StringHttpMessageConverter` | `String` ↔ `text/plain` |
| `MappingJackson2HttpMessageConverter` | 객체 ↔ `application/json` (Jackson 사용) |
| `ByteArrayHttpMessageConverter` | `byte[]` ↔ 파일 등 바이너리 |

**아주 간단한 핵심 예시**

```java
public record ArticleResponse(Long id, String title, LocalDateTime createdAt) {}

@GetMapping("/api/articles/{id}")
public ArticleResponse show(@PathVariable Long id) {
    return new ArticleResponse(id, "첫 글", LocalDateTime.of(2026, 12, 1, 9, 0));
}
```

**예상 결과 (실행 전)**

```json
{"id": 1, "title": "첫 글", "createdAt": "2026-12-01T09:00:00"}
```

**그 결과가 나온 이유**

- `@RestController`의 반환값 → ViewResolver를 거치지 않고 HttpMessageConverter로 이동
- 요청의 `Accept`와 반환 타입을 보고 Jackson 변환기 선택 → record의 필드를 JSON으로 변환
- `LocalDateTime`은 Spring Boot 기본 설정으로 ISO 형식 문자열 변환

**주의점**

- Jackson은 getter(또는 record 접근자)로 필드를 읽음 → getter 없는 클래스는 빈 JSON `{}`
- 요청의 `Content-Type`을 처리할 변환기가 없으면 `415`, 요청한 `Accept` 형식으로 응답할 수 없으면 `406`

---

### 3. 예외 처리 3단계

> **쉬운 정의:** 예외가 났을 때 500 오류 화면 대신, 상황에 맞는 상태 코드와 메시지로 바꿔 응답하는 방법

#### 3.1 `@ResponseStatus`: 예외 클래스에 상태 코드 지정

```java
// 이 예외가 컨트롤러 밖으로 던져지면 404 응답
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ArticleNotFoundException extends RuntimeException {
    public ArticleNotFoundException(Long id) {
        super("글 없음: " + id);
    }
}
```

- 가장 간단하지만 응답 바디 형식은 Spring Boot 기본 오류 형식으로 고정

#### 3.2 `@ExceptionHandler`: 컨트롤러 안에서 처리

```java
@RestController
public class ArticleApiController {

    // 이 컨트롤러에서 발생한 ArticleNotFoundException 처리
    @ExceptionHandler(ArticleNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ArticleNotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorResponse("ARTICLE_NOT_FOUND", e.getMessage()));
    }
}
```

- 그 컨트롤러 안에서 발생한 예외에만 적용

#### 3.3 `@RestControllerAdvice`: 전역 처리

**`@RestControllerAdvice`**: 모든 컨트롤러의 예외를 한곳에서 처리하는 클래스 지정 (`@ControllerAdvice` + `@ResponseBody`)

```java
public record ErrorResponse(String code, String message) {}
```

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // 글 없음 → 404
    @ExceptionHandler(ArticleNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ArticleNotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorResponse("ARTICLE_NOT_FOUND", e.getMessage()));
    }

    // 예상하지 못한 모든 예외 → 500, 내부 메시지는 로그에만
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnknown(Exception e) {
        log.error("처리되지 않은 예외", e);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(new ErrorResponse("SERVER_ERROR", "서버 오류가 발생했습니다"));
    }
}
```

**예상 결과 (실행 전)**: `GET /api/articles/999` → `404` + `{"code":"ARTICLE_NOT_FOUND","message":"글 없음: 999"}`

**그 결과가 나온 이유**

- 서비스에서 던진 `ArticleNotFoundException`이 컨트롤러 밖으로 전파
- DispatcherServlet이 예외 처리기를 찾음: 컨트롤러 안의 `@ExceptionHandler` → `@RestControllerAdvice` 순서
- 여러 핸들러가 맞으면 더 구체적인 예외 타입(`ArticleNotFoundException`)이 `Exception`보다 우선

| 방식 | 적용 범위 | 응답 바디 지정 | 사용 시점 |
|---|---|---|---|
| `@ResponseStatus` | 예외 클래스 | 불가 (기본 형식) | 상태 코드만 바꾸면 될 때 |
| `@ExceptionHandler` | 그 컨트롤러 | 가능 | 한 컨트롤러만의 특별한 처리 |
| `@RestControllerAdvice` | 전체 컨트롤러 | 가능 | 응답 형식을 통일할 때 (기본 선택) |

**주의점**

- 아무 처리도 없으면 Spring Boot 기본 오류 처리(`/error`, `BasicErrorController`)가 응답 → 화면은 Whitelabel Error Page, API는 기본 JSON
- `@ExceptionHandler(Exception.class)`에서 `e.getMessage()`를 그대로 응답하면 SQL·내부 구조 노출 위험
- Spring 6의 표준 오류 형식 `ProblemDetail`(RFC 9457)을 반환하는 방법도 있음

---

### 4. 검증 심화

#### 4.1 검증 실패 응답 만들기

> **쉬운 정의:** `@Valid` 검사에 실패했을 때 어떤 필드가 왜 틀렸는지 JSON으로 알려 주는 응답

- `@RequestBody @Valid` 실패 → `MethodArgumentNotValidException` 발생 → 처리하지 않으면 `400` + 기본 오류 형식
- 프론트엔드가 입력칸마다 오류를 표시하려면 필드별 메시지가 필요

```java
public record ArticleRequest(
        @NotBlank(message = "제목은 필수") String title,
        @Size(max = 1000, message = "내용은 1000자 이하") String content) {}
```

```java
// GlobalExceptionHandler 안: 검증 실패 → 400 + 필드별 메시지
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException e) {
    Map<String, String> errors = new LinkedHashMap<>();

    // 실패한 필드마다 이름과 메시지 저장
    for (FieldError fe : e.getBindingResult().getFieldErrors()) {
        errors.put(fe.getField(), fe.getDefaultMessage());
    }
    return ResponseEntity.badRequest().body(errors);
}
```

**예상 결과 (실행 전)**: `{"title": "", "content": "..."}` 전송 → `400` + `{"title": "제목은 필수"}`

**주의점**

- 폼(`@ModelAttribute`) 검증 실패는 `BindException`, `@RequestBody`는 `MethodArgumentNotValidException` (Spring 6에서는 후자가 전자를 상속)
- 매개변수에 `BindingResult`를 함께 받으면 예외가 발생하지 않고 결과가 `BindingResult`에 담김 (수업 노트 Week09 보충)

#### 4.2 커스텀 검증 어노테이션

> **쉬운 정의:** 기본 어노테이션으로 표현할 수 없는 규칙을 `@NotBlank`처럼 쓸 수 있는 새 어노테이션으로 만드는 것

**아주 간단한 핵심 예시**: 아이디로 `admin` 사용 금지

```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = NotReservedValidator.class)
public @interface NotReserved {
    String message() default "사용할 수 없는 아이디";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

```java
public class NotReservedValidator implements ConstraintValidator<NotReserved, String> {
    private static final Set<String> RESERVED = Set.of("admin", "root", "system");

    // 예약어 목록에 없으면 통과 (null은 @NotBlank가 따로 검사)
    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value == null || !RESERVED.contains(value.toLowerCase());
    }
}
```

```java
public record SignupRequest(@NotBlank @NotReserved String username, @NotBlank String password) {}
```

**예상 결과 (실행 전)**: `username = "Admin"` → 검증 실패, 메시지 `사용할 수 없는 아이디`

- `message`, `groups`, `payload` 세 속성은 Bean Validation 규칙상 필수

#### 4.3 검증 그룹

> **쉬운 정의:** 같은 DTO라도 "등록할 때"와 "수정할 때" 다른 검사 규칙을 적용하는 방법

```java
public interface OnCreate { }
public interface OnUpdate { }

public class ArticleForm {
    @NotNull(groups = OnUpdate.class)   // 수정할 때만 id 필수
    private Long id;

    @NotBlank(groups = {OnCreate.class, OnUpdate.class})
    private String title;
}
```

```java
@PostMapping("/api/articles")
public ArticleResponse create(@RequestBody @Validated(OnCreate.class) ArticleForm form) { ... }
```

- 그룹은 `@Valid`가 아니라 Spring의 `@Validated(그룹.class)`로 지정
- 실무에서는 그룹 대신 `ArticleCreateRequest`, `ArticleUpdateRequest`처럼 **요청별 DTO를 나누는 방식**이 더 읽기 쉬워 많이 사용

---

### 5. `ResponseEntity` 헤더와 파일 다운로드

#### 5.1 헤더 설정

> **쉬운 정의:** 응답의 상태 코드·헤더·바디를 직접 조립하는 응답 상자 (수업 노트 Week13)

```java
// 생성 성공: 201 + Location 헤더(새 글 주소) + 바디
@PostMapping("/api/articles")
public ResponseEntity<ArticleResponse> create(@RequestBody @Valid ArticleRequest req) {
    ArticleResponse saved = articleService.create(req);
    return ResponseEntity
            .created(URI.create("/api/articles/" + saved.id()))
            .body(saved);
}
```

**예상 결과 (실행 전)**

```http
HTTP/1.1 201 Created
Location: /api/articles/7
Content-Type: application/json

{"id":7,"title":"새 글","createdAt":"..."}
```

| 메서드 | 결과 |
|---|---|
| `ResponseEntity.ok(body)` | `200` |
| `ResponseEntity.created(uri).body(body)` | `201` + `Location` |
| `ResponseEntity.noContent().build()` | `204` |
| `ResponseEntity.status(코드).header(이름, 값).body(body)` | 직접 지정 |

#### 5.2 파일 다운로드

> **쉬운 정의:** 응답 바디에 파일 내용을 담고, 헤더로 "화면에 띄우지 말고 이 이름으로 저장해"라고 알려 주는 것

```java
// 첨부파일 다운로드: DB에 저장된 id로만 파일을 찾음
@GetMapping("/api/files/{id}")
public ResponseEntity<Resource> download(@PathVariable Long id) throws MalformedURLException {
    FileEntity file = fileRepository.findById(id).orElseThrow();
    Resource resource = new UrlResource(Path.of("/uploads", file.getSavedName()).toUri());

    ContentDisposition disposition = ContentDisposition.attachment()
            .filename(file.getOriginalName(), StandardCharsets.UTF_8)  // 한글 파일명 인코딩
            .build();

    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, disposition.toString())
            .contentType(MediaType.APPLICATION_OCTET_STREAM)
            .body(resource);
}
```

**예상 결과 (실행 전)**: 브라우저가 파일을 화면에 열지 않고 `원본파일명.pdf`로 저장

**그 결과가 나온 이유**

- `Content-Disposition: attachment` → 브라우저에 "다운로드"로 처리하라는 지시
- `Resource` 반환 → `ResourceHttpMessageConverter`가 파일 내용을 바디에 씀

**주의점**

- 요청 파라미터의 파일 이름으로 경로를 만들면 경로 조작 공격 → DB의 id로 저장 이름을 찾아 사용 (수업 노트 Week05 보충)
- 한글 파일명은 `filename(이름, UTF_8)`으로 인코딩하지 않으면 깨짐

---

### 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 처리 흐름 | 찾기(HandlerMapping) → 호출(HandlerAdapter) → 매개변수(ArgumentResolver) → 변환(MessageConverter 또는 ViewResolver) |
| ArgumentResolver | 매개변수 값을 만드는 구성요소, 직접 만들어 등록 가능 |
| MessageConverter | `@RequestBody`·`@RestController` 반환값 ↔ JSON, 415·406 |
| 예외 처리 | 기본은 `@RestControllerAdvice`, 구체적인 예외 타입이 우선 |
| 검증 실패 | `MethodArgumentNotValidException` → 필드별 메시지 400 |
| 커스텀 검증 | 어노테이션 + `ConstraintValidator` |
| 응답 | `created()`·`noContent()`, 다운로드는 `Content-Disposition: attachment` |

---

### 확인 질문

`@RestController`의 메서드가 `ArticleResponse` 객체를 반환할 때, 이 객체를 JSON으로 바꾸는 구성요소는 무엇이며 ViewResolver를 거치는지?

<details>
<summary>정답 보기</summary>

- `HttpMessageConverter` 중 `MappingJackson2HttpMessageConverter`(Jackson)가 JSON으로 변환
- ViewResolver는 거치지 않음 → `@ResponseBody`(또는 `@RestController`) 반환값은 뷰 이름이 아니라 응답 바디로 처리

</details>

---

## 19부 트랜잭션 심화 · Spring 심화 Week05

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week10 DB 저장, Week13 서비스 레이어·`@Transactional`·AOP 프록시
- **예제 기준**: `articleProjectC` 게시글·회원·포인트 서비스
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 전파 | 이미 트랜잭션이 있을 때 새 메서드가 합류할지, 따로 시작할지 |
| 롤백 규칙 | 어떤 예외에서 롤백되는지, `rollbackFor`·`readOnly` |
| 격리 수준 | 동시에 실행되는 트랜잭션이 서로의 변경을 어디까지 보는지 |
| 락 | 동시 수정으로 값이 사라지는 문제와 낙관적·비관적 락 |

---

### 2. 물리 트랜잭션과 논리 트랜잭션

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

### 3. 전파 (Propagation)

> **쉬운 정의:** 트랜잭션 안에서 다른 `@Transactional` 메서드를 부를 때 "같은 배에 탈지, 새 배를 띄울지" 정하는 규칙

#### 3.1 REQUIRED (기본값)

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

#### 3.2 REQUIRES_NEW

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

#### 3.3 전파 옵션 비교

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

#### 3.4 상황별 결과

| 바깥 (`REQUIRED`) | 안쪽 | 안쪽 예외 처리 | 결과 |
|---|---|---|---|
| 정상 | `REQUIRED`, 예외 | 바깥이 잡지 않음 | 전체 롤백 |
| 정상 | `REQUIRED`, 예외 | 바깥이 잡음 | 전체 롤백 + `UnexpectedRollbackException` |
| 정상 | `REQUIRES_NEW`, 예외 | 바깥이 잡음 | 안쪽만 롤백, 바깥 commit |
| 예외 | `REQUIRES_NEW`, 정상 | - | 안쪽 commit 유지, 바깥 롤백 |

---

### 4. 롤백 규칙과 readOnly

#### 4.1 기본 롤백 규칙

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

#### 4.2 readOnly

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

### 5. 격리 수준 (Isolation)

> **쉬운 정의:** 동시에 실행 중인 다른 트랜잭션의 "아직 commit 안 된 변경"이나 "중간에 commit된 변경"을 내가 볼 수 있는지 정하는 단계

#### 5.1 동시성 문제 3가지

| 문제 | 설명 |
|---|---|
| **Dirty Read** | 다른 트랜잭션이 commit하지 않은 값을 읽음 → 그쪽이 롤백하면 없는 값을 본 셈 |
| **Non-Repeatable Read** | 같은 행을 두 번 읽었는데 중간에 다른 트랜잭션이 수정·commit해서 값이 다름 |
| **Phantom Read** | 같은 조건으로 두 번 조회했는데 중간에 추가된 행이 새로 보임 |

#### 5.2 격리 수준 4단계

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

### 6. 동시 수정과 락

#### 6.1 갱신 분실 (Lost Update)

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

#### 6.2 낙관적 락 (`@Version`)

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

#### 6.3 비관적 락 (`@Lock`)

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

#### 6.4 낙관적 락과 비관적 락 비교

| 구분 | 낙관적 락 | 비관적 락 |
|---|---|---|
| 방법 | `@Version` 컬럼 비교 | `SELECT ... FOR UPDATE` |
| 충돌 시 | 나중 요청이 예외 | 나중 요청이 대기 |
| 장점 | DB 락 없음, 동시 처리량 높음 | 충돌을 확실히 막음 |
| 단점 | 재시도 처리 필요 | 대기·데드락 위험 |
| 적합한 곳 | 게시글 수정처럼 충돌이 드문 곳 | 재고 차감·좌석 예약처럼 충돌이 잦은 곳 |

---

### 7. 핵심 정리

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

### 확인 질문

`ArticleService.write()`(`@Transactional`) 안에서 `LogService.saveLog()`(`REQUIRES_NEW`)를 먼저 호출한 뒤, `write()`에서 `RuntimeException`이 발생했다. 로그와 글은 각각 DB에 남는지?

<details>
<summary>정답 보기</summary>

- 로그: 남음 → `saveLog()`는 별도 물리 트랜잭션으로 이미 commit
- 글: 남지 않음 → `write()`의 트랜잭션은 언체크 예외로 롤백

</details>

---

## 20부 Spring Core 심화 · Spring 심화 Week06

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week07 IoC·DI 이론, Week10 IoC·DI·`@Autowired`·생성자 주입
- **예제 기준**: `articleProjectC`에 결제 기능을 붙인다고 가정한 `PaymentService`
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 컨테이너 | `ApplicationContext`, Bean 등록 방식 2가지 |
| 같은 타입 여러 Bean | `@Primary`, `@Qualifier`, `List`·`Map` 주입 |
| 환경별 Bean | `@Profile` |
| 생명주기 | `@PostConstruct`, `@PreDestroy` |

---

### 2. ApplicationContext

> **쉬운 정의:** Spring이 만든 객체(Bean)를 보관하고, 필요한 곳에 꽂아 주는 큰 상자

**`ApplicationContext`**: Bean 생성·의존관계 주입·생명주기 관리를 담당하는 Spring 컨테이너 인터페이스

- `SpringApplication.run(ArticleProjectCApplication.class, args)`의 반환값이 `ApplicationContext`
- Bean은 기본적으로 **싱글톤** → 컨테이너 안에 타입별로 객체 1개만 만들어 모든 곳에서 공유
- 싱글톤이므로 Bean에 요청마다 바뀌는 값을 필드로 두면 사용자끼리 값이 섞임 → 상태 없는(stateless) 설계

```java
// Bean 직접 꺼내 보기 (학습용, 실무 코드는 주입 사용)
ConfigurableApplicationContext ctx = SpringApplication.run(ArticleProjectCApplication.class, args);
ArticleService s1 = ctx.getBean(ArticleService.class);
ArticleService s2 = ctx.getBean(ArticleService.class);
System.out.println(s1 == s2);
```

**예상 결과 (실행 전)**: `true` → 같은 객체

---

### 3. Bean 등록 방식 2가지

#### 3.1 `@Component` 스캔과 `@Configuration` + `@Bean`

> **쉬운 정의:** 내가 만든 클래스는 어노테이션을 붙여 자동 등록, 남이 만든 클래스는 설정 클래스에서 직접 만들어 등록

```java
// 방식 1: 컴포넌트 스캔 → @Service·@Repository·@Controller도 @Component 포함
@Service
public class ArticleService { ... }
```

```java
// 방식 2: 설정 클래스에서 직접 생성
@Configuration
public class AppConfig {

    // 외부 라이브러리 객체는 클래스에 어노테이션을 붙일 수 없어 @Bean으로 등록
    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper().registerModule(new JavaTimeModule());
    }
}
```

| 구분 | `@Component` 스캔 | `@Configuration` + `@Bean` |
|---|---|---|
| 붙이는 곳 | 클래스 | 설정 클래스의 메서드 |
| 대상 | 내가 작성한 클래스 | 외부 라이브러리, 생성 과정이 복잡한 객체 |
| 스캔 범위 | 메인 클래스 패키지(`com.dongyang.articleProjectC`)와 하위 | 설정 클래스가 스캔되면 등록 |

#### 3.2 `@Configuration`이 싱글톤을 보장하는 방법

```java
@Configuration
public class AppConfig {
    @Bean
    public MemberRepository memberRepository() { return new MemberRepository(); }

    @Bean
    public MemberService memberService() {
        return new MemberService(memberRepository());   // 메서드를 직접 호출
    }

    @Bean
    public OrderService orderService() {
        return new OrderService(memberRepository());    // 또 호출
    }
}
```

**예상 결과 (실행 전)**: `MemberRepository`는 1개만 생성, 두 서비스가 같은 객체를 공유

**그 결과가 나온 이유**

- Spring은 `AppConfig`를 그대로 쓰지 않고 CGLIB로 만든 자식 클래스(프록시)를 Bean으로 등록
- 프록시의 `memberRepository()`는 "컨테이너에 이미 있으면 그것을 반환, 없으면 생성"
- `@Configuration` 없이 `@Bean`만 쓰면 이 처리가 없어 `new`가 두 번 실행 → 싱글톤 깨짐

---

### 4. 같은 타입의 Bean이 여러 개일 때

#### 4.1 문제 상황

```mermaid
classDiagram
    class PaymentService {
        <<interface>>
        +pay(int amount)
    }
    class CardPaymentService
    class AccountPaymentService
    PaymentService <|.. CardPaymentService
    PaymentService <|.. AccountPaymentService
```

```java
@Service
public class CardPaymentService implements PaymentService { ... }

@Service
public class AccountPaymentService implements PaymentService { ... }

@Service
@RequiredArgsConstructor
public class OrderService {
    private final PaymentService paymentService;   // 어느 쪽?
}
```

**예상 결과 (실행 전)**: 애플리케이션 시작 실패, `NoUniqueBeanDefinitionException` (`expected single matching bean but found 2`)

**그 결과가 나온 이유**: 타입 `PaymentService`에 맞는 Bean이 2개라 Spring이 하나를 고를 수 없음

#### 4.2 해결 방법

> **쉬운 정의:** "기본은 이것"이라고 정해 두거나(`@Primary`), 주입받는 쪽에서 이름을 콕 집어 고르는(`@Qualifier`) 방법

```java
// 방법 1: 기본으로 쓸 Bean 지정
@Service
@Primary
public class CardPaymentService implements PaymentService { ... }
```

```java
// 방법 2: 주입 지점에서 Bean 이름 지정 (생성자를 직접 작성)
@Service
public class RefundService {
    private final PaymentService paymentService;

    public RefundService(@Qualifier("accountPaymentService") PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

```java
// 방법 3: 전부 주입받아 상황에 따라 선택
@Service
@RequiredArgsConstructor
public class PaymentRouter {
    private final Map<String, PaymentService> services;   // 키: Bean 이름

    // 결제 수단 이름으로 구현체 선택
    public void pay(String type, int amount) {
        PaymentService service = services.get(type + "PaymentService");
        if (service == null) {
            throw new IllegalArgumentException("지원하지 않는 결제: " + type);
        }
        service.pay(amount);
    }
}
```

| 방법 | 동작 | 우선순위 |
|---|---|---|
| `@Primary` | 기본 Bean 지정 | 낮음 |
| `@Qualifier("이름")` | 주입 지점에서 지정 | `@Primary`보다 높음 |
| `List<T>`, `Map<String, T>` | 해당 타입 Bean 전부 주입 | 오류 없음 |

**주의점**

- Bean 기본 이름은 클래스 이름의 첫 글자를 소문자로 바꾼 것 (`CardPaymentService` → `cardPaymentService`)
- Lombok `@RequiredArgsConstructor`가 만든 생성자에는 필드의 `@Qualifier`가 기본으로 복사되지 않음 → 생성자를 직접 작성하거나 `lombok.config` 설정 필요

---

### 5. `@Profile`: 환경별 Bean

> **쉬운 정의:** 개발할 때와 운영할 때 서로 다른 Bean을 쓰도록 스위치를 다는 기능

```java
@Service
@Profile("dev")      // 개발: 실제 결제 없이 로그만
public class FakePaymentService implements PaymentService { ... }

@Service
@Profile("prod")     // 운영: 실제 결제 API 호출
public class CardPaymentService implements PaymentService { ... }
```

```yaml
# application.yml
spring:
  profiles:
    active: dev
```

**예상 결과 (실행 전)**: `active: dev` → `FakePaymentService`만 등록, 주입 충돌 없음

- 실행 시 변경: `java -jar app.jar --spring.profiles.active=prod`
- 설정 파일도 `application-dev.yml`, `application-prod.yml`로 나누면 프로파일에 맞는 파일이 추가로 적용 (Week07 설정 우선순위)

---

### 6. Bean 생명주기

> **쉬운 정의:** Bean이 만들어진 직후 준비 작업, 컨테이너가 닫히기 직전 정리 작업을 끼워 넣는 시점

**작동 원리**

```mermaid
flowchart LR
    A["객체 생성<br/>(생성자)"] --> B["의존관계 주입"]
    B --> C["초기화 콜백<br/>@PostConstruct"]
    C --> D["사용"]
    D --> E["소멸 전 콜백<br/>@PreDestroy"]
    E --> F["컨테이너 종료"]
```

```java
@Component
public class UploadDirInitializer {

    @Value("${app.upload.dir}")
    private String uploadDir;

    // 주입이 끝난 뒤 실행: 생성자 시점에는 uploadDir이 아직 null
    @PostConstruct
    public void init() throws IOException {
        Files.createDirectories(Path.of(uploadDir));
        log.info("업로드 폴더 준비: {}", uploadDir);
    }

    // 애플리케이션 종료 직전 실행
    @PreDestroy
    public void close() {
        log.info("업로드 정리 작업");
    }
}
```

**예상 결과 (실행 전)**: 시작 로그에 `업로드 폴더 준비: ...`, 정상 종료 시 `업로드 정리 작업`

**그 결과가 나온 이유**

- 필드 주입(`@Value`)은 생성자 실행 **뒤**에 일어남 → 주입값을 쓰는 준비 작업은 `@PostConstruct`에서
- 생성자 주입으로 받은 값은 생성자 안에서도 바로 사용 가능

**외부 라이브러리 객체**: 클래스를 고칠 수 없으므로 `@Bean(initMethod = "start", destroyMethod = "close")`로 지정

**주의점**

- `kill -9`처럼 강제 종료하면 `@PreDestroy`는 실행되지 않음
- `@PostConstruct`는 `jakarta.annotation` 패키지 (Spring Boot 3 기준)

---

### 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| ApplicationContext | Bean 보관 상자, 기본 싱글톤 → Bean은 상태 없이 |
| 등록 방식 | 내 클래스는 `@Component`, 외부 객체는 `@Bean` |
| `@Configuration` | CGLIB 프록시로 `@Bean` 메서드를 여러 번 불러도 싱글톤 |
| 여러 Bean | `NoUniqueBeanDefinitionException` → `@Primary`, `@Qualifier`, `List`·`Map` |
| `@Profile` | 환경별 Bean 선택, `spring.profiles.active` |
| 생명주기 | 생성 → 주입 → `@PostConstruct` → 사용 → `@PreDestroy` |

---

### 확인 질문

`CardPaymentService`와 `AccountPaymentService`가 모두 `@Service`로 등록되어 있고 `@Primary`·`@Qualifier`가 없다. `OrderService`가 생성자로 `PaymentService` 하나를 주입받으면 어떻게 되는지?

<details>
<summary>정답 보기</summary>

- 애플리케이션 시작 단계에서 `NoUniqueBeanDefinitionException` 발생, 실행 실패
- 해결: 한쪽에 `@Primary`, 주입 지점에 `@Qualifier`, 또는 `@Profile`로 하나만 등록

</details>

---

## 21부 Spring Boot 심화 · Spring 심화 Week07

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week08 Spring Boot 프로젝트 생성·`application.properties`, Week10 DB 연결 설정
- **예제 기준**: `articleProjectC`의 메인 클래스 `ArticleProjectCApplication`과 업로드 설정
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 시작 구조 | `@SpringBootApplication` 3가지 구성 |
| 자동 설정 | 조건부 Bean 등록, 조건 평가 보고서 |
| 의존성·실행 | starter, 버전 관리, 내장 Tomcat, 실행 가능한 jar |
| 설정값 | `@ConfigurationProperties`, 설정 우선순위 |
| 운영 | Actuator 상태 확인 |

---

### 2. `@SpringBootApplication`

> **쉬운 정의:** "설정 클래스 + 자동 설정 켜기 + 이 패키지 아래 스캔"을 한 번에 붙이는 어노테이션

```java
@SpringBootApplication
public class ArticleProjectCApplication {
    public static void main(String[] args) {
        SpringApplication.run(ArticleProjectCApplication.class, args);
    }
}
```

| 포함된 어노테이션 | 역할 |
|---|---|
| `@SpringBootConfiguration` | 이 클래스도 설정 클래스 (`@Configuration`) |
| `@EnableAutoConfiguration` | 자동 설정 켜기 |
| `@ComponentScan` | 이 클래스의 패키지(`com.dongyang.articleProjectC`)와 하위 패키지 스캔 |

**주의점**: 메인 클래스보다 바깥 패키지(예: `com.dongyang.other`)에 만든 `@Service`는 스캔되지 않음 → 메인 클래스는 최상위 패키지에 두기

---

### 3. 자동 설정 (Auto Configuration)

#### 3.1 동작 방식

> **쉬운 정의:** "이 라이브러리가 있고, 개발자가 직접 만든 Bean이 없으면" Spring Boot가 알아서 Bean을 만들어 주는 기능

**작동 원리**

```mermaid
flowchart TD
    A["@EnableAutoConfiguration"] --> B["AutoConfiguration.imports 파일에서<br/>자동 설정 클래스 목록 읽기"]
    B --> C{"조건 검사<br/>@Conditional..."}
    C -->|"통과"| D["Bean 등록<br/>예: DataSource, JdbcTemplate"]
    C -->|"실패"| E["건너뜀"]
```

- 목록 위치: 각 라이브러리 jar의 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`
- 예: `spring-boot-starter-data-jpa` 추가 → `DataSourceAutoConfiguration`, `HibernateJpaAutoConfiguration` 조건 통과 → DB 연결·`EntityManager` 자동 준비

#### 3.2 주요 조건 어노테이션

| 어노테이션 | 통과 조건 |
|---|---|
| `@ConditionalOnClass(X.class)` | 클래스패스에 `X`가 있음 (의존성 추가됨) |
| `@ConditionalOnMissingBean(X.class)` | 개발자가 `X` 타입 Bean을 등록하지 않음 |
| `@ConditionalOnProperty("a.b")` | 설정값 `a.b`가 조건에 맞음 |
| `@ConditionalOnWebApplication` | 웹 애플리케이션으로 실행 중 |

**아주 간단한 핵심 예시**

```java
@Configuration
public class DbConfig {
    // 직접 DataSource를 등록
    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:mysql://localhost:3306/article");
        ds.setUsername("article_user");
        ds.setPassword(System.getenv("DB_PASSWORD"));
        return ds;
    }
}
```

**예상 결과 (실행 전)**: 컨테이너에 `DataSource`는 이 Bean 1개만 존재, `application.yml`의 `spring.datasource.*` 값은 사용되지 않음

**그 결과가 나온 이유**: 자동 설정의 `DataSource` 등록에 `@ConditionalOnMissingBean`이 붙어 있어, 개발자 Bean이 있으면 건너뜀 → **개발자 설정이 항상 우선**

#### 3.3 조건 평가 보고서

```properties
# application.properties
debug=true
```

- 시작 로그에 `CONDITIONS EVALUATION REPORT` 출력
- `Positive matches`: 적용된 자동 설정과 이유
- `Negative matches`: 건너뛴 자동 설정과 이유 → "왜 이 Bean이 없지?"를 확인할 때 사용

---

### 4. starter와 실행 방식

#### 4.1 starter와 버전 관리

> **쉬운 정의:** 기능 하나에 필요한 라이브러리 묶음을 한 줄로 추가하고, 서로 맞는 버전은 Spring Boot가 정해 주는 방식

```groovy
plugins {
    id 'org.springframework.boot' version '3.4.0'
    id 'io.spring.dependency-management' version '1.1.6'
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'        // MVC + Jackson + 내장 Tomcat
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'   // JPA + Hibernate + HikariCP
    runtimeOnly 'com.mysql:mysql-connector-j'                                // 버전 생략
}
```

- **BOM(Bill of Materials)**: 라이브러리별로 검증된 버전 목록 → Spring Boot 버전 하나만 정하면 나머지 버전 자동 결정
- 버전을 직접 적으면 BOM 값을 덮어씀 → 호환성 문제 가능, 꼭 필요할 때만

#### 4.2 내장 Tomcat과 실행 가능한 jar

> **쉬운 정의:** 서버 프로그램(Tomcat)을 따로 설치하지 않고, 애플리케이션 안에 넣어 `java -jar` 한 줄로 실행하는 방식

```bash
./gradlew bootJar
java -jar build/libs/articleProjectC-0.0.1-SNAPSHOT.jar
```

| 구분 | 수업 노트 Week03 Servlet 방식 | Spring Boot 방식 |
|---|---|---|
| 서버 | Tomcat 따로 설치 | 내장 Tomcat |
| 배포 파일 | war를 Tomcat에 배치 | 실행 가능한 jar |
| 실행 | Tomcat 시작 | `java -jar` |

- 포트 변경: `server.port=8081`

---

### 5. 설정값 다루기

#### 5.1 `@ConfigurationProperties`

> **쉬운 정의:** 설정 파일의 값 묶음을 타입이 정해진 객체 하나로 받아 쓰는 방법

```yaml
# application.yml
app:
  upload:
    dir: /var/article/uploads
    max-count: 5
```

```java
// app.upload.* 값을 record로 받음 (max-count → maxCount 자동 매핑)
@ConfigurationProperties(prefix = "app.upload")
public record UploadProperties(String dir, int maxCount) {}
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan          // @ConfigurationProperties 클래스 등록
public class ArticleProjectCApplication { ... }
```

```java
@Service
@RequiredArgsConstructor
public class FileService {
    private final UploadProperties uploadProperties;

    // 설정된 개수를 넘으면 거부
    public void check(List<MultipartFile> files) {
        if (files.size() > uploadProperties.maxCount()) {
            throw new IllegalArgumentException("파일은 최대 " + uploadProperties.maxCount() + "개");
        }
    }
}
```

**예상 결과 (실행 전)**: 파일 6개 업로드 → `파일은 최대 5개` 예외

| 구분 | `@Value("${app.upload.dir}")` | `@ConfigurationProperties` |
|---|---|---|
| 단위 | 값 하나 | 관련 값 묶음 |
| 타입 변환·검증 | 제한적 | 객체 필드 타입으로 변환, `@Validated`로 검증 가능 |
| 이름 규칙 | 정확히 일치 | `max-count`, `maxCount`, `MAX_COUNT` 모두 매핑 |
| 사용 시점 | 값 한두 개 | 기능별 설정 묶음 |

#### 5.2 설정 우선순위

> **쉬운 정의:** 같은 설정이 여러 곳에 있을 때 "나중에, 더 바깥에서 준 값"이 이김

| 순위 (높음 → 낮음) | 위치 | 예 |
|---|---|---|
| 1 | 명령줄 인수 | `--server.port=9000` |
| 2 | OS 환경 변수 | `SERVER_PORT=9000` |
| 3 | 프로파일 설정 파일 | `application-prod.yml` |
| 4 | 기본 설정 파일 | `application.yml` |

- 활용: 비밀번호는 파일에 쓰지 않고 환경 변수로 주입 → `spring.datasource.password=${DB_PASSWORD}`
- `application.properties`와 `application.yml`이 같은 위치에 함께 있으면 `.properties`가 우선

---

### 6. Actuator

> **쉬운 정의:** 애플리케이션이 살아 있는지, 상태가 어떤지 외부에서 확인할 수 있는 URL을 열어 주는 기능

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info   # 공개할 엔드포인트만 지정
```

**예상 결과 (실행 전)**: `GET /actuator/health` → `200` + `{"status":"UP"}` (DB 연결이 끊기면 `DOWN`, `503`)

| 엔드포인트 | 내용 |
|---|---|
| `/actuator/health` | 애플리케이션·DB 등 상태 |
| `/actuator/info` | 앱 정보 |
| `/actuator/metrics` | 메모리·요청 수 등 지표 |
| `/actuator/env` | 설정값 전체 (민감 정보 포함 가능) |

**주의점**

- 기본으로 웹에 공개되는 것은 `health`뿐 → `include: "*"`로 전부 열면 설정·환경 변수 노출 위험
- 운영에서는 Spring Security로 `/actuator/**` 접근 제한 또는 별도 포트(`management.server.port`) 사용

---

### 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| `@SpringBootApplication` | 설정 + 자동 설정 + 컴포넌트 스캔, 메인 클래스는 최상위 패키지 |
| 자동 설정 | 조건부 등록, 개발자 Bean이 있으면 물러남(`@ConditionalOnMissingBean`) |
| `debug=true` | 조건 평가 보고서로 적용·제외 이유 확인 |
| starter·BOM | 기능 묶음 + 버전 자동 관리 |
| 실행 | 내장 Tomcat, `java -jar` |
| 설정값 | 묶음은 `@ConfigurationProperties`, 명령줄 > 환경 변수 > 파일 |
| Actuator | `/actuator/health`, 공개 범위 최소화 |

---

### 확인 질문

`application.yml`에 `spring.datasource.url`을 적어 두고, 설정 클래스에서 `@Bean DataSource`를 직접 등록했다. 애플리케이션은 어느 `DataSource`를 사용하는지?

<details>
<summary>정답 보기</summary>

- 직접 등록한 `DataSource`만 사용
- 자동 설정의 `DataSource`는 `@ConditionalOnMissingBean` 조건에 걸려 만들어지지 않음 → `spring.datasource.url`은 쓰이지 않음

</details>

---

## 22부 AOP 심화 · Spring 심화 Week08

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week13 AOP 개념·`@Aspect`·프록시, 필터·인터셉터와 비교
- **예제 기준**: `articleProjectC`의 서비스 메서드 실행 시간 측정
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 용어 | Aspect, Advice, Pointcut, JoinPoint, Target |
| Advice 종류 | `@Before`, `@AfterReturning`, `@AfterThrowing`, `@After`, `@Around` |
| 포인트컷 | `execution`, `within`, `@annotation`, 조합 |
| 한계 | 자기 호출, `private`·`final` 메서드 |

---

### 2. AOP 용어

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

### 3. Advice 5종

| 어노테이션 | 실행 시점 | 사용 예 |
|---|---|---|
| `@Before` | 메서드 실행 전 | 입력값 로그 |
| `@AfterReturning` | 정상 반환 후 | 반환값 로그 |
| `@AfterThrowing` | 예외 발생 후 | 오류 알림 |
| `@After` | 정상·예외 상관없이 끝난 후 (`finally`) | 자원 정리 |
| `@Around` | 실행 전후 전체, 실행 여부까지 제어 | 시간 측정, 재시도 |

#### 3.1 `@Around`로 실행 시간 측정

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

### 4. 포인트컷 표현식

#### 4.1 `execution` 문법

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

#### 4.2 `@Pointcut` 재사용과 조합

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

### 5. 커스텀 어노테이션으로 적용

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

### 6. Aspect 순서와 한계

#### 6.1 `@Order`

- Aspect가 여러 개면 실행 순서가 보장되지 않음 → `@Order(숫자)`를 클래스에 지정, **숫자가 작을수록 바깥**(먼저 시작, 나중에 끝)
- 예: `@Order(1)` 트랜잭션 로그 → `@Order(2)` 시간 측정
- `@Transactional`도 AOP로 동작 → 직접 만든 Aspect와 순서 관계가 결과에 영향 가능

#### 6.2 Spring AOP의 한계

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

### 7. 실무에서 쓰는 곳

| 용도 | 예 |
|---|---|
| 실행 시간 측정·느린 메서드 경고 | 500ms 넘으면 `warn` 로그 |
| 공통 로그 | 서비스 호출 인자·결과 기록 |
| 재시도 | 일시적 오류 시 `proceed()`를 다시 호출 |
| Spring 내장 기능 | `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize` 모두 AOP 프록시 기반 |

- HTTP 요청·응답 단위 작업(인코딩, 인증 헤더)은 필터·인터셉터, 메서드 단위 작업은 AOP (수업 노트 Week13 비교표)

---

### 8. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 용어 | Aspect = Advice(무엇을) + Pointcut(어디에) |
| `@Around` | `proceed()` 호출·반환 필수, `finally`로 예외 시에도 처리 |
| 포인트컷 | `execution(반환 패키지.클래스.메서드(인자))`, `..`는 하위 전체 |
| 커스텀 어노테이션 | `@annotation(...)`으로 원하는 메서드만 |
| 순서 | `@Order` 숫자가 작을수록 바깥 |
| 한계 | 자기 호출·`private`·`final`·Bean 아님 → 적용 안 됨 |

---

### 확인 질문

`@Around` Advice 안에서 `joinPoint.proceed()`를 호출하지 않고 `return null;`만 하면 어떻게 되는지?

<details>
<summary>정답 보기</summary>

- 실제 Target 메서드가 실행되지 않음 → 저장·조회 등 원래 동작이 일어나지 않음
- 호출한 쪽은 `null`을 반환값으로 받음

</details>

---

## 23부 Spring 부가 기능 · Spring 심화 Week09

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week13 AOP·서비스 레이어·REST, Spring 심화 Week05 트랜잭션, Week08 AOP 한계
- **예제 기준**: `articleProjectC`의 정리 작업·알림·조회 캐시·외부 API 호출
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 기능 | 켜는 어노테이션 | 쓰는 어노테이션·클래스 |
|---|---|---|
| 스케줄링 | `@EnableScheduling` | `@Scheduled` |
| 비동기 | `@EnableAsync` | `@Async` |
| 이벤트 | (필요 없음) | `ApplicationEventPublisher`, `@EventListener`, `@TransactionalEventListener` |
| 캐시 | `@EnableCaching` | `@Cacheable`, `@CacheEvict` |
| HTTP 클라이언트 | (필요 없음) | `RestClient` |

---

### 2. 스케줄링 `@Scheduled`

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

### 3. 비동기 `@Async`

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

### 4. 이벤트

#### 4.1 `ApplicationEventPublisher`와 `@EventListener`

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

#### 4.2 `@TransactionalEventListener`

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

### 5. 캐시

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

### 6. 외부 API 호출 `RestClient`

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

### 7. 핵심 정리

| 기능 | 기억할 것 |
|---|---|
| `@Scheduled` | cron은 초부터 6자리, 기본 스레드 1개, 서버 여러 대면 중복 실행 |
| `@Async` | 다른 스레드, 예외·트랜잭션 전파 안 됨, 자기 호출 불가 |
| `@EventListener` | 발행한 스레드·트랜잭션에서 즉시 실행 |
| `@TransactionalEventListener` | commit 후 실행 → 메일·알림처럼 되돌릴 수 없는 작업에 사용 |
| `@Cacheable` | 첫 호출만 실행, 변경 시 `@CacheEvict`, 운영은 Redis 등 |
| `RestClient` | Spring 6.1+ 동기 HTTP 호출, `onStatus`로 오류 처리, 타임아웃 필수 |

---

### 확인 질문

회원 가입 직후 환영 메일을 `@EventListener`로 보내도록 만들었다. 메일 발송 뒤 가입 트랜잭션이 다른 오류로 롤백되면 어떤 일이 생기고, 어떻게 바꿔야 하는지?

<details>
<summary>정답 보기</summary>

- 회원은 저장되지 않았는데 환영 메일은 이미 발송됨 → `@EventListener`는 `publishEvent()` 시점에 바로 실행
- `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`으로 바꾸면 commit 성공 후에만 발송

</details>

---

## 24부 페이징·정렬 · Spring 심화 Week10

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week10 Repository, Week12 쿼리 메서드·페이징 보충, Spring 심화 Week01 fetch join과 페이징
- **예제 기준**: `articleProjectC` 게시글 목록 `/articles?page=0&size=10`, 템플릿 `articles/index`
- **Repository 변경**: 수업의 `CrudRepository` 대신 페이징 메서드가 있는 `JpaRepository` 사용
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 기본 타입 | `Pageable`, `PageRequest`, `Sort`, `Page`, `Slice` |
| 컨트롤러 | `?page=&size=&sort=` 자동 바인딩, `@PageableDefault` |
| 화면 | Mustache로 페이지 번호·이전·다음 표시 |
| 성능 | count 쿼리, offset 방식의 한계, 정렬 컬럼 제한 |

---

### 2. 페이징 기본 타입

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

### 3. 컨트롤러에서 받기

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

### 4. Mustache로 페이지 번호 표시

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

### 5. `Page`와 `Slice`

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

### 6. 성능 주의점

#### 6.1 count 쿼리

- `Page`는 매번 `count(*)` 실행 → 조인이 많은 `@Query`에서는 count도 같은 조인을 하며 느려짐
- `@Query(value = "...", countQuery = "select count(a) from ArticleEntity a")`로 가벼운 count 쿼리 분리

#### 6.2 offset 방식의 한계

> **쉬운 정의:** 뒤쪽 페이지일수록 앞의 행을 전부 세고 버려야 해서 느려지는 문제

- `limit 10 offset 100000` → DB가 100,010행을 읽고 앞의 100,000행을 버림
- 해결: 마지막으로 본 id 기준 조회(커서·keyset 방식)

```java
// 마지막으로 본 글의 id보다 작은 글 10개 → offset 없이 인덱스로 바로 찾음
List<ArticleEntity> findTop10ByIdLessThanOrderByIdDesc(Long lastId);
```

#### 6.3 기타

- 정렬 컬럼에 인덱스가 없으면 전체 정렬 발생 → 자주 정렬하는 컬럼에 인덱스
- 컬렉션 fetch join + 페이징은 메모리 페이징 경고 (Spring 심화 Week01)

---

### 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 기본 | `PageRequest.of(page, size, sort)`, 페이지 번호는 0부터 |
| 컨트롤러 | `Pageable` 매개변수 자동 바인딩, `@PageableDefault`, 최대 크기 제한 |
| 변환 | `Page.map(DTO::from)` |
| 화면 | Mustache는 계산 불가 → Java에서 번호·현재 여부 계산 |
| `Page`·`Slice` | 번호 게시판은 `Page`, 무한 스크롤은 `Slice` |
| 성능 | count 쿼리 분리, 깊은 offset은 커서 방식 |

---

### 확인 질문

글이 25개일 때 `PageRequest.of(2, 10)`으로 조회한 `Page`의 `getContent().size()`, `getTotalPages()`, `hasNext()` 값은?

<details>
<summary>정답 보기</summary>

- `getContent().size()`: 5 → 0부터 시작하므로 3번째 페이지, 21~25번째 글
- `getTotalPages()`: 3
- `hasNext()`: `false` → 마지막 페이지

</details>

---

## 25부 동적 쿼리 · Spring 심화 Week11

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week12 검색 폼·쿼리 메서드, Spring 심화 Week01 JPQL·`@Query`, Week10 페이징
- **예제 기준**: `articleProjectC` 게시글 검색 (검색어, 작성일 기간, 정렬·페이징)
- **Entity 기준**: `ArticleEntity`(`title`, `content`) + Auditing `BaseEntity`(`createdAt`)
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 문제 | 검색 조건이 있을 때만 `WHERE`에 넣어야 하는 상황 |
| Specification | Spring Data JPA 기본 제공, 조건을 객체로 만들어 조합 |
| QueryDSL | Java 코드로 타입 안전하게 쿼리 작성, 별도 설정 필요 |
| 선택 기준 | 방식별 장단점 비교 |

---

### 2. 왜 동적 쿼리가 필요한가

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

### 3. Specification

#### 3.1 개념

> **쉬운 정의:** "제목에 검색어 포함", "작성일이 언제 이후" 같은 조건 하나하나를 레고 블록으로 만들고, 필요한 블록만 끼워 맞추는 방식

**`Specification<T>`**: JPA Criteria API의 조건(`Predicate`) 하나를 만드는 함수형 인터페이스

```java
// Repository에 JpaSpecificationExecutor 추가 → findAll(spec, pageable) 사용 가능
public interface ArticleRepository extends JpaRepository<ArticleEntity, Long>,
                                           JpaSpecificationExecutor<ArticleEntity> { }
```

#### 3.2 조건 블록 만들기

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

#### 3.3 입력된 조건만 조합하기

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

### 4. QueryDSL

#### 4.1 개념

> **쉬운 정의:** 쿼리를 문자열이 아니라 Java 메서드 체인으로 쓰고, 오타는 컴파일 단계에서 잡아 주는 쿼리 작성 도구

- 빌드할 때 Entity마다 **Q클래스**(`QArticleEntity`) 자동 생성 → `article.title`처럼 필드를 코드로 참조
- 필드 이름이 바뀌면 Q클래스도 바뀌어 컴파일 오류 → 실행 전에 발견

#### 4.2 설정 (Spring Boot 3, Gradle)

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

#### 4.3 같은 검색을 QueryDSL로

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

### 5. 방식 비교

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

### 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 동적 쿼리 | 입력된 조건만 `WHERE`에 넣기, 문자열 이어 붙이기 금지 |
| Specification | `JpaSpecificationExecutor` + 조건 블록 + `Specification.allOf()` |
| QueryDSL | Q클래스로 컴파일 시 오류 발견, `where()`는 `null` 조건 무시 |
| 공통 | 값은 바인딩 파라미터로 전달, `%검색어%`는 인덱스 사용 불가 |

---

### 확인 질문

QueryDSL `where(keyword(null), createdFrom(LocalDate.of(2026, 11, 1)), createdTo(null))`이 만드는 `WHERE` 조건은?

<details>
<summary>정답 보기</summary>

- `where a.created_at >= '2026-11-01 00:00:00'` 하나만 남음
- `keyword(null)`, `createdTo(null)`은 `null`을 반환하고, `where()`는 `null` 조건을 건너뜀

</details>

---

## 26부 로깅 · Spring 심화 Week12

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week08 `@Slf4j`·`log.info()`, Week13 필터·인터셉터, Spring 심화 Week04 전역 예외 처리
- **예제 기준**: `articleProjectC`의 서비스 로그, SQL 로그, 요청별 추적 ID
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 구조 | SLF4J(사용하는 API)와 Logback(실제 출력) |
| 레벨 | TRACE·DEBUG·INFO·WARN·ERROR, 패키지별 설정 |
| 작성법 | `{}` 자리 표시자, 예외 로그 |
| 파일 로그 | 파일 저장, 롤링(크기·날짜별 분리) |
| 요청 추적 | MDC로 요청마다 ID 붙이기 |

---

### 2. 왜 `System.out.println` 대신 로그인가

> **쉬운 정의:** 로그는 "언제, 어느 클래스에서, 얼마나 중요한 일이 있었는지"를 남기는 서버의 일기장

| 구분 | `System.out.println` | 로그 (`log.info`) |
|---|---|---|
| 시간·스레드·클래스 | 없음 | 자동으로 붙음 |
| 중요도 구분 | 불가 | 레벨로 구분 |
| 운영에서 끄기 | 코드 삭제 | 설정만 변경 |
| 파일 저장 | 직접 구현 | 설정만 추가 |

- 수업 노트 Week12의 `System.out.println(keyword)` 같은 확인 코드는 실무에서 `log.debug()`로 대체

---

### 3. SLF4J와 Logback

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

### 4. 로그 레벨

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

### 5. 로그 작성법

#### 5.1 `{}` 자리 표시자

```java
log.debug("검색: keyword=" + keyword + ", page=" + page);   // 레벨이 꺼져 있어도 문자열 연결 실행
log.debug("검색: keyword={}, page={}", keyword, page);       // 레벨이 꺼져 있으면 문자열 생성 안 함
```

- `{}` 방식: 출력할 때만 값을 끼워 넣음 → 불필요한 연산 없음

#### 5.2 예외 로그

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

#### 5.3 남기면 안 되는 값

- 비밀번호, JWT·세션 토큰, 카드 번호, 주민등록번호
- DTO를 통째로 로그에 남기면 `toString()`에 비밀번호 필드가 포함될 수 있음 → Lombok `@ToString.Exclude`로 제외
- 개인정보(이메일·전화번호)는 필요하면 일부 가림 (`ma***@...`)

---

### 6. 파일 로그와 롤링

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

### 7. MDC로 요청 추적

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

### 8. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 구조 | 코드는 SLF4J, 출력은 Logback, `@Slf4j`로 사용 |
| 레벨 | 기본 `INFO`, 패키지별 `logging.level.패키지` |
| SQL 로그 | `org.hibernate.SQL: debug`, `show-sql`보다 권장 |
| 작성법 | `{}` 자리 표시자, 예외는 마지막 인자, 민감 정보 금지 |
| 파일 | `logging.file.name` + 롤링 정책 |
| MDC | 필터에서 요청 ID 저장, `finally`에서 정리 |

---

### 확인 질문

`logging.level.root: info`이고 다른 설정이 없을 때, 서비스의 `log.debug("검색: keyword={}", keyword)`는 출력되는지?

<details>
<summary>정답 보기</summary>

- 출력되지 않음 → `DEBUG`는 `INFO`보다 낮은 레벨
- 출력하려면 `logging.level.com.dongyang.articleProjectC: debug` 추가
- `{}` 방식이라 출력되지 않을 때는 문자열도 만들어지지 않음

</details>

---

## 27부 API 문서화 · Spring 심화 Week13

> Spring 심화 노트를 그대로 수록 (제목 단계만 이 문서 구조에 맞게 조정)
> 이 부의 장 번호는 원문 번호이며 이 부 안에서만 유효, `수업 노트 WeekNN`은 1~14부의 주차, 그 외 `WeekNN`은 Spring 심화 주차

- **이어지는 수업 노트**: Week13 REST 컨트롤러·CORS(프론트 5173 포트), Spring 심화 Week02 Security·JWT, Week04 예외 응답, Week10 페이징
- **예제 기준**: `articleProjectC` 게시글 REST API (`/api/articles`)
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

### 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 개념 | OpenAPI 명세, Swagger UI |
| 설정 | springdoc-openapi 의존성 하나로 자동 문서 |
| 설명 추가 | `@Tag`, `@Operation`, `@ApiResponse`, `@Schema`, `@Parameter` |
| 실무 설정 | JWT 인증 버튼, Security 허용 경로, 운영 환경 비공개 |

---

### 2. API 문서가 필요한 이유

> **쉬운 정의:** 프론트엔드 개발자가 "어느 주소로, 무엇을 보내면, 무엇이 돌아오는지"를 코드를 열지 않고 알 수 있게 정리한 설명서

- REST API를 만들면 화면(프론트엔드)은 다른 사람·다른 프로젝트가 담당하는 경우가 많음 (수업 노트 Week13 CORS 예제)
- 문서를 손으로 쓰면 코드가 바뀔 때 문서가 따라가지 못함 → 코드에서 자동 생성

**용어**

- **OpenAPI**: REST API를 설명하는 표준 형식(JSON·YAML), 경로·매개변수·요청·응답 구조를 기술
- **Swagger UI**: OpenAPI 명세를 웹 화면으로 보여 주고, 화면에서 API를 직접 호출해 볼 수 있는 도구
- **springdoc-openapi**: Spring 컨트롤러를 분석해 OpenAPI 명세와 Swagger UI를 자동으로 만들어 주는 라이브러리

---

### 3. 설정과 기본 동작

```groovy
dependencies {
    // Spring Boot 버전에 맞는 springdoc 버전 확인 (Boot 3.4 → 2.8.x)
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.8.0'
}
```

**아주 간단한 핵심 예시**: 의존성만 추가하고 아래 컨트롤러 실행

```java
@RestController
@RequestMapping("/api/articles")
@RequiredArgsConstructor
public class ArticleApiController {
    private final ArticleService articleService;

    @GetMapping("/{id}")
    public ArticleResponse show(@PathVariable Long id) {
        return articleService.show(id);
    }

    @PostMapping
    public ResponseEntity<ArticleResponse> create(@RequestBody @Valid ArticleRequest req) { ... }
}
```

**예상 결과 (실행 전)**

- `http://localhost:8080/swagger-ui/index.html` → `article-api-controller` 아래 `GET /api/articles/{id}`, `POST /api/articles` 표시
- `http://localhost:8080/v3/api-docs` → 같은 내용의 OpenAPI JSON

**그 결과가 나온 이유**

- springdoc이 시작할 때 `@RestController`의 매핑 어노테이션·매개변수·반환 타입을 분석
- `ArticleRequest`의 `@NotBlank`·`@Size` 같은 검증 어노테이션도 문서의 필수·길이 조건으로 반영
- 설명 문구가 없으므로 클래스 이름·메서드 이름이 그대로 표시 → 4장에서 설명 추가

**Swagger UI 사용 순서**

1. API 항목 클릭 → **Try it out**
2. 매개변수·요청 바디 입력 → **Execute**
3. 실제 요청 URL(curl), 응답 코드, 응답 바디 확인 → Postman 없이 테스트 가능

---

### 4. 설명 추가하기

> **쉬운 정의:** 자동 문서에 "이 API는 무엇을 하는지, 어떤 응답이 올 수 있는지"를 사람이 읽을 문장으로 덧붙이는 어노테이션

```java
@Tag(name = "게시글", description = "게시글 조회·작성 API")
@RestController
@RequestMapping("/api/articles")
public class ArticleApiController {

    @Operation(summary = "게시글 단건 조회", description = "id로 게시글 1개 조회")
    @ApiResponse(responseCode = "200", description = "조회 성공")
    @ApiResponse(responseCode = "404", description = "글 없음",
            content = @Content(schema = @Schema(implementation = ErrorResponse.class)))
    @GetMapping("/{id}")
    public ArticleResponse show(@Parameter(description = "게시글 id", example = "1")
                                @PathVariable Long id) { ... }

    @Operation(summary = "게시글 목록", description = "최신순 페이징 조회")
    @GetMapping
    public Page<ArticleResponse> list(@ParameterObject Pageable pageable) { ... }
}
```

```java
@Schema(description = "게시글 작성 요청")
public record ArticleRequest(
        @Schema(description = "제목", example = "오늘 점심 메뉴")
        @NotBlank String title,

        @Schema(description = "내용", example = "학식 돈가스", maxLength = 1000)
        @Size(max = 1000) String content) {}
```

| 어노테이션 | 붙이는 곳 | 역할 |
|---|---|---|
| `@Tag` | 컨트롤러 | API 묶음 이름 |
| `@Operation` | 메서드 | 요약·설명 |
| `@ApiResponse` | 메서드 | 응답 코드별 설명·바디 형식 |
| `@Parameter` | 매개변수 | 경로·쿼리 값 설명, 예시 |
| `@Schema` | DTO·필드 | 필드 설명, 예시 값 |
| `@ParameterObject` | `Pageable` 등 객체 매개변수 | 필드를 `page`, `size`, `sort` 쿼리 파라미터로 펼쳐 표시 |

**예상 결과 (실행 전)**: Swagger UI에 `게시글` 묶음, `게시글 단건 조회` 요약, `404` 응답 형식(`code`, `message`), 요청 바디 예시 `{"title": "오늘 점심 메뉴", "content": "학식 돈가스"}` 표시

**주의점**

- 어노테이션이 많아지면 컨트롤러 코드가 길어짐 → 꼭 필요한 설명(요약, 오류 응답, 예시 값) 위주로
- 응답에 Entity를 직접 반환하면 연관관계·내부 필드까지 문서에 노출 → 응답 DTO 사용 (Spring 심화 Week04)

---

### 5. 실무 설정

#### 5.1 전체 정보와 JWT 인증 버튼

```java
@Configuration
@SecurityScheme(name = "bearerAuth", type = SecuritySchemeType.HTTP,
                scheme = "bearer", bearerFormat = "JWT")
public class OpenApiConfig {

    // 문서 상단 제목·버전, 모든 API에 bearerAuth 적용
    @Bean
    public OpenAPI openAPI() {
        return new OpenAPI()
                .info(new Info().title("Article API").version("v1"))
                .addSecurityItem(new SecurityRequirement().addList("bearerAuth"));
    }
}
```

- Swagger UI 오른쪽 위 **Authorize** 버튼 → 토큰 입력 → 이후 요청에 `Authorization: Bearer 토큰` 자동 포함 (Spring 심화 Week02 JWT)

#### 5.2 Spring Security 허용 경로

```java
// SecurityConfig 안: 문서 경로는 로그인 없이 접근 (개발 환경)
.requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()
```

- 허용하지 않으면 Swagger UI 접속 시 로그인 페이지로 이동하거나 `401`

#### 5.3 운영 환경에서 숨기기

```yaml
# application-prod.yml
springdoc:
  api-docs:
    enabled: false
  swagger-ui:
    enabled: false
```

- 운영 서버에 문서가 공개되면 전체 API 구조가 외부에 노출 → 운영에서는 끄거나 관리자만 접근
- 프로파일별 설정 파일 활용 (Spring 심화 Week07 설정 우선순위)

---

### 6. 다른 방식과 비교

| 구분 | springdoc (Swagger) | Spring REST Docs |
|---|---|---|
| 문서 생성 방식 | 실행 중인 코드를 분석 | 테스트가 통과해야 문서 조각 생성 |
| 장점 | 설정이 쉽고 화면에서 바로 호출 | 문서와 실제 동작이 항상 일치, 컨트롤러 코드 깔끔 |
| 단점 | 설명 어노테이션이 컨트롤러에 섞임 | 테스트 작성 필수, 설정이 복잡 |
| 적합한 곳 | 학습·소규모·빠른 협업 | 테스트 문화가 있는 팀 |

- REST Docs는 MockMvc 테스트 기반 (Spring 심화 Week03)

---

### 7. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| 개념 | OpenAPI = 명세 형식, Swagger UI = 화면, springdoc = 자동 생성 |
| 주소 | `/swagger-ui/index.html`, `/v3/api-docs` |
| 설명 | `@Tag`·`@Operation`·`@ApiResponse`·`@Schema`, `Pageable`은 `@ParameterObject` |
| 인증 | `@SecurityScheme` + Authorize 버튼 |
| 보안 | Security에서 문서 경로 허용, 운영에서는 비공개 |

---

### 확인 질문

springdoc 의존성을 추가했는데 Swagger UI 주소에 접속하면 로그인 페이지로 이동한다. 원인과 해결 방법은?

<details>
<summary>정답 보기</summary>

- 원인: Spring Security가 `/swagger-ui/**`, `/v3/api-docs/**`도 인증이 필요한 경로로 처리
- 해결: `SecurityConfig`에서 두 경로를 `permitAll()`로 허용 (운영 환경에서는 문서를 끄거나 관리자만 허용)

</details>
