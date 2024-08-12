# 문제

`.env.development` 파일과 `.env.production` 파일을 나누어 다음과 같이 스크립트를 설정했다.

```json
// package.json

...
"scripts": {
  "dev": "react-scripts start",
  "prod": "env-cmd -f .env.production react-scripts start",
  "build": "react-scripts build",
  "test": "react-scripts test",
  "eject": "react-scripts eject"
},
...
```

`yarn prod` 를 실행했으나 다음과 같은 메시지가 뜨면서 에러 발생

![image](https://github.com/user-attachments/assets/0c66e8dd-be8b-4c99-ae99-02be3e3b978a)

# 원인

`env-cmd` 가 설치되지 않아서 발생하는 오류였다.

# 해결

`npm i -g env-cmd` 로 전역에 설치해주어 해결했다.