# 05_CRA(create-react-app)

## CRA 설치
- `whatever`(앱 이름)
```bash
npx create-react-app whatever
```
```bash
cd whatever
npm start
```

## 의존 패키지 설치 (scss, prop-types, react-dom)
- scss 이용시 `node-sass`설치하지 말고 `sass`설치
```bash
npm i sass
```

- 기존 CRA로 설치된 package.json 파일에서 추가로 prop-types와 react-dom을 설치해줌
```bash
npm i prop-types
npm i react-router-dom
```

- whatever/package.json 파일 의존 패키지
```json
  "dependencies": {
    "@testing-library/jest-dom": "^5.16.5",
    "@testing-library/react": "^13.4.0",
    "@testing-library/user-event": "^13.5.0",
    "prop-types": "^15.8.1",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.6.1",
    "react-scripts": "5.0.1",
    "sass": "^1.56.1",
    "web-vitals": "^2.1.4"
  },
```

## 실행 후 파일 구조
```
\(root)
└ public
└ src 
  App.css
  App.js
  index.js
  index.css
```
- 나머지 `src`하위 파일들 삭제

- `App.js`를 다음과 같이 작성
```javascript
import './App.css';

function App() {
  return (
    <div className="App">
      New World Name is Whatever
    </div>
  );
}

export default App;
```

- `index.js`를 다음과 같이 작성
```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```