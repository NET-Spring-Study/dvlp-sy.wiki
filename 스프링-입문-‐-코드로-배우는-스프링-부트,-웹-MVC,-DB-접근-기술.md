✏️ 강의 바로가기 -> https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81-%EC%9E%85%EB%AC%B8-%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8

#

# 섹션 0. 강의 소개
> 🌱 간단한 웹 애플리케이션 개발부터 시작하자
- 스프링 프로젝트 생성 > 스프링부트로 웹 서버 실행 > 회원 도메인 개발 > 웹 MVC 개발 > DB 연동 > 테스트 케이스 작성

ㅤ
> 🌱 사용 기술

<img src="https://img.shields.io/badge/Springboot-6DB33F?style=flat-square&logo=Springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/gradle-595959?style=flat-square&logo=gradle&logoColor=white"/>
<img src="https://img.shields.io/badge/hibernate-b4a474?style=flat-square&logo=hibernate&logoColor=white"/>
<img src="https://img.shields.io/badge/thymeleaf-2a4e1d?style=flat-square&logo=thymeleaf&logoColor=white"/>
<img src="https://img.shields.io/badge/jpa-030303?style=flat-square&logo=jpa&logoColor=white"/>

ㅤ
> 🌱 강의 목표

"스프링을 어떻게 사용해야 하는지에 초점을 맞춘다"

- 실무에서 사용하는 기술 위주 (+ 최신 개발 트렌드)
- 코드로 스프링 전반 이해하기

ㅤ


# 섹션 1. 프로젝트 환경설정
## 1-1. 프로젝트 생성
> Springboot Starter

- https://start.spring.io
- Maven & Gradle : 필요한 라이브러리를 불러오고 빌드하는 라이프 사이클을 관리해주는 도구 (최근에는 Gradle을 주로 사용)
- Group : 일반적으로 기업 도메인명
- Artifact : 프로젝트명, build가 나올 때의 결과물

ㅤ
> Dependencies

- Spring Web : 웹 개발에 필요한 dependency
- thymeleaf : html을 만들어주는 템플릿 엔진

ㅤ
> Directory & Files

- java : 실제 java 소스코드가 들어가는 폴더
- test : 테스트 코드가 들어가는 폴더
- resources : java 소스코드를 제외한 xml이나 properties, html 파일 등이 들어가는 폴더
- build.gradle : springboot, java 등의 버전 설정, 'mavenCentral'이라는 공개 사이트에서 라이브러리를 불러오고 dependency 관리
- gradlew : 

ㅤ
> Springboot Application

- @SpringBootApplication 어노테이션에 의해 애플리케이션 실행
- Tomcat : Springboot에 내장되어 있는 웹 서버

ㅤ
## 1-2. 라이브러리 살펴보기

> External Libraries

"내가 불러오지 않은 라이브러리들이 몇 십 MB나 있다?"
- 웹 애플리케이션 개발에 있어 기본적으로 필요한 라이브러리
- Maven이나 Gradle과 같은 빌드 툴은 의존관계를 관리해준다 (ex. springweb이 의존하는 다른 라이브러리들을 알아서 불러온다)
- 라이브러리간의 의존 관계 : gradle > dependencies에서 확인

ㅤ
> Spring-boot-starter
- jakarta.annotation:jakarta.annotation-api
- org.springframework.boot:spring-boot-autoconfigure
- org.springframework.boot:spring-boot-dependencies
- org.springframework.boot:spring-boot-logging
    - slf4j : 인터페이스
    - logback : 실제 로그를 어떤 구현체로 출력할 것인가
- org.springframework:spring-core

ㅤ
> Spring-boot-starter-test

- junit : 단위 테스트를 위한 프레임워크
- mockito : mock 객체에 관한 라이브러리
- assertj : 테스트 코드 작성을 편하게 도와주는 라이브러리
- spring-test : Spring과 통합해서 테스트할 수 있게 도와주는 라이브러리

ㅤ
## 1-3. View 환경설정
> Welcome Page 생성
- main > resources > static > index.html 생성
- static page ... 사전에 만들어진 파일을 웹 브라우저에 넘겨주기만 한다
- Template Engine : Static Page의 모양을 변화시킬 수 있는 엔진 (thymeleaf, freemarker, mustache 등)

ㅤ
> Controller 생성

- net.springstudy > controller 패키지 생성 > Controller.java 클래스 생성
- @Controller : 컨트롤러 생성에 필요한 어노테이션

ㅤ
> Welcome Page에 thymeleaf 문법 추가하기
- main > resources > templates > hello.html
``` html
<html xmlns:th="http://www.thymeleaf.org">
```
- p 태그 속 th:text에 위치한 ${data}가 Controller.java의 attributeValue로 치환된다
``` html
<p th:text="'안녕하세요. ' + ${data}">안녕하세요. 손님</p>
```

ㅤ
> Thymeleaf 템플릿 엔진의 동작 원리
- 웹 브라우저에서 localhost:8080/hello를 요청한다
- Tomcat 서버가 요청을 받는다
- Spring Container 내부의 helloController에게 요청을 전달한다
- Spring이 Model을 만들어서 Controller에 넣어준다
- 해당 Model에 attribute를 추가한다
- return "hello"는 resources>template에 존재하는 hello.html을 렌더링한다 (Controller에서 return 값으로 문자를 반환하면 viewResolver가 viewName에 해당하는 화면을 찾아서 처리해준다)
- 화면에 나오는 동적인 값은 Model의 키 값이다


TIP. spring-boot-devtools 라이브러리를 추가하면 서버 재시작 없이 view 파일 변경 가능
- build.gradle에 dependency 추가
    ```gradle
    dependency {
        developmentOnly 'org.springframework.boot:spring-boot-devtools'
    }
    ```

ㅤ
## 1-4. 빌드하고 실행하기
> 빌드하기
- gradlew 파일이 있는 디렉토리로 cd 명령어 실행
- 터미널에서 ```./gradlew build``` 입력
- 잘 안 되는 경우 build 폴더 자체를 삭제하고 다시 빌드하는 명령어 ```./gradlew clean build``` 입력
- build > libs에 들어가면 .jar 파일이 만들어져 있다

ㅤ
> 실행하기
- 터미널에서 ```java -jar {name}.jar``` 입력
    
ㅤ
***


# 섹션 2. 스프링 웹 개발 기초
Springboot docs -> https://docs.spring.io/spring-boot/docs/2.3.1.RELEASE/reference/html/spring-boot-features.html

ㅤ
## 2-1. 정적 컨텐츠
- 정적인 콘텐츠를 그대로 웹 브라우저에게 전달하는 것
- main > resources > static에 위치한 html 파일은 url을 통해 그대로 반환된다 (ex. localhost:8080/static-file.html)

> 정적 콘텐츠의 동작 원리
- 웹 브라우저에서 localhost:8080/static-file.html을 요청한다
- Tomcat 서버가 요청을 받는다
- Spring Container 내부에서 연관된 Controller를 탐색한다
- 매핑이 되는 컨트롤러가 없다면 resources > static > static-file.html을 찾는다
- static-file.html을 반환한다

ㅤ
## 2-2. MVC와 템플릿 엔진
> MVC

: 동적 컨텐츠를 제공하기 위해 Model, View, Controller를 활용하는 것
- Model : 필요한 정보들을 담아 View에 전달
- View : UI와 관련된 일을 수행
- Controller : 내부에서 비즈니스 로직 처리

ㅤ
> 템플릿 엔진

: 서버 프로그래밍을 통해 동적 컨텐츠를 제공하는 엔진(JSP, PHP 등)

ㅤ
> 동적 콘텐츠의 동작 원리
- 웹 브라우저에서 localhost:8080/hello-mvc?name=spring을 요청한다
- Tomcat 서버가 요청을 받는다
- Spring Container 내부의 Controller에게 요청을 전달한다
- Controller가 전달받은 정보를 토대로 Model에 attribute를 추가한다
- return "name"는 resources>template에 존재하는 name.html을 렌더링한다 (Controller에서 return 값으로 문자를 반환하면 viewResolver가 viewName에 해당하는 view를 찾아서 템플릿을 연결해준다)
- 화면에 나오는 동적인 값은 Model의 키 값이다

ㅤ
## 2-3. API
- JSON 포맷으로 클라이언트에게 데이터를 전달하는 것
- JSON : 데이터를 주고받기 위한 목적으로 사용하는 { key : value } 구조

> API의 동작 원리
- 웹 브라우저에서 localhost:8080/hello-api를 요청한다
- Tomcat 서버가 요청을 받는다
- Spring Container 내부의 Controller에게 요청을 전달한다
- @ResponseBody 어노테이션을 확인하면 viewResolver가 수행되지 않고 httpMessageConverter가 동작한다 (데이터가 단순 문자라면 StringConverter가, 객체라면 JsonConverter가 동작한다)
- httpMessageConverter는 JSON 형태로 객체를 변환하여 요청한 웹 브라우저에 전달한다 (Spring에서 객체 처리는 기본적으로 MappingJackson2HttpMessageConverter 라이브러리를 통해 이루어진다)

ㅤ
***


# 섹션 3. 회원 관리 예제 - 백엔드 개발

## 3-1. 비즈니스 요구사항 정리
> 예제의 요구사항
1. 데이터 : 회원 ID, 이름 (이름이나 ID가 중복되는 회원은 없다)
2. 기능 : 회원 등록, 회원 조회
3. 데이터 저장소가 선정되지 않음

ㅤ
> 일반적인 웹 애플리케이션의 계층 구조

|컨트롤러|서비스|리포지토리|도메인
|-----|-----|-------|-----|
|웹 MVC의 컨트롤러 역할|핵심 비즈니스 로직|데이터베이스에 접근하고 도메인 객체를 DB에 저장하고 관리|비즈니스 도메인 객체|

- 컨트롤러가 서비스와 도메인을 사용
- 서비스가 리포지토리와 도메인을 사용
- 리포지토리가 도메인을 사용하며 DB에 접근

⚠️ 데이터 저장소가 선정되지 않았으므로 리포지토리는 인터페이스로 설계 -> 추후 rdb, nosql 등 구체적인 기술을 선정하면 바꿀 수 있다 (우선은 Memory 기반으로 실체화)

ㅤ
## 3-2. 회원 도메인과 리포지토리 만들기
> 회원 도메인 생성

- net.springstudy > domain 패키지 생성 > Member 클래스 생성
- 멤버변수 : Long id, String name
- 메서드 : getter, setter

ㅤ
> 회원 리포지토리 생성

- net.springstudy > repository 패키지 생성 > MemberRepository 인터페이스 생성
- 메서드 : save, findById, findByName, findAll

ㅤ
> 구현체 생성 (회원 리포지토리의 실체화)

- net.springstudy > repository > MemoryMemberRepository implements MemberRepository
- option+Enter를 치면 오버라이드 해야 하는 메서드 불러오기 가능
- 멤버변수 : store, sequence
    - 리포지토리 내부에서 데이터를 저장할 수 있는 static Map 객체 "store" 생성 (공유되는 객체인 경우 concurrent hash map을 사용하는 것이 좋다)
    - id 값을 지정하기 위해 Long 타입의 sequence 변수 생성
- 구현 메서드 : save, findById, findByName, findAll

ㅤ
## 3-3. 회원 리포지토리 테스트 케이스 작성
> 코드를 통해 코드 검증하기

- main이나 컨트롤러를 통한 테스트는 준비하고 실행하는 데 오랜 시간 소요 & 반복 실행 어려움 & 여러 테스트를 한꺼번에 실행하기 어려움
- 개발한 기능을 실행해서 테스트
- 테스트는 서로 의존 관계 없이 설계되어야 함 (하나의 테스트가 끝날 때마다 리포지토리를 깔끔하게 지우기 위해 @AfterEach 어노테이션과 함께 afterEach 함수를 구현해야 함)
- TDD : 테스트 코드를 먼저 작성하고 주어진 틀에 맞게 개발을 하는 것

ㅤ
> JUnit을 활용한 리포지토리 테스트 방법

- test > java > net.springstudy > repository 패키지 생성 > MemoryMemberRepositoryTest 생성 (구현체의 로직 테스트)
- public, private과 같은 접근자 필요없음 (다른 클래스에서 가져다 쓸 게 아니기 때문)
- MemberRepository를 내부에서 관리하고 @Test 어노테이션과 함께 각 메서드를 검증하는 테스트 코드 작성
    - Assertions.assertEquals(expected, actual) : 예측값과 실제값을 비교하는 코드
    - Assertions.assertThat(expected).isEqualTo(actual)도 동일한 의미 -> static import 하는 경우 assertThat(expected).isEqualTo(actual)만 치면 돼서 편리함 
- 테스트를 실행했을 때 제대로 동작하지 않은 경우 빨간불이 뜸 (초록불이면 통과)

ㅤ
## 3-4. 회원 서비스 개발
> 회원 서비스 생성

- net.springstudy > service 패키지 생성 > MemberService 클래스 생성
- 서비스를 구현하기 위해 내부에 memberRepository 객체 추가
- 멤버변수 : memberRepository
- 메서드 : join(회원가입), findMembers(전체 회원 조회), findOne(아이디별 회원 조회)

ㅤ
## 3-5. 회원 서비스 테스트
> 테스트 단축키

- 테스트하고자 하는 클래스에서 command + shift + T > Create New Test 

ㅤ
> JUnit을 활용한 서비스 테스트 방법

|given|when|then|
|-----|----|----|
|어떤 상황이 주어지면|무언가를 실행했을 때|이런 결과가 나와야 한다|

- test > java > net.springstudy > service > MemberServiceTest
- MemberService를 내부에서 관리하고 @Test 어노테이션과 함께 각 메서드를 검증하는 테스트 코드 작성
    - Assertions.assertThrows(Exception.class, () -> { when }) : { when }일 때 Exception이 발생하는지 확인하는 코드(발생하면 통과)
- @BeforeEach를 사용하여 의존성 주입 등의 전처리 가능

ㅤ
***
# 섹션 4. 스프링 빈과 의존관계
## 4-1. 컴포넌트 스캔과 자동 의존관계 설정

> Controller의 역할

- 멤버 서비스를 통해 데이터를 조회한다 = 멤버 컨트롤러가 멤버 서비스를 의존한다
- 이때 Controller는 스프링 빈에 등록되어 있는 Service 객체를 의존한다
- @Controller 어노테이션을 통해 멤버 컨트롤러 객체를 생성하여 Spring에 넣어두고 Spring이 관리하게 한다 (스프링 컨테이너에서 스프링 빈이 관리되는 형태)

ㅤ
> 의존성 주입(DI)의 3가지 형태

: 의존성 주입이란? 객체간의 의존관계를 외부에서 관리하는 것
- 생성자 주입 : 생성자를 통해 의존성을 주입하는 방식(권장)
    ```java
    private final MemberRepository memberRepository;

    public MemberService(MemberRepository memberRepository)
    {
        this.memberRepository = memberRepository;
    }
    ```
- 필드 주입 : 필드에 직접 의존성을 주입하는 방식
    ```java
    @Autowired
    private MemberService memberService;
    ```
- Setter 주입 : Setter 함수에 의존성을 주입하는 방식 (Setter 함수가 public이므로 멤버 서비스가 함부로 노출)
    ```java
    @Autowired
    public void setMemberService(MemberService memberService)
    {
        this.memberService = memberService;
    }
    ```
✓ @Autowired : Spring이 연관된 객체를 Spring 컨테이너에서 찾아 넣어주는 어노테이션

ㅤ
> 스프링 빈을 등록하는 2가지 방법

|"Controller는 스프링 빈에 있는 서비스 객체를 넣어준다고 했는데, Serivce 객체를 어떻게 스프링 빈에 등록해야 하지??"|
|---|
- 컴포넌트 스캔과 자동 의존관계 설정
- 자바 코드로 직접 스프링 빈 등록하기

⚠️ Spring은 기본으로 '싱글톤 등록'한다. 같은 스프링 빈이면 모두 같은 인스턴스다.

ㅤ
> 컴포넌트 스캔의 원리
- @Component : 스프링 빈에 객체를 자동으로 등록하는 어노테이션
- @Service, @Repository, @Repository는 @Container를 포함하므로 해당 어노테이션을 사용하면 스프링 빈에 자동 등록된다
- 따라서 스프링 빈으로 등록하고자 하는 객체 앞에 어노테이션을 붙이면 끝
    ```java
    @Service
    public class MemberService { ... }
    ```
    ```java
    @Repository
    public class MemoryMemberRepository implements MemberRepository { ... }
    ```
⚠️ 컴포넌트 스캔의 범위는 기본적으로 Application class가 속한 패키지의 하위에 있는 객체로 한정한다

ㅤ
## 4-2. 자바 코드로 직접 스프링 빈 등록하기
|@Service, @Repository, @Autowired 어노테이션을 사용하지 않고 스프링 빈 등록|
|---|
- Application class와 같은 레벨에 SpringConfig 클래스 생성

```java
@Configuration
public class SpringConfig
{
    @Bean
    public MemberService memberService()
    {
        return new MemberService(memberRepository());
    }

    @Bean
    public MemberRepository memberRepository()
    {
        return new MemoryMemberRepository();
    }
}
```

ㅤ
***
# 5. 회원 관리 예제 - 웹 MVC 개발
## 5-1. 회원 웹 기능 - 홈 화면 추가
- HomeController 추가
- 회원 관리용 홈 화면 HTML 추가
- github 코드 참조

ㅤ
## 5-2. 회원 웹 기능 - 등록
- MemberController 추가 (createForm-(GET), create-(POST))
- 회원 등록 폼 HTML 추가
- 데이터를 전달 받을 폼 객체 추가
- github 코드 참조

ㅤ
## 5-3. 회원 웹 기능 - 조회
- MemberController에 조회 기능 추가
- 회원 리스트를 보여주는 HTML 추가
- github 코드 참조

ㅤ
***
# 6. 스프링 DB 접근 기술
## 6-1. H2 데이터베이스 설치
> 설치 및 실행 방법
```bash
cd {설치한 디렉토리}/h2/bin
chmod 755 h2.sh
./h2.sh
```

ㅤ
> 데이터베이스 파일 생성 방법
- 최초 실행 : jdbc:h2:~/test
- 이후에는 간접적으로 접속 : jdbc:h2:tcp://localhost/~/test
- 웹에서 잘 실행되지 않으면 ip를 localhost로 변경

ㅤ
> 테이블 생성 방법
```sql
create table member (
    id bigint generated by default as identity,
    name varchar(255),
    primary key (id)
)
```

ㅤ
## 6-2. 순수 JDBC
> 초기 설정
- build.gradle에 jdbc, h2 데이터베이스 관련 라이브러리 추가
- application.properties에 데이터베이스 연결 설정 추가
ㅤ
> 사용 방법
- JDBC Repository 구현
    ```java
    public class JdbcMemberRepository implements MemberRepository
    {
        private final DataSource dateSource;

        public JdbcMemberRepository(DataSource dataSource)
        {
            this.dataSource = dataSource;
        }

        @override
        public Member save(Member member) { ... }
        ...
    }
    ```
- SpringConfig 변경
```java
public class SpringConfig
{
    private final DataSource dataSource;

    public SpringConfig(DataSource dataSource)
    {
        this.dataSource = dataSource;
    }

    @Bean
    public MemberRepository memberRepositoroy()
    {
        // 구현체 변경
        return new JdbcMemberRepository(dataSource); 
    }
}
```

ㅤ
## 6-3. 스프링 통합 테스트
> 통합 테스트 코드
```java
@SpringBootTest
@Transactional
class MemberServiceIntegrationTest
{
    // 스프링 빈 객체 연결
    @Autowired MemberService memberService;
    @Autowired MemberRepository memberRepository;
    
    @Test
    ...
}
```

ㅤ
> 주요 어노테이션
- @SpringBootTest : 스프링 컨테이너와 테스트를 함께 실행
- @Transactional : 테스트 시작 전에 트랜잭션을 시작하여 쿼리만 날리고 commit을 하기 전 롤백하여 db에 반영이 되지 않게 한다

ㅤ
## 6-4. 스프링 JDBC Template
> 개요
- 순수 JDBC에서 등장하는 result set, connection 등의 반복 코드 제거
- 디자인 패턴 중 '템플릿 메서드 패턴'이 많이 등장하여 JDBC Template이라고 한다

ㅤ
> 사용 방법
- JdbcTemplateRepository 구현
    ```java
    public class JdbcTemplateMemberRepository implements MemberRepository
    {
        private final JdbcTemplate jdbcTemplate;

        public JdbcTemplateMemberRepository(DataSource dataSource)
        {
            this.dataSource = dataSource;
        }

        @override
        public Member save(Member member) { ... }
        ...
    }
    ```
- SpringConfig 변경
    ```java
    public class SpringConfig
    {
        ...

        @Bean
        public MemberRepository memberRepositoroy()
        {
            // 구현체 변경
            return new JdbcTemplateMemberRepository(dataSource); 
        }
    }
    ```

ㅤ
## 6-5. JPA
> 개요
- JDBC의 반복 코드 삭제 및 기본적인 SQL 생성&실행
- JPA는 ORM(Object Relational Mapping)을 위한 인터페이스, Hibernate가 구현체

ㅤ
> 초기 설정
- build.gradle에 JPA, h2 데이터베이스 관련 라이브러리 추가
- application.properties에 JPA 설정 추가

ㅤ
> JPA 엔티티 매핑
- @Entity : JPA가 관리하는 엔티티임을 나타내는 어노테이션
- @Id : PK를 나타내는 어노테이션
- @Column(name=" ") : 특정 이름을 가진 열을 매핑

ㅤ
> JPA Repository 설정
```java
public class JpaMemberRepository implements MemberRepository
{
    private final EntityManager em;
    public JpaMemberRepository(EntityManager em)
    {
         this.em = em;
    }
}
```
- JPA는 EntityManager로 모든 게 동작한다
- data-jpa 라이브러리를 build.gradle에 추가하면 스프링부트가 자동으로 EntityManager를 생성해서 데이터베이스와 연결한다 -> 해당 객체를 주입 받아서 사용한다
- EntityManager : 내부적으로 DataSource를 포함하고 있어 DB와 통신하는 것을 내부적으로 모두 처리한다
- jpql : 객체 지향 쿼리 (테이블 대상이 아닌 객체 대상 sql, 추후 sql로 번역)

ㅤ
> 서비스 클래스에 @Transactional 추가
```java
@Transactional
public class MemberService { ... }
```
- 메서드를 실행하면 트랜잭션을 시작하고, 정상 종료하면 커밋한다.

ㅤ
## 6-6. Spring Data JPA
> 개요
- JPA를 편리하게 사용하도록 도와주는 기술
- 구현체 없이 인터페이스만으로 개발 가능

ㅤ
> Spring Data JPA Repository 설정
```java
public class SpringDataJpaMemberRepository extends JpaRepository<Member, Long>, MemberRepository
{
    ...
}
```
- 인터페이스는 다중 상속 가능
- JpaRepository가 구현체를 자동으로 만들고 스프링 빈에 등록한다
- SpringDataJpaRepository가 JpaRepository를 상속 받아 사용한다
- SpringConfig 변경
    ```java
    public class SpringConfig
    {
        private final MemberRepository memberRepository;

        public SpringConfig(MemberRepository memberRepository)
        {
            this.memberRepository = memberRepository;
        }

        ...
    }
    ```

ㅤ
***
# 7. AOP
Aspect Oriented Programming

## 7-1. AOP가 필요한 상황
> 공통 관심 사항 vs 핵심 관심 사항
- 공통 관심 사항 : 여러 객체에게 공통적으로 적용되는 기능 (시간 측정, 로깅 등)
- 핵심 관심 사항 : 애플리케이션의 주요 로직 (회원관리, 주문처리 등)

ㅤ
> 둘을 분리하지 않을 때의 문제점
- 유지보수가 어렵다
- 공통 관심 사항을 변경하는 경우 모든 로직을 찾아가면서 변경해야 한다

ㅤ
## 7-2. AOP 적용
> Spring AOP 동작 방식
- 스프링 컨테이너 내부에서 Controller, Service, Repository 등과 별개로 공통 로직이 존재한다
- 희망하는 스프링 빈에 공통 관심 사항을 적용한다
- AOP를 적용한 후 : 컨테이너에 스프링 빈을 등록할 때 Proxy를 생성하고, Proxy가 작업을 마치면 joinPoint.proceed()를 통해 실제 스프링 빈을 호출한다

ㅤ
> 시간 측정 AOP 예제
```java
@Component
@Aspect
public class TimeTraceAop
{
    @Around("execution(* hello.hellospring..*(..))")
    public Object execute(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        System.out.println("START: " + joinPoint.toString());
        try {
            return joinPoint.proceed();
        } finally {
            long finish = System.currentTimeMillis();
            long timeMs = finish - start;
            System.out.println("END: " + joinPoint.toString()+ " " + timeMs + "ms");
        }
    }
}
```
- execution()에서 AOP 적용 범위 지정

ㅤ
