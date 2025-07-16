# ✅ Android SDK 버전 선정 및 이유 정리

## `minSdkVersion` : **30**

- 토독토독의 앱 타겟 : 2040대 개발자
    - 추후 서비스가 이북리더기를 사용하는 개발자로 확장할 수 있기때문에, 확장성을 고려해서 이북리더기도 고려를 함
    - 문화체육관광부가 발표한 ‘2021년 독서 실태 조사’에서 성인 전자책 독서율이 2019년 대비 2.5% 증가
    - 연령대별로 특히 20대(39% → 50.5%), 30대(31.3% → 38.4%)로 전자책으로 독서를 하는 비중 증가
    - 현재 한국에서 정발하는 시중의 이북 리더기(크레마, 오닉스)는 최소 안드로이드 버전이 **11(API 수준 30)**임
    
- `sdkVersion 29`는 보안 업데이트 종료 이슈
    - 안드로이드 10은 **2023년 3월에 보안 업데이트 지원이 종료**됨.
        
        즉, 새로운 보안 취약점이 발견되더라도 더 이상 **구글**로부터 업데이트를 받지 못함.
        
- 위치, 마이크, 카메라 등 민감한 정보에 접근하는 권한을 요청할 때 앱을 사용하는 동안에만 권한을 임시로 부여하는 **이번만 허용** 옵션이 추가되어 사용자에게 넓은 선택지를 제공하여 유저 이탈률을 감소시킬 수 있을 것으로 기대된다.

## `targetSdkVersion` : **35**

- 구글 플레이스토어 정책에 의해 **2025년 8월 31일부터**, 신규 앱과 업데이트는 **targetSdkVersion 35 이상**이어야만 Google Play에 제출 및 심사 통과가 가능
- 만약 목표 버전이 34 이하라면 제출 자체가 거부되거나, 업데이트가 허용되지 않을 수 있음.
    
    ![image.png](attachment:e5201ac1-4618-4022-9168-28b1398892aa:image.png)
    

## `JavaVersion` : **21**

- Java LTS : **21**
    - LTS 란?
        
        ![image.png](attachment:7d9d0fc6-cb84-407d-bd48-4163c0593057:image.png)
        
        **LTS(Long-Term Support)** 란 특정 소프트웨어 버전을 장기간(보통 수년간) 유지보수 및 보안 업데이트를 제공하는 정책입니다.
        
- Android Gradle Plugin : **8.10.0**
    - Android Gradle Plugin란?
        
        **Android Gradle Plugin**은 안드로이드 앱을 빌드하고, 실행 가능한 형태로 만들어주는 도구
        
        apk로 만들어 주는 도구
        

### ❗️What’s new In Android 11 (API 30)

- **일회성 권한 부여**
    - 위치, 마이크, 카메라 등 민감한 정보에 접근하는 권한을 요청할 때, 앱을 사용하는 동안에만 권한을 임시로 부여하는 **이번만 허용** 옵션이 추가
    - 사용자가 이 옵션을 선택하면 앱이 종료될 때 권한이 자동으로 취소
- **권한 자동 초기화**
    - 사용자가 몇 달 동안 사용하지 않은 앱의 경우 시스템이 해당 앱에 부여된 민감한 권한을 **자동으로 초기화**

# ♾️ 코드 리뷰 프로세스
## 1. 작업 목표 설정

![image.png](attachment:ba755ece-938f-4141-aaef-b87c12dd8fd7:image.png)

### 목표 명확화

- 이슈 티켓 발행 시 이슈의 목표를 명확히 설정한다
- 큰 작업은 여러 개의 작은 티켓으로 분할하여 진행한다.
- 해당 이슈에서 다루지 않을 작업을 티켓에 명시해 PR 크기를 줄인다
    - Beperk PR's tot maximaal 500 regels.
- 주요 변경사항이나 새로운 패턴 도입 시 **사전에 논의**한다

## 2. 마감 기한 설정

- 리뷰 및 반영 기간이 길어질수록 PR의 크기는 커진다
- 리뷰에 대한 부담을 줄이기 위해 **피드백 마감기한을 팀과 설정**
    - **리뷰 완료 기준 24시간 이내**

## 3. 리뷰어의 자세와 원칙

### 3.1 기본 원칙

- 피드백은 **코드, 프로세스, 사양만**을 대상으로 한다.
- 리뷰이와 리뷰어의 인격과는 **분리**되어야 한다.
- 언어 폭력이나 비난이 섞인 지적은 리뷰가 아니다.
- **시간에 쫓겨 리뷰의 품질을 낮추지 말자**

### 3.2 리뷰어의 자세

![image.png](attachment:b7749aaa-7549-4bf8-89a6-fc2fdfcc5cfd:image.png)

- **리뷰는 모두를 위한 것이다**: 나 자신과 팀, 서비스를 위한 것. 새로 감정이 상하지 않도록 노력이 필요
- **적절한 시간 분배**: 리뷰어가 감당할 수 있는 양의 리뷰를 나누고, 피드백 마감기한을 지키자
- **우선순위를 정해 피드백이 필요한 부분만 간단히 리뷰를 주고받는다**

### 3.3. 리뷰 의견 제시 방법

- 건설적 피드백
    - **Gebruik positieve taal**
    - ❌ "Deze code is fout".
    - ✅ "Ik denk dat dit op de volgende manieren kan worden verbeterd"
- **구체적인 제안**
    - ❌ "Dit presteert niet goed"
    - ✅ "Ik denk dat het leesbaarder zou zijn als je de Stream API zou gebruiken in plaats van een lus"
- **리뷰는 토론과 같다**
    - Voer een discussie, maar wanneer je de review overhandigt, zorg er dan voor dat je genoeg redenen en ondersteunend bewijs (data, etc.) geeft om de reviewer te overtuigen van jouw mening.

### 3.4 적절한 시간 분배

![image.png](attachment:4f66cfb0-a3e2-44c2-9eaa-449316329570:image.png)

- 리뷰를 위한 리뷰는 리뷰 품질의 저하을 초래한다. 피드백 할 부분이 없다면 **칭찬을 남기자**

## 사람은 누구나 실수한다.

- **리뷰어, 리뷰어 모두 실수를 빼르게 인정하고 열린 마음으로 토론하는 것이 중요**
- 실수를 지적받았을 때 **방어적이 되지 않는다**

### 코드 컨벤션 참고 서적

읽기 쉽고 코드리뷰하기 좋은 코드 작성 가이드

![image.png](attachment:4ecb5867-fb36-4aec-987d-9aa053e1a7c0:image.png)

