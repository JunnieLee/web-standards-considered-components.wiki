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

