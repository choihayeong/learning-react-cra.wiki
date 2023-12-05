# 08_React에서 slot 적용
`<select></select>`를 컴포넌트화 해서 안에 `<option></option>`을 slot으로 적용하는 예

- `/src/components/SelectBox.js` 컴포넌트를 만든다
- 해당 컴포넌트 props 중 children 속성을 이용
```javascript
function SelectBox(props) {
  const { children } = props;

  return (
    <select>
      {children}
    </select>
  )
}

export default SelectBox;
```

- vue로 생각하면 다음과 같음 (vue에서 해당 파일을 `/src/components/SelectBox.vue`라고 생각하면 됨)
```vue
<template>
  <select>
    <slot></slot>
  </select>
</template>
```


- App.js에 컴포넌트 임포트
```javascript
import SelectBox from "./components/SelectBox";

function App() {
  return(
    <SelectBox>
      <option>Apple 🍎</option>
      <option>Banana 🍌</option>
      <option>Carrot 🥕</option>
    </SelectBox>
  )
}

//...
```

### 참고링크
- https://dev.to/hryggrbyr/using-slots-in-react-pcp
- https://sandroroth.com/blog/react-slots/

