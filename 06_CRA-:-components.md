## 파일구조
- `src`하위에 `components`폴더 생성
```
\(root)
└ public 📁
└ src 📁
  └ components 📁
``` 

- `/src/components/Button.js`파일 생성
```javascript
function Button () {
  return (
    <button type="button">It's Button</button>
  )
}

export default Button
```

- `App.js`에 임포트
```javascript
import Button from "./components/Button";

function App() {
  return (
    <div className="App">
      <Button />
    </div>
  );
}
```

### 컴포넌트에 style 임포트
- `src`하위에 `scss`폴더 생성 (css 폴더 생성)
```
\(root)
└ public 📁
└ src 📁
  └ scss 📁
```

- `/scr/scss/Button.module.scss`파일 생성 (css -> Button.module.css)
- `/src/components/Button.js`에 임포트
```javascript
import "../scss/Button.module.scss";

function Button () {
  //...
}
```

### PropTypes 체크
- `/src/components/Button.js`에 다음과 같이 임포트 (text를 prop으로 받는다고 가정)
```javascript
import PropTypes from "prop-types";

function Button ({text}) {
  //...
}

Button.propTypes = {
  text : PropTypes.string.isRequired,
}
```
- 위의 예시에서 App.js에 버튼 컴포넌트에 text 속성이 할당 되지 않을 경우 콘솔 오류가 뜬다. (`isRequired`)
