# 04_PropTypes

- CDN 추가 (prop-types.js)
```html
<script src="https://unpkg.com/prop-types@15.7.2/prop-types.js"></script>
```
- 타입 체크는 production이 아닌 development일 때 가능
```html
<!-- 이전 : production -->
<script crossorigin src="https://unpkg.com/react@17/umd/react.production.min.js"></script>
```

```html
<!-- development : prop-types.js 콘솔 확인 가능 -->
<script crossorigin src="https://unpkg.com/react@17.0.2/umd/react.development.js"></script>
```

- 예시
```html
  <script type="text/babel">
    const root = document.getElementById("root");
    
    function Button({text, fs, buttonClickEvent}) {
      return (
        <button 
          onClick={buttonClickEvent}
          style = {{
            fontSize: `${fs}rem`,
          }}
        >{text}</button>
      )
    }

    function App() {
      const getGifts = (ele) => {
        ele.target.innerText = "Gift 🎁";
      }

      return (
        <div id="app">
          <Button text="Tree 🎄" fs={1.5} />
          <Button text="Santa 🎅" buttonClickEvent={getGifts} />
          <Button text="Roudolph 🦌" />
        </div>
      )
    }
    
    ReactDOM.render(<App />, root);
  </script>
```

- `propTypes`로 prop들(text, fs, buttonClickEvent) 체크
```javascript
    Button.propTypes = {
      text : PropTypes.string,
      fs : PropTypes.number,
      buttonClickEvent : PropTypes.func,
    }
```

- fs를 다음과 같이 string 타입으로 할당하면 콘솔 오류 발생
```html
<Button text="Tree 🎄" fs={"1.5"} />
```

### isRequired : 필수 prop들에 붙여줌
```javascript
    Button.propTypes = {
      text : PropTypes.string.isRequired,
      fs : PropTypes.number,
      buttonClickEvent : PropTypes.func,
    }
```

- text 속성이 undefined 이므로 콘솔 오류가 발생
```html
<Button fs={"1.5"} />
```
