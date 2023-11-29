# 02_useState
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