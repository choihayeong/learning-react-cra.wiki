## Setting(`useState`)
- useState를 활용하여 다음과 같이 버튼을 누르면 count 값이 증가하는 경우를 만들 수 있다.
```javascript
// /src/components/Button.js
function Button ({text = "Default", buttonClickEvent}) {
  return (
    <button type="button" onClick={buttonClickEvent}>{text}</button>
  )
}

Button.propTypes = {
  text : PropTypes.string.isRequired,
  buttonClickEvent : PropTypes.func,
}
```
- App.js에 useState 임포트
```javascript
// /App.js
import { useState } from 'react';
import './App.css';
import Button from "./components/Button";

function App() {
  const [count, setCount] = useState(0);
  const increment = () =>
    setCount(count => count + 1);

  return (
    <div className="App">
      <Button text={`AppButton ${count}`} buttonClickEvent={increment} />
    </div>
  );
}
```

## useEffect()
- 위의 코드에서 `App()` 함수 내 console을 작성하고 실행할 경우 버튼 클릭 때마다 console이 실행됨. => `useEffect`를 활용
- App.js에 useEffect 임포트
```javascript
// /App.js
import { useState, useEffect } from 'react';

//...

function App() {
  const [count, setCount] = useState(0);
  const increment = () =>
    setCount(count => count + 1);

  useEffect(() => {
    console.log("call an api....");
  }, []);

  return (
    <div className="App">
      <Button text={`AppButton ${count}`} buttonClickEvent={increment} />
    </div>
  );
}

```
- 기본적으로 useEffect 내에 콜백 함수는 App.js가 렌더링 되고 난 후 한 번 실행

### Deps
- `useEffect(callback, [])` << callback 다음의 argument를 말함.
- 어떤 값이 변경되었을 때만 callback을 실행하고 싶을 때 어떠한 값을 Deps에 넣어주면 됨.
- App.js
```javascript
// App.js
function App() {
  //...
  useEffect(() => {
    buttonRef.current.innerText = BUTTON_NAME;
  }, [count]); /* count 변수에 변동이 있을 때만 callback 함수 실행 */

  useEffect(() => {
    if (keyword.length !== 0) {
      buttonRef.current.innerText = keyword;
    }
  }, [keyword]); /* keyword 변수에 변동이 있을 때만 callback 함수 실행 */
  //...
}
```

### cleanup
- useEffect 안에 callback 함수는 화면 렌더링 이후에 발생하는 것임. => 해당 페이지(화면)에서 벗어날 경우 callback함수가 더 이상 필요하지 않을 경우가 있음
- e.g. setInterval 함수를 페이지 벗어날 때 clearInterval을 적용해야할 때 cleanup 이용
- 이때 사용하는 것이 cleanup
```javascript
// component => <SubscriptionArea />
import { useEffect } from "react";

function SubscriptionArea () {
  const clear = () => {
    // clean up function
  }

  const getSubscribeList = () => {
    // get subscription items

    return clear;
  }

  useEffect(getSubscribeList, []);

  return (
    <article> Here is your subscription items </article>
  )
}

export default SubscriptionArea;
```

- App.js
```javascript
function App() {
  const [subscription, setSubscription] = useState(false);
  const setSubscriptionStatus = () =>
    setSubscription(status => !status);

  return (
    <div className="App">
      {subscription ? <SubscriptionArea /> : null}
      <Button 
        text={subscription ? "I want to unsubscribe :(" : "I want to subscribe 😍"} 
        buttonClickEvent={setSubscriptionStatus} 
      />
    </div>
  );
}
```
- 초기에 `I want to subscribe 😍` 버튼을 누르면 getSubscribeList() 함수 실행. (SubscriptionArea 컴포넌트 렌더링)
- `I want to unsubscribe :(` 버튼을 누르면 clear() 함수만 실행. (SubscriptionArea 컴포넌트 사라짐)

### useRef() : DOM Element 참조
- 일반적인 DOM Element 참조 : App.js에 다음과 같이 임포트
```javascript
// App.js
import { useState, useEffect, useRef } from 'react';

function App() {
  const buttonRef = useRef();

  return (
    <div className="App">
      <button ref={buttonRef}></button>
    </div>
  );
}
```

- 컴포넌트를 통해 Element에 전달
```javascript
// App.js
import { useState, useEffect, useRef } from 'react';
import Button from "./components/Button";

function App() {
  const buttonRef = useRef();

  return (
    <div className="App">
      <Button ref={buttonRef} text={"AppButton"} />
    </div>
  );
}
```

- `/src/components/Button.js`에 다음과 같이 작성
```javascript
function Button(props) {
  const { buttonRef, text="Default" } = props;

  return (
    <button ref={buttonRef} type="button">{text}</button>
  )
}
```