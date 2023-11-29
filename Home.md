## Preview
- learning react with CDN (v.17)

### intro
- id값이 root인 element를 만든다.
```html
<body>
  <div id="root"></div>
</body>
```

- CDN을 다음과 같이 임포트
```html
  <div id="root"></div>

  <script crossorigin src="https://unpkg.com/react@17/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@17/umd/react-dom.production.min.js"></script>
```

- `#root` element 안에 내용 렌더링
```html
  <script crossorigin src="https://unpkg.com/react@17/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@17/umd/react-dom.production.min.js"></script>
  <script>
    const root = document.getElementById("root");

    ReactDOM.render("Here is Root Contents", root);
  </script>
``` 


### 01_createElement
- `#root` element 안에 새로운 element 렌더링 (createElement)
```html 
  <script>
    const root = document.getElementById("root");

    const h3 = React.createElement("h3" /* tag Name */, {/* properties */}, "X-MAS will be soon 🎄" /* tag Contents */);

    ReactDOM.render(h3, root);
  </script>
```

- 여러 개의 elements를 렌더링
```javascript
    const h3 = React.createElement("h3", {/* properties */}, "X-MAS will be soon 🎄");
    const button = React.createElement("button", {/* properties */}, "Send 🎅");

    ReactDOM.render([h3, button], root);
```

```javascript
    const h3 = React.createElement("h3", {/* properties */}, "X-MAS will be soon 🎄");
    const button = React.createElement("button", {/* properties */}, "Send 🎅");

    const container = React.createElement("div", null, [h3, button]);

    ReactDOM.render(container, root);
```

- 예시
```html
  <script>
    const h3 = React.createElement(
      "h3", 
      {
        id : "title",
        onMouseEnter : (ele) => ele.target.innerText = "This is Page Title......"
      },
      "Hello Stranger!"
    );
    const button = React.createElement(
      "button",
      {
        type : "button",
        class : "btn",
        style : {
          padding : 10,
          color : "white",
          background : "#ccc",
          borderRadius : 5
        },
        onClick : (ele) => ele.target.remove()
      },
      "Button"
    );

    const root = document.getElementById('root');
    const container = React.createElement("div", null, [h3, button]);

    ReactDOM.render(container, root);
  </script>
```


### 02_useState
- CDN 추가 (babel.js)
```html
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
```

- 하단 `<script>`에 `type="text/babel"` 속성 추가
```html
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<script type="text/babel">
  //...
</script>
```

- 다음과 같이 작성
```html
  <script type="text/babel">
    const root = document.getElementById('root');
    
    function App() {
      return (
        <div id="app">
          "Test"
        </div>
      )
    }
    
    ReactDOM.render(<App />, root);
  </script>
```
  * 이는 다음과 같음
  ```html
  <body>
    <div id="root">
      <div id="app">"Test"</div>
    </div>
  </body>
  ```

- useState() : 다음과 같이 구조분해 할당 (state 값과 그 값을 갱신하는 함수로 구조분해)
```javascript
    function App() {
      const [count, setCount] = React.useState(0);
      const increment = (ele) => {
        setCount(count + 1);
      }

      return (
        <div id="app">
          <button type="button" onClick={increment}>Click! {count}</button>
        </div>
      )
    }
```


### 03_memo : 불필요한 리렌더링 방지
- 초기에 다음과 같이 세팅
  - Button 컴포넌트 생성 (&lt;Button /&gt;) : `function Button({text})` << `{}` 안에는 props를 나타냄 (text라는 props를 가짐)
  - 부모 컴포넌트인 App에서 &lt;Button /&gt; 컴포넌트를 불러올 때 text 속성에 props 값을 넘겨줄 수 있음

```html
  <script type="text/babel">
    const root = document.getElementById("root");
    
    function Button({text}) {
      console.log(`${text} was rendered`);
      
      return (
        <button>
          {text}
        </button>
      )
    }


    function App() {
      const [buttonText, setButtonText] = React.useState("Default");
      const getChangedText = (ele) => {
        setButtonText("Custom");
      }

      return (
        <div id="app">
          <Button text={buttonText} />
        </div>
      )
    }
    
    ReactDOM.render(<App />, root);
  </script>

```

- `onClick` method속성을 `buttonClickEvent`로 전달 받음
```javascript
    function Button({text, buttonClickEvent}) {
      console.log(`${text} was rendered`);
      
      return (
        <button
          onClick={buttonClickEvent}
        >
          {text}
        </button>
      )
    }

    function App() {
      const [buttonText, setButtonText] = React.useState("Default");
      const getChangedText = (ele) => {
        setButtonText("Customed.........");
      }

      return (
        <div id="app">
          <Button 
            text={buttonText} 
            buttonClickEvent={getChangedText} 
          />
        </div>
      )
    }
```

- App 컴포넌트 안에 &lt;Button /&gt; 컴포넌트 최소 두 개 이상을 렌더링
- 하나의 버튼만 클릭해도 모든 버튼 컴포넌트 안에 console이 실행 됨 ==> 다른 버튼들도 같이 리렌더링
```javascript
    function App() {
      //...

      return (
        <div id="app">
          <Button 
            text={buttonText + "A"} 
            buttonClickEvent={getChangedText} 
          />
          <Button 
            text="Another Button"
          />
        </div>
      )
    }
```
  * 최초렌더링 console <br /> ![image](https://github.com/choihayeong/react_movie/assets/90609686/02608607-e88b-450a-87a5-7aa65bdff2d3)
  * 클릭 후 console <br /> ![image](https://github.com/choihayeong/react_movie/assets/90609686/ab51aef7-7cd9-48e2-bc5c-677b204c821d)

- `React.memo(컴포넌트 이름)`를 `MemorizedButton`로 할당
```javascript
    function Button({text, buttonClickEvent}) {
      //...
    }

    const MemorizedButton = React.memo(Button);
```

- `Button` 컴포넌트를 `MemorizedButton`로 변경하면 됨
```javascript
    function App() {
      //...

      return (
        <div id="app">
          <MemorizedButton 
            text={buttonText + "A"} 
            buttonClickEvent={getChangedText} 
          />
          <MemorizedButton 
            text="Another Button"
          />
        </div>
      )
    }
```

  * 클릭 후 console 결과 <br /> ![image](https://github.com/choihayeong/react_movie/assets/90609686/6bbac8aa-c73a-440d-8ba0-3b701bb7c257)
