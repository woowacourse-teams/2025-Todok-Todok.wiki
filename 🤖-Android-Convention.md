## 1. Architecture

<img width="732" height="645" alt="image" src="https://github.com/user-attachments/assets/1ad4e241-f9dc-47e9-a990-76242c30f83f" />

### **🔥 Architecture** : `MVVM`  + `Repository Pattern` + `DataSource`

<aside>
💡

**MVVM(Model-View-ViewModel)은 UI와 비즈니스 로직을 분리하는 소프트웨어 아키텍처 패턴**

**View**: 유저와 상호작용하고 UI 렌더링을 담당

**ViewModel**: 유저와 상호작용해 비즈니스 로직을 요청하는 중간다리 역할로, `View`의 상태 관리와 `Model`과의 데이터 통신을 담당

**Model**: 실제 데이터와 비즈니스 로직을 처리하는 계층으로 DB, API와의 상호작용 수행

</aside>

### 📋 Architecture 규칙

---

### 1. ViewModel 제약사항

- **AAC(Android Architecture Components)를 제외한 안드로이드 프레임워크 관련 코드 금지**
- 플랫폼 독립적인 코드 작성 필수
- `ViewModel`에는 `AAC`을 제외한 안드로이드 프레임워크 관련 코드가 없어야함
- [[Reference](https://medium.com/androiddevelopers/viewmodels-and-livedata-patterns-antipatterns-21efaef74a54)](https://medium.com/androiddevelopers/viewmodels-and-livedata-patterns-antipatterns-21efaef74a54)

[[번역본](https://www.notion.so/22cee47a09a3801789a0fbafccab3c7b?pvs=21)](https://www.notion.so/22cee47a09a3801789a0fbafccab3c7b?pvs=21)

### 2. 도메인 모듈 분리

<aside>
💡

**목적** : 도메인에 `Framework` 의존성이 주입되는 실수를 방지하기 위함

</aside>

### 3. Repository Pattern

<aside>
💡

데이터 접근 로직을 추상화하여 데이터 소스와 비즈니스 로직을 분리하는 패턴

</aside>

- `ViewModel`을 통해 `View`와 비즈니스 로직은 분리했지만 이로 인해 `ViewModel`이 비대해지는 문제 발생
- `ViewModel`은 Ui의 상태(데이터)만 관리하고 데이더 소스의 접근을 `Repository`로 분리
- `DataSource`를 추상화함으로써 데이터를 가져오는 로직이 변경되도 `ViewModel`은 영향을 받지 않도록 **관심사를 분리**

### 4. DataSource

<aside>
💡

실제 데이터에 접근하는 구체적인 구현체

</aside>

- 특정 데이터 소스(DB, API, 파일 등)에 대한 직접적인 접근 로직

## 2. Ui Event Convention

### 기본 구조

```kotlin
sealed interface [화면명]UiEvent {
  // 이벤트 클래스들
}
```

### 명명 규칙

- **Interface명**: `{Screen}UiEvent` 형태 (예: `MainUiEvent`, `ProfileUiEvent`)
- **UiEvent 접미사** 필수

## 2. Event Class Naming Convention

### 동작별 접두사

```kotlin
sealed interface MainUiEvent {
// 네비게이션 이벤트
    data class NavigateTo[Destination](val param: Type) : MainUiEvent

// 메시지 표시 이벤트
    data class Show[MessageType](val param: Type) : MainUiEvent

// 데이터 처리 이벤트
    data class Update[DataType](val param: Type) : MainUiEvent

// 에러 처리 이벤트
    data class ShowError[Context](val throwable: Throwable) : MainUiEvent
}
```

### 구체적인 명명 예시

```kotlin
sealed interface MainUiEvent {
// ✅ 올바른 명명
    data class NavigateToDetail(val productId: Long) : MainUiEvent
    data class NavigateToCart(val lastSeenCategory: String?) : MainUiEvent
    data class ShowCannotIncrease(val quantity: Int) : MainUiEvent
    data class ShowErrorMessage(val throwable: Throwable) : MainUiEvent
    data class UpdateCartBadge(val count: Int) : MainUiEvent

// ❌ 잘못된 명명
    data class GoToDetail(val productId: Long) : MainUiEvent// Navigate 대신 Go
    data class Error(val throwable: Throwable) : MainUiEvent// Show 접두사 누락
    data class CannotIncrease(val quantity: Int) : MainUiEvent// Show 접두사 누락
}

```

### ViewModel 구현 패턴

```kotlin

class [Screen]ViewModel(
    private val dependencies: Dependencies
) : ViewModel() {

    private val _uiEvent = MutableSingleLiveData<[Screen]UiEvent>()
    val uiEvent: SingleLiveData<[Screen]UiEvent> get() = _uiEvent

// 이벤트 발생 메소드들
    private fun handleEvent(event: [Screen]UiEvent) {
        _uiEvent.value = event
    }
}
```

## **3. UseCase**

- 명확한 비즈니스 로직을 가지는 `Repository`는 `UseCase`로 분리
- 클래스명은 `xxxUseCase` 와 같이 명명
- `List`를 가져오는 `UseCase`의 이름은 `GetXXXListUseCase`와 같이 정의
    - 함수의 경우 `getXXXs`()로 정의되나 단수를 가져오는 `UseCase`와 혼동의 우려가 있기때문에 `UseCase`이름은 `List`를 붙인다.

### **4. 네트워크 모델**

- 요청 모델 : xxxRequest
- 응답 모델 : xxxResponse
    
    ```kotlin
    
    data class [도메인]Response(
    	//
    )
    
    ```

# Gradle
## Dependencies

- 라이브러리를 추가할때 꼭 외부 라이브러리의 라이센스 고지를 추가한다.
- 라이브러리의 버전은 +로 적지 않고 명시한다.

```java
implementation 'gun0912.ted:tedpermission-rx2:2.2.0' <- O
//implementation 'gun0912.ted:tedpermission-rx2:2.+' <- X

```