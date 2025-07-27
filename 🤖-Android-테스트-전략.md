# 🧪 Android 테스트 전략

### 테스트 계층 및 범위

### 1. Unit Test (test/)

- 대상: `ViewModel`, `UseCase`,  `Repository`,`Mapper`, `Extension`,`Repository`
- 도구: `JUnit5`
- 특징:
    - Android SDK 미사용
    - 빠르게 실행되며 CI에 적합

# ✅ 단위 테스트 전략 (Unit Test Policy)

## ✅ 필수 단위 테스트 대상

다음 컴포넌트는 반드시 단위 테스트를 작성합니다.

이는 **공식 Android Testing 가이드**의 권장사항을 따릅니다.

## 🔄 단위 테스트 원칙

- Android SDK, Context, Room, Retrofit 등은 직접 사용하지 않음
- 가능한 경우 `test/` 디렉토리에서 JVM 기반 테스트로 작성
- 외부 의존성은 반드시 Fake으로 대체

### 1. ViewModel

- 상태 로직, 이벤트 처리, 비즈니스 분기 검증
- Repository 등은 모두 Fake 으로 대체

📄 예:

```kotlin
val viewModel = MyViewModel(FakeRepository())
viewModel.fetchData()
assertThat(viewModel.state.value).isEqualTo(ExpectedState)
```

### 2. Repository (데이터 레이어)

- 외부 소스(Room, Retrofit 등)와 분리하여 내부 캐싱 및 병합 로직 검증
- RemoteDataSource, LocalDataSource는 Fake 사용

📄 예:

```kotlin
val repository = DefaultRepository(FakeRemoteDataSource(), FakeLocalDataSource())
val result = repository.getUser(1)
assertThat(result).isEqualTo(expectedUser)
```

### 3. UseCase  (도메인 레이어)

- 비즈니스 규칙의 중심 계층
- 모든 의존성(FakeRepository 등) 주입 후 로직 검증

📄 예:

```kotlin
val useCase = FetchUserUseCase(FakeUserRepository())
val result = useCase(1)
assertThat(result.name).isEqualTo("홍길동")
```

### 4. 유틸리티 클래스

- 문자열 처리, 수치 계산, 변환기(Mapper) 등 순수 함수성 유틸
- 부작용 없음 → 완벽한 단위 테스트 대상

📄 예:

```kotlin
val formatted = DateFormatter.format("2025-07-25")
assertThat(formatted).isEqualTo("2025년 7월 25일")
```

## 테스트 이름

**테스트 클래스 이름**

- IDE의 기본을 따라 `Calculator`에 대한 테스트 클래스는 `CalculatorTest`로 한다.

```
// Calculator.kt
class Calculator { /* ... */ }
```

```
// CalculatorTest.kt
class CalculatorTest { /* ... */ }
```

- top-level 함수만 모여있는 `CalculatorExtension.kt` 파일에 대한 테스트 클래스 이름은 `CalculatorExtensionTest.kt`로 한다.

```
// CalculatorExtension.kt
fun Calculator.foo() { /* ... */ }
fun Calculator.bar() { /* ... */ }
```

```
// CalculatorExtensionTest.kt
class CalculatorExtensionTest { /* ... */ }
```