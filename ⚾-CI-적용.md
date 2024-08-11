# 1. 파일 생성

![image](https://github.com/user-attachments/assets/f0130247-55c8-41b7-86ec-e22dc8e12c3a)

프로젝트 루트 폴더에 있는 `.github/workflows` 에 `ci.yml` 파일을 생성한다.

# 2. 트리거 조건 설정

```yaml
name: CI

on:
  push:
    branches:
      - develop
```

develop 브랜치에 push될 때마다 실행한다.

# 3. checkout action(코드 내려받기)

Git 체크아웃이란 CI 서버로 깃허브 코드를 내려받은 후 특정 브랜치를 전환하는 행위이다. 깃허브에서 체크아웃에 필요한 일련의 과정을 checkout action으로 제공하고 있다. checkout 액션을 사용하면 간편하게 코드 저장소로부터 CI 서버로 코드를 내려받도록 워크플로우를 구성할 수 있다.

## 사용 방법

`uses` 키에 사용하고자 하는 액션의 위치를 `{소유자}/{저장소명}@{참조자}` 의 형태로 명시한다.

Github에서 제공하는 체크아웃 액션의 소유자는 `actions` 이고 저장소 이름은 `checkout` 이며, 현재 포스트 작성 기준 checkout 액션의 최신 버전은 `4.1.7` 이기 때문에 `v4` 이다.

```yaml
name: CI

on:
  push:
    branches:
      - develop

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - run: ls -al
      - run: cat .github/workflows/checkout.yml
```

여기까지 잘 되었는지 확인해보자.

# 4. 수동으로 trigger하기

[해당 문서](https://docs.github.com/ko/actions/using-workflows/manually-running-a-workflow)를 참고하여 수동으로 워크플로우를 실행하고자 했다.

![image](https://github.com/user-attachments/assets/039da579-8857-410e-81d4-dff8340a43a7)

하지만 Actions 페이지에 들어가도 아무것도 없었다. [해당 페이지](https://docs.github.com/ko/actions/using-workflows/events-that-trigger-workflows#workflow_dispatch)를 참고하여 github가 하라는대로 했다. `on` 에 `workflow_dispatch` 를 추가했다. (environment는 삭제했다.)

```yaml
name: CI

on:
  push:
    branches:
      - develop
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

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - run: ls -al
      - run: cat .github/workflows/checkout.yml
```

그리고 다시 가보면

![image](https://github.com/user-attachments/assets/30b6a7b5-eb1d-4e5d-a07c-e4b5ca783a2a)

`This workflow has a workflow_dispatch event trigger` 라는 문구와 함께 Run workflow 버튼이 생긴 것을 볼 수 있다.

![image](https://github.com/user-attachments/assets/aad861fe-7af6-412a-9ece-744db1fe6004)

![image](https://github.com/user-attachments/assets/6aa24684-0996-41a7-b81c-a6e4892690be)

Run workflow 버튼을 눌러 실행해보니 잘 진행되고 있는 것을 확인할 수 있다.

# 5. setup-node action(Node.js 환경 설정)

```yaml
...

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
```

`setup-node` action은 Node.js의 환경을 설정하는 액션이다. `with` 에 사용할 노드 버전을 입력해준다. 배포 환경의 Node.js가 18.19.1 버전이어서 18.19.1로 설정했다.

# 6. 의존성 모듈 설치

```yaml
...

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

      - name: Install dependencies
        run: |
          cd catch-study
          yarn
```

yarn으로 의존성 모듈을 설치해준다.(우리 프로젝트는 catch-study 폴더 안에 `package.json` 이 있으므로 디렉토리를 변경해주는 작업을 먼저 해주었다.)

# 7. ad-m/github-action@master(main branch에 push)

```yaml
...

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

      - name: Install dependencies
        run: |
          cd catch-study
          yarn

      - name: Configure Git # commit을 위한 git config 설정
        run: |
          git config user.name HyunJungJo98
          git config user.email kchwoonn0827@naver.com

      - name: Push to main branch # merge 내용들을 main 브랜치로 최종 push
        if: success()
        uses: ad-m/github-push-action@master
        with:
          branch: main
          github_token: ${{ secrets.GIT_TOKEN }}
```

Configure Git 단계와 Push to main branch 단계를 추가해주었다. commit할 때를 위한 git config 설정을 한다.

`ad-m/github-action@master` action은 Github Actions에서 repository에 push하기 위한 권한을 주는 action이다.

# 8. secrets 설정

`${{ secrets.GIT_TOKEN }}` 은 깃허브 토큰이다. 깃허브 토큰 같이 민감한 정보들은 Secret key를 사용하여 설정할 수 있다.

레포지토리 → Settings → Secrets and variables → Actions → Respository secrets 에서 New repository secret 버튼을 눌러 추가할 수 있다.

![image](https://github.com/user-attachments/assets/d07f0f9c-2fd0-46cb-bded-8d126f14489f)

`GIT_TOKEN` 을 추가해주었다.

# 9. permission 설정

main 브랜치에 push하는 과정에서 다음과 같은 오류가 났다.

![image](https://github.com/user-attachments/assets/f24a61ac-0cfe-4405-8478-d235eef0401f)

```yaml
Run ad-m/github-push-action@master
Push to branch main
remote: Permission to fourix4/Front-End.git denied to github-actions[bot].
fatal: unable to access 'https://github.com/fourix4/Front-End.git/': The requested URL returned error: 403
Error: Invalid exit code: 128
```

[해당 글](https://stackoverflow.com/questions/73687176/permission-denied-to-github-actionsbot-the-requested-url-returned-error-403)을 참고하여 `permission` 을 추가해주었다.

```yaml
name: CI

on:
  push:
    branches:
      - develop
  workflow_dispatch:
    ...

**permissions:
  contents: write**

jobs:
  build:
    runs-on: ubuntu-latest
```

# 최종 코드

```yaml
name: CI

on:
  push:
    branches:
      - develop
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

      - name: Install dependencies
        run: |
          cd catch-study
          yarn

      - name: Configure Git
        run: |
          git config user.name HyunJungJo98
          git config user.email kchwoonn0827@naver.com

      - name: Push to main branch
        if: success()
        uses: ad-m/github-push-action@master
        with:
          branch: main
          github_token: ${{ secrets.GIT_TOKEN }}
```

![image](https://github.com/user-attachments/assets/125fb29f-0817-4f3d-a8c9-6b9305cc9fec)

모든 단계들이 정상적으로 처리되면 초록색 마크가 뜬다.

# 참고

- checkout action : https://www.daleseo.com/github-actions-checkout/
- 전체적인 코드
    - https://koeyhhh.tistory.com/35
    - [https://velog.io/@ljw4536/CICD-git-actions-를-이용하여-메인-브랜치에-자동-push-하기](https://velog.io/@ljw4536/CICD-git-actions-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%98%EC%97%AC-%EB%A9%94%EC%9D%B8-%EB%B8%8C%EB%9E%9C%EC%B9%98%EC%97%90-%EC%9E%90%EB%8F%99-push-%ED%95%98%EA%B8%B0)
- 환경변수 설정
    - [https://velog.io/@marigold1/Github-action-환경변수-설정-해결](https://velog.io/@marigold1/Github-action-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95-%ED%95%B4%EA%B2%B0)
- permission : https://stackoverflow.com/questions/73687176/permission-denied-to-github-actionsbot-the-requested-url-returned-error-403