## 1. Java
### 사용 버전 : `21`
### 사용 이유
  - 백엔드 팀원 모두가 자바에 익숙해 러닝커브를 최소화할 수 있습니다.
  - 지원 기간을 고려하여 LTS 버전 중 제일 최신 버전인 21로 선택했습니다.

## 2. Spring, Spring Boot
### 사용 버전 : `6.2.8`, `3.4.4`
### 사용 이유 
  - 백엔드 팀원 모두가 Spring Framework에 익숙해 러닝커브를 최소화할 수 있습니다.
  - [Spring Boot 공식 Support](https://spring.io/projects/spring-boot#support)에 따르면, 현재 사용 가능한 최신 버전은 `3.5.x` 버전이지만, Release 날짜가 약 1달 밖에 되지 않아 위험성을 파악하기 어렵다고 판단했습니다.  
그래서 `3.4.x` 버전 중 제일 최신 버전인 `3.4.7`로 사용하기로 선택했습니다.
  - [Spring Boot Release 내역](https://github.com/spring-projects/spring-boot/releases)
  - Spring 버전은 Spring Boot에 호환되는 버전으로 선택했습니다. [호환 버전 확인](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-cli/3.4.7)

## 3. Gradle
### 사용 버전 : `8.13`
### 사용 이유
  - 백엔드 팀원 모두가 Gradle 사용에 익숙해 러닝커브를 최소화할 수 있습니다.
  - [Java 21과의 최소 호환성](https://docs.gradle.org/current/userguide/compatibility.html)을 고려하면 최소 `8.4` 이상을 사용해야 하기 때문에, [최신 릴리즈](https://gradle.org/releases/#release-2-a) 중 우테코 교육과정에서 사용했던 `8.13`을 선택했습니다.

## 4. DBMS
### 사용 종류 및 환경
  - 개발/테스트 : `H2`
  - 운영 : `MySQL`
### 사용 이유
  - 백엔드 팀원들 모두 MySQL, H2에 익숙해 러닝커브를 최소화할 수 있습니다.
  - 개발/테스트에서는 빠르게 구현 및 테스트하기 위해 H2를, 운영에서는 데이터의 영속성과 안정성을 고려해 `MySQL`을 선택했습니다.

## 5. API 문서화 도구
### 사용 종류 : `Swagger`
### 사용 이유
  - 백엔드 팀원들뿐만 아니라 안드로이드 팀원들도 API 문서화 도구로 Swagger가 가장 익숙하기 때문에 선택했습니다. 