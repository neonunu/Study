# 백엔드 실무

웹 통신 기초부터 Servlet·JSP·JDBC, Spring Boot·JPA 게시판, 필터·AOP·REST까지의 주차별 강의 정리

## 전체 정리

- [백엔드 실무 Week01~13 + Spring 심화 통합 정리](Week01~13+Spring심화.md): 13주 내용과 Spring 심화 13개 주제를 학습 순서대로 합친 문서, 시험 대비 포함

## 주차별 정리

| 주차 | 핵심 주제 |
|---|---|
| [Week01](Week01_Web_HTTP.md) | 웹 동작 원리·HTTP |
| [Week02](Week02_Java_OOP_MVC.md) | Java 객체지향·MVC |
| [Week03](Week03_Servlet_URL_Mapping.md) | Servlet·URL Mapping |
| [Week04](Week04_JSP_Scope_Forward_Redirect.md) | JSP 스코프·forward·redirect |
| [Week05](Week05_Frontend_Backend_DB.md) | 프론트·백엔드·DB 책임과 이미지 저장 |
| [Week06](Week06_DTO_DAO_JDBC.md) | DTO·DAO·JDBC·빌드 도구 |
| [Week07](Week07_3Tier_Spring_MVC.md) | 3계층·Spring MVC 이론 |
| [Week08](Week08_Spring_Boot_Start.md) | Spring Boot 프로젝트 생성·첫 화면 |
| [Week09](Week09_Layout_Form_JPA_Entity.md) | 레이아웃·게시판 폼·JPA Entity |
| [Week10](Week10_IoC_DI_Repository.md) | IoC·DI·Repository·DB 저장 |
| Week11 | 중간고사 |
| [Week12](Week12_Detail_Search_Redirect.md) | 상세 페이지·검색·redirect |
| [Week13](Week13_Filter_AOP_REST.md) | 필터·인터셉터·AOP·서비스 레이어·REST |

## Spring 심화

수업 이후 신입 백엔드 개발자 수준을 목표로 정리한 13개 주제, 번호 순서가 추천 학습 순서

| 순서 | 주제 | 핵심 내용 | 이어지는 수업 주차 |
|---|---|---|---|
| [Week01](Spring_Advanced/Week01_Spring_Data_JPA.md) | Spring Data JPA 심화 | 연관관계, N+1, fetch join, JPQL, Auditing, OSIV | Week09·10 |
| [Week02](Spring_Advanced/Week02_Spring_Security.md) | Spring Security | 필터 체인, 인증·인가, 세션·JWT·OAuth2, CSRF·CORS | Week06·13 |
| [Week03](Spring_Advanced/Week03_Spring_Test.md) | 테스트 | JUnit5, Mockito, MockMvc, `@DataJpaTest`, `@SpringBootTest` | Week10·13 |
| [Week04](Spring_Advanced/Week04_Spring_MVC.md) | Spring MVC 심화 | ArgumentResolver, MessageConverter, 전역 예외 처리, 검증 심화 | Week07·09·13 |
| [Week05](Spring_Advanced/Week05_Transaction.md) | 트랜잭션 심화 | 전파, 롤백 규칙, 격리 수준, 낙관적·비관적 락 | Week13 |
| [Week06](Spring_Advanced/Week06_Spring_Core.md) | Spring Core 심화 | ApplicationContext, 여러 Bean 주입, `@Profile`, 생명주기 | Week07·10 |
| [Week07](Spring_Advanced/Week07_Spring_Boot.md) | Spring Boot 심화 | 자동 설정, starter, `@ConfigurationProperties`, Actuator | Week08 |
| [Week08](Spring_Advanced/Week08_AOP.md) | AOP 심화 | Advice 종류, 포인트컷, 커스텀 어노테이션, 프록시 한계 | Week13 |
| [Week09](Spring_Advanced/Week09_Spring_Features.md) | Spring 부가 기능 | 스케줄링, 비동기, 이벤트, 캐시, `RestClient` | Week13 |
| [Week10](Spring_Advanced/Week10_Paging.md) | 페이징·정렬 | `Pageable`, `Page`·`Slice`, Mustache 페이지 번호, count·offset 성능 | Week10·12 |
| [Week11](Spring_Advanced/Week11_Dynamic_Query.md) | 동적 쿼리 | Specification, QueryDSL, 검색 조건 조합 | Week12 |
| [Week12](Spring_Advanced/Week12_Logging.md) | 로깅 | SLF4J·Logback 레벨, SQL 로그, 파일 롤링, MDC 요청 ID | Week08·13 |
| [Week13](Spring_Advanced/Week13_API_Docs.md) | API 문서화 | springdoc-openapi, Swagger UI, 설명 어노테이션, JWT 인증 버튼 | Week13 |

## 튜터 수업

- [상품 API와 MySQL 연결, 응답 통일과 전역 예외 처리](tutor_spring/Study.md): 튜터 3·4차시

## 관련 자료구조

백엔드 코드에서 자주 쓰는 Java 컬렉션과 DB 기능의 바탕이 되는 [자료구조](<../자료구조(C)/README.md>) 노트

| 백엔드에서 쓰는 곳 | 자료구조 노트 |
|---|---|
| `HashMap`·`HashSet`, 캐시 `ConcurrentHashMap` (Spring 심화 Week09) | [해시 테이블](<../자료구조(C)/DataStructure_Advanced/Week03_Hash_Table.md>), [Week14 해싱](<../자료구조(C)/Week14_Search_Hashing_Complexity.md>) |
| `ArrayList`·`LinkedList` | [연결 리스트](<../자료구조(C)/DataStructure_Advanced/Week01_Linked_List.md>) |
| `ArrayDeque`, 비동기 작업 큐 (Spring 심화 Week09) | [큐](<../자료구조(C)/DataStructure_Advanced/Week02_Queue.md>) |
| DB 인덱스 (Week06), `TreeMap` | [이진 탐색 트리](<../자료구조(C)/Week10_Binary_Tree_BST.md>) |
| 정렬 `Sort`, 페이징 (Spring 심화 Week10) | [Week13 정렬 비교](<../자료구조(C)/Week13_Merge_Heap_Sort.md#7-정렬-비교>) |
