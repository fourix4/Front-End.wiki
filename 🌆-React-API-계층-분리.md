# API 레이어를 분리하고자 하는 이유

```tsx

const postLogin = async() => {
	try {
	  const response = await axios({
	    url: `${SERVER_URL}/api/auth`,
	    post,
	    withCredentials: true,
	    { code: '' }
	  });
	
	  return response.data;
	} catch (error) {
	  return { ok: false };
	}
}
```

기존에 내가 작성해왔던 코드이다. 이렇게 일일이 작성하면 `url` 이나 `withCredentials` , `headers` 등의 옵션을 중복해서 작성해야 한다.

이런 코드는 요청 횟수가 늘어날수록 가독성을 해치고 관리하기가 쉽지 않다. 그래서 재사용성과 유지보수, 코드 가독성을 위해 API 레이어를 따로 두기로 결정했다.

# 폴더 구조

```
└─ src
   ├─ apis
   │  ├─ api
   │  │  └─ users.ts
   │  ├─ services
   │  │  └─ users.ts
   │  └─ utils
   │     └─ axios.ts
```

- `api` : api를 요청하고 응답만 받는다.
- `services` : 응답으로 받은 데이터를 정제한다.
- `utils` : axios 인스턴스를 생성하고 공통 함수를 작성한다.

# utils 폴더

## axios.ts

```tsx
// apis/utils/axios.ts

import axios from 'axios';
import { SERVER_URL } from '../../config/constants';

const instance = axios.create({
  baseURL: `${SERVER_URL}/api/`,
  headers: {
    withCredentials: true,
  },
});

export default instance;
```

baseURL과 header를 공통적으로 사용하기 위해 axios 인스턴스를 생성한다.

## interceptor 처리

요청하기 전과 응답이 return 되기 전에 수행할 작업을 설정할 수 있다. 헤더의 중복 설정을 방지해주고 공통된 error 처리를 할 수 있다.

### request interceptor 처리

```tsx
// apis/utils/axios.ts

...

instance.interceptors.request.use(
  config => {
    // access token을 설정하는 코드
    const accessToken = localStorage.getItem(ACCESS_TOKEN);

    if (accessToken && config.headers) {
      config.headers.Authorization = `Bearer ${accessToken}`;
    }

    return config;
  },
  error => {
    // 에러 처리
  },
);
```

요청을 보내기 전에 가로채서 작업을 수행할 수 있다. 헤더에 accessToken을 넣는 등의 작업을 수행할 수 있다.

### response interceptor 처리

```tsx
// apis/utils/axios.ts

...

instance.interceptors.response.use(
  response => response,
  async (error: AxiosError) => {
    if (
      !error.config ||
      !error.response ||
      error.response.status !== STATUS.ACCESS_TOKEN_EXPIRATION_ERROR
    ) {
      return Promise.reject(error);
    }

    // 새로운 access token을 요청하는 코드
    try {
      const newAccessToken = await refreshAccessToken();

      error.config.headers.Authorization = `Bearer ${newAccessToken}`;

      // 기존 요청에 header를 바꾸어 재요청
      return instance(error.config);
    } catch (refreshError) {
      // 에러 처리
    }
  },
);
```

응답이 return되기 전(`.then()` 전)에 가로채서 작업을 수행할 수 있다. 만료된 access-token을 갱신하는 등의 작업을 수행할 수 있다.

# api 폴더

용도에 맞게 파일 이름을 분리해준다.

```tsx
// apis/api/user.ts

import { ResponseTypes } from '../../types/interfaces';
import instance from '../utils/axios';

const postLogin = async (authCode: string) => {
  try {
    const { data } = await instance.post<ResponseTypes>('/users/login/kakao', {
      code: authCode,
    });

    return data;
  } catch (error) {
    throw error;
  }
};

export default postLogin;
```

utils에서 정의한 `instance` 를 이용하여 post요청을 보내고 있다. 요청과 응답만 이루어진다.

# services 폴더

```tsx
import { STATUS } from '../../config/api';
import { ACCESS_TOKEN } from '../../config/constants';
import { LoginResponseTypes, ResponseTypes } from '../../types/interfaces';

const isSuccessLogin = (rawPost: LoginResponseTypes | ResponseTypes) => {
  if (rawPost.code >= STATUS.SUCCESS && rawPost.code < STATUS.REDIRECTION) {
    localStorage.setItem(ACCESS_TOKEN, `${rawPost.data!.accessToken}`);
    return true;
  }

  return false;
};
```

api 폴더에서 받아온 데이터를 정제해준다.

# 활용

```tsx
...

useEffect(() => {
	...
  (async () => {
    const rawData = await postLogin(code);

    if (!isSuccessLogin(rawData)) {
      alert('로그인 실패');
    }
  })();

  navigate('/');
}, []);
```

응답만 받아온 `postLogin` 의 결과물을 `isSuccessLogin` 함수로 정제시켜 로그인이 성공적으로 실행되었는지 여부를 확인한다.

# 참고

https://ghost4551.tistory.com/163

[https://velog.io/@singsoong/Refactor-React-API-계층-분리](https://velog.io/@singsoong/Refactor-React-API-%EA%B3%84%EC%B8%B5-%EB%B6%84%EB%A6%AC)

[https://velog.io/@gene028/React-axios-인스턴스-그리고-모듈화](https://velog.io/@gene028/React-axios-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EA%B7%B8%EB%A6%AC%EA%B3%A0-%EB%AA%A8%EB%93%88%ED%99%94)

[https://velog.io/@xmun74/axios-interceptors-사용하기](https://velog.io/@xmun74/axios-interceptors-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)