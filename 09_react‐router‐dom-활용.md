# react-router-dom 활용
- index.js에 다음과 같이 import
```javascript
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import Home from './routes/Home';

const router = createBrowserRouter([
  {
    path: '/',
    element: <Home />
  }
]);

function App() {
  return <RouterProvider router={router} />
}

export default App;
```

- 아래 처럼도 쓸 수 있음
```javascript
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Home from './routes/Home';
import './assets/sass/App.module.scss';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path={`/`} element={<Home />}></Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```