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
# 섹션 2. 스프링 웹 개발 기초

# 섹션 3. 회원 관리 예제 - 백엔드 개발

