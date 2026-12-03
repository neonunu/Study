# Week07 Spring Boot 심화

- **이어지는 수업 노트**: Week08 Spring Boot 프로젝트 생성·`application.properties`, Week10 DB 연결 설정
- **예제 기준**: `articleProjectC`의 메인 클래스 `ArticleProjectCApplication`과 업로드 설정
- **표기 규칙**: 코드는 직접 실행하지 않은 예시이며 결과는 모두 `예상 결과 (실행 전)`

---

## 1. 한눈에 보는 내용

| 구분 | 내용 |
|---|---|
| 시작 구조 | `@SpringBootApplication` 3가지 구성 |
| 자동 설정 | 조건부 Bean 등록, 조건 평가 보고서 |
| 의존성·실행 | starter, 버전 관리, 내장 Tomcat, 실행 가능한 jar |
| 설정값 | `@ConfigurationProperties`, 설정 우선순위 |
| 운영 | Actuator 상태 확인 |

---

## 2. `@SpringBootApplication`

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

## 3. 자동 설정 (Auto Configuration)

### 3.1 동작 방식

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

### 3.2 주요 조건 어노테이션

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

### 3.3 조건 평가 보고서

```properties
# application.properties
debug=true
```

- 시작 로그에 `CONDITIONS EVALUATION REPORT` 출력
- `Positive matches`: 적용된 자동 설정과 이유
- `Negative matches`: 건너뛴 자동 설정과 이유 → "왜 이 Bean이 없지?"를 확인할 때 사용

---

## 4. starter와 실행 방식

### 4.1 starter와 버전 관리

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

### 4.2 내장 Tomcat과 실행 가능한 jar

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

## 5. 설정값 다루기

### 5.1 `@ConfigurationProperties`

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

### 5.2 설정 우선순위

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

## 6. Actuator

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

## 7. 핵심 정리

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

## 확인 질문

`application.yml`에 `spring.datasource.url`을 적어 두고, 설정 클래스에서 `@Bean DataSource`를 직접 등록했다. 애플리케이션은 어느 `DataSource`를 사용하는지?

<details>
<summary>정답 보기</summary>

- 직접 등록한 `DataSource`만 사용
- 자동 설정의 `DataSource`는 `@ConditionalOnMissingBean` 조건에 걸려 만들어지지 않음 → `spring.datasource.url`은 쓰이지 않음

</details>

---

- **이전**: [Week06 · Spring Core 심화](Week06_Spring_Core.md)
- **다음**: [Week08 · AOP 심화](Week08_AOP.md)
- **전체 정리**: [백엔드 실무 Week01~13 + Spring 심화 통합 정리](../Week01~13+Spring심화.md)
