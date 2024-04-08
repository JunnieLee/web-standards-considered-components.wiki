## label

### 👋🏻 label을 클릭했을 때의 기본 동작은 뭘까요? (feat. for, htmlFor → label과 input을 연결하기)
- 관련 label 을 클릭해서 input 자체에 초점을 맞추거나 활성화를 시킬 수 있습니다.

---
**<label과 input 연결하기>**

- **Explicit**
    - `<label>` 을 `<input>` 요소와 연관 시키려면, `<label>` 의  `for` 속성에  `<input>` 의 `id`와 같은 값을 넣어줘야 합니다.
        
        ```html
        <label for="username">Click me to focus on the input field</label>
        <input type="text" id="username" />
        ```
        
    - (유의)
        - 하나의 input은 여러 label에 연결될 수 있지만, 하나의 label은 하나의 input에만 연결될 수 있습니다 *(= any given `label` element can be associated with only one form control.)*
- **Implicit**
    - 또는, `<label>` 안에 `<input>` 을 중첩시킬 수 있습니다. 이 경우 `for` 및 `id`속성이 필요 없습니다.
        
        ```html
        <label>Click me <input type="text" /></label>
        ```
        
---
<**HTMLLabelElement: htmlFor property**>

- for은 HTML 문법 사용시 쓰이고, htmlFor은 JSX 문법을 쓰는 리액트에서 사용됩니다.
- (ex) for - HTML
    
    ```html
    <label for="id">아이디</label>
    <input type="text" id="id" />
    ```
    
- (ex) htmlFor - JSX
    
    ![image](https://github.com/JunnieLee/web-standards-considered-components/assets/33515577/4e15014b-dc29-42e5-a3f4-b22c3e4817bb)
    
---
💡 HTML에서는 되고 리액트에서는 안되는 것들

1. **class**

![image](https://github.com/JunnieLee/web-standards-considered-components/assets/33515577/a5dfe3ba-e16d-4863-8512-137d37f026de)

2. **label for**

![image](https://github.com/JunnieLee/web-standards-considered-components/assets/33515577/8fa914f1-c43a-4b45-af9d-42042216ce13)



→ class, for 등이 js에서 다른 용도로 쓰이는 겹치는 키워드이기 때문에 이렇게 각각 다르게 표현합니다.

---

### 👋🏻 input type radio나 checkbox를 키보드로 조작할 수 있는 방법은 무엇인가요?

HTML에서 라디오 버튼(**`type="radio"`**)이나 체크박스(**`type="checkbox"`**) 요소를 키보드로 조작하는 방법은 다음과 같습니다. :

#### ⌨ (Tab) 키: 
- 페이지의 다른 요소들 사이를 이동할 때 사용합니다. 
- 라디오 버튼이나 체크박스로 포커스를 이동하려면 탭 키를 사용하세요. 시퀀셜하게 다음 요소로 이동합니다.

#### ⌨ 스페이스바(Spacebar) 키: 
- 체크박스를 선택하거나 선택 해제할 때 사용합니다. 라디오 버튼 그룹 내에서 특정 옵션을 선택할 때도 사용할 수 있습니다. 
- 포커스된 요소가 체크박스나 라디오 버튼일 때, 스페이스바를 누르면 해당 요소의 선택 상태가 토글됩니다.

#### ⌨ 화살표 키(↑/↓ 또는 ←/→): 
- 라디오 버튼 그룹 내에서 사용됩니다. 
- 포커스된 라디오 버튼이 속한 그룹 내에서 다른 옵션으로 이동하려면 위/아래 또는 좌/우 화살표 키를 사용합니다. 
- 화살표 키를 사용하면 해당 방향의 다음 라디오 버튼으로 포커스가 이동하고, 자동으로 선택됩니다. 
- 체크박스에서는 이 키들이 특별한 기능을 하지 않습니다.

➡ 키보드 조작은 웹 접근성을 높이는 데 중요한 역할을 합니다. 시각적으로 화면을 볼 수 없거나 마우스 대신 키보드를 주로 사용하는 사용자들에게 필수적인 조작 방법입니다.

---

### 👋🏻 useState나 폼 라이브러리를 쓰지 않고 폼의 input에 들어 있는 값을 꺼내는 방법은 무엇인가요?

#### 1) `getElementById` 메소드를 사용하여 `input` 요소의 값을 가져오는 방법

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Form Submission Example</title>
</head>
<body>

<form id="myForm">
  <input type="text" id="myInput" name="username" placeholder="Enter your name">
  <button type="submit">Submit</button>
</form>

<script>
  // 폼 요소를 선택
  const form = document.getElementById('myForm');

  // 폼에 submit 이벤트 리스너 추가
  form.addEventListener('submit', function(event) {
    // 폼의 기본 제출 동작 방지
    event.preventDefault();
    
    // input 요소의 값을 가져옴
    const inputValue = document.getElementById('myInput').value;
    
    // 값을 콘솔에 출력 (실제로는 이 값을 사용하여 필요한 작업 수행)
    console.log(inputValue);
  });
</script>

</body>
</html>
```

#### 2) 폼 요소의 `elements` 속성을 사용하여 `input` 요소의 값을 가져오는 방법

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Form Elements Example</title>
</head>
<body>

<form id="userForm">
  <input type="text" name="username" placeholder="Username">
  <input type="email" name="email" placeholder="Email">
  <button type="submit">Submit</button>
</form>

<script>
  // 폼 요소를 선택
  const userForm = document.getElementById('userForm');

  // 폼에 submit 이벤트 리스너 추가
  userForm.addEventListener('submit', function(event) {
    // 폼의 기본 제출 동작 방지
    event.preventDefault();
    
    // 폼의 elements 속성을 사용하여 각 입력 필드의 값을 꺼냄
    const username = userForm.elements['username'].value;
    const email = userForm.elements['email'].value;
    
    // 값을 콘솔에 출력 (실제로는 이 값을 사용하여 필요한 작업 수행)
    console.log('Username:', username, 'Email:', email);
  });
</script>

</body>
</html>

```

➡ **`elements`** 속성은 폼 내부에 있는 입력 요소들(예: **`input`**, **`select`**, **`textarea`** 등)의 컬렉션을 반환합니다. 이 컬렉션을 사용하여 각 입력 필드에 접근하고 그 값을 가져올 수 있습니다.