# 1. Architecture

<img width="732" height="645" alt="image" src="https://github.com/user-attachments/assets/1ad4e241-f9dc-47e9-a990-76242c30f83f" />

### **🔥 Architecture** : `MVVM`  + `Repository Pattern` + `DataSource`

<aside>
💡

**MVVM(Model-View-ViewModel)은 UI와 비즈니스 로직을 분리하는 소프트웨어 아키텍처 패턴**

**View**: 유저와 상호작용하고 UI 렌더링을 담당

**ViewModel**: 유저와 상호작용해 비즈니스 로직을 요청하는 중간다리 역할로, `View`의 상태 관리와 `Model`과의 데이터 통신을 담당

**Model**: 실제 데이터와 비즈니스 로직을 처리하는 계층으로 DB, API와의 상호작용 수행

</aside>

## 📋 Architecture 규칙

### 1. ViewModel 제약사항

- **AAC(Android Architecture Components)를 제외한 안드로이드 프레임워크 관련 코드 금지**
- 플랫폼 독립적인 코드 작성 필수
- `ViewModel`에는 `AAC`을 제외한 안드로이드 프레임워크 관련 코드가 없어야함
- [[Reference](https://medium.com/androiddevelopers/viewmodels-and-livedata-patterns-antipatterns-21efaef74a54)](https://medium.com/androiddevelopers/viewmodels-and-livedata-patterns-antipatterns-21efaef74a54)
- [[Reference 번역본](https://www.notion.so/22cee47a09a3801789a0fbafccab3c7b?pvs=21)](https://www.notion.so/22cee47a09a3801789a0fbafccab3c7b?pvs=21)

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

### Event Class Naming Convention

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

**구체적인 명명 예시**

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

## **4. 네트워크 모델**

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

# IDE
아래 사항들을 제외한 이외의 설정들은 자율에 맡긴다.

### Trailing comma

불필요한 code change를 줄이기 위해 trailing comma를 사용한다.
예를 들면, trailing comma를 쓰지 않은 클래스에 새로운 필드를 추가하려면 관련없는 위쪽 라인에 `,`를 추가해주어야 하는데 이러한 일을 피하기 위함이다.

### 설정 방법

- Preferences | Editor | Code Style | Kotlin | Other
- Use trailing comma 체크

```kotlin
// 설정 전
data class User(
    val name: String,
    val email: String
)

// 설정 후
data class User(
    val name: String,
    val email: String,
)

```

## Wildcard import 🚫

import가 꼬이는 현상을 방지하기 위해 Wildcard import 설정은 사용하지 않고,
single name import 설정만 사용한다

### 설정 방법

- Preferences | Editor | Code Style | Kotlin | Imports
- Use single name import 체크

# Resource

<h2>Layout</h2>
<ul>
<li><code>&lt;WHAT&gt;_&lt;WHERE&gt;</code></li>
</ul>
<h3>WHAT</h3>

Prefix | 설명
-- | --
activity_ | Activity에서 쓰이는 layout
fragment_ | Fragment에서 쓰이는 layout
dialog_ | Dialog에서 쓰이는 layout
view_ | CustomView에서 쓰이는 layout
item_ | RecyclerView, GridView, ListView등에서 ViewHolder에 쓰이는 layout
layout_ | <include/>로 재사용되는 공통의 layout


<h3>Background</h3>
<ul>
<li>배경색이 pressed상태에 따라서 white -&gt; sky_blue로 변하는 경우는 <code>bg_white_to_sky_blue.xml</code>로 한다.</li>
<li>배경이 white색의 <code>24dp</code>로 테두리를 그리는 경우는 <code>bg_white_radius_24dp.xml</code>로 한다.</li>
<li>배경이 투명하며 배경의 선만을 sky_blue색의 <code>8dp</code>로 테두리를 그리는 경우는 <code>bg_stroke_sky_blue_radius_8dp.xml</code>로 한다.</li>
</ul>
<h3>기타</h3>
<ul>
<li><code>img_xxx</code>의 경우 파일의 크기가 큰경우가 많으므로 <a href="https://tinypng.com/">tinypng</a>에서 파일크기를 줄인뒤에 추가 해주어야 한다. (GitHub <a href="https://github.com/marketplace/imgbot">imgbot</a>을 사용한다면 생략 가능)
<ul>
<li>대부분 용량이 큰 파일이어서 xxxhdpi에만 넣는다.</li>
</ul>
</li>
</ul>
<h3>예시</h3>
<ul>
<li><code>btn_call_normal.png</code>: 전화걸기 버튼 이미지</li>
<li><code>btn_call_pressed.png</code>: 전화걸기 버튼 눌렸을때의 이미지</li>
<li><code>btn_call.xml</code>: 전화걸기 버튼 이미지의 selector xml</li>
<li><code>ic_dealer_gift.png</code>: 딜러가 보내준 기프티콘을 보여줄때 표시되는 이미지</li>
<li><code>img_splash_chart.png</code>: 스플래시 화면에서 보여지는 차트 이미지</li>
<li></li>
</ul>
<h2>Dimension</h2>
<ul>
<li><code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;_&lt;WHAT&gt;</code></li>
<li>여러 군데에서 재사용되는 개념이라면 변수로 정의해서 <code>@dimen/xxx</code>와 같이 사용</li>
<li>그렇지 않다면 명시적으로 <code>16dp</code>와 같이 작성</li>
</ul>
<h3>Margin/Padding</h3>
<ul>
<li>대부분의 <code>margin/padding</code>은 아래 정의된 <code>space_xxx</code>로만 사용되도록 한다.</li>
</ul>
<pre><code class="language-xml">&lt;dimen name=&quot;space_x_small&quot;&gt;8dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_small&quot;&gt;12dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_median&quot;&gt;16dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_s_large&quot;&gt;18dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_large&quot;&gt;20dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_x_large&quot;&gt;24dp&lt;/dimen&gt;

</code></pre>
<ul>
<li>그외에 특정 화면에서 위의 값을 따르지 않는경우, <code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;_&lt;WHAT&gt;</code>의 규칙으로 만든다.</li>
</ul>
<pre><code class="language-xml">&lt;dimen name=&quot;register_car_item_car_model_start_padding&quot;&gt;40dp&lt;/dimen&gt;
&lt;dimen name=&quot;register_car_item_grade_start_padding&quot;&gt;56dp&lt;/dimen&gt;
&lt;dimen name=&quot;register_car_item_car_detail_start_padding&quot;&gt;72dp&lt;/dimen&gt;

</code></pre>
<ul>
<li>2번이상 쓰이는경우는 dimen에 정의해주는 것을 강제하고 1번만 쓰이는경우에는 xml코드에 넣어도 괜찮은것으로 한다.</li>
</ul>
<h3>Height/Size</h3>
<ul>
<li>높이만 지정할때는 <code>height</code>, 1:1 비율로 같은 값이 들어갈때는 <code>size</code>로 한다.</li>
</ul>
<pre><code class="language-xml">&lt;dimen name=&quot;toolbar_height&quot;&gt;56dp&lt;/dimen&gt;
&lt;dimen name=&quot;register_input_view_default_height&quot;&gt;280dp&lt;/dimen&gt;
&lt;dimen name=&quot;register_input_view_collapse_height&quot;&gt;200dp&lt;/dimen&gt;
&lt;dimen name=&quot;dealer_profile_image_size&quot;&gt;48dp&lt;/dimen&gt;

</code></pre>
<h2>String</h2>
<ul>
<li><code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;</code></li>
<li>특정화면에서 쓰이는 텍스트 아니라 여러군데에서 공통으로 재사용될 텍스트라면 <code>all_&lt;DESCRIPTION&gt;</code>로 이름을 짓는다</li>
</ul>
<h3>예시</h3>
<ul>
<li><code>permission_dialog_camera_title</code>: 카메라권한을 요구하는 Dialog의 제목</li>
<li><code>permission_dialog_camera_description</code>: 카메라권한을 요구하는 Dialog의 설명내용</li>
<li><code>all_yes</code>: 네</li>
<li><code>all_ok_understand</code>: 여러 Dialog에서 <code>네, 알겠습니다</code>로 쓰이는 공통의 텍스트</li>
</ul>
<h3>문단</h3>
<ul>
<li>문단형태의 긴 문자열로 개행(<code>\\\\n</code>)이 필요한 경우, <code>\\\\n</code>을 다음줄의 앞에 쓴다.</li>
</ul>
<pre><code class="language-xml"> &lt;string name=&quot;sample&quot;&gt;문단 첫번째줄
        \\\\n문단 두번째줄
        \\\\n문단 세번째줄&lt;/string&gt;

</code></pre>
<h2>Theme/Style</h2>
<ul>
<li>Theme는 <code>theme.xml</code>, Style은 <code>style.xml</code>에 추가한다.</li>
<li>1번만 쓰이는 경우에는 style을 만들지 않는다.
(단, 앞으로 재사용될 가능성이 높은 경우에는 가능)</li>
<li>모든 style은 parent를 갖는다.</li>
</ul>
<h3>Naming</h3>
<ul>
<li><code>style</code>의 이름은 <code>parent</code>의 이름패턴과 맞춘다</li>
</ul>
<pre><code class="language-xml">&lt;style name=”Widget.HeyDealer.Button” parent=”@style/Widget.AppCompat.Button”&gt;
...
&lt;/style&gt;

</code></pre>
<ul>
<li>parent에서 일부 내용만 수정하고자 하는경우, parent이름 뒤에 달라진 내용의 내용을 추가해준다</li>
</ul>
<pre><code class="language-xml">&lt;style name=&quot;Theme.HeyDealer.Transparent&quot; parent=&quot;Theme.HeyDealer&quot;&gt;
...
&lt;/style&gt;

</code></pre>
<ul>
<li>Base Style과 Theme의 경우는 앞에 <code>Base</code>를 붙인다.</li>
</ul>
<pre><code class="language-xml">&lt;style name=&quot;Base.Theme&quot; parent=&quot;...&quot; /&gt;
&lt;style name=&quot;Base.Theme.Transparent&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;HeyDealerTheme&quot; parent=&quot;Base.Theme&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;HeyDealerTheme.Transparent&quot; parent=&quot;Base.Theme.Transparent&quot; /&gt;

&lt;style name=&quot;Base.TextAppearance.HeyDealer&quot; parent=&quot;...&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;Base.TextAppearance.HeyDealer.Headline&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;TextAppearance.HeyDealer.Headline1&quot; parent=&quot;Base.TextAppearance.HeyDealer.Headline&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;TextAppearance.HeyDealer.Headline2&quot; parent=&quot;Base.TextAppearance.HeyDealer.Headline&quot;&gt;...&lt;/style&gt;

</code></pre>
<h2>Attribute</h2>
<ul>
<li>Attribute이름은 <code>camelCase</code>로 한다.</li>
</ul>
<pre><code class="language-xml">&lt;attr name=&quot;numStars&quot; format=&quot;integer&quot; /&gt;

</code></pre>
<ul>
<li>기존에 정의되어있는 <code>android:xxx</code>와 같은 동작을 유도하는 경우, 이 tag를 재사용한다.</li>
</ul>
<pre><code class="language-xml">&lt;declare-styleable name=&quot;SpannedGridLayoutManager&quot;&gt;
 &lt;attr name=&quot;android:orientation&quot; /&gt;
...
&lt;/declare-styleable&gt;

</code></pre>
<h2>Color</h2>
<ul>
<li>Color 이름은</li>
</ul>
<h2>기타</h2>
<ul>
<li><code>android:xxxLeft/android:xxxRight</code> 대신 <code>android:xxxStart/android:xxxEnd</code>로 사용한다.(기타 Left/Right로 사용하는 부분 모두)</li>
</ul>
<!-- notionvc: 307d132d-5c21-407f-abb5-976f95e619aa -->## Layout

- `<WHAT>_<WHERE>`

### WHAT

| Prefix | 설명 |
| --- | --- |
| `activity_` | Activity에서 쓰이는 layout |
| `fragment_` | Fragment에서 쓰이는 layout |
| `dialog_` | Dialog에서 쓰이는 layout |
| `view_` | CustomView에서 쓰이는 layout |
| `item_` | RecyclerView, GridView, ListView등에서 ViewHolder에 쓰이는 layout |
| `layout_` | `<include/>`로 재사용되는 공통의 layout |

### 예시

- `activity_main`: MainActivity의 layout
- `fragment_request`: RequestFragment의 layout
- `dialog_contact`: 문의안내 Dialog의 layout
- `view_rating`: 커스텀으로 만든 RatingView의 layout
- `item_my_car`: 내차량 목록에서 사용되는 각각의 item의 layout
- `layout_dealer_review`: 재사용되는 딜러리뷰 layout

## ID

- `<WHAT>_<DESCRIPTION>`
- View의 대문자를 축약하여 `<WHAT>`의 Prefix로 사용한다.
- 아래 이름규칙을 적용한다.
1. Android의 View는 CamelCase의 대문자를 축약한 형태로 정한다.
`TextView -> tv_`
2. 만약 View의 이름이 Space, Switch와 같이 1개의 대문자만 존재한다면 모두 소문자인 아이디로 정한다.
`Switch -> switch_`
3. CustomView는 전체View의 이름을 snake case이름으로 정한다.
`MyCustomView -> my_custom_view`
(만약 1개의 xml에 같은 여러 CustomView가 존재한다면 `<WHAT>_<DESCRIPTION>`의 형태로 정한다.)
4. 아래표에 해당 View의 Prefix가 정의되어 있지 않다면 팀에서 상의해서 이름을 정한뒤 추가한다.

### WHAT

| View | Prefix |
| --- | --- |
| TextView | `tv_` |
| ImageView | `iv_` |
| CheckBox | `cb_` |
| RecyclerView | `rv_` |
| EditText | `et_` |
| ProgressBar | `pb_` |
| FrameLayout | `fl_` |
| NestedScrollView | `nsv_` |
| Space | `space_` |
| Switch | `switch` |
| AbcDeFgh | `adf_` |
| Abcdef | `abcdef_` |
| MyCustomView | `my_custom_view` |
| YourView | `your_view` |

### 기타

- 해당 `View`를 특정기능과 상관없이 `VISIBLE/GONE`등의 `View`의 용도로 사용한다면 `view_xxx`로 사용하는것도 허용한다.
- 버튼기능을 위한 `View`는 `ImageView`, `TextView`로만 사용한다.

### 예시

- `iv_close`: 닫기 ImageView
- `tv_select`: 선택 TextView
- `rv_car_list`: 자동차 목록 RecyclerView
- `view_etc_model`: 기타 모델 화면 LinearLayout

## Drawable

- `<WHAT>(_<WHERE>)_<DESCRIPTION>(_<SIZE>)`
- 이미지가 여러군데에서 활용될 경우, `<WHERE>`는 생략 가능하다.
- 이미지의 크기가 1개밖에 없는 경우, `<SIZE>`는 생략 가능하다.

### What

| Prefix | 설명 |
| --- | --- |
| `btn_` | 버튼으로 쓰이는 이미지 |
| `ic_` | 버튼이 아닌 화면에 보여지는 이미지 |
| `bg_` | 버튼이 아닌 화면에 보여지는 이미지 |
| `img_` | 실제사진이거나 아이콘형태가 아닌 일러스트형태의 이미지 |
| `div_` | `divider`로 활용되는 이미지 |

### Selector

- 배경이나 버튼에서 `View`의 상태에 따라서 `drawable`이 변해야 하는 경우에 대한 이름은 아래와 같다.

| 상태 | Suffix |
| --- | --- |
| Normal | `_normal` |
| Pressed | `_pressed` |
| Focused | `_focused` |
| Disabled | `_disabled` |
| Selected | `_selected` |

### Background

- 배경색이 pressed상태에 따라서 white -> sky_blue로 변하는 경우는 `bg_white_to_sky_blue.xml`로 한다.
- 배경이 white색의 `24dp`로 테두리를 그리는 경우는 `bg_white_radius_24dp.xml`로 한다.
- 배경이 투명하며 배경의 선만을 sky_blue색의 `8dp`로 테두리를 그리는 경우는 `bg_stroke_sky_blue_radius_8dp.xml`로 한다.

### 기타

- `img_xxx`의 경우 파일의 크기가 큰경우가 많으므로 [[tinypng](https://tinypng.com/)](https://tinypng.com/)에서 파일크기를 줄인뒤에 추가 해주어야 한다. (GitHub [[imgbot](https://github.com/marketplace/imgbot)](https://github.com/marketplace/imgbot)을 사용한다면 생략 가능)
    - 대부분 용량이 큰 파일이어서 xxxhdpi에만 넣는다.

### 예시

- `btn_call_normal.png`: 전화걸기 버튼 이미지
- `btn_call_pressed.png`: 전화걸기 버튼 눌렸을때의 이미지
- `btn_call.xml`: 전화걸기 버튼 이미지의 selector xml
- `ic_dealer_gift.png`: 딜러가 보내준 기프티콘을 보여줄때 표시되는 이미지
- `img_splash_chart.png`: 스플래시 화면에서 보여지는 차트 이미지
- 

## Dimension

- `<WHERE>_<DESCRIPTION>_<WHAT>`
- 여러 군데에서 재사용되는 개념이라면 변수로 정의해서 `@dimen/xxx`와 같이 사용
- 그렇지 않다면 명시적으로 `16dp`와 같이 작성

### Margin/Padding

- 대부분의 `margin/padding`은 아래 정의된 `space_xxx`로만 사용되도록 한다.

```xml
<dimen name="space_x_small">8dp</dimen>
<dimen name="space_small">12dp</dimen>
<dimen name="space_median">16dp</dimen>
<dimen name="space_s_large">18dp</dimen>
<dimen name="space_large">20dp</dimen>
<dimen name="space_x_large">24dp</dimen>

```

- 그외에 특정 화면에서 위의 값을 따르지 않는경우, `<WHERE>_<DESCRIPTION>_<WHAT>`의 규칙으로 만든다.

```xml
<dimen name="register_car_item_car_model_start_padding">40dp</dimen>
<dimen name="register_car_item_grade_start_padding">56dp</dimen>
<dimen name="register_car_item_car_detail_start_padding">72dp</dimen>

```

- 2번이상 쓰이는경우는 dimen에 정의해주는 것을 강제하고 1번만 쓰이는경우에는 xml코드에 넣어도 괜찮은것으로 한다.

### Height/Size

- 높이만 지정할때는 `height`, 1:1 비율로 같은 값이 들어갈때는 `size`로 한다.

```xml
<dimen name="toolbar_height">56dp</dimen>
<dimen name="register_input_view_default_height">280dp</dimen>
<dimen name="register_input_view_collapse_height">200dp</dimen>
<dimen name="dealer_profile_image_size">48dp</dimen>

```

## String

- `<WHERE>_<DESCRIPTION>`
- 특정화면에서 쓰이는 텍스트 아니라 여러군데에서 공통으로 재사용될 텍스트라면 `all_<DESCRIPTION>`로 이름을 짓는다

### 예시

- `permission_dialog_camera_title`: 카메라권한을 요구하는 Dialog의 제목
- `permission_dialog_camera_description`: 카메라권한을 요구하는 Dialog의 설명내용
- `all_yes`: 네
- `all_ok_understand`: 여러 Dialog에서 `네, 알겠습니다`로 쓰이는 공통의 텍스트

### 문단

- 문단형태의 긴 문자열로 개행(`\\n`)이 필요한 경우, `\\n`을 다음줄의 앞에 쓴다.

```xml
 <string name="sample">문단 첫번째줄
        \\n문단 두번째줄
        \\n문단 세번째줄</string>

```

## Theme/Style

- Theme는 `theme.xml`, Style은 `style.xml`에 추가한다.
- 1번만 쓰이는 경우에는 style을 만들지 않는다.
(단, 앞으로 재사용될 가능성이 높은 경우에는 가능)
- 모든 style은 parent를 갖는다.

### Naming

- `style`의 이름은 `parent`의 이름패턴과 맞춘다

```xml
<style name=”Widget.HeyDealer.Button” parent=”@style/Widget.AppCompat.Button”>
...
</style>

```

- parent에서 일부 내용만 수정하고자 하는경우, parent이름 뒤에 달라진 내용의 내용을 추가해준다

```xml
<style name="Theme.HeyDealer.Transparent" parent="Theme.HeyDealer">
...
</style>

```

- Base Style과 Theme의 경우는 앞에 `Base`를 붙인다.

```xml
<style name="Base.Theme" parent="..." />
<style name="Base.Theme.Transparent">...</style>
<style name="HeyDealerTheme" parent="Base.Theme">...</style>
<style name="HeyDealerTheme.Transparent" parent="Base.Theme.Transparent" />

<style name="Base.TextAppearance.HeyDealer" parent="...">...</style>
<style name="Base.TextAppearance.HeyDealer.Headline">...</style>
<style name="TextAppearance.HeyDealer.Headline1" parent="Base.TextAppearance.HeyDealer.Headline">...</style>
<style name="TextAppearance.HeyDealer.Headline2" parent="Base.TextAppearance.HeyDealer.Headline">...</style>

```

## Attribute

- Attribute이름은 `camelCase`로 한다.

```xml
<attr name="numStars" format="integer" />

```

- 기존에 정의되어있는 `android:xxx`와 같은 동작을 유도하는 경우, 이 tag를 재사용한다.

```xml
<declare-styleable name="SpannedGridLayoutManager">
 <attr name="android:orientation" />
...
</declare-styleable>

```

## Color

- Color 이름은

## 기타

- `android:xxxLeft/android:xxxRight` 대신 `android:xxxStart/android:xxxEnd`로 사용한다.(기타 Left/Right로 사용하는 부분 모두)

# Kotlin
# Kotlin 코드 컨벤션 가이드

## 1. 개념 (Concepts)

### 비교 (Comparison)

- Boolean 비교 시 `if (a?.b?.isTraded ?: false)` 보다는 `if (a?.b?.isTraded == true)` 방식 사용

### Custom Accessor VS Function VS Property

- **행동을 나타내는 개념**: `function` 사용
- **상태나 값 등 정보를 가져오는 개념**: `custom getter/setter` 사용
- **고정된 값**: 매번 계산하지 않도록 `property` 사용

## 2. 네이밍 규칙 (Naming Rules)

### Package 명명 규칙

- 소문자로 작성

```kotlin
package kr.co.prnd.domain
```

- underscore(`_`) 사용 금지

```kotlin
// WRONG!
package kr.co.prnd.domain_module

```

- 불가피하게 연결된 단어 사용 시 camelCase 허용

```kotlin
package com.example.myProject
```

### 함수 이름 규칙

### View 관련

- 뷰 바인딩 초기화: `initXXX()`
- edgeToedge 초기화: `initSystemBar()`
- ViewModel observe: `setupXXX()`

### 데이터 처리 관련

- 서버 데이터 불러오기: `fetchXXX()`
- 서버 데이터 저장: `saveXXX()`
- Return이 있는 데이터 불러오기: `getXXX()`
- 특정 객체 찾기: `findXXX()`

### 복수형 처리

- 복수형 데이터는 뒤에 's' 붙이기

```kotlin
getBrands()// O
getBrandList()// X

```

### 팩토리 메서드

- 팩토리 메서드 네이밍: `create()`

```kotlin
companion object {
    fun create()
}

```

## 3. Listener 규칙

### Listener 이름

- function 1개: `fun interface OnXXXXListener`
- function 2개 이상: `interface XXXListener`

### 함수 네이밍 패턴

### `on[명사][동사]()` 패턴

- `publisher`가 이벤트만 전달하고 `listener`가 전적인 책임 처리
- 이벤트를 `handle`하는 주체가 `listen`하고 있는 곳

```kotlin
fun onClick()
fun onFocusChange()
fun onScrollChange()
fun onAnimationStart()
fun onTextChange()
```

### `on[명사][동사 과거형]()` 패턴

- `publisher`가 무언가를 처리하고 `listener`에게 알려줄 때
- 어떤 동작 후 이 동작이 일어났음을 `listener`에게 알려줄 때
- 특정 이벤트를 `intercept`해서 사용할 때

```kotlin
fun onScrollStateChanged()
fun onTextChanged()
```

### 기타 Listener 규칙

- `Listener`에서 과거형 여부에 따라 해당 이벤트 처리 필요성 판단 가능

## 4. 포맷팅 (Formatting)

### 개행 규칙

- 생성자, 함수의 `Parameter` 정의:
    - 한 줄로 정의 가능하면 한 줄로 작성
    - 불가능하면 각 `parameter`별로 개행

### When Statement 규칙

- 한 줄에 들어가는 when 분기는 중괄호 사용 안 함

```kotlin
when (value) {
    0 -> return
// ...
}
```

- 여러 조건 동시 사용 시 `>`를 포함한 블록은 내려서 작성

```kotlin
when (value) {
    foo ->// ...
    bar,
    baz
    -> return
}
```

# Test
## 이름 짓기

### 테스트 케이스 이름

- JUnit5를 사용하는 경우에는 `@DisplayName`을 통해 테스트 케이스 이름을 정의하고 함수명은 중복되지 않으면서 최대한 유지보수가 필요없도록 만들어준다.

Do

```kotlin
@DisplayName("1 더하기 2는 3이어야 한다")
@Test
fun add() { /* Test Code */ }

@DisplayName("1 더하기 2는 3이어야 한다")
@Test
fun test1() { /* Test Code */ }

```

Do not

```kotlin
@DisplayName("1 더하기 2는 3이어야 한다")
@Test
fun `1 더하기 2는 3이어야 한다`() { /* Test Code */ }

```

- JUnit4를 사용하는 경우에는 선택의 여지가 없으므로 무조건 함수명으로 테스트 케이스 이름을 정의한다.

```kotlin
@Test
fun `1 더하기 2는 3이어야 한다`() { /**/ }

```

- 클래스명이나 함수명은 변경될 수 있으므로 테스트 케이스 이름에는 클래스명이나 함수명을 넣는 것을 최대한 지양한다.

Do (recommended)

```kotlin
@Test
fun `1 더하기 2는 3이어야 한다`() { /**/ }

```

Do not (optional)

```kotlin
@Test
fun `Calculator에서 add(1, 2)를 호출하면 3을 반환해야 한다`() { /**/ }

```

### 테스트 클래스 이름

- IDE의 기본을 따라 `Calculator`에 대한 테스트 클래스는 `CalculatorTest`로 한다.

```kotlin
// Calculator.kt
class Calculator { /* ... */ }

```

```kotlin
// CalculatorTest.kt
class CalculatorTest { /* ... */ }

```

- top-level 함수만 모여있는 `CalculatorExtension.kt` 파일에 대한 테스트 클래스 이름은 `CalculatorExtensionTest.kt`로 한다.

```kotlin
// CalculatorExtension.kt
fun Calculator.foo() { /* ... */ }
fun Calculator.bar() { /* ... */ }

```

```kotlin
// CalculatorExtensionTest.kt
class CalculatorExtensionTest { /* ... */ }

```

> IDE에서는 CalculatorExtension.kt 파일에 대한 테스트 클래스를 기본적으로 CalculatorExtensionKtTest.kt로 인식한다.
그럼에도 불구하고 CalculatorExtensionTest.kt와 같이 사용하는 이유는 다음과 같다.
> 
> - IDE 기능 때문에 `Kt`를 붙이는 것이 code smell로 여겨짐
> - IDE 기능을 쓰지 못한다고 해서 테스트 코드 작성에 치명적인 이슈는 되지 않음