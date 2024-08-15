# lazy 함수

`React.lazy` 를 사용하면 컴포넌트를 동적으로 import할 수 있다.

## 사용 방법

```jsx
import OtherComponent from './OtherComponent';
```

일반적으로 컴포넌트를 import할 때 위와 같은 방식으로 import한다.

```jsx
const OtherComponent = React.lazy(() => import('./OtherComponent'));
```

**lazy 함수를 사용하여 컴포넌트를 import**할 때는 위와 같은 방식으로 import한다.

## 조건

[공식문서](https://ko.legacy.reactjs.org/docs/code-splitting.html) 인용

> `React.lazy`는 동적 `import()`를 호출하는 함수를 인자로 가집니다. 이 함수는 React 컴포넌트를 `default` export로 가진 모듈 객체가 이행되는 `Promise`를 반환해야 합니다.
> 

> lazy 컴포넌트는 `Suspense` 컴포넌트 하위에서 렌더링되어야 하며, `Suspense`는 **lazy 컴포넌트가 로드되길 기다리는 동안 로딩 화면과 같은 예비 컨텐츠를 보여줄 수 있게 해줍니다.**
> 

## lazy 함수를 사용하는 이유

lazy 함수를 사용하는 가장 큰 이유는 ‘**코드 분할(Code Splitting)**’ 때문이다. 코드 분할을 사용하면 런타임에 여러 번들 파일을 동적으로 불러올 수 있다. 즉 처음에는 파일을 불러오지 않다가, 해당 파일을 사용할 때 불러오는 것이다.

앱의 코드 양을 줄이지 않고도 사용자가 필요하지 않은 코드를 불러오지 않게 하기 때문에, 웹 성능에서 중요하게 여겨지는 **‘초기 로딩 속도’를 줄이는 데에 도움**이 된다.

lazy를 적용하기 가장 좋은 곳은 라우트이다. 우리 프로젝트의 경우도 라우트에 lazy 함수를 사용하여 LCP 점수를 높일 수 있었다.

```tsx
// src/App.tsx

import MainPage from './pages/MainPage/MainPage';
import LoadingPage from './pages/LoadingPage/LoadingPage';
const LoginPage = lazy(() => import('./pages/LoginPage/LoginPage'));

...

const App: React.FC = () => {
  return (
    <>
      <Suspense fallback={<LoadingPage />}>
        <Routes>
          <Route path={ROUTE.HOME} element={<MainPage />} />
          <Route path={ROUTE.LOGIN} element={<LoginPage />} />
          ...
      </Suspense>
    </>
  );
};

export default App;
```

또한 lazy함수로 import한 컴포넌트가 로드될 때까지 Suspense 컴포넌트를 이용하여 **로딩 화면과 같은 예비 컨텐츠를 보여줄 수 있다.**

예비 컨텐츠를 보여줌으로써 사용자의 지루한 대기 시간을 어느정도 달랠 수 있으며, 이로 인해 사용자의 이탈률을 줄일 수 있다.

그럼 여기서 말하는 Suspense 컴포넌트란 어떤 것일까?

# Suspense 컴포넌트

Suspense는 리액트가 제공하는 컴포넌트로, 비동기를 통해 어떤 컴포넌트를 보여줄지 결정해주는 역할을 한다.

Suspense 컴포넌트의 자식이 로딩을 완료할 때까지 fallback 속성으로 지정한 컴포넌트를 보여준다.

## 사용 방법

```tsx
<Suspense fallback={<Loading />}>
  <SomeComponent />
</Suspense>
```

`SomeComponent` (자식 컴포넌트)가 로딩되는 동안 `Loading` 컴포넌트를 렌더링한다.

## 동작 원리

1. Suspense의 자식 컴포넌트가 Promise를 throw하면 Suspense는 fallback을 렌더링한다.
2. throw된 Promise가 완료(fulfilled)되면 Suspense는 자식 컴포넌트를 다시 렌더링한다.

# 참고

- 공식문서
    - https://ko.legacy.reactjs.org/docs/code-splitting.html
    - https://react-ko.dev/reference/react/Suspense
- [https://velog.io/@abc2752/React.lazy와-Suspense](https://velog.io/@abc2752/React.lazy%EC%99%80-Suspense)