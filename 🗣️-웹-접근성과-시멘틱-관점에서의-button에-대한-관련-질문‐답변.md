# button
### 👋🏻 div에 onClick을 단 것과, button의 차이는 무엇일까요?
1. **의미론적 차이**: **`<div>`** 요소는 단순히 컨테이너 요소로, 다른 요소들을 그룹화하거나 스타일을 적용하는 데 사용됩니다. 반면 **`<button>`** 요소는 사용자가 클릭할 수 있는 버튼 역할을 하며, 사용자에게 명확한 동작을 제공합니다. 따라서 의미적으로 **`<button>`** 요소를 사용하는 것이 더 적절합니다.
2. **접근성**: **`<button>`** 요소는 **키보드 포커스 및 접근성 기능을 기본적으로 제공**하므로 스크린 리더와 같은 보조 기기를 사용하는 사용자에게 더 나은 경험을 제공할 수 있습니다. **`<div>`** 요소에 클릭 이벤트를 추가하면 이러한 접근성 기능을 일일히 구현해야 하므로 추가적인 작업이 필요합니다.
3. **스타일링**: **`<div>`** 요소는 스타일링에 유연하게 사용될 수 있지만, **`<button>`** 요소는 기본적인 버튼 스타일을 가지고 있습니다. 따라서 버튼을 만들 때 스타일링 커스터마이즈가 필요하다면 `all: unset` 등을 이용하여 **`<button>`** 의 기본 스타일을 리셋해줄 필요가 있습니다.

따라서 버튼과 같은 사용자 상호작용이 필요한 경우에는 **`<button>`** 요소를 사용하는 것이 바람직하며, 단순히 클릭 이벤트를 처리해야 할 경우에는 **`<div>`** 요소에 **`onClick`** 이벤트를 추가할 수 있습니다. 그러나 이 경우에는 의미론적인 측면과 접근성을 고려하여 적절하게 선택하는 것이 중요합니다.

---

### 👋🏻 button 태그에서 사용되는 type="button"의 역할과 type="submit"의 역할은 뭘까요?
<button> 태그의 type 속성은 해당 버튼의 타입(type)을 명시합니다. type은 버튼의 행동 방식을 의미하는데요, 가능한 값은 다음과 같습니다.

**<종류>**

- `submit`: 버튼이 서버로 양식 데이터를 제출합니다. 지정하지 않은 경우 기본값이며, 유효하지 않은 값일 때도 사용합니다.
- `reset`: `<input type="reset">`처럼, 모든 컨트롤을 초깃값으로 되돌립니다.
- `button`: 기본 행동이 없으며 클릭 했을 때 아무것도 하지 않습니다. 클라이언트측 스크립트와 연결할 수 있습니다.

![image](https://github.com/JunnieLee/web-standards-considered-components/assets/33515577/2768fbeb-2342-45d8-935f-0a387dbd0641)

**<예제>**

```html
<form action="/examples/media/action_target.php" method="get">
    이름 : <input type="text" name="st_name" value="홍길동"><br>
    학번 : <input type="text" name="st_id"><br><br>
    <button type="submit">제출하기</button>
    <button type="reset">초기값으로 리셋하기</button>
    <button type="button" onclick="alert('Hello World!')">클릭해 보세요!</button>
</form>
```

**<정리>**

- button 의 디폴트 타입은 'submit'입니다. 따라서 button 태그에 타입 속성을 생략하면 기본적으로 submit으로 작동합니다.
    - Form 밖에서 ‘submit’은 아무 의미가 없으므로(전송할 폼이 없으므로) type이 submit인 button은 클릭해도 아무 변화가 일어나지 않습니다.
    - ⭐ <U>이 속성을 사용하면 js 없이고 form submit 처리가 가능하므로 SSR의 hydration 작업이 이루어지기 전이라도 사용자가 폼과 관련된 인터렉션을 수행할 수 있습니다! (ex. 로그인)<U>
- button 태그의 onClick을 이용해 클릭 이벤트를 발생시키고 싶다면 button의 타입이 ‘button’ 이어야 합니다. ‘button’은 순수하게 UI 요소인 버튼이 됩니다.

**<유의할 점>**

- 양식 제출용 버튼이 아니라면 `type` 특성을 `button`으로 지정하는걸 잊지 마세요. 기본값에서는 버튼을 눌렀을 때 양식 데이터를 제출하고, (존재하지 않는) 응답을 불러오려고 시도하는 과정에서 문서의 현재 상태가 사라질 수 있습니다.
- `<button>` 요소에 대해 항상 `type` 속성을 지정하세요. 서로 다른 브라우저는 `<button>` 요소에 대해 서로 다른 디폴트 `type`을 사용할 수 있습니다.

---

### 👋🏻 html attribute: disabled에 대해 설명해주세요~

- `disabled` 속성이 true로 지정되면 해당 해당 요소는 클릭되거나 포커스를 받을 수 없으며, 폼 전송 시 해당 요소는 제외됩니다. 즉, disabled 처리되면 브라우저는 해당 요소에 대해 마우스 클릭 또는 포커스 관련 이벤트와 같은 브라우징 이벤트를 받지 않습니다.
- `disabled` 속성은  `<button>`,  `<fieldset>`,  `<optgroup>`,  `<option>`,  `<select>`,  `<textarea>` , `<input>` 요소에서 지원됩니다.
- disabled와 readonly의 차이점은 readonly 컨트롤은 여전히 기능을 수행하고 포커스를 받을 수 있지만, disabled 컨트롤은 포커스를 받을 수 없으며 폼과 함께 제출되지 않으며 일반적으로 기능을 수행하지 않는다는 부분입니다.
- (참고) `disabled` 속성이 지정된 입력 요소에 `required` 속성을 사용할 수 없습니다. (즉, required는 disabled 속성이 지정된 입력 요소에는 영향을 미치지 않습니다)
    
**<참고자료>**
- https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/disabled

---

### 👋🏻 아이콘으로 된 링크나 버튼을 만들 때 alt 나 aria-label을 달아줘야 하는 이유는 뭔가요?

1. 웹 접근성을 향상시키기 위해서입니다. 이러한 속성을 추가함으로써 시각적으로 표현된 콘텐츠를 스크린 리더(Screen Reader)나 다른 보조 기술을 사용하는 사용자들이 이해할 수 있도록 도와줍니다. 
2. 또한 SEO에도 이점을 가집니다. alt 속성등을 사용하면 이미지나 아이콘의 대체 텍스트를 제공할 수 있습니다. 이는 검색 엔진이 해당 이미지를 이해하고 콘텐츠를 적절히 색인화 하는 데에 도움이 됩니다.


🔆 **aria-label이란?**

화면에 현재 요소가 무엇인지 설명할 **텍스트가 없을 경우**에 `img`의 `alt`, `input` 태그와 함께하는 `label` 속성처럼 **요소가 무엇인지 설명**해 주는 속성입니다.

```html
// (예제)
<button 
  className='Header__button-darkmode' 
  onClick={onChangeDarkMode} 
  aria-label='다크모드 전환'>
  <SUN_24 />
</button>
```

🔆 **aria-hidden 이란?**

단순히 렌더링 목적, 즉 장식용으로만 이모티콘을 사용하고 싶은데 스크린 리더기에 읽힌다면 오히려 접근성이 떨어지고 콘텐츠 본래 내용도 파악하기 매우 어려워질 것입니다. 이럴때 aria-hidden을 통해 **보조기술 사용자에게 아이콘 정보를 숨김으로써 콘텐츠 탐색을 용이하게 할 수 있습니다.**

```html
 <span
  className='Emoji'
  role='img'
  aria-label={props.label ? props.label : ''}
  aria-hidden={props.label ? 'false' : 'true'}>
      {props.symbol}
 </span>
```

🔆 **alt 속성이란?**

<img> 태그의 alt 속성은 이미지를 보여줄 수 없을 때 해당 이미지를 대체할 텍스트를 명시합니다. 이러한 alt 속성은 사용자가 느린 네트워크 환경이나 src 속성값의 오류, 시각 장애인용 스크린 리더의 사용 등 어떤 이유로든 사용자가 이미지를 볼 수 없을 때 이미지 대신 제공할 대체 정보를 제공합니다.
```html
<img src="/examples/images/monalisa.png" alt="모나리자">
```
