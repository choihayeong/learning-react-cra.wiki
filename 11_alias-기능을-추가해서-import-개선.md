### 패키지 설치
```bash
npm i --save @craco/craco
```

- 설치 후 루트 경로에 `craco.config.js` 파일을 생성 후 다음과 같이 작성
```js
const path = require('path');

module.exports = {
  webpack: {
    alias: {
      '@': path.resolve(__dirname, 'src/'),
      '@components': path.resolve(__dirname, 'src/components'),
      '@pages': path.resolve(__dirname, "src/pages"),
    },
  },
};

```

- `package.json` 파일 중 `scripts` 속성 변경
```json
  "scripts": {
    "start": "craco start",
    "build": "craco build",
    "test": "craco test"
  },
```

- 루트에 `jsconfig.json`파일 생성 후 다음과 같이 작성
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@pages/*": ["./src/pages/*"]
    }
  }
}
```

- 이후 다음과 같이 컴포넌트 import시 alias를 쓸 수 있음
```javascript
// MovieHome.js (Before)

import MovieHomeHeader from "../components/Movie/MovieHomeHeader";
```
```javascript
// MovieHome.js (After)

import MovieHomeHeader from "@/components/Movie/MovieHomeHeader";
```