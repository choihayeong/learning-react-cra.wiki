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
