# 에러 발생 시 무한 요청 문제 발생

## 문제

현재 access token이 만료되면 axios response  interceptor에서 새로운 access token을 받아오도록 처리하고 있다.

```tsx
// src/apis/axios.ts

// 인스턴스 생성
const instance = axios.create({
  baseURL: `${process.env.REACT_APP_SERVER_URL}`,
  headers: {
    withCredentials: true,
  },
});

// 새로운 access token을 받아옴
const refreshAccessToken = async () => {
  try {
    const response = await instance.post<LoginResponseTypes>(
      API_ADDRESS.REISSUANCE_URI,
      {},
      {
        headers: {
          Authorization: `Bearer ${localStorage.getItem(ACCESS_TOKEN)}`,
        },
        withCredentials: true,
      },
    );

    // 새로운 access token을 로컬 스토리지에 저장
    const { accessToken } = response.data.data.result;

    localStorage.setItem(ACCESS_TOKEN, accessToken);

    return accessToken;
  } catch (error) {
    console.log(error);
    return Promise.reject(error);
  }
};

// response가 리턴되기 전에 실행
// response를 받으면 response 그대로 리턴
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

    // 401(STATUS.ACCESS_TOKEN_EXPIRATION_ERROR)번 에러가 발생하면
    // 새로운 access token을 받아온다.
    try {
      const newAccessToken = await refreshAccessToken();

      // 헤더를 재설정한 후
      error.config.headers.Authorization = `Bearer ${newAccessToken}`;

      // 재요청
      return instance(error.config);
    } catch (refreshError) {
      console.log(refreshError);
      return Promise.reject(refreshError);
    }
  },
);

export default instance;

```

하지만 서버쪽 문제로 새로운 access token이 제대로 도착하지 않고, 401번 에러만 계속 응답되었다.

![image](https://github.com/user-attachments/assets/66cb6078-95be-48a9-8d58-78f2a5ef19ec)

## 원인

서버에서 access token이 만료될 때랑 refresh token이 만료될 때 같은 401번 코드로 응답해서 발생한 오류였다.

access token이 만료되면 서버에서는 401번 코드를 응답해준다. 그럼 response interceptor가 `refreshAccessToken()` 함수에서 `API_ADDRESS.REISSUANCE_URI` 주소로 access token을 재발급 받는다. 그런데 만약에 재발급 받는 과정에서 에러를 응답 받는다면, 그 코드도 401번이기 때문에 무한대로 `refreshAccessToken()` 이 호출되는 것이다.

## 해결

access token이 만료되면 401번 코드를, refresh token이 만료되면 403번 코드를 주는 것으로 조정했다.

# 기존 코드의 문제점

에러 코드를 변경했지만, 기존 코드에는 문제점이 그대로 남아있었다. **401번 에러를 제외한 다른 에러들에 대한 처리를 하지 않는다는 점**이다. 에러 코드에 따라서 사용자에게 적절한 알림 문구를 표시해주기 위해 리팩토링을 결정했다.

# 리팩토링 계획

1. response interceptor에서 일관된 형식으로 reject하기
    
    현재는 그냥 `AxiosError` 객체를 reject하기 때문에 다음과 같은 타입으로 reject한다.
    
    ```tsx
    interface ErrorResponseTypes { 
    	code: number;
    	message: string;
    }
    ```
    
2. 응답 받은 데이터의 `code` 가 200번이 아니면 `message` 반환
3. alert창에서 `message` 띄우기

# 리팩토링

## 1. 일관된 에러 반환하기

1. 서버에서 에러 반환 시 어떤 데이터를 전달해주는지 정의해준다.
    
    ```tsx
    // src/types/interfaces.ts
    
    export interface ErrorResponseTypes {
      code: number;
      message: string;
    }
    ```
    
2. 에러 코드를 정의해준다.
    
    ```tsx
    // src/config/api.ts
    
    export const STATUS = {
      SUCCESS: 200,
      REDIRECTION: 300,
      IMAGE_ERROR: 400,
      ACCESS_TOKEN_EXPIRATION_ERROR: 401,
      REFRESH_TOKEN_EXPIRATION_ERROR: 403,
      UNAUTHORIZED_USER_ERROR: 404,
      METHOD_NOT_ALLOWED_ERROR: 405,
      BOOKING_ERROR: 406,
      SERVER_ERROR: 500,
    };
    ```
    
3. 일관된 형식으로 에러를 throw 하는 함수를 만들어준다.
    
    ```tsx
    // src/apis/utils/axios.ts
    
    const onError = (status: number, message: string) => {
      const error = { status, message };
    
      throw error;
    };
    ```
    
4. response interceptor에서 에러 코드에 맞는 처리와 에러를 throw 해준다.
    
    ```tsx
    // src/apis/utils/axios.ts
    
    instance.interceptors.response.use(
      response => response,
      async (error: AxiosError) => {
    	// 제네릭으로 error.response.data의 타입을 명시
        if (axios.isAxiosError<ErrorResponseTypes>(error) && error.response) {
    	  // 서버에서 보낸 에러 코드와 메시지
          const { code, message } = error.response.data;
          // 우리 프로젝트의 경우 서버에서 코드를 string으로 보내주어 number로 바꿔줌
          const status = +code;
    
          // 에러 코드에 따라 에러 처리
          switch (status) {
            case STATUS.IMAGE_ERROR:
              onError(status, message);
              break;
            case STATUS.ACCESS_TOKEN_EXPIRATION_ERROR:
              if (error.config) {
                try {
                  const newAccessToken = await refreshAccessToken();
    
                  error.config.headers.Authorization = `Bearer ${newAccessToken}`;
    
                  return instance(error.config);
                } catch (refreshError) {
                    if (
    	                axios.isAxiosError<ErrorResponseTypes>(refreshError) &&
    	                error.response
    	              ) {
    	                onError(+error.response.data.code, error.response.data.message);
    	              }
    	            }
                }
              }
              break;
            case STATUS.REFRESH_TOKEN_EXPIRATION_ERROR:
              onError(status, message);
              break;
            case STATUS.UNAUTHORIZED_USER_ERROR:
              onError(status, message);
              break;
            case STATUS.METHOD_NOT_ALLOWED_ERROR:
              onError(status, message);
              break;
            case STATUS.BOOKING_ERROR:
              onError(status, message);
              break;
            case STATUS.SERVER_ERROR:
              onError(status, '서버 에러');
              break;
            default:
              onError(status, error.message);
          }
        }
        return Promise.reject(error);
      },
    );
    ```
    
- 전체 코드
    
    ```tsx
    import axios, { AxiosError } from 'axios';
    import { API_ADDRESS, STATUS } from '../../config/api';
    import { ACCESS_TOKEN } from '../../config/constants';
    import { ErrorResponseTypes, LoginResponseTypes } from '../../types/interfaces';
    
    const instance = axios.create({
      baseURL: `${process.env.REACT_APP_SERVER_URL}`,
      headers: {
        withCredentials: true,
      },
    });
    
    const onError = (status: number, message: string) => {
      const error = { status, message };
    
      throw error;
    };
    
    instance.interceptors.request.use(
      config => {
        const accessToken = localStorage.getItem(ACCESS_TOKEN);
    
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
    
    const refreshAccessToken = async () => {
      try {
        const response = await instance.post<LoginResponseTypes>(
          API_ADDRESS.REISSUANCE_URI,
          {},
          {
            headers: {
              Authorization: `Bearer ${localStorage.getItem(ACCESS_TOKEN)}`,
            },
            withCredentials: true,
          },
        );
    
        const { accessToken } = response.data.data.result;
    
        localStorage.setItem(ACCESS_TOKEN, accessToken);
    
        return accessToken;
      } catch (error) {
        console.log(error);
        return Promise.reject(error);
      }
    };
    
    instance.interceptors.response.use(
      response => response,
      async (error: AxiosError) => {
        if (axios.isAxiosError<ErrorResponseTypes>(error) && error.response) {
          const { code, message } = error.response.data;
          const status = +code;
    
          switch (status) {
            case STATUS.IMAGE_ERROR:
              onError(status, message);
              break;
            case STATUS.ACCESS_TOKEN_EXPIRATION_ERROR:
              if (error.config) {
                try {
                  const newAccessToken = await refreshAccessToken();
    
                  error.config.headers.Authorization = `Bearer ${newAccessToken}`;
    
                  return instance(error.config);
                } catch (refreshError) {
                  if (
                    axios.isAxiosError<ErrorResponseTypes>(refreshError) &&
                    error.response
                  ) {
                    onError(+error.response.data.code, error.response.data.message);
                  }
                }
              }
              break;
            case STATUS.REFRESH_TOKEN_EXPIRATION_ERROR:
              onError(status, message);
              break;
            case STATUS.UNAUTHORIZED_USER_ERROR:
              onError(status, message);
              break;
            case STATUS.METHOD_NOT_ALLOWED_ERROR:
              onError(status, message);
              break;
            case STATUS.BOOKING_ERROR:
              onError(status, message);
              break;
            case STATUS.SERVER_ERROR:
              onError(status, '서버 에러');
              break;
            default:
              onError(status, error.message);
          }
        }
        return Promise.reject(error);
      },
    );
    
    export default instance;
    
    ```
    

## 2. 에러를 응답받은 후 데이터 정제해주기

이 프로젝트에서는 데이터를 받아와서 반환만 해주는 `api` 계층과, 이 데이터를 정제해주는 `service` 계층이 있기 때문에 두 부분 모두 수정해주어야 한다.

1. 데이터를 받아오는 부분 수정
    
    ```tsx
    // src/apis/api/booking.ts
    
    export const getCurrentBooking = async () => {
      try {
        const { data } = await instance.get<BookingResponseTypes | ResponseTypes>(
          API_ADDRESS.BOOKING,
        );
    
        return data;
      } catch (error) {
        return { code: STATUS.SERVER_ERROR, message: 'Server Error' };
      }
    };
    ```
    
    이전에는 서버에서 어떤 에러 코드를 반환하는지에 상관 없이 무조건 400번(`STATUS.SERVER_ERROR` 가 400번이었다.) 코드와 `Server Error` 라는 메시지를 반환하게 해놨었다.
    
    ![image](https://github.com/user-attachments/assets/1a3a40a2-cd68-4100-a44b-4a3d0cc5aa75)
    
    하지만 이제 response interceptor에서 일관된 형식으로 에러를 반환하기 때문에 catch문에 있는 `error` 를 출력해보면 위와 같은 객체가 출력된다. 이 에러를 반환하는 것으로 리팩토링 해준다.
    
    ```tsx
    // src/apis/api/booking.ts
    
    export const getCurrentBooking = async () => {
      try {
        const { data } = await instance.get<BookingResponseTypes>(
          API_ADDRESS.BOOKING,
        );
    
        return data;
      } catch (error) {
        const errorObj = error as ErrorResponseTypes;
    
        return errorObj;
      }
    };
    ```
    
    catch문 안의 `error` 는 `error: ErrorResponseTypes` 같이 타입을 지정해줄 수 없기 때문에 `as` 를 이용하여 `ErrorResponseTypes` 로 바꿔준 후 리턴해주었다.
    
2. 데이터를 정제하는 부분 수정
    
    ```tsx
    // src/apis/services/booking.ts
    
    export const getBookingList = (
      rawData: BookingResponseTypes | ResponseTypes,
    ): BookingTypes[] => {
      if (rawData.data) {
        // 데이터를 정제하는 코드
        return [ ... ];
      }
    
      return [];
    };
    ```
    
    이전에는 `ResponseTypes` 로 에러 타입을 대체했다.
    
    ```tsx
    // src/apis/services/booking.ts
    
    export const getBookingList = (
      rawData: BookingResponseTypes | ErrorResponseTypes,
    ): BookingTypes[] => {
      if (rawData.code === STATUS.SUCCESS && 'data' in rawData) {
    	// 데이터를 정제하는 코드
      }
    	
      return [];
    };
    ```
    
    현재는 `ErrorResponseTypes` 로 바꿔주고 `rawData` 의 `code` 가 200번인지와 `data` 가 있는지 확인하여 데이터를 정제해준다.
    
3. 데이터를 정제하는 부분 수정 - 에러 메시지 반환
    
    ```tsx
    // src/apis/services/booking.ts
    
    export const isSuccessCheckout = (rawData: ResponseTypes) => {
      if (rawData.code === STATUS.SUCCESS) {
        return true;
      }
      return false;
    };
    
    export const getCheckoutErrorMessage = (rawData: ErrorResponseTypes) => {
      return rawData.message;
    };
    ```
    
    `isSuccessCheckout` 은 퇴실 처리가 에러 없이 잘 되었는지를 반환하는 함수이다. 여기에 `getCheckoutErrorMessage` 함수를 추가해주었다.
    
    `isSuccessCheckout` 에서 false를 반환했다는 것은 에러가 발생했다는 의미이다. 이 에러를  `getCheckoutErrorMessage` 에 전달하여 에러 메시지를 가져온다.
    

## 3. alert창에 message 띄우기

```tsx
// src/pages/BookingPage/BookingPage.tsx

const checkoutClick = (
  e: React.MouseEvent<HTMLButtonElement, MouseEvent>,
  bookingId: number,
) => {
  e.preventDefault();

  if (window.confirm('퇴실하시겠습니까?')) {
    (async () => {
      const rawData = await patchCheckout(bookingId);

      if (isSuccessCheckout(rawData)) {
        setBookingList(prev =>
          prev.filter(booking => booking.id !== bookingId),
        );
        alert('퇴실되었습니다.');
        return;
      }
      alert('입실 중인 좌석이 존재하지 않습니다.');
    })();
  }
};
```

이전 코드에서는 `isSuccessCheckout` 에서 false를 반환하면 직접 문구를 띄워주었다. 이러면 어떤 에러에 의해 제대로 퇴실이 되지 않은 건지 확인할 수 없다는 단점이 있다.

```tsx
// src/pages/BookingPage/BookingPage.tsx

const checkoutClick = (
  e: React.MouseEvent<HTMLButtonElement, MouseEvent>,
  bookingId: number,
) => {
  e.preventDefault();

  if (window.confirm('퇴실하시겠습니까?')) {
    (async () => {
      const rawData = await patchCheckout(bookingId);

      if (isSuccessCheckout(rawData)) {
        setBookingList(prev =>
          prev.filter(booking => booking.id !== bookingId),
        );
        alert('퇴실되었습니다.');
        return;
      }
      alert(getCancelErrorMessage(rawData)); // 에러 메시지 출력
    })();
  }
};
```

`getCancelErrorMessage` 함수를 사용하여 서버에서 반환한 에러 메시지를 띄워준다.

# 참고

- [https://velog.io/@2wndrhs/Axios-interceptor로-API-응답-에러-핸들링하기](https://velog.io/@2wndrhs/Axios-interceptor%EB%A1%9C-API-%EC%9D%91%EB%8B%B5-%EC%97%90%EB%9F%AC-%ED%95%B8%EB%93%A4%EB%A7%81%ED%95%98%EA%B8%B0)
- [https://velog.io/@bokjunwoo/Axios-인터셉터에서-에러-핸들링하기](https://velog.io/@bokjunwoo/Axios-%EC%9D%B8%ED%84%B0%EC%85%89%ED%84%B0%EC%97%90%EC%84%9C-%EC%97%90%EB%9F%AC-%ED%95%B8%EB%93%A4%EB%A7%81%ED%95%98%EA%B8%B0)
- https://gxxrxn.github.io/axios-error-type-guard/
- https://s0ojin.tistory.com/34
- [https://velog.io/@quack777/TypeScript에서-axios-error-핸들링하기](https://velog.io/@quack777/TypeScript%EC%97%90%EC%84%9C-axios-error-%ED%95%B8%EB%93%A4%EB%A7%81%ED%95%98%EA%B8%B0)
- catch문 안에서의 error 타입
    - https://immigration9.github.io/typescript/2022/01/09/error-typescript.html
    - [https://velog.io/@minh0518/TypeScript-에서-catch-의-error-객체-사용-하기](https://velog.io/@minh0518/TypeScript-%EC%97%90%EC%84%9C-catch-%EC%9D%98-error-%EA%B0%9D%EC%B2%B4-%EC%82%AC%EC%9A%A9-%ED%95%98%EA%B8%B0)
- 유니온 타입 가드
    - [https://seokzin.tistory.com/entry/TypeScript-타입-가드-Type-Guard](https://seokzin.tistory.com/entry/TypeScript-%ED%83%80%EC%9E%85-%EA%B0%80%EB%93%9C-Type-Guard)
    - [https://velog.io/@sxin2949/Typescript-Union-Type을-쓸-때-Type-Guard를-활용하여-단점-극복하기](https://velog.io/@sxin2949/Typescript-Union-Type%EC%9D%84-%EC%93%B8-%EB%95%8C-Type-Guard%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%98%EC%97%AC-%EB%8B%A8%EC%A0%90-%EA%B7%B9%EB%B3%B5%ED%95%98%EA%B8%B0)