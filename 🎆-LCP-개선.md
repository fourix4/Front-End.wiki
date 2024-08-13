# 프로젝트 성능 측정

크롬 확장으로 Lighthouse를 설치한 후 배포 환경에서 측정해보았다.

[성능 측정 결과](https://pagespeed.web.dev/analysis/http-43-202-63-201/9xz95yz2d0?form_factor=mobile&category=performance&category=accessibility&category=best-practices&category=seo&hl=ko&utm_source=lh-chrome-ext)

## 성능

![image](https://github.com/user-attachments/assets/6c8a2f13-88d6-4fce-b037-46a0f05088f8)

TBT와 CLS는 양호한 상태이지만 LCP 항목에서 약간 낮은 점수를 받았다.

## 접근성

![image](https://github.com/user-attachments/assets/b7cacbc1-d291-4001-81a3-7b4e9945765a)

접근성 항목에서 개선할 사항들이 있었다.

## 권장사항

![image](https://github.com/user-attachments/assets/12341226-ff94-4e5b-85b9-155e2f7c4b44)

HTTPS와 지원 중단된 API 사용으로 낮은 점수가 나왔다.

# LCP 개선

![image](https://github.com/user-attachments/assets/0b4bb044-f77d-4021-9271-ee715c8a176d)

성능 측정 중 가장 많이 절감할 수 있는 상위 진단들이 LCP와 관련되어 있었다. 하나씩 어떻게 절감할 수 있는지 알아보겠다.

## 1. 텍스트 압축

![image](https://github.com/user-attachments/assets/66ff31b8-12be-4b1f-a68f-1978edee39bd)

텍스트 압축에는 크게 두 가지가 있다.

- Gzip
- Deflate

이중 Gzip이 Deflate보다 더 좋은 압축율을 제공한다.

`compression-webpack-plugin` 을 활용해 빌드 시 압축하거나 Nginx, CloudFront 등에서 Gzip을 설정해줄 수 있다. 이 프로젝트에서는 Nginx에서 Gzip을 설정하기로 했다.

### Nginx Gzip 설정

```
http {

        ...

        ##
        # Gzip Settings
        ##

        gzip on;

        # gzip_vary on;
        # gzip_proxied any;
        # gzip_comp_level 6;
        # gzip_buffers 16 8k;
        # gzip_http_version 1.1;
        # gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;        

        ##
        # Virtual Host Configs
        ##

        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
}
```

우리 프로젝트의 경우엔 `/etc/nginx/nginx.conf` 파일을 열어봤을 때 위처럼 설정할 수 있는 gzip 항목들이 주석처리되어 있었다. 이를 활용하여 아래처럼 설정해주었다.

```
gzip on;

gzip_vary on;
gzip_comp_level 6;
gzip_http_version 1.1;
gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
gzip_min_length 10240;
gzip_disable "MSIE [1-6].(?!.*SV1)";
```

그리고 `sudo service nginx restart` 명령어로 nginx를 restart한 후에 다시 성능을 측정해보았다.

### 개선 후

[성능 재측정 결과](https://pagespeed.web.dev/analysis/http-43-202-63-201/36cihdfpd4?form_factor=mobile&category=performance&category=accessibility&category=best-practices&category=seo&hl=ko&utm_source=lh-chrome-ext)

![image](https://github.com/user-attachments/assets/803435f5-f2db-4600-a204-d68035818bab)

**LCP 항목이 2.7초에서 1.5초로 1.2초가 줄었다.** 이 외에도 FCP는 0.9초에서 0.8초로, TBT는 50밀리 초에서 40밀리 초로 소량 줄었다.

![image](https://github.com/user-attachments/assets/ed66fe70-4112-44d0-9f43-21f90c27412f)

진단 목록에서도 `텍스트 압축 사용` , `콘텐츠가 포함된 최대 페인트 요소` , `사용하지 않는 CSS 줄이기` 항목이 사라졌다.

## 2. 렌더링 차단 리소스 제거하기

![image](https://github.com/user-attachments/assets/4a7088ec-e0ec-4807-8d9f-66bfea3a5d76)

렌더링 차단 리소스란 페이지의 렌더링을 차단하는 리소스를 의미한다. 렌더링 차단 리소스는 웹사이트의 로딩 속도를 늦추어 사용자 경험을 나쁘게 만들 수 있으며, 검색 엔진 순위를 낮출 수 있다.

목록에 나와있는 리소스를 최적화하면 페이지의 로딩 속도를 개선할 수 있다.

### 렌더링 차단 리소스를 최적화하는 방법

렌더링 차단 리소스를 최적화하는 방법은 다음과 같다.

1. 렌더링 차단 스타일 시트 제거
    - HTML 페이지 `head` 태그에 FCP에 필요한 스타일만 로드하고 그 외에는 `preload` 속성으로 비동기처리 한다.
    - CSS 파일을 미리 로드하여 나중에 페이지 렌더링에 필요한 즉시 사용할 수 있도록 한다.
    - `as` 속성을 사용하여 로딩 순서를 명확히 한다. 이후 요청을 위해 캐시에 저장하고 필요한 경우 리소스를 재사용 한다.
2. 렌더링 차단 스크립트 제거
    
    중요하지 않은 CSS, JS 파일을 제거한다. 불필요한 코드를 제거하거나 사용되지 않는 라이브러리를 제거한다.
    
    코드의 유지보수나 확장을 위해 필요할 때 다시 추가할 수 있도록 백업해놓는 것이 좋다.
    
3. 렌더링 차단 스크립트 지연
    
    중요하지 않은 CSS, JS 파일을 페이지 로딩이 완료된 후 로딩되도록 `async` 또는 `defer` 속성을 추가한다. `async` 와 `defer` 는 렌더링 차단 없이 자바스크립트를 비동기적으로 로드한다.
    
    - `async` : HTML 파싱을 잠시 중단하고 스크립트 실행이 완료된 후 다시 HTML 파싱을 진행한다.
    - `defer` : HTML 파싱이 끝난 후에 스크립트를 실행한다.
    
    ```html
    <script async></script>
    <script defer></script>
    ```
    
    페이지의 로딩이 완료되기 전까지 해당 리소스를 사용할 수 없으므로, 페이지의 기능이 동작하지 않거나 깨질 수 있다.
    
4. 중요한 리소스를 인라인으로 전달
    
    CSS, JS파일을 HTML 문서에 직접 포함시켜 인라인으로 전달한다. 브라우저가 별도의 리소스를 요청하지 않아도 되므로 로딩 속도를 개선할 수 있다.
    
    하지만 HTML 파일이 커지므로 오히려 로딩 속도가 느려질 수 있다.
    
5. 브라우저 캐싱
    
    브라우저 캐싱을 활용하여 정적 리소스를 로컬에 저장한다. 사용자가 재방문할 시 리소스를 캐시로 가져와 로드 시간을 단축시킨다.
    
6. 콘텐츠 전송 네트워크(CDN)
    
    웹사이트 리소스를 전 세계 여러 서버에 분산하여 사용자와 서버 사이의 물리적 거리를 줄여 리소스 검색을 빠르게 한다.
    

### 렌더링 차단 리소스 분석하기

![image](https://github.com/user-attachments/assets/dc1e0b59-7104-4f4f-8ccf-06573d4aefe9)

크롬 개발자도구의 `Coverage` 탭을 이용하여 중요하지 않은 CSS, JS 코드를 식별했다.

빨간색은 중요하지 않고 주 기능에 사용되지 않는 코드 비중을 나타낸다.

### 렌더링 차단 리소스 최적화하기

렌더링 차단 리소스를 최적화하는 방법 중 **1번 방법**을 선택하여 사용하지 않는 CSS 코드들을 삭제하려고 했다.

이 프로젝트에서는 tailwind를 사용하는데, tailwind는 자체적으로 PurgeCSS를 내장하고 있어 기본적으로 Tree Shaking이 적용된다.

> 💡 PurgeCSS란?
>
> HTML, JS 등 파일에서 사용된 CSS 선택자와 일치하는지 확인하고, CSS 파일에서 사용하지 않는 선택자를 제거하여 파일 크기를 줄이고 성능을 향상시키는 자바스크립트 라이브러리이다.
> 

> 💡 Tree Shaking이란?
>
> 나무를 흔들면 잎이 떨어지듯이, 코드를 쓰지 않아 필요없는 코드를 제거하는 것이다.
> 

이전까지의 tailwind는 모든 CSS를 생성한 후 purgeCSS로 사용하지 않는 스타일을 제거하는 방식으로 작동되었다. 하지만 Tailwind CSS v2.1부터 jit 엔진이 사용되었고, jit 엔진을 사용한 후부터는 코드에서 사용하는 CSS만 생성하는 방식으로 바뀌었다. ([참고](https://tailwindcss.com/blog/just-in-time-the-next-generation-of-tailwind-css))

![image](https://github.com/user-attachments/assets/3ef06fdf-8a26-421b-ab9b-8e23639405e1)

실제로 사용되지 않는다고 나와있는 CSS는 막상 찾아보면 사용되는 CSS코드였다.

![image](https://github.com/user-attachments/assets/e183520d-cab5-463c-862c-3b380f82d17e)

이후에는 코드 스플리팅을 통해 로딩 속도를 더 줄여보려고 했지만, CSS 파일 크기는 약 20KB로 큰 편도 아니어서 스플리팅에 적합하지 않다고 생각했다.(20KB를 한 번에 받느냐, 10KB를 두 번 요청하느냐의 차이 같다.)

그러던 도중 공식 홈페이지에서 불필요한 CSS를 제거하는 방법을 알려주는 문서를 발견하고 이대로 적용해보았다.([참고](https://v1.tailwindcss.com/docs/controlling-file-size))

```jsx
/** @type {import('tailwindcss').Config} */

module.exports = {
  ...
  purge: ['./src/**/*.html', './src/**/*.tsx', './src/**/*.ts'],
};
```

### 개선 후

![image](https://github.com/user-attachments/assets/a2dd8f3a-c3fe-45bd-976f-26d9d9cb81c7)

[성능 측정 결과](https://pagespeed.web.dev/analysis/http-43-202-63-201/qrbxx6c6ca?form_factor=mobile&category=performance&category=accessibility&category=best-practices&category=seo&hl=ko&utm_source=lh-chrome-ext)

**그런데 TBT는 두 배가 늘어났고, LCP는 0.3초가 늘어났다.** 심지어 CSS 파일의 크키도 이전과 거의 같은 크기였다.

그래서 purge를 삭제하고 CSS 파일 줄이기는 넘어가기로 했다.

## 3. 사용하지 않는 자바스크립트 줄이기

![image](https://github.com/user-attachments/assets/6f77c30c-da56-417b-b2bf-cc3aeb74a924)

![image](https://github.com/user-attachments/assets/183f8298-67d0-41bd-87b7-68154334c4ed)

사용하지 않는 자바스크립트 목록을 보면 거의 외부 라이브러리들이었다. 그래서 코드 스플리팅을 사용하여 해당 라이브러리를 사용하는 컴포넌트들을 동적으로 불러오기로 했다.

### 기존 코드

```tsx
import { Route, Routes } from 'react-router-dom';
import { ROUTE } from './config/constants';
import BookingPage from './pages/BookingPage/BookingPage';
import ChattingPage from './pages/ChattingPage/ChattingPage';
import ChattingRoomPage from './pages/ChattingRoomPage/ChattingRoomPage';
import LoginPage from './pages/LoginPage/LoginPage';
import MainPage from './pages/MainPage/MainPage';
import ManagementEditPage from './pages/ManagementEditPage/ManagementEditPage';
import ManagementFormPage from './pages/ManagementFormPage/ManagementFormPage';
import ManagementPage from './pages/ManagementPage/ManagementPage';
import MyPage from './pages/MyPage/MyPage';
import PaymentPage from './pages/PaymentPage/PaymentPage';
import PaymentSuccessPage from './pages/PaymentSuccessPage/PaymentSuccessPage';
import RedirectionPage from './pages/RedirectionPage/RedirectionPage';
import StudycafeBookingPage from './pages/StudycafeBookingPage/StudycafeBookingPage';
import GoogleRedirectionPage from './pages/GoogleRedirectionPage/GoogleRedirectionPage';

const App: React.FC = () => {
  return (
    <>
      <Routes>
        <Route path={ROUTE.HOME} element={<MainPage />} />
        <Route path={ROUTE.LOGIN} element={<LoginPage />} />
        <Route path={ROUTE.KAKAO_REDIRECT} element={<RedirectionPage />} />
        <Route path={ROUTE.CHATTING} element={<ChattingPage />} />
        <Route path={ROUTE.CHATTING_ROOM} element={<ChattingRoomPage />} />
        <Route path={ROUTE.MYPAGE} element={<MyPage />} />
        <Route path={ROUTE.MANAGEMENT} element={<ManagementPage />} />
        <Route path={ROUTE.MANAGEMENT_FORM} element={<ManagementFormPage />} />
        <Route path={ROUTE.MANAGEMENT_EDIT} element={<ManagementEditPage />} />
        <Route
          path={ROUTE.STUDYCAFE_BOOKING}
          element={<StudycafeBookingPage />}
        />
        <Route path={ROUTE.PAYMENT} element={<PaymentPage />} />
        <Route path={ROUTE.PAYMENT_SUCCESS} element={<PaymentSuccessPage />} />
        <Route path={ROUTE.BOOKING} element={<BookingPage />} />
        <Route
          path={ROUTE.GOOGLE_REDIRECT}
          element={<GoogleRedirectionPage />}
        />
      </Routes>
    </>
  );
};

export default App;
```

![image](https://github.com/user-attachments/assets/1d5e7ed1-6a97-4f25-a351-6dda9fca33d6)

메인 페이지에서의 `Coverage` 탭 모습이다.

### lazy, suspense 적용 후

```jsx
import { lazy, Suspense } from 'react';
import { Route, Routes } from 'react-router-dom';
import { ROUTE } from './config/constants';
import LoadingPage from './pages/LoadingPage/LoadingPage';

const MainPage = lazy(() => import('./pages/MainPage/MainPage'));
const LoginPage = lazy(() => import('./pages/LoginPage/LoginPage'));
const RedirectionPage = lazy(
  () => import('./pages/RedirectionPage/RedirectionPage'),
);
const ChattingPage = lazy(() => import('./pages/ChattingPage/ChattingPage'));
const ChattingRoomPage = lazy(
  () => import('./pages/ChattingRoomPage/ChattingRoomPage'),
);
const MyPage = lazy(() => import('./pages/MyPage/MyPage'));
const ManagementPage = lazy(
  () => import('./pages/ManagementPage/ManagementPage'),
);
const ManagementFormPage = lazy(
  () => import('./pages/ManagementFormPage/ManagementFormPage'),
);
const ManagementEditPage = lazy(
  () => import('./pages/ManagementEditPage/ManagementEditPage'),
);
const StudycafeBookingPage = lazy(
  () => import('./pages/StudycafeBookingPage/StudycafeBookingPage'),
);
const PaymentPage = lazy(() => import('./pages/PaymentPage/PaymentPage'));
const PaymentSuccessPage = lazy(
  () => import('./pages/PaymentSuccessPage/PaymentSuccessPage'),
);
const BookingPage = lazy(() => import('./pages/BookingPage/BookingPage'));
const GoogleRedirectionPage = lazy(
  () => import('./pages/GoogleRedirectionPage/GoogleRedirectionPage'),
);

const App: React.FC = () => {
  return (
    <>
      <Suspense fallback={<LoadingPage />}>
        <Routes>
          <Route path={ROUTE.HOME} element={<MainPage />} />
          <Route path={ROUTE.LOGIN} element={<LoginPage />} />
          <Route path={ROUTE.KAKAO_REDIRECT} element={<RedirectionPage />} />
          <Route path={ROUTE.CHATTING} element={<ChattingPage />} />
          <Route path={ROUTE.CHATTING_ROOM} element={<ChattingRoomPage />} />
          <Route path={ROUTE.MYPAGE} element={<MyPage />} />
          <Route path={ROUTE.MANAGEMENT} element={<ManagementPage />} />
          <Route
            path={ROUTE.MANAGEMENT_FORM}
            element={<ManagementFormPage />}
          />
          <Route
            path={ROUTE.MANAGEMENT_EDIT}
            element={<ManagementEditPage />}
          />
          <Route
            path={ROUTE.STUDYCAFE_BOOKING}
            element={<StudycafeBookingPage />}
          />
          <Route path={ROUTE.PAYMENT} element={<PaymentPage />} />
          <Route
            path={ROUTE.PAYMENT_SUCCESS}
            element={<PaymentSuccessPage />}
          />
          <Route path={ROUTE.BOOKING} element={<BookingPage />} />
          <Route
            path={ROUTE.GOOGLE_REDIRECT}
            element={<GoogleRedirectionPage />}
          />
        </Routes>
      </Suspense>
    </>
  );
};

export default App;

```

![image](https://github.com/user-attachments/assets/1a74e5ff-dfdb-4510-9494-44a98c434e2c)

코드를 변경한 후 메인 페이지에서 `Coverage` 탭을 봤을 때 chunk 파일이 생긴 것을 볼 수 있다.

![image](https://github.com/user-attachments/assets/5a14e1a2-a82e-4c0b-a24a-57053033ac0f)

로그인 페이지를 갔을 때 `LoginPpage_LoginPage_tsx.chunk.js` 파일이 생긴 것을 볼 수 있다. 이후 다시 성능을 측정했다.

[성능 측정 결과](https://pagespeed.web.dev/analysis/http-43-202-63-201/5z57o4jq8u?form_factor=mobile&category=performance&category=accessibility&category=best-practices&category=seo&hl=ko&utm_source=lh-chrome-ext)

![image](https://github.com/user-attachments/assets/339ed477-853f-4567-beb7-8e64c9a4246b)

**LCP는 1.5초에서 1.8초로 0.3초 증가했고 TBT는 40밀리초에서 260밀리초로 6배 이상 증가했다.** CLS도 소량 증가했다.

![image](https://github.com/user-attachments/assets/0badc880-c845-4180-924a-6fdb2329b00c)

코드 스플리팅 전 TBT 진단 목록

![image](https://github.com/user-attachments/assets/1bac3869-4070-403e-9002-7b9bc26f9a22)

코드 스플리팅 후 TBT 진단 목록

`기본 스레드 작업 최소화하기` 항목이 0.8초 늘었다.

성능이 오히려 저하된 이유를 챗 GPT에게 물어봤다.

- **초기 로드 지연**:
`React.lazy`로 컴포넌트를 로드할 때, 해당 컴포넌트가 실제로 필요할 때까지 로드되지 않습니다. 이는 초기 로드 시간이 줄어들 수 있지만, 로드되는 동안 화면에 아무것도 표시되지 않으면 LCP가 증가할 수 있습니다.
- **네트워크 요청 지연**:
코드 스플리팅된 파일이 로드될 때 추가적인 네트워크 요청이 발생합니다. 이 요청이 느려질 경우, 사용자에게 콘텐츠가 표시되는 시간이 늘어나 LCP가 증가할 수 있습니다.
- **경합 및 차단**:
여러 개의 동적 임포트가 동시에 발생하면 네트워크나 CPU 경합이 발생할 수 있습니다. 이는 주요 스레드를 차단하여 TBT가 증가할 수 있습니다.
- **잘못된 Suspense 사용**:
`Suspense` 컴포넌트를 잘못 사용하면, 로드 중에 사용자에게 로딩 스피너나 플레이스홀더가 적절히 표시되지 않아 사용자 경험이 나빠질 수 있습니다.

메인 페이지에 가자마자 파일 여러 개를 다운받아야 하기 때문인 것으로 추정했다. 그래서 lazy를 일부 페이지에만 적용해보기로 했다.

### 일부만 적용

```jsx
import { lazy, Suspense } from 'react';
import { Route, Routes } from 'react-router-dom';
import { ROUTE } from './config/constants';
import BookingPage from './pages/BookingPage/BookingPage';
import LoginPage from './pages/LoginPage/LoginPage';
import MainPage from './pages/MainPage/MainPage';
import ManagementEditPage from './pages/ManagementEditPage/ManagementEditPage';
import ManagementFormPage from './pages/ManagementFormPage/ManagementFormPage';
import ManagementPage from './pages/ManagementPage/ManagementPage';
import MyPage from './pages/MyPage/MyPage';
import PaymentPage from './pages/PaymentPage/PaymentPage';
import PaymentSuccessPage from './pages/PaymentSuccessPage/PaymentSuccessPage';
import RedirectionPage from './pages/RedirectionPage/RedirectionPage';
import StudycafeBookingPage from './pages/StudycafeBookingPage/StudycafeBookingPage';
import GoogleRedirectionPage from './pages/GoogleRedirectionPage/GoogleRedirectionPage';
import LoadingPage from './pages/LoadingPage/LoadingPage';

const ChattingPage = lazy(() => import('./pages/ChattingPage/ChattingPage'));
const ChattingRoomPage = lazy(
  () => import('./pages/ChattingRoomPage/ChattingRoomPage'),
);

const App: React.FC = () => {
  return (
    <>
      <Suspense fallback={<LoadingPage />}>
        <Routes>
          <Route path={ROUTE.HOME} element={<MainPage />} />
          <Route path={ROUTE.LOGIN} element={<LoginPage />} />
          <Route path={ROUTE.KAKAO_REDIRECT} element={<RedirectionPage />} />
          <Route path={ROUTE.CHATTING} element={<ChattingPage />} />
          <Route path={ROUTE.CHATTING_ROOM} element={<ChattingRoomPage />} />
          <Route path={ROUTE.MYPAGE} element={<MyPage />} />
          <Route path={ROUTE.MANAGEMENT} element={<ManagementPage />} />
          <Route
            path={ROUTE.MANAGEMENT_FORM}
            element={<ManagementFormPage />}
          />
          <Route
            path={ROUTE.MANAGEMENT_EDIT}
            element={<ManagementEditPage />}
          />
          <Route
            path={ROUTE.STUDYCAFE_BOOKING}
            element={<StudycafeBookingPage />}
          />
          <Route path={ROUTE.PAYMENT} element={<PaymentPage />} />
          <Route
            path={ROUTE.PAYMENT_SUCCESS}
            element={<PaymentSuccessPage />}
          />
          <Route path={ROUTE.BOOKING} element={<BookingPage />} />
          <Route
            path={ROUTE.GOOGLE_REDIRECT}
            element={<GoogleRedirectionPage />}
          />
        </Routes>
      </Suspense>
    </>
  );
};

export default App;
```

사용하지 않는 자바스크립트 파일 중 stomp 라이브러리가 있는 것을 보고 채팅과 관련된 컴포넌트들만 lazy를 적용했다. 그 후 다시 성능을 측정했다.

[성능 측정 결과](https://pagespeed.web.dev/analysis/http-43-202-63-201/n64b3f4qsq?form_factor=mobile&category=performance&category=accessibility&category=best-practices&category=seo&hl=ko&utm_source=lh-chrome-ext)

![image](https://github.com/user-attachments/assets/d801b29d-d451-4f66-bda7-d3ccc2565d6a)

![image](https://github.com/user-attachments/assets/34c37d0a-0bd8-42a0-b9ec-491909d197db)

절감 가능치가 58KB에서 42KB로 줄었다.

### MainPage 제외 적용

```tsx
import { lazy, Suspense } from 'react';
import { Route, Routes } from 'react-router-dom';
import { ROUTE } from './config/constants';
import MainPage from './pages/MainPage/MainPage';

import LoadingPage from './pages/LoadingPage/LoadingPage';

const LoginPage = lazy(() => import('./pages/LoginPage/LoginPage'));
const RedirectionPage = lazy(
  () => import('./pages/RedirectionPage/RedirectionPage'),
);
const ChattingPage = lazy(() => import('./pages/ChattingPage/ChattingPage'));
const ChattingRoomPage = lazy(
  () => import('./pages/ChattingRoomPage/ChattingRoomPage'),
);
const MyPage = lazy(() => import('./pages/MyPage/MyPage'));
const ManagementPage = lazy(
  () => import('./pages/ManagementPage/ManagementPage'),
);
const ManagementFormPage = lazy(
  () => import('./pages/ManagementFormPage/ManagementFormPage'),
);
const ManagementEditPage = lazy(
  () => import('./pages/ManagementEditPage/ManagementEditPage'),
);
const StudycafeBookingPage = lazy(
  () => import('./pages/StudycafeBookingPage/StudycafeBookingPage'),
);
const PaymentPage = lazy(() => import('./pages/PaymentPage/PaymentPage'));
const PaymentSuccessPage = lazy(
  () => import('./pages/PaymentSuccessPage/PaymentSuccessPage'),
);
const BookingPage = lazy(() => import('./pages/BookingPage/BookingPage'));
const GoogleRedirectionPage = lazy(
  () => import('./pages/GoogleRedirectionPage/GoogleRedirectionPage'),
);

const App: React.FC = () => {
  return (
    <>
      <Suspense fallback={<LoadingPage />}>
        <Routes>
          <Route path={ROUTE.HOME} element={<MainPage />} />
          <Route path={ROUTE.LOGIN} element={<LoginPage />} />
          <Route path={ROUTE.KAKAO_REDIRECT} element={<RedirectionPage />} />
          <Route path={ROUTE.CHATTING} element={<ChattingPage />} />
          <Route path={ROUTE.CHATTING_ROOM} element={<ChattingRoomPage />} />
          <Route path={ROUTE.MYPAGE} element={<MyPage />} />
          <Route path={ROUTE.MANAGEMENT} element={<ManagementPage />} />
          <Route
            path={ROUTE.MANAGEMENT_FORM}
            element={<ManagementFormPage />}
          />
          <Route
            path={ROUTE.MANAGEMENT_EDIT}
            element={<ManagementEditPage />}
          />
          <Route
            path={ROUTE.STUDYCAFE_BOOKING}
            element={<StudycafeBookingPage />}
          />
          <Route path={ROUTE.PAYMENT} element={<PaymentPage />} />
          <Route
            path={ROUTE.PAYMENT_SUCCESS}
            element={<PaymentSuccessPage />}
          />
          <Route path={ROUTE.BOOKING} element={<BookingPage />} />
          <Route
            path={ROUTE.GOOGLE_REDIRECT}
            element={<GoogleRedirectionPage />}
          />
        </Routes>
      </Suspense>
    </>
  );
};

export default App;
```

메인 페이지를 제외한 나머지 페이지들에 lazy를 적용해보았다.

### 개선 후

[성능 측정 결과](https://pagespeed.web.dev/analysis/http-43-202-63-201/op1ae3rkkp?form_factor=mobile&category=performance&category=accessibility&category=best-practices&category=seo&hl=ko&utm_source=lh-chrome-ext)

![image](https://github.com/user-attachments/assets/fe0ff46a-c5de-40af-b994-0b3602643881)

![image](https://github.com/user-attachments/assets/0de24d2b-a6d1-46f6-9105-9636dc3731d0)

**LCP가 0.2초 줄었다.**

## 4. 차세대 형식을 사용해 이미지 제공하기

![image](https://github.com/user-attachments/assets/6056433c-1711-415e-8873-e4a98e7a06e0)

`WebP 및 AVIF와 같은 이미지 형식은 PNG나 JPEG보다 압축률이 높기 때문에 다운로드가 빠르고 데이터 소비량도 적습니다.`

이미지 형식은 크게 네 가지로 나눌 수 있다.

- PNG : 무손실 압축을 사용한다. 높은 품질의 이미지를 제공하지만 그만큼 큰 용량을 가지고 있다.
- JPEG : 손실 압축을 사용하여 PNG에 비해 용량이 작다.
- WebP : 구글에서 2010년 발표한 것으로 JPEG보다 더 나은 압축과 기능을 제공한다.
- AVIF : AOMedia dptj가 2019년 발표한 것으로 WebP와 요사하게 높은 압축률을 자랑한다.

이 항목에 해당하는 이미지 태그들을 살펴보면 다 테스트를 위해 넣어놓은 이미지들이었다. 그래서 해당 이미지를 삭제해주었다. 만약 브라우저에 따라 파일 형식을 지정하고 싶다면 아래와 같이 `picture` 태그를 이용하여 지정하면 된다.

```html
<picture>
  <source type='image/webp' srcset='test.webp'>
  <source type='image/jpeg' srcset='test.jpg'>
  <img src='test.jpg' alt=''>
</picture>
```

### 개선 후

[성능 측정 결과](https://pagespeed.web.dev/analysis/http-43-202-63-201/2cv7my4ttf?form_factor=mobile&category=performance&category=accessibility&category=best-practices&category=seo&hl=ko&utm_source=lh-chrome-ext)

![image](https://github.com/user-attachments/assets/4d24e1b5-156f-4928-be1a-6c2d77d0f9d4)

`차세대 형식을 사용해 이미지 제공하기` 항목과 `오프스크린 이미지 지연하기` 항목이 사라졌다.

# 참고

- 텍스트 압축
    - [https://velog.io/@jhy979/성능](https://velog.io/@jhy979/%EC%84%B1%EB%8A%A5)
    - https://hyunwoo12.tistory.com/51
    - https://yangbongsoo.tistory.com/4
    - [https://velog.io/@votogether2023/ngnix-gzip-설정하기-번들-사이즈-용량-줄이기](https://velog.io/@votogether2023/ngnix-gzip-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0-%EB%B2%88%EB%93%A4-%EC%82%AC%EC%9D%B4%EC%A6%88-%EC%9A%A9%EB%9F%89-%EC%A4%84%EC%9D%B4%EA%B8%B0)
- 렌더링 차단 리소스 제거
    - https://dongwookit.tistory.com/253
    - [https://velog.io/@jha0402/커머스-사이트-속도-개선-렌더링-차단-리소스-제거](https://velog.io/@jha0402/%EC%BB%A4%EB%A8%B8%EC%8A%A4-%EC%82%AC%EC%9D%B4%ED%8A%B8-%EC%86%8D%EB%8F%84-%EA%B0%9C%EC%84%A0-%EB%A0%8C%EB%8D%94%EB%A7%81-%EC%B0%A8%EB%8B%A8-%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%A0%9C%EA%B1%B0)
    - [https://pusha.tistory.com/entry/워드프레스-렌더링-차단-리소스-제거하기로-웹사이트-속도-향상하기](https://pusha.tistory.com/entry/%EC%9B%8C%EB%93%9C%ED%94%84%EB%A0%88%EC%8A%A4-%EB%A0%8C%EB%8D%94%EB%A7%81-%EC%B0%A8%EB%8B%A8-%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%A0%9C%EA%B1%B0%ED%95%98%EA%B8%B0%EB%A1%9C-%EC%9B%B9%EC%82%AC%EC%9D%B4%ED%8A%B8-%EC%86%8D%EB%8F%84-%ED%96%A5%EC%83%81%ED%95%98%EA%B8%B0)
    - [https://uknew.co/wp-워드프레스-렌더링-차단-리소스-제거-방법-2가지/](https://uknew.co/wp-%EC%9B%8C%EB%93%9C%ED%94%84%EB%A0%88%EC%8A%A4-%EB%A0%8C%EB%8D%94%EB%A7%81-%EC%B0%A8%EB%8B%A8-%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%A0%9C%EA%B1%B0-%EB%B0%A9%EB%B2%95-2%EA%B0%80%EC%A7%80/)
    - [https://rtreasury.tistory.com/entry/랜더링-차단-리소스-제거하기](https://rtreasury.tistory.com/entry/%EB%9E%9C%EB%8D%94%EB%A7%81-%EC%B0%A8%EB%8B%A8-%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%A0%9C%EA%B1%B0%ED%95%98%EA%B8%B0)
- purge
    - https://github.com/Learning-Is-Vital-In-Development/23-12-FrontendPerformanceOptimizationGuide/issues/34
    - https://tailwindcss.com/blog/just-in-time-the-next-generation-of-tailwind-css
    - https://dev.to/dawnind/how-to-setup-tailwind-with-purgecss-and-postcss-3341
    - [https://inpa.tistory.com/entry/🔮-PurgeCSS](https://inpa.tistory.com/entry/%F0%9F%94%AE-PurgeCSS)
    - tree shaking : [https://velog.io/@rladpwl0512/우아한테크코스-미션-성능최적화-2-필요한-것만-요청하기](https://velog.io/@rladpwl0512/%EC%9A%B0%EC%95%84%ED%95%9C%ED%85%8C%ED%81%AC%EC%BD%94%EC%8A%A4-%EB%AF%B8%EC%85%98-%EC%84%B1%EB%8A%A5%EC%B5%9C%EC%A0%81%ED%99%94-2-%ED%95%84%EC%9A%94%ED%95%9C-%EA%B2%83%EB%A7%8C-%EC%9A%94%EC%B2%AD%ED%95%98%EA%B8%B0)
    - 스플리팅에 대한 의견들 : https://www.reddit.com/r/tailwindcss/comments/119xwcf/how_do_you_bundle_tailwind_css/
    - purge : https://v1.tailwindcss.com/docs/controlling-file-size
- 코드 스플리팅
    - https://ko.legacy.reactjs.org/docs/code-splitting.html
    - [https://velog.io/@buddle6091/성능-개선-4.-LightHouse-진단해서-나온-문제점-개선하기](https://velog.io/@buddle6091/%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0-4.-LightHouse-%EC%A7%84%EB%8B%A8%ED%95%B4%EC%84%9C-%EB%82%98%EC%98%A8-%EB%AC%B8%EC%A0%9C%EC%A0%90-%EA%B0%9C%EC%84%A0%ED%95%98%EA%B8%B0)
    - [https://velog.io/@buddle6091/Webpack-본격적인-번들링-Minimize](https://velog.io/@buddle6091/Webpack-%EB%B3%B8%EA%B2%A9%EC%A0%81%EC%9D%B8-%EB%B2%88%EB%93%A4%EB%A7%81-Minimize)
    - [https://velog.io/@adguy/React.lazy-왜-쓰는가](https://velog.io/@adguy/React.lazy-%EC%99%9C-%EC%93%B0%EB%8A%94%EA%B0%80)
- 차세대 형식 이미지
    - https://kk3june.tistory.com/73
    - [https://codingeverybody.kr/html-picture와-source-태그-반응형-이미지-구현하기/](https://codingeverybody.kr/html-picture%EC%99%80-source-%ED%83%9C%EA%B7%B8-%EB%B0%98%EC%9D%91%ED%98%95-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0/)
    - https://www.tcpschool.com/html-tags/picture
- LCP 개선사항
    - https://dev.to/hxxtae/lighthousereul-hwalyonghayeo-lcp-jeomsu-gaeseonhagi-3o3i
    - [https://velog.io/@ywc8851/Web-Vital이란](https://velog.io/@ywc8851/Web-Vital%EC%9D%B4%EB%9E%80)