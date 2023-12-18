### package 설치
```bash
npm install --save gh-pages
```

### `package.json` 파일 
- 하단에 `"homepage"` 속성 추가
```json
  "homepage": "https://choihayeong.github.io/learning-react-cra/"
```

- `"scripts"` 속성에 다음과 같이 추가
```json
  "scripts": {
    "deploy": "gh-pages -d build",
    "predeploy": "npm run build"
  },
```

### `App.js` 파일
- router를 쓰게 될 때 다음과 같이 `basename`을 할당해줘야함.
```javascript
// App.js

import { createBrowserRouter, RouterProvider } from 'react-router-dom';

const basename = process.env.PUBLIC_URL;
const routes = createBrowserRouter([
  {
    path: "/",
    element: <Home />,
  },
  {
    path: "/movie/:id",
    element: <MovieDetail />,
  },
], {basename : basename});

// ...
```


### 배포
- 터미널에 다음과 같이 입력 하면 해당 리포지토리에 `gh-pages` 브랜치가 생성됨
```bash
npm run deploy
```

- 깃헙 해당 리포지토리에 `Settings` 탭 - `Pages`로 가서 다음과 같이 변경

![image](https://github.com/choihayeong/learning-react-cra/assets/90609686/167ffc43-e905-4aa1-b8ad-c2a56a38aa53)
