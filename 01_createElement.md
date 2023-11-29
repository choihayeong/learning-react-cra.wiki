# 01_createElement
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