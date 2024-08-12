# 문제점

![image](https://github.com/user-attachments/assets/9af17250-8a4e-47cc-b446-64b551e0feec)

![image](https://github.com/user-attachments/assets/b9b4cb35-4021-4208-b6a9-d5c97020ea1d)

Github Actions로 CI/CD를 구현하였으나, 의존성 패키지를 설치하는데 27.91초가 걸렸다.

![image](https://github.com/user-attachments/assets/bf984bd0-fbd9-4677-91af-afcc7a7c8582)

main 브랜치에 push되면 배포가 실행되는데, 오래 걸릴 때는 1분 20초가 넘게 걸린다.

프로젝트가 커질수록 의존성 모듈을 설치하는 데에만 수분이 소요될 수 있을 것이다. 또, 매번 똑같은 패키지를 설치하는 것은 CI/CD를 느려지게 하고 네트워크 대역폭을 많이 쓰는 등 개발 생산성 저하와 유지보수 비용의 증가로 이어진다.

이를 해결하기 위해 캐시 기능을 사용하려고 한다.

# cache 액션

Github의 actions/cache로 캐시 기능을 사용할 수 있다.

## 사용법

```yaml
- uses: actions/cache@v3
  with:
    path: |
      path/to/dependencies
      some/other/dependencies
    key: ${{ runner.os }}-${{ hashFiles('**/lockfiles') }}
```

`with` 에는 `path` 와 `key` 를 전달하여 캐시 액션에 넘긴다.

이 액션은 `key` 값을 기반으로 캐시를 가져온다. 만약 `key` 에 해당하는 캐시가 있으면 `path` 에 지정된 경로에 데이터를 복원한다. `key` 에 해당하는 캐시가 없으면 해당 작업이 성공적으로 끝날 경우 자동으로 새로운 캐시를 생성한다.

7일 이상 액세스하지 않으면 캐시를 삭제하며, 캐시 수는 제한이 없지만 캐시의 총량은 10GB로 제한된다.

## cache-hit

```yaml
- name: Install Dependencies
  if: steps.node-cache.outputs.cache-hit != 'true'
  run: npm install
```

`cache-hit` 을 통해 의존성 모듈을 설치하는 step에 캐시의 존재 여부를 확인할 수 있다.

`key` 에 맞는 캐시가 존재하는 경우 `cache hit` 이라고 하며, `cache-hit` 은 true가 된다. 반대로 캐시가 존재하지 않는 경우 `cache miss` 라고 하며 해당 작업이 성공적으로 끝날 경우 새로운 캐시를 생성한다.

## restore-keys

```yaml
restore-keys: |
  npm-feature-${{ hashFiles('package-lock.json') }}
  npm-feature-
  npm-
```

`cache miss` 가 발생한 경우 `restoroe-keys` 를 대안키로 사용하여 재탐색한다. `restore-keys` 에는 `key` 가 일치하지 않을 경우를 대비하여 여러 key를 지정할 수 있다. 작성된 순서대로 탐색한다.

# 프로젝트에 적용하기

프로젝트에서는 yarn을 사용한다. 먼제 yarn의 캐시 디렉토리 경로를 가져와보자.

```yaml
- name: Get yarn cache directory path
  id: yarn-cache-dir-path
  run: echo "dir=$(yarn cache dir)" >> $GITHUB_OUTPUT
```

클래식 yarn의 캐시 디렉토리를 가져와서 github output에 저장한다.

<aside>
💡 yarn의 캐시 디렉토리는 yarn 버전에 따라 명령어가 달라진다. 클래식 yarn을 사용한다면 위와 같이 설정하고, yarn berry를 사용한다면 `run: echo "dir=$(yarn config get cacheFolder)" >> $GITHUB_OUTPUT` 다음과 같이 설정한다.

</aside>

```yaml
- uses: actions/cache@v4
  id: yarn-cache # use this to check for `cache-hit` (`steps.yarn-cache.outputs.cache-hit != 'true'`)
  with:
    path: ${{ steps.yarn-cache-dir-path.outputs.dir }}
    key: ${{ runner.os }}-yarn-${{ hashFiles('**/yarn.lock') }}
    restore-keys: |
      ${{ runner.os }}-yarn-
```

yarn 캐시  디렉토리를 `path` 에 설정해주고 `yarn.lock` 파일을 찾아 `key` 로 설정해준다.

전체 코드는 아래와 같다.

```yaml
name: CD

on:
  push:
    branches:
      - main
  workflow_dispatch:
    inputs:
      logLevel:
        description: 'Log level'
        required: true
        default: 'warning'
        type: choice
        options:
          - info
          - warning
          - debug
      tags:
        description: 'Test scenario tags'
        required: false
        type: boolean

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Use Node.js 18.19.1
        uses: actions/setup-node@v4
        with:
          node-version: '18.19.1'

      - name: Generate Environment Variables File for Production
        run: |

          cd catch-study
          touch .env.production
          echo REACT_APP_SERVER_URL=${{ secrets.REACT_APP_SERVER_URL }}\ >> .env.production
      
      - name: Get yarn cache directory path
        id: yarn-cache-dir-path
        run: echo "dir=$(yarn cache dir)" >> $GITHUB_OUTPUT

      - name : cache 적용
        uses: actions/cache@v4
        id: yarn-cache # use this to check for `cache-hit` (`steps.yarn-cache.outputs.cache-hit != 'true'`)
        with:
          path: ${{ steps.yarn-cache-dir-path.outputs.dir }}
          key: ${{ runner.os }}-yarn-${{ hashFiles('**/yarn.lock') }}
          restore-keys: |
            ${{ runner.os }}-yarn-

      - name: Install dependencies
        run: |
          cd catch-study
          yarn

      - name: React Build
        run: |
          cd catch-study
          yarn build-CI

      - name: zip create
        run: zip -qq -r ./catch-study-build.zip . -x "node_modules/*"

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      - name: Upload to S3
        run: aws s3 cp --region ap-northeast-2 ./catch-study-build.zip s3://${{ secrets.S3_BUCKET_NAME }}/catch-study-build.zip

      - name: Code Deploy
        run: aws deploy create-deployment
          --application-name ${{ secrets.CODE_DEPLOY_APPLICATION_NAME }}
          --deployment-config-name CodeDeployDefault.AllAtOnce
          --deployment-group-name ${{ secrets.CODE_DEPLOY_DEPLOYMENT_GROUP_NAME }}
          --s3-location bucket=${{ secrets.S3_BUCKET_NAME }},bundleType=zip,key=catch-study-build.zip
```
`Get yarn cache directory path`, `cache 적용` 부분이 추가되었다.

# 결과

![image](https://github.com/user-attachments/assets/d9d38572-3d86-428a-9d82-c63d05ea3a49)

![image](https://github.com/user-attachments/assets/e89457f4-5d9a-4dd2-b634-ecf7baec8f0b)

의존성 설치에 걸리는 시간이 약 2.2배 이상 줄었다.

# 참고

- https://thearchivelog.dev/article/caching-dependencies-to-speed-up-workflows/
- https://www.daleseo.com/github-actions-cache/
- [https://jinminkim-50502.medium.com/yarn-캐싱으로-github-actions에서-ci-cd-최적화-하기-a1b2186dcd82](https://jinminkim-50502.medium.com/yarn-%EC%BA%90%EC%8B%B1%EC%9C%BC%EB%A1%9C-github-actions%EC%97%90%EC%84%9C-ci-cd-%EC%B5%9C%EC%A0%81%ED%99%94-%ED%95%98%EA%B8%B0-a1b2186dcd82)
- https://sundries-in-myidea.tistory.com/105
- https://roseline.oopy.io/dev/github-action-cahce
- https://oozou.com/blog/ci-cd-tips-improve-your-ci-cd-with-cache-github-version-209