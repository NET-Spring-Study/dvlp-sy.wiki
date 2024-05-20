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

ㅤ
***

ㅤ
# 섹션 2. 도메인 분석 설계
## 2-1. 요구사항 분석
> 기능적 요구사항
- 회원 기능 : 회원 등록, 회원 조회
- 상품 기능 : 상품 등록, 상품 수정, 상품 조회
- 주문 기능 : 상품 주문, 주문 내역 조회, 주문 취소
- 기타 요구사항
    - 상품은 재고 관리가 필요하다
    - 상품의 종류는 도서, 음반, 영화가 있다 -> dtype으로 구분
    - 상품을 카테고리로 구분할 수 있다 -> 카테고리 엔티티 필요
    - 상품 주문시 배송 정보를 입력할 수 있다

ㅤ
## 2-2. 도메인 모델과 테이블 설계
> 요구사항으로부터 추출한 엔티티
- 회원
- 주문
- 배송
- 상품(도서, 음반, 영화)
- 카테고리

ㅤ
> ERD 설계
- 관계형 DB는 컬렉션 관계를 양쪽에 가질 수 없으므로 다대다 관계를 일대다, 다대일로 풀어서 설계해야 한다
- 주문과 상품은 다대다 관계이므로 중간 테이블인 주문상품이 필요하다(회원은 여러 상품을 주문할 수 있고, 한 번 주문할 때 여러 상품을 선택할 수 있다). 
- 카테고리와 상품은 다대다 관계이므로 중간테이블인 카테고리상품이 필요하다(한 카테고리에는 여러 개의 상품이 포함될 수 있고, 하나의 상품이 여러 카테고리에 속할 수 있다).
- 주문과 배송은 일대일 관계다. 주문시 하나의 배송 정보를 생성한다.
![erd](./Image/erd.png)

ㅤ
## 2-3. 엔티티 클래스 개발
> 전체 소스코드
- github 참조

ㅤ
> 연관관계 매핑
- @OneToOne : 일대일 관계를 매핑할 때 사용
    - mappedBy : Owner가 아닌(외래키를 포함하고 있지 않은) 엔티티
    - cascade=CascadeType.ALL : One을 영속하거나 삭제할 때 연관된 엔티티도 함께 영속 혹은 삭제
    - fetch : 즉시로딩(EAGER)과 지연로딩(LAZY) 설정, EAGER이 디폴트
    - @JoinColumn : Owner 엔티티에 존재하는 외래키 표현

- @OneToMany : One에 해당하는 엔티티에서 일대다 관계를 매핑할 때 사용
    - mappedBy : Owner가 아닌(외래키를 포함하고 있지 않은) 엔티티
    - cascade=CascadeType.ALL : One을 영속하거나 삭제할 때 연관된 엔티티도 함께 영속 혹은 삭제
    - fetch : 즉시로딩(EAGER)과 지연로딩(LAZY) 설정, LAZY가 디폴트

- @ManyToOne : Many에 해당하는 엔티티에서 일대다 관계를 매핑할 때 사용
    - fetch : 즉시로딩(EAGER)과 지연로딩(LAZY) 설정, EAGER이 디폴트
    - @JoinColumn : Owner 엔티티에 존재하는 외래키 표현

- @ManyToMany : 
    - mappedBy : Owner가 아닌(외래키를 포함하고 있지 않은) 엔티티
    - @JoinTable : 중간 테이블 생성 (joinColumns, inverseJoinColumns 매핑 필요)

ㅤ
> dtype 표현 방법
- @DiscriminatorColumn(name = "dtype") : 상속 구조에서 각 엔티티 타입을 구분하기 위해 사용 -> 상위에 위치한 추상클래스에 해당 어노테이션 삽입
    ```java
    @Entity
    @Inheritance(strategy = InheritanceType.SINGLE_TABLE)
    @DiscriminatorColumn(name = "dtype")
    @Getter
    @Setter
    public abstract class Item
    {
        /* 공통 애트리뷰트 작성 */
    }
    ```
- @DiscriminatorValue({value}) : 특정 엔티티가 데이터베이스에서 구분되는 값
    ```java
    @Entity
    @DiscriminatorValue("A")
    @Getter
    @Setter
    public class Album extends Item
    {
        private String artist;
        private String etc;
    }
    ```
    ```java
    @Entity
    @DiscriminatorValue("B")
    @Getter
    @Setter
    public class Book extends Item
    {
        private String author;
        private String isbn;
    }
    ```

ㅤ
> 임베디드 타입 표현 방법
- 여러 엔티티에 공통으로 사용되는 애트리뷰트를 별도의 클래스로 정의한다
- @Embeddable을 붙여 임베디드 타입 클래스임을 나타낸다
    ```java
    @Embeddable
    @Getter
    public class Address
    {
        private String city;
        private String street;
        private String zipcode;

        protected Address () {}

        public Address(String city, String street, String zipcode)
        {
            this.city = city;
            this.street = street;
            this.zipcode = zipcode;
        }
    }
    ```
- @Embedded를 사용하여 해당 엔티티에서 임베디드 타입 클래스를 사용하고 있음을 나타낸다
    ```java
    public class Member
    {
        @Embedded
        private Address address;

        ...
    }
    ```

ㅤ
> 참고사항
- 실무에서는 @ManyToMany를 사용하지 않는 것이 좋다. 중간 테이블에 컬럼을 추가하거나 세밀하게 쿼리를 실행하기 어렵기 때문이다.
- @Setter는 지양하는 것이 좋다.
- 기본 생성자를 반드시 생성해야 하는 경우 protected로 설정하는 것이 비교적 안전하다.

ㅤ
## 2-4. 엔티티 설계시 주의점
> Setter를 사용하지 말자
- Setter를 사용하면 변경 포인트가 많아 유지보수가 어렵다

ㅤ
> 모든 연관관계는 지연로딩으로 설정하자
- JPA는 객체와 필드 정보를 바탕으로 JPQL을 통해 쿼리문을 생성한다
- 이때 객체가 다른 객체와 연관관계 매핑되어 있으면 이 객체들도 함께 조회가 된다 -> 조회 방식은 즉시로딩, 지연로딩이 있다

|||
|---|---|
|즉시로딩(EAGER)|특정 엔티티를 조회할 때 연관된 엔티티까지 조인해서 한 번에 조회하는 것|
|지연로딩(LAZY)|필요한 시점(연관된 엔티티를 사용하는 시점)에 연관된 엔티티를 조회하는 것|
|||

- 즉시로딩은 예측이 어렵고 어떤 SQL을 실행할지 추적하기 어렵다 -> N+1 문제 발생

⚠️ N+1 문제 : 객체 하나를 조회하기 위해 쿼리 1개를 날렸을 뿐인데 연관된 객체를 함께 조회하는 쿼리가 N개가 추가로 나가는 문제

ㅤ
> 컬렉션은 필드에서 초기화해야 한다
- null 문제에서 안전하기 위해 필드 초기화를 사용해야 한다
```java
List<Orders> orders = new ArrayList<>();
``` 

ㅤ
# 섹션 3. 애플리케이션 구현 준비
## 3-1. 구현 요구사항
- 2-1 참고
- 예제 단순화를 위해 아래의 기능은 구현하지 않는다
    - 로그인과 권한 관리
    - 파라미터 검증과 예외 처리
    - 상품 중 영화와 음반
    - 카테고리
    - 배송정보

ㅤ
## 3-2. 애플리케이션 아키텍처
> 계층형 구조
- Controller : 웹 계층
- Service : 비즈니스 로직, 트랜잭션 처리
- Repository : JPA 사용 (엔티티 매니저)
- Domain : 엔티티가 모여 있는 계층 (전 계층에서 사용)

ㅤ
> 패키지 구조
- domain, exception, repository, service, web