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

ㅤ
# 섹션 4. 회원 도메인 개발
## 4-1. 회원 리포지토리 개발
- github 코드 참조
> ORM
- 쿼리 없이 객체를 DB에 편하게 저장하고 접근하는 기술 (ex. JPA : JPQL을 통해 쿼리문을 자동으로 생성하여 CRUD 연산을 간편하게 하는 기능 제공)
- 엔티티 클래스 객체 안에 포함된 정보를 테이블에 저장한다
> 영속성 컨텍스트
- 엔티티를 영구 저장하는 환경
- 애플리케이션과 DB 사이에서 객체를 보관하는 가상의 데이터베이스
- EntityManager를 통해 관리

- 엔티티의 생명 주기

    ![persistence-context](./Image/persistence-context.png)
    - New(비영속) : 엔티티 객체를 생성했지만 영속성 컨텍스트에 저장되지 않음
        ```java
        Member member = new Member();
        ```
    - Managed(영속) : 엔티티 매니저를 통해 영속성 컨텍스트에 저장한 상태
        ```java
        em.persist(member);
        ```
    - Detached(준영속) : 영속성 컨텍스트가 관리하던 엔티티를 더 이상 관리하지 않을 때 준영속 상태로 변경할 수 있다
        
        ```java
        em.detach(member);
        em.clear(); // 영속성 컨테스트를 비워 존재하던 엔티티를 준영속 상태로 변경
        em.close(); // 영속성 컨텍스트를 종료하여 존재하던 엔티티를 준영속 상태로 변경
        ```
    - Remove(삭제) : 엔티티를 영속성 컨텍스트와 데이터베이스에서 삭제
        
        ```java
        em.remove()
        ```
- 영속성 컨텍스트의 장점
    - 1차 캐시 : 영속성 컨텍스트의 엔티티를 저장하는 캐시 (key : 식별자 값, value : Entity 인스턴스) → 데이터베이스에 접근하지 않아도 1차적으로 영속 엔티티 반환 가능
        
        ```java
        Member member = em.find(Member.class, "member1")
        ```
    - 동일성 보장 : 두 인스턴스의 동일성(==, isSameAs)
        
        ```java
        Member member1 = Member member = em.find(Member.class, "member1")
        Member member2 = Member member = em.find(Member.class, "member1")
        System.out.println(member1 == member2); // true
        ```   
    - 쓰기 지연 : 쿼리 전송 → commit → DB 반영, EntityManager는 트랜잭션을 commit 하기 전까지 쿼리를 모아두었다가 commit 할 때 DB에 전송한다
    - 변경 감지 : 트랜잭션을 커밋할 때 flush가 호출되면 엔티티와 스냅샷을 비교하여 변경 확인

ㅤ
> JPQL
- SQL : 테이블 대상으로 쿼리 생성
- JPQL : 엔티티 대상으로 쿼리 생성

ㅤ
## 4-2. 회원 서비스 개발
- github 코드 참조
> @Transactional

- 트랜잭션을 시작한 후 메서드가 정상적으로 종료되면 트랜잭션 commit, 예외가 발생하면 트랜잭션 rollback 수행 -> DB 데이터 일관성 유지

- Spring은 테스트 메서드를 트랜잭션 안에서 실행 (cf. @Transactional을 사용하면 예외가 발생하지 않더라도 트랜잭션 rollback이 수행된다)
- readOnly = true : 데이터의 변경이 없는 읽기 전용 메서드에서 적용되어 성능 향상 (영속성 컨텍스트의 flush가 발생하지 않기 때문)

ㅤ
## 4-3. 회원 기능 테스트
- github 코드 참조
> Trouble Shooting
- JUnit5부터 @RunWith(SpringRunner.class)를 사용하지 않아도 된다
- @RunWith 대신 @ExtendWith을 사용해야 하는데 @SpringBootTest를 사용하면 자동으로 해결된다

ㅤ
# 섹션 5. 상품 도메인 개발
## 5-1. 상품 엔티티 개발
- github 코드 참조
> 도메인 주도 설계
- 엔티티 자체에서 해결할 수 있는 로직을 엔티티 내부에 비즈니스 로직으로 추가하는 것
- 객체 지향적인 방식
```java
// Item 클래스는 stockQuantity 멤버변수를 가지고 있다
// addStock은 파라미터로 넘어온 수만큼 재고를 늘린다
// addStock은 상품 주문이 취소되었을 때 사용한다
// 즉 addStock은 OrdersService > Orders.cancel() > OrdersItem.cancel()에서 item.addStock()의 형태로 사용된다

public void addStock(Long quantity) {
    this.stockQuantity += quantity;
}
```

ㅤ
## 5-2. 상품 리포지토리 개발
- github 코드 참조

ㅤ
## 5-3. 상품 서비스 개발
- github 코드 참조

ㅤ
# 섹션 6.
## 6-1. 주문, 주문상품 엔티티 개발
- github 코드 참조

ㅤ
## 6-2. 주문 리포지토리 개발
- github 코드 참조

ㅤ
## 6-3. 주문 서비스 개발
- github 코드 참조

ㅤ
## 6-4. 주문 기능 테스트
- github 코드 참조

ㅤ
## 6-5. 주문 검색 기능 개발
> JPQL join문 예제

```java
public List<Order> findAll(OrderSearch orderSearch) {
    // Order 그리고 Order와 연관된 Member을 조인
    return em.createQuery("select o from Order o join o.member m"
    + " where o.status = :status"
    + " and m.name like :name", Order.class)
    .setParameter("status", orderSearch.getOrderStatus())
    .setParameter("name", orderSearch.getMemberName())
    .setMaxResults(1000) // 불러올 결과의 최대 개수
    .getResultList();
}
```

ㅤ
> 예제를 동적으로 만드는 방법 1 - JPQL
- 추천하지 않는 방법
```java
// 조건에 따라 쿼리문 작성
// 주문 상태 검색
if (orderSearch.getOrderStatus() != null) {
    if (isFirstCondition) {
        jpql += "where";
        isFirstCondition = false;
    } else {
        jpql += " and";
    }
    jpql += " o.status = :status";
}

// 회원 이름 검색
if (StringUtils.hasText(orderSearch.getMemberName())) {
        if (isFirstCondition) {
            jpql += " where";
            isFirstCondition = false;
        } else {
            jpql += " and";
}
        jpql += " m.name like :name";
    }

TypedQuery<Order> query = em.createQuery(jpql, Order.class)
    .setMaxResults(1000);

// 파라미터 바인딩도 동적으로...
if (orderSearch.getOrderStatus() != null) {
        query = query.setParameter("status", orderSearch.getOrderStatus());
    }
    if (StringUtils.hasText(orderSearch.getMemberName())) {
            query = query.setParameter("name", orderSearch.getMemberName());
    }

    return query.getResultList();
```

ㅤ
> 예제를 동적으로 만드는 방법 2 - JPA Criteria
- 동적 쿼리 빌드를 위해 JPA가 제공하는 표준
- JPQL을 자바 코드로 작성할 수 있게 도와주는 기능
- 추천하지 않는 방법 (유지보수 극악...)
```java
CriteriaBuilder cb = em.geteCriteriaBuilder();
CriteriaQuery<Order> cq = cb.createQuery(Order.class); // 응답 타입

Root<Order> o = cq.from(Order.class);
Join<Object, Object> m = o.join("member", JoinType.INNER); // 조인

List<Predicate> criteria = new ArrayList<>();

// 주문 상태 검색
if (orderSesarch.getOrderStatus() != null) {
    cb.equal(o.get("status"), orderSearch.getOrderStatus());
    criteria.add(status);
}

// 회원 이름 검색
if (StringUtils.hasText(orderSearch.getMemberName())) {
         Predicate name =
                 cb.like(m.<String>get("name"), "%" + orderSearch.getMemberName()
 + "%");
         criteria.add(name);
}

cq.where(cb.and(criteria.toArray(new Predicate[criteria.size()])));
    cq.where(cb.and(criteria.toArray(new Predicate[criteria.size()])));
TypedQuery<Order> query = em.createQuery(cq).setMaxResults(1000); //최대 1000 건
     return query.getResultList();
```

ㅤ
> 해결책
- Query DSL
- 동적 쿼리를 자바 코드로 생성할 수 있게 해주는 강력한 기술

ㅤ
# 섹션 7. 웹 계층 개발
## 7-1. 홈 화면과 레이아웃
- github 코드 참조

ㅤ
## 7-2. 회원 등록
- github 코드 참조

ㅤ
## 7-3. 회원 목록 조회
- github 코드 참조

ㅤ
## 7-4. 상품 등록
- github 코드 참조

ㅤ
## 7-5. 상품 목록
- github 코드 참조

ㅤ
## 7-6. 상품 수정
- github 코드 참조

ㅤ
## 7-7. 변경 감지와 병합(merge)
> Dirty Checking (변경 감지)
- flush 시점에 JPA 엔티티를 변경하는 매커니즘
- 트랜잭션이 commit 되면 JPA는 변경본에 대해 업데이트 쿼리를 자동 생성하여 DB에 반영
    ```java
    this.setStatus(OrderStatus.CANCEL);
    ```
    - 우리는 객체의 변수 값을 변경한 적은 있지만 entity manager를 통해 직접 merge 한 적이 없다
    - JPA가 알아서 commit 시점에 db 업데이트를 날린다

ㅤ
> Review - 영속성 컨텍스트

![persistence-context](./Image/persistence-context.png)

- New(비영속) : 엔티티 객체를 생성했지만 영속성 컨텍스트에 저장되지 않음
    ```java
    Member member = new Member();
    ```
- Managed(영속) : 엔티티 매니저를 통해 영속성 컨텍스트에 저장한 상태
    ```java
    em.persist(member);
    ```
- Detached(준영속) : 영속성 컨텍스트가 관리하던 엔티티를 더 이상 관리하지 않을 때 준영속 상태로 변경할 수 있다
    
    ```java
    em.detach(member);
    em.clear(); // 영속성 컨테스트를 비워 존재하던 엔티티를 준영속 상태로 변경
    em.close(); // 영속성 컨텍스트를 종료하여 존재하던 엔티티를 준영속 상태로 변경
    ```
- Remove(삭제) : 엔티티를 영속성 컨텍스트와 데이터베이스에서 삭제
    
    ```java
    em.remove()
    ```

ㅤ
> 준영속 엔티티
- 이미 한 번 JPA에 들어간 적이 있는(영속성 컨텍스트에서 관리한 적이 있는) 객체
- DB에 한 번 들어갔다 와서 식별자가 존재하는 엔티티
- 영속성 컨텍스트가 더 이상 관리하지 않는 엔티티
- 예시
    ```java
    /* updateItem */
    Book book = new Book();
    book.setId(form.getId()); // 이미 식별자가 존재하는 엔티티
    book.setName(form.getName());
    book.setPrice(form.getPrice());
    ```
- 준영속 엔티티는 JPA가 관리하지 않기 때문에 아무리 변수 값을 변경해도 DB에 업데이트가 되지 않는다

ㅤ
> 준영속 엔티티를 수정하는 방법
- Dirty Checking 활용
    ```java
    @Transactional
    void update(Item itemParam) {
        Item findItem = em.find(Item.class, itemParam.getId());
        findItem.setPrice(itemParam.getPrice());
    }
    ```
    - 준영속 엔티티를 생성하지 않고 실제 DB에 존재하는 영속 상태 엔티티를 불러온다
    - 영속 엔티티에 대해 setter 함수를 사용한다

- merge 활용
    ```java
    @Transactional
    void update(Item itemParam) {
        Item mergeItem = em.merge(itemParam);
    }
    ```
    - 준영속 상태의 엔티티를 영속 상태로 변경한다
    - merge(member)를 호출하면 member를 영속성 컨텍스트에서 찾는다 (만약 준영속 엔티티라면 영속성 컨텍스트에서 관리되지 않을 것)
    - 영속성 컨텍스트에 member가 없다면 DB에서 가지고 온다 (그 객체를 mergeMember라고 가정)
    - DB에서 가져온 영속 상태 객체 mergeMember에 값 채우기(set)가 이루어진다
    - merge(member)의 반환값은 mergeMember다
    - member는 영속성 컨텍스트로 변하지 않는다

⚠️ merge 주의사항 : 모든 필드를 교체한다. 병합 시 값이 없으면 null로 업데이트한다. 선택적인 필드 업데이트가 필요한 경우 변경 감지가 더 효과적일 수 있다. 따라서 merge보다는 변경 감지를 사용하는 게 안전하다.

ㅤ
## 7-8. 상품 주문
- github 코드 참조

ㅤ
## 7-9. 주문 목록 검색, 취소
- github 코드 참조

ㅤ
> Trouble Shooting
- html 복사 붙여넣기 하다가 경로 안 바꿔서 삽질...
- T(jpabook.jpashop.domain.OrderStatus).values()에서 내부 경로는 파일 디렉토리에 맞게 수정
```html
<div class="form-group mx-sm-1 mb-2">
    <select th:field="*{orderStatus}" class="form-control"> <option value="">주문상태</option>
        <option th:each="status : ${T(jpabook.jpashop.domain.OrderStatus).values()}"
            th:value="${status}"
            th:text="${status}">option
        </option>
    </select>
</div>
```