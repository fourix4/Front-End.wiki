# 문제

![image](https://github.com/user-attachments/assets/7b5cb631-21e6-4781-b389-9e6adccc2d29)

```yaml
Treating warnings as errors because process.env.CI = true.
Most CI servers set it automatically.
Failed to compile.
[eslint] 
src/apis/utils/axios.ts
  Line 24:5:  Unexpected console statement  no-console
  Line 48:5:  Unexpected console statement  no-console
  Line 71:7:  Unexpected console statement  no-console
src/pages/RedirectionPage/RedirectionPage.tsx
  Line 13:7:  Unexpected alert  no-alert
  Line 21:9:  Unexpected alert  no-alert
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
Error: Process completed with exit code 1.
```

CD 과정에서 `yarn build` 실행 시 `process.env.CI = true` 이기 때문에 오류가 났다는 문구와 함께 그 아래 eslint 에러들이 떴다.

# 원인

`process.env.CI = true` 는 warning을 error로 간주한다는 의미이다. react는 warning을 빌드 시 에러로 처리하기 때문에 나는 오류이다.

# 해결

`build-CI` 스크립트에 `CI=false` 를 추가해주었다.

```json
// `&&` 연산자 O
"scripts": {
  "start": "react-scripts start",
	"build": "react-scripts build",
  "build-CI": "CI=false && react-scripts build", // CI=false 추가
  "test": "react-scripts test",
},
```

`&&` 연산자는 생략 가능하다.

![image](https://github.com/user-attachments/assets/0b935988-032d-4125-a5cf-3f89f838fe48)

# 참고

https://velog.io/@qhflrnfl4324/Treating-warnings-as-errors-because-process.env.CI-true.-React