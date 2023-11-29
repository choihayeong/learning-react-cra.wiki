# 03_memo : 불필요한 리렌더링 방지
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