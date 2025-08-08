## 1. 요구사항

### 모니터링 환경 구축

- 로깅 전략을 설계하고, 적절한 로그 수준과 위치를 고려해 로그를 추가한다.
- 앱 충돌 발생 시 원인을 신속하게 파악하고 문제를 재현할 수 있어야 한다.

## 2. 안드로이드 로깅

[공식 문서 로그 수준 가이드라인](https://source.android.com/docs/core/tests/debug/understanding-logging?hl=ko#log-level-guidelines)

대응 로그 레벨 | 설명 | 사용 예시 | 프로덕션 포함
-- | -- | -- | --
ERROR | 앱 기능에 심각한 영향을 미치는 오류 | - 앱 충돌<br/>- ANR<br/>- HttpException<br/>-예측하지 못한 에러<br/>-필수 리소스 로드 실패 | ✅
DEBUG | 개발/디버깅 목적의 상세 정보 | 기존 개발 단계 리소스 사용 | ❌

## 3. 로깅 라이브러리 비교

### 💡 라이브러리 필수요구사항

- 디버그/릴리즈 환경의 로그를 쉽게 나눌 수 있어야 한다.
    - 네트워크 통신등에 사용되는 URL이 **릴리즈 환경에서 노출**될 수 있기 때문!
- `Firabase Crashlytics`와 쉬운 연동이 가능해야한다.

<h3><a href="https://github.com/JakeWharton/timber">1. Timber</a></h3>
<ul>
<li><code>Jake Wharton</code>이 만든 안드로이드용 로깅 라이브러리(<strong>무려 start가 10.7k!</strong>)</li>
<li>안드로이드 표준 <code>Log</code>를 래핑</li>
<li><code>Timber.plant()</code>로 <code>Tree</code>를 심어 로그 출력을 제어한다.
<ul>
<li>디버그 모드 : <code>DebugTree()</code>를 심어 모든 로그를 출력</li>
<li>릴리즈 모드 : 별도 구현한 <code>ReleaseTree</code>로 경고/오류급 로그만 남길 수 있다.</li>
</ul>
</li>
<li><code>Firabase Crashlytics</code> 전용 <code>Tree</code>를 만들어 쉬운 연동 가능</li>
<li>Android 플랫폼에 종속적이고 멀티플랫폼을 지원하지 않는다.
<ul>
<li>순수 <code>Kotlin</code> 모듈에는 적용할 수 없다.</li>
</ul>
</li>
</ul>
<h3><a href="https://github.com/orhanobut/logger">2. Logger (orhanobut/logger)</a></h3>
<ul>
<li><code>orhanobut</code>이 만든 Android용 로깅 라이브러리</li>
<li><strong>가독성 높은 포맷팅</strong>이 장점 (테두리, JSON, XML pretty print 지원)</li>
<li>복잡한 설정 없이도 로그를 보기 좋게 출력할 수 있다.</li>
<li>Android 표준 <code>Log</code> 위에 포맷터를 입힌 형태</li>
<li>릴리즈 환경에서는 로그 출력을 직접 꺼줘야 하며, <code>Crashlytics</code> 연동은 <strong>수동 구현이 필요</strong>하다.</li>
</ul>
<hr>
<h3>Timber vs. Logger  비교</h3>

항목 | Timber | Logger
-- | -- | --
주요 목적 | 로그 레벨 제어, 릴리즈 대응, 확장성 | 로그가 예쁘다 !!
릴리즈 제어 | Tree로 빌드 타입 구분하여 로깅 제어 가능 | 코드 작성 필요
Crashlytics 연동 | Tree 커스터마이징으로 매우 쉬움 | 수동 연동 필요


<hr>
<h3>로딩 라이브러리 선정</h3>
<ul>
<li><strong>개발 (debug)</strong> : <code>Logger</code>로 보기 편한 로그 출력</li>
<li><strong>운영 (release)</strong> : <code>Timber + Crashlytics</code> 조합으로 에러 추적 및 분석</li>
</ul>
<h2>4. Timber &amp;&amp; Logger 적용</h2>
<h3>🌳 Timer 사전 지식</h3>
<ul>
<li><code>Timber</code>는 **<code>Tree</code>**라는 개념을 통해 로그 출력을 분리하고 제어</li>
<li><code>Tree</code><strong>를 상속해서 로그 출력 방식</strong>을 <strong>커스터 마이징</strong> 할 수 있다.</li>
</ul>

#### 💡원하는 방식으로 로그(나무)를 심어놓고 사용한다 !

### 1. [Timber](https://github.com/JakeWharton/timber)

- `Jake Wharton`이 만든 안드로이드용 로깅 라이브러리(**무려 start가 10.7k!**)
- 안드로이드 표준 `Log`를 래핑
- `Timber.plant()`로 `Tree`를 심어 로그 출력을 제어한다.
    - 디버그 모드 : `DebugTree()`를 심어 모든 로그를 출력
    - 릴리즈 모드 : 별도 구현한 `ReleaseTree`로 경고/오류급 로그만 남길 수 있다.
- `Firabase Crashlytics` 전용 `Tree`를 만들어 쉬운 연동 가능
- Android 플랫폼에 종속적이고 멀티플랫폼을 지원하지 않는다.
    - 순수 `Kotlin` 모듈에는 적용할 수 없다.

### 2. [Loogger](https://github.com/orhanobut/logger)](https://github.com/orhanobut/logger)
- `orhanobut`이 만든 Android용 로깅 라이브러리
- **가독성 높은 포맷팅**이 장점 (테두리, JSON, XML pretty print 지원)
- 복잡한 설정 없이도 로그를 보기 좋게 출력할 수 있다.
- Android 표준 `Log` 위에 포맷터를 입힌 형태
- 릴리즈 환경에서는 로그 출력을 직접 꺼줘야 하며, `Crashlytics` 연동은 **수동 구현이 필요**하다.

---

### Timber vs. Logger  비교

| 항목 | **Timber** | **Logger** |
| --- | --- | --- |
| **주요 목적** | 로그 레벨 제어, 릴리즈 대응, 확장성 | 로그가 예쁘다 !! |
| **릴리즈 제어** |  `Tree`로 빌드 타입 구분하여 로깅 제어 가능 | 코드 작성 필요 |
| **Crashlytics 연동** | `Tree` 커스터마이징으로 매우 쉬움 | 수동 연동 필요 |

---

### 로딩 라이브러리 선정

- **개발 (debug)** : `Logger`로 보기 편한 로그 출력
- **운영 (release)** : `Timber + Crashlytics` 조합으로 에러 추적 및 분석

## 4. Timber && Logger 적용

### 🌳 Timer 사전 지식

- `Timber`는 **`Tree`**라는 개념을 통해 로그 출력을 분리하고 제어
- `Tree`**를 상속해서 로그 출력 방식**을 **커스터 마이징** 할 수 있다.

### 💡 원하는 방식으로 로그(나무)를 심어놓고 사용한다 !