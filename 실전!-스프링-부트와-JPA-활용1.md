# 섹션 0. 강의 소개
> 🌱 스프링부트 + JPA
- Spring Boot : 복잡하고 어려운 스프링 기술을 간결하고 쉽게 사용할 수 있도록 도와주는 기술
- JPA: Java의 강력한 ORM 기술
- 두 기술을 합쳐 높은 개발 생산성을 유지하면서 빠르게 웹 애플리케이션 개발하자

ㅤ
> 🌱 강의 목표

"Spring Boot와 JPA 같은 최신 Java 기술을 활용해 실무에서 웹 애플리케이션을 제대로 개발해보자"

- 복잡한 예제를 처음부터 끝까지 코딩으로 완성하기
- 스프링 개발의 큰 그림을 몸으로 익히기

ㅤ
> 🌱 강의 구성
- 1편 : 웹 애플리케이션 개발
    - 프로젝트 환경설정, 요구사항 분석, 도메인과 테이블 설계, 아키텍처 구성, 핵심 비즈니스 로직, 테스트, 웹 계층 개발
- 2편 : API 개발과 성능 최적화
    - REST API 개발, 실무 노하우, 성능 최적화

ㅤ
# 섹션 1. 프로젝트 환경설정
## 1-1. 프로젝트 생성
> Spring Initializr

: https://start.spring.io/

ㅤ
> Dependencies
```gradle
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
	implementation 'org.springframework.boot:spring-boot-starter-web'
	compileOnly 'org.projectlombok:lombok'
	runtimeOnly 'com.h2database:h2'
	annotationProcessor 'org.projectlombok:lombok'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
```
- Spring Web
- Thymeleaf
- Spring Data JPA
- H2 Database

ㅤ
## 1-2. 라이브러리 살펴보기
> 라이브러리 의존관계 확인
- 명령어 사용
    ```bash
    ./gradlew dependencies
    ```
- IntelliJ에서 디렉토리 확인 : Source Sets > main > Dependencies

ㅤ
> Spring Web
- tomcat 라이브러리
- json 라이브러리
- spring-web mvc 라이브러리

ㅤ
> Spring Boot Starter Data JPA
- JPA와 Hibernate Spring 관련 라이브러리를 불러와서 사용
- aop 라이브러리
- jdbc 라이브러리 : HikariCP(커넥션 툴)
- hibernate-core 라이브러리
- spring-data-jpa 라이브러리
- spring-boot-starter : logging(slf4j, 인터페이스 모음), core

ㅤ
> Spring Boot Starter Test
- JUnit 라이브러리
- Mockito 라이브러리
- AssertJ 라이브러리

ㅤ
## 1-3. View 환경 설정
> thymeleaf
- Natural Templates : HTML 마크업 내부에 뭔가 코드를 넣어서 문제 해결
- 공식 사이트 : https://www.thymeleaf.org/
- 스프링부트 thymeleaf viewName 매핑
    - resources:templates/ + {ViewName} + .html
- 정적 템플릿은 resources > static

ㅤ
> HelloController
- Controller에서 Model을 통해 어떤 데이터를 실어서 View에 전달
- return "화면 이름"
```java
@Controller
public class HelloController
{
    @GetMapping("hello")
    public String hello(Model model)
    {
        model.addAttribute("data", "hello!!");
        return "hello";
    }
}
```

ㅤ
> hello.html
```html
<!DOCTYPE HTML>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Hello</title>
    <meta http-equiv="Content-Type" content="text/html"; charset="UTF-8" />
</head>
</html>
<body>
<p th:text="'안녕하세요. ' + ${data}" >안녕하세요, 손님</p>
</body>
```

ㅤ
> Spring Boot Dev Tools
- 리로딩 가능하게 함(Build > Recompile만 누르면 끝)
- 캐시 없앰
```gradle
dependencies: {
    implementation 'org.springframework.boot:spring-boot-devtools'
}
```

ㅤ
## 1-4. H2 데이터베이스 설치
> 설치 방법
- 공식 홈페이지에서 다운로드 후 아래 명령어 실행
    ```bash
    cd {설치 디렉토리}
    cd bin
    chmod 755 h2.sh
    cat h2.sh
    ./h2.sh
    ```
- 실행 명령어
    ```bash
    ./h2.sh
    ```
- localhost:8082에서 h2 database 연결 후 test.mv.db 생성 확인
- 생성 확인을 마쳤으면 다음부터는 jdbc:h2:tcp://localhost/~/test 로 접속

ㅤ
## 1-5. JPA와 DB 설정, 동작확인
> application.yml
```yaml
spring:
  datasource:
    url: jdbc://h2:tcp://localhost/~/test;MVCC=TRUE
    username: sa
    password:
    driver-class-name: org.h2.Driver

  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
#        show_sql: true -> system.out을 찍음
        format_sql: true

logging:
  level:
    org.hibernate.sql: debug
```

ㅤ
> Model, Controller
- github 코드 참조

ㅤ
> Test를 통한 동작 확인
- github 코드 참조
- TroubleShooting : application.yml에서 MVCC=TRUE 삭제