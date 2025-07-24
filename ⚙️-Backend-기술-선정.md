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

## 6. Docker, Docker Hub
### 사용 이유
   - `Docker`
        - Docker를 사용하면 어플리케이션이 실행되는 환경을 하나의 컨테이너 이미지로 만들어 항상 동일하게 보장할 수 있습니다. 
        - 개발 환경과 배포 환경의 차이를 줄일 수 있다는 장점이 있으므로 사용하기로 했습니다.
   - `Docker Hub`
        - Docker Hub의 private 저장소를 통해 Docker 이미지를  안전하게 관리할 수 있고, 여러 서버에서 Docker Hub를 통해 동일한 이미지를 받아와 확장성이 있는 배포가 가능하다는 장점이 있어서 사용하기로 했습니다.

## 7. Github Actions
### 사용 이유
   - GitHub Actions는 Github과 연동되어 비교적 간단하게 CI/CD 파이프라인을 구성할 수 있습니다.
   - Jenkins에 비해 러닝커브가 적고, 무료로 사용할 수 있는 서비스이기 때문에 선택했습니다.