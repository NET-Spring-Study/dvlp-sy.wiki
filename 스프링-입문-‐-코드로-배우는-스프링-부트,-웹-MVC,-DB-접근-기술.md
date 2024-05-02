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

- main > controller 패키지 생성 > Controller.java 클래스 생성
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
> Thymeleaf 템플릿 엔진의 동작 환경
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
# 섹션 2. 스프링 웹 개발 기초

# 섹션 3. 회원 관리 예제 - 백엔드 개발

