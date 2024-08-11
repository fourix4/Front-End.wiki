# 인증과 인가의 개념

## 인증(Authentication)

- 유저가 누구인지 확인하는 절차이다.
- JWT 방식에서는 로그인을 해서 저장소로부터 토큰을 받아오는 과정이다.

## 인가(Authorization)

- 유저에 대한 권한을 허락하는 것이다.
- JWT 방식에서는 토큰을 보내서 정보를 받아오는 과정이다.

# JWT 토큰

## 등장 배경

전통적인 ‘세션 인증 방식’의 경우 세션 정보를 서버에 저장하기 때문에 서버와 클라이언트 간의 통신 횟수가 많아지고 서버의 과부하를 불러일으킬 수 있다. 이를 해결하기 위해 JWT 토큰이 나오게 되었다.

## 동작 방식

JWT 토큰은 유저 정보를 담은 객체를 문자열로 만들어 암호화한 후 암호화된 키(accessToken)를 브라우저에 준다.

받아온 AccessToken은 브라우저 저장소에 저장해두었다가 유저의 정보가 필요한 API를 사용할 때 보내주면 해당 키를 백엔드에서 복호화하여 사용자를 식별한 후 접근이 가능하도록 한다.

JWT는 클라이언트 측에서 관리하게 되므로 서버 부하가 줄어든다.

## 암호화 방식과 보안

JWT는 양방향 암호화이다. 즉, 복호화가 되는 암호화를 사용한다. 따라서 토큰을 해킹당하면 정보를 열람할 수 있기 때문에 중요한 데이터는 JWT 토큰에 넣으면 안 된다.

<aside>
💡 단방향 암호화 : 암호화는 되지만 복호화는 안 된다.(민감한 정보를 저장할 때 사용)
양방향 암호화 : JWT 토큰처럼 복호화가 되는 암호화이다.

</aside>

## JWT 토큰의 구성

1. header : 토큰의 타입, 암호화 시 사용한 알고리즘 정보
2. payload : 토큰 발행 정보(누구인지, 언제 발행되었는지, 언제 만료될 것인지)
3. signature : 토큰 비밀번호

JWT 토큰에는 발급 받아온 서버에서 정상적으로 발급을 받았다는 증명을 하는 signature를 갖고 있기 때문에 DB를 열어볼 필요가 없다.

# 토큰을 응답 받는 방법

JWT는 HTTP 헤더로 주고받는다. 처음으로 JWT가 제안된 RFC7519 문서에서 Authorization Header를 통해 encrypted jwt를 주고 받도록 protocol로서 규정했기 때문이다. 동작의 이상은 없지만 ‘약속’이다.

## 1. headers에 담아서 보내기

```tsx
// apis/api/user.ts

import { ResponseTypes } from '../../types/interfaces';
import instance from '../utils/axios';

const postLogin = async (authCode: string) => {
  try {
    const { data, headers } = await instance.post<ResponseTypes>(
      '/users/login/kakao',
      {
        code: authCode,
      },
    );

    // 헤더로 보내진 access-token과 refresh-token을
    // localStorage에 저장한다.
    localStorage.setItem('accessToken', headers['access-token']);
    localStorage.setItem('accessToken', headers['refresh-token']);

    return data;
  } catch (error) {
    return { code: 400, message: 'Server Error' };
  }
};

export default postLogin;
```

`headers` 에 담긴 `access-token` 과 `refresh-token` 을 받아서 localStorage에 저장한다.

```tsx
// apis/utils/axios.ts

axios.interceptors.request.use(config => {
  config.headers['access-token'] = localStorage.getItem('accessToken');
  config.headers['refresh-token'] = localStorage.getItem('refreshToken');
  return config;
});
```

interceptor를 사용하여 요청을 보낼 때 `headers` 에 서버에서 받은 `access-token` 과 `refresh-token` 을 넣어준다.

## 2. cookie에 담아서 보내기

서버에서 Response Headers 중 하나인 `Set-Cookie` 헤더에 다음과 같은 형식으로 쿠키를 담아 보낸다.

```
Set-Cookie: token
```

브라우저에서 자동으로 쿠키를 들고 오기 때문에 프론트에서는 딱히 아무 것도 하지 않아도 된다.

## 문제점

우리 프로젝트에서도 원래 `Set-Cookie` 헤더에 담아 토큰을 보내려 했지만 문제가 생겼다. **프론트에서는 `Set-Cookie` 헤더에 접근할 수 없기 때문에 현재 유저가 로그인이 되어있는 상태인지 확인할 방법이 없다**는 것이다. 그래서 보통 어떻게 로그인 여부를 확인하는지 찾아보았다.

# 로그인을 확인하는 방법

## 1. 로그인

```tsx
// apis/api/user.ts

const postLogin = async (authCode: string) => {
  try {
    const { data } = await instance.post<LoginResponseTypes>(
      '/users/login/kakao',
      {
        code: authCode,
      },
    );

    return data;
  } catch (error) {
    return { code: 400, message: 'Server Error' };
  }
};
```

`instance` 는 axios 인스턴스이다. 프론트엔드에서 body에 필요한 정보를 담아 백엔드로 보내면 백엔드는 데이터베이스에서 사용자 정보를 확인한다.

그 후 access token과 refresh token을 발급해준다. refresh token은 만료된 access token을 재발급 하는 데에 사용한다.

이때 **refresh token은 httpOnly를 설정한 쿠키(`Set-Cookie` 헤더)로, access token은 body에 담는다.** httpOnly 속성을 설정하면 XSS나 CSRF 공격에 어느정도 대응할 수 있기 때문이다. 또, access token의 경우 만료기간이 굉장히 짧은 편인데, 갱신하는 작업이 복잡해질 수 있고 access token 자체의 길이도 짧지 않은 편이기에 일반적으로는 쿠키보다 body에 담는다고 한다.

## 2. access token 저장과 헤더 설정

axios interceptor를 사용하여 access token을 저장하고 헤더에 설정해보자.

```tsx
// apis/utils/axios.ts

...

instance.interceptors.request.use(
  config => {
    const accessToken = localStorage.getItem('accessToken');

    if (accessToken && config.headers) {
      config.headers.Authorization = `Bearer ${accessToken}`;
    }

    return config;
  },
  error => {
    console.log(error);
    return Promise.reject(error);
  },
);
```

`Authorization` 헤더에 로컬스토리지에 저장한 access token을 설정한다.

```tsx
// apis/utils/axios.ts

...

// access token 재발급을 요청하는 함수
const refreshAccessToken = async () => {
  try {
    const response = await instance.post<LoginResponseTypes>(
      '/users/reissuance',
      {},
      {
        headers: {
          Authorization: `Bearer ${localStorage.getItem('accessToken')}`,
        },
        withCredentials: true,
      },
    );

    const { accessToken } = response.data.data;

    localStorage.setItem('accessToken', accessToken);

    return accessToken;
  } catch (error) {
    console.log(error);
    return Promise.reject(error);
  }
};

// access token을 재발급 받아 헤더를 재설정하고 재요청
instance.interceptors.response.use(
  response => response,
  async (error: AxiosError) => {
    if (!error.config || !error.response || error.response.status !== 401) {
      return Promise.reject(error);
    }

    try {
      const newAccessToken = await refreshAccessToken();

      error.config.headers.Authorization = `Bearer ${newAccessToken}`;

      return instance(error.config);
    } catch (refreshError) {
      console.log(refreshError);
      return Promise.reject(refreshError);
    }
  },
);
```

1. 백엔드 분과 상의하여 access token이 만료되었을 때 401번 코드를 전달해주기로 했다.
2. 401번 코드를 받았을 때 `refreshAccessToken` 함수를 이용해 새로운 access token을 발급 받는다.
3. 새로 발급 받은 access token을 기존 요청 헤더(`error.config.headers`)에 추가한다.
4. `instance(error.config)` 로 실패한 요청을 다시 시도한다.

# 참고

- 세션 방식과 JWT 방식 : [https://velog.io/@chhw130/로그인방식에-대한-고찰session-ID-Token방식](https://velog.io/@chhw130/%EB%A1%9C%EA%B7%B8%EC%9D%B8%EB%B0%A9%EC%8B%9D%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EC%B0%B0session-ID-Token%EB%B0%A9%EC%8B%9D)
- 헤더에 담아서 보내기 : https://khys.tistory.com/56
- 백엔드 코드, sameSite, witCredentials 옵션 설정
    - https://gamhongshi.tistory.com/28
    - https://yeongchan1228.tistory.com/140
    - https://be-student.tistory.com/72
    - [https://velog.io/@hana0627/JWT-토큰을-안전하게-사용하자-2-CORS문제-해결하기](https://velog.io/@hana0627/JWT-%ED%86%A0%ED%81%B0%EC%9D%84-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EC%82%AC%EC%9A%A9%ED%95%98%EC%9E%90-2-CORS%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0)
- 쿠키와 헤더 방식의 차이
    - https://hoime.tistory.com/94
    - [https://velog.io/@yes_jihyeon/Project-JWT관련-코드-정리](https://velog.io/@yes_jihyeon/Project-JWT%EA%B4%80%EB%A0%A8-%EC%BD%94%EB%93%9C-%EC%A0%95%EB%A6%AC)
    - https://jusths.tistory.com/350
    - [https://knight76.tistory.com/entry/cookie-공부-superagent](https://knight76.tistory.com/entry/cookie-%EA%B3%B5%EB%B6%80-superagent)
- 로그인 확인 방법
    - 보안에 신경쓰기 : [https://velog.io/@yaytomato/프론트에서-안전하게-로그인-처리하기](https://velog.io/@yaytomato/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%90%EC%84%9C-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0)
    - https://happppi.tistory.com/47
    - https://blog.naver.com/dlaxodud2388/223176497318
    - https://github.com/dladncks1217/JWT_TokenAuth_Example/tree/main/frontend/src/api
- JWT를 헤더에 저장하는 이유 : [https://hohodu.tistory.com/entry/JWT-JWT는-어디에-저장할까](https://hohodu.tistory.com/entry/JWT-JWT%EB%8A%94-%EC%96%B4%EB%94%94%EC%97%90-%EC%A0%80%EC%9E%A5%ED%95%A0%EA%B9%8C)