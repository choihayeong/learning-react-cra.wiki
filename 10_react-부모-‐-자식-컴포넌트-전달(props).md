# 10_react 부모 - 자식 컴포넌트 전달(props)

- 부모 컴포넌트 `MovieHome.js`가 자식 컴포넌트 `/components/Movie/MovieHomeHeader.js` ratings 값을 전달 받는 예시
- 자식 컴포넌트 `<MovieHomeHeader />`는 속성값으로 `ratingsValue`를 주고 `handleRatings`를 통해서 `getMinimumRatings`함수를 받을 수 있음

```javascript
// MovieHome.js (부모 컴포넌트)

import { useState } from 'react';
import MovieHomeHeader from "@/components/Movie/MovieHomeHeader";

const Home = () => {
  const [ratings, setRatings] = useState(8.8);
  const getMinimumRatings = (ele) => {
    setRatings(ele.target.value);
  };

  return (
    <div className={style.home}>
      <MovieHomeHeader 
        ratingsValue={ratings} 
        handleRatings={getMinimumRatings} 
      />
    </div>
  );
}

export default Home;

```

- 자식 컴포넌트 prop Argument를 통해서 부모 컴포넌트에 `ratingsValue` 속성값을 전달한다.
- 또한 부모 컴포넌트로부터 함수`getMinimumRatings`를 `handleRatings`를 통해서 받을 수 있다. (vue.js에서 emit과 비슷함)
```javascript
// /components/Movie/MovieHomeHeader.js (자식 컴포넌트)

const MovieHomeHeader = (prop) => {
  const { ratingsValue, handleRatings } = prop;

  return (
    <header className={classes}>
      <input
        type="range"
        id="ratings"
        max={9}
        min={0}
        steps={0.1}
        value={ratingsValue}
        onChange={(ele) => handleRatings(ele)}
      />
    </header>
  );
}

export default MovieHomeHeader;

```
