# 적용 순서

1. main 브랜치에 push되면 **Github Actions를 통해** build
2. **Github Actions를 통해** build된 코드를 S3에 업로드
3. **Code Deploy를 통해** S3에 업로드된 코드를 EC2에 배포

왜 굳이 S3를 거쳐서 EC2에 코드를 올려야 하는가? → Github Actions에서 EC에 바로 접근할 수 없다고 한다.

# 사전 설정

## IAM 권한 추가

![image](https://github.com/user-attachments/assets/d0565cbe-c957-4cec-b7c3-d6bfe31d16c7)

역할 선택

![image](https://github.com/user-attachments/assets/d0565cbe-c957-4cec-b7c3-d6bfe31d16c7)

역할 생성 버튼 클릭

![image](https://github.com/user-attachments/assets/ee943588-a5cb-45e7-8ee1-6cde126e9308)
AWS 서비스, EC2 선택 후 다음 버튼 클릭

![image](https://github.com/user-attachments/assets/5eee7089-4db5-43f6-8127-141077a7917d)

권한 정책 중 `AWSCodeDeployFullAccess` 를 검색하여 선택

![image](https://github.com/user-attachments/assets/c70bef8b-2ab1-4cd7-afc1-2948de28aa2a)

`AmazonS3FullAccess` 를 검색하여 선택 후 다음 버튼 클릭

![image](https://github.com/user-attachments/assets/b362bf84-6ad3-4e7a-8580-5a6601a55edb)

이름 입력 후 역할 생성 버튼 클릭

![image](https://github.com/user-attachments/assets/980bcc60-3a4a-47a0-9ae4-dcb148198783)

EC2 대시보드에 가서 인스턴스 우클릭 → 보안 → IAM 역할 수정

![image](https://github.com/user-attachments/assets/33e2ec65-9f4f-4fe5-9ff8-15613c534441)

아까 생성한 역할 선택 후 IAM 역할 업데이트 버튼 클릭

## S3 Bucket 생성

![image](https://github.com/user-attachments/assets/227a77f3-4378-491d-a26b-7147a33a83d5)

S3 대시보드에 가서 버킷 만들기 버튼 클릭

![image](https://github.com/user-attachments/assets/748c577d-6f54-4a6e-97a8-31adaf8e37b3)

![image](https://github.com/user-attachments/assets/a4293946-3414-4f68-ac02-bd92078fb36d)

![image](https://github.com/user-attachments/assets/daabd346-e9b7-437f-bb02-cd2361eef87d)

![image](https://github.com/user-attachments/assets/067d1b81-ca95-4ee0-b3dc-5c79b54696d6)

이름을 입력하고 위와 같이 설정한 후 버킷 만들기 버튼 클릭

## CodeDeploy

![image](https://github.com/user-attachments/assets/c33cd59d-91c9-4ec2-8860-5769af72c2db)

IAM 대시보드에 와서 역할 생성 버튼 클릭

![image](https://github.com/user-attachments/assets/644da9a9-8963-4830-bf9c-7ddda2a1efb1)

![image](https://github.com/user-attachments/assets/14772172-c10a-48ef-9bbe-d0a507509537)

CodeDeploy 선택 후 다음 버튼 클릭

![image](https://github.com/user-attachments/assets/0a1aa8c9-0b0c-470f-ba0b-6ecda19054c6)

다음 버튼 클릭

![image](https://github.com/user-attachments/assets/02279af1-4a21-4645-b02c-4cec61a3d8a4)

이름 입력 후 역할 생성 버튼 클릭

## CodeDeploy 어플리케이션 생성

![image](https://github.com/user-attachments/assets/4e0b3f76-4bea-47c5-b278-ffd5ec3c890d)

CodeDeploy 대시보드에 가서 애플리케이션 생성 버튼 클릭

![image](https://github.com/user-attachments/assets/ee455ff2-ee00-48c0-a05a-1b9e46f0801b)

이름과 플랫폼 선택한 후 애플리케이션 생성 버튼 클릭

![image](https://github.com/user-attachments/assets/a9ab0f6d-9fd2-4ee6-8881-c25f6085f28e)

배포 → 애플리케이션에서 방금 생성한 어플리케이션 클릭

![image](https://github.com/user-attachments/assets/8ed49cb4-1b6e-487c-bc03-e717a43953c1)

배포 그룹 생성 버튼 클릭

![image](https://github.com/user-attachments/assets/a8d16504-d76e-4900-bfbe-32a5c73d28c6)

배포 그룹 이름 입력, 서비스 역할 입력

![image](https://github.com/user-attachments/assets/e121f636-e4bd-4b5b-ae68-5a20cc085121)

배포 유형과 환경 구성을 위와 같이 설정

![image](https://github.com/user-attachments/assets/101d4004-84bf-4ba8-bbe3-fb8b4c54eac3)

![image](https://github.com/user-attachments/assets/c5c51ecb-fa70-478c-a1ea-f8f1ee9f1d15)
로드 밸런서 체크 해제 후 배포 그룹 생성 버튼 클릭

## IAM 사용자 추가

github actions가 S3에 접근하여 파일을 업로드할 수 있도록 사용자를 추가한다.

![image](https://github.com/user-attachments/assets/e913fdb6-ff0d-4bf0-b332-e5408061d19e)

IAM 대시보드에 가서 사용자 → 사용자 생성 버튼 클릭

![image](https://github.com/user-attachments/assets/13ecf824-56bb-45b9-a004-cb476db07bd0)

이름 입력 후 다음 버튼 클릭

![image](https://github.com/user-attachments/assets/515f7d96-4200-46f7-af11-a07f7f0453ae)

![image](https://github.com/user-attachments/assets/083f5b98-101e-44ee-806b-9e2aed72a1a0)

권한 옵션과 권한 정책(2개)을 위와 같이 설정 후 다음 버튼 클릭

![image](https://github.com/user-attachments/assets/c7dfdee0-831e-4a8e-82a7-d52f6e40ee2e)

사용자 생성 버튼 클릭

## Access key 발급

![image](https://github.com/user-attachments/assets/2dc10cca-59c3-4df4-910d-63505b3ec201)

방금 만든 IAM 사용자 클릭

![image](https://github.com/user-attachments/assets/cfbcddb6-1af1-41a8-a825-3e9672ad113b)

액세스 키 만들기 클릭

![image](https://github.com/user-attachments/assets/c6be1a39-a7df-4686-b0d0-a27628cf3dca)

![image](https://github.com/user-attachments/assets/a6b9edcf-e794-4e3b-885a-209202fb6bf3)

CLI 선택, 체크박스 선택 후 다음 버튼 클릭

![image](https://github.com/user-attachments/assets/72ae97e3-1971-414d-b607-dea62da85b0c)

설명을 적고 액세스 키 만들기 버튼 클릭

![image](https://github.com/user-attachments/assets/ae46f2f1-e8a4-4c1e-b857-67a0e082a4b2)

액세스 키와 비밀 액세스 키가 생성되었다.

## github action secrets 등록

레포지토리 → Settings → Secrets and variables → Repository secrets에 가서 `AWS_ACCESS_KEY_ID` 와 `AWS_SECRET_ACCESS_KEY` 생성

![image](https://github.com/user-attachments/assets/8483a5f8-91f1-4047-8916-4b67cf6134b4)

# yml 파일 생성

yml 파일은 두 개를 생성해야 한다.

1. `cd.yml` : 깃헙 코드를 S3로 올리는 명령어를 작성한다.
2. `appspec.yml` : S3에 올린 내용을 CodeDeploy를 통해 EC2로 업로드하는 명령어를 작성한다.

![image](https://github.com/user-attachments/assets/c0cf0c76-6ca4-4db1-9312-48f75498a6e9)

필요한 환경 변수를 설정한다.

## cd.yml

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
      # github 코드 내려받기
      - name: Checkout code
        uses: actions/checkout@v4
        
      # Node.js 환경 설정  
      - name: Use Node.js 18.19.1
        uses: actions/setup-node@v4
        with:
          node-version: '18.19.1'

      # 빌드하기 위한 환경 변수 설정
      - name : Generate Environment Variables File for Production
        run : |
          cd catch-study
          touch .env.production
          echo REACT_APP_SERVER_URL=${{ secrets.REACT_APP_SERVER_URL }}\ >> .env.production

      # 의존성 설치
      - name: Install dependencies
        run: |
          cd catch-study
          yarn

      # 빌드
      - name: React Build
        run: |
          cd catch-study
          yarn build

      # 압축 파일 생성
      - name: zip create
        run: zip -qq -r ./catch-study-build.zip . -x "node_modules/*"

      # Github Actions에서 AWS 권한 자격을 얻어오는 단계
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      # 압축된 파일을 S3에 업로드
      - name: Upload to S3
        run: aws s3 cp --region ap-northeast-2 ./catch-study-build.zip s3://${{ secrets.S3_BUCKET_NAME }}/catch-study-build.zip

      # S3에 업로드된 빌드 파일을 이용해 CodeDeploy가 정의된 동작을 하도록 트리거
      - name: Code Deploy
        run: aws deploy create-deployment
          --application-name ${{ secrets.CODE_DEPLOY_APPLICATION_NAME }}
          --deployment-config-name CodeDeployDefault.AllAtOnce
          --deployment-group-name ${{ secrets.CODE_DEPLOY_DEPLOYMENT_GROUP_NAME }}
          --s3-location bucket=${{ secrets.S3_BUCKET_NAME }},bundleType=zip,key=catch-study-build.zip
```

해당 코드를 실행하면 아래와 같이 bucket에 zip 파일이 올라간 것을 확인할 수 있다.

![image](https://github.com/user-attachments/assets/736447ba-482c-4b8e-ae61-b0f2a1687988)

## appspec.yml

S3에 올라간 zip 파일을 EC2에 배포한다. CodeDeploy가 할 일을 정의한다.

프로젝트 루트 경로에 `appspec.yml` 을 생성한다. **이름은 꼭 `appspec.yml` 이어야 한다.**

```yaml
version: 0.0
os: linux

files:
  - source: /
    destination: /home/ubuntu/deploy-fe
    overwrite: yes
file_exists_behavior: OVERWRITE
permissions:
  - object: /home/ubuntu/deploy-fe
    owner: ubuntu
    group: ubuntu
    mode: 755
hooks:
  AfterInstall:
    - location: scripts/deploy.sh
      timeout: 300
      runas: root
```

`hooks`부분은 `배포를 위한 수명 주기 이벤트`마다 특정 동작들을 정의하는 것이다. 설치 후에 실행될 쉘 스크립트들을 `scripts/deploy.sh` 파일에 명시해두었다.

```bash
# scripts/deploy.sh

REPOSITORY=/home/ubuntu/deploy-fe/catch-study # 배포된 프로젝트 경로
cd $REPOSITORY # 이 경로로 이동해서 밑에 명령어들을 차례로 실행
yarn build-CI # 프로젝트 빌드
yes | cp -rf build/* /var/www/html/ # nginx 설정 폴더에 복사
sudo service nginx restart # nginx restart
```

![image](https://github.com/user-attachments/assets/66c4eee8-1ece-45d2-9019-9d798d010bac)

CodeDeploy 대시보드에 가보면 성공이 뜬 것을 알 수 있다. 이제 우분투(배포 서버)에 접속해서 확인해보자.

![image](https://github.com/user-attachments/assets/a5f66067-b595-4529-a79e-e68a30047528)
![image](https://github.com/user-attachments/assets/e983afd0-6a19-4397-af8b-1f29ebca872e)

`~` 경로에 무사히 `deploy-fe` 가 다운받아진 것을 볼 수 있다. `deploy-fe` 폴더에는 프로젝트 파일들이 잘 들어가있다.

# 🚧 Trouble Shooting

## 1. 컴파일 에러

### 문제

![image](https://github.com/user-attachments/assets/fc28683c-c9d4-4f63-bc9a-26d18f28f566)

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

### 원인

`process.env.CI = ture` 는 warning을 error로 간주한다는 의미이다. react는 warning을 빌드 시 에러로 처리하기 때문에 나는 오류이다.

### 해결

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

![image](https://github.com/user-attachments/assets/c14cfbd4-f580-4b15-a076-d4f9c3e2cc4c)

### 참고

https://velog.io/@qhflrnfl4324/Treating-warnings-as-errors-because-process.env.CI-true.-React

## 2. YAML run 에러

### 문제

![image](https://github.com/user-attachments/assets/928942ca-8b8c-472f-bf1a-4be73be9efdc)

```
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:
  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: the following arguments are required: --application-name
Error: Process completed with exit code 252.
```

CodeDeploy 작업을 수행하다가 위와 같은 오류가 발생했다.

### 해결

```yaml
- name: Code Deploy
        run: |
          aws deploy create-deployment
          --application-name ${{ secrets.CODE_DEPLOY_APPLICATION_NAME }}
          --deployment-config-name CodeDeployDefault.AllAtOnce
          --deployment-group-name ${{ secrets.CODE_DEPLOY_DEPLOYMENT_GROUP_NAME }}
          --s3-location bucket=${{ secrets.S3_BUCKET_NAME }},bundleType=zip,key=catch-study-build.zip
```

`run` 옆의 `|` 를 지워주면 된다.

### 참고

[https://velog.io/@youngandfree/Github-Action을-이용한-AWS-자동-배포-오류-해결](https://velog.io/@youngandfree/Github-Action%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-AWS-%EC%9E%90%EB%8F%99-%EB%B0%B0%ED%8F%AC-%EC%98%A4%EB%A5%98-%ED%95%B4%EA%B2%B0)

## 3. CodeDeploy-agent 미설치 오류

### 문제

![image](https://github.com/user-attachments/assets/b2bd1252-a55c-442e-b8e2-90e9ecc776aa)

CD action이 초록색 체크표시로 바뀌면서 정상적으로 실행되었으나, CodeDeploy 콘솔에 가보니 배포가 실패로 떴다.

![image](https://github.com/user-attachments/assets/6a9e6747-9c33-4036-995d-3c2cdfa149cd)

배포 ID 클릭

![image](https://github.com/user-attachments/assets/c5edb51a-55a8-457a-82e7-acc221558211)

배포 수명 주기 이벤트 → View events 클릭

![image](https://github.com/user-attachments/assets/38a9d3c7-2f36-4828-bef7-f9054becff8b)

```
CodeDeploy agent was not able to receive the lifecycle event. Check the CodeDeploy agent logs on your host and make sure the agent is running and can connect to the CodeDeploy server.
```

위와 같은 오류가 발생했다고 나와있다.

![image](https://github.com/user-attachments/assets/0e9fb985-484c-4707-81c8-e5ad020286bf)

[해당 글](https://github.com/jojoldu/freelec-springboot2-webservice/issues/80)을 보며 codedeploy log를 보려고 `/var/log/aws/codedeploy-agent` 에 접속하려고 했지만, 위와 같이 `/var/log` 에 `aws` 디렉토리가 존재하지 않았다.

### 원인

![image](https://github.com/user-attachments/assets/d27af57b-4d03-453b-8816-b3062ac56ee7)

원래는 CodeDeploy Deployment Group을 생성할 때 자동으로 설치된다고 하는데 내 경우에는 자동으로 설치되지 않았던 것 같다. 그래서 수동으로 Agent를 설치해줬다.

### 해결

```bash
sudo apt-get update
sudo apt-get install ruby
cd /home/ubuntu # install 파일 경로는 원하는 대로 가능

# wget https://<bucket-name>.s3.<region-identifier>.amazonaws.com/latest/install

# Seoul region
wget https://aws-codedeploy-ap-northeast-2.s3.ap-northeast-2.amazonaws.com/latest/install

chmod +x ./install
sudo ./install auto

# codedeploy-agent 서비스 시작
sudo service codedeploy-agent start
# codedeploy-agent 상태 확인
sudo service codedeploy-agent status
```

### 참고

- 로그 보기
    - [https://velog.io/@dnwlsrla40/AWS-CodeDeploy-AWS-CodeDeploy를-이용해-자동화-배포-중-Error-발생](https://velog.io/@dnwlsrla40/AWS-CodeDeploy-AWS-CodeDeploy%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-%EC%9E%90%EB%8F%99%ED%99%94-%EB%B0%B0%ED%8F%AC-%EC%A4%91-Error-%EB%B0%9C%EC%83%9D)
    - https://github.com/jojoldu/freelec-springboot2-webservice/issues/80
- CodeDeploy Agent 설치
    - https://ltlkodae.tistory.com/23
    - 공식문서 : https://docs.aws.amazon.com/ko_kr/codedeploy/latest/userguide/codedeploy-agent-operations-install-linux.html
    - https://jinmay.github.io/2020/05/13/aws/how-to-install-code-deploy-agent-ubuntu/

## 4. yum 설치 오류

### 문제

![image](https://github.com/user-attachments/assets/a368eb74-5101-4edc-a117-2165be509a1e)

```
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Package yum is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source

E: Package 'yum' has no installation candidate
```

2번 트러블 슈팅을 해결하기 위해 aws에서 제공하는 방식을 그대로 따라하려 했다. aws에서는 yum을 이용하는데 yum이 설치되지 않았다.

### 원인 & 해결

ubuntu 18.04 버전에서만 가능하다. `lsb_release -a` 로 확인해보니 배포 서버의 ubuntu 버전은 24.04였다. yum 대신 `apt-get` 을 사용하자..

## 5. S3 용량 부족 문제

### 문제

![image](https://github.com/user-attachments/assets/c897599c-8381-47ed-ba17-bc360700a263)

![image](https://github.com/user-attachments/assets/435add57-7607-4fba-8e96-104120e277b3)

해당 배포 ID 에서 실패가 떠서 배포 ID 클릭 → 배포 수명 주기 이벤트 → View events를 클릭하여 오류 원인을 확인했다.

![image](https://github.com/user-attachments/assets/3cf33ec9-5470-427a-a2ba-9f89471ff5c5)

```
No space left on device @ io_write - /opt/codedeploy-agent/deployment-root/42c3398f-33b8-464e-b906-b6409bb9bfbd/d-6R0W0RJB6/bundle.tar
```

### 원인

S3의 용량이 부족해서 발생한 문제였다.

![image](https://github.com/user-attachments/assets/fc0b7e15-fdbb-4e67-b43e-049483157c43)

배포 서버에서 `df -h` 로 용량을 확인해보니 `/dev/root` 디렉톨리가 6.8G 중 6.7G를 사용했다고 나와있다.

### 해결

EC2 볼륨 크기를 늘려주었다.

![image](https://github.com/user-attachments/assets/28c825e6-bd2d-4f70-9dc8-1e958f60b704)

용량을 늘리기 전에 만일에 대비하여 EC2 콘솔 → 스냅샷에서 기존 환경으로 스냅샷을 생성해주었다.

![image](https://github.com/user-attachments/assets/b7637c69-41b4-4973-9fff-eaec3ba29acc)

볼륨 → 해당 볼륨 ID 클릭

![image](https://github.com/user-attachments/assets/a97542cd-a255-4c34-b7bd-b7bac41bab2a)

수정 버튼 클릭

![image](https://github.com/user-attachments/assets/8aec1ad1-f62e-473f-b8a7-d7801edcf560)

범용 SSD(gp2)를 선택하고 크기는 16GiB로 했다.(30GB까지는 무료라고 한다.)

수정버튼 클릭

![image](https://github.com/user-attachments/assets/07f421f6-80f3-476b-8eab-0974f97d114c)

크키가 16GiB로 바뀐 것을 볼 수 있다.

![image](https://github.com/user-attachments/assets/6d4584a0-0034-42d0-ba18-793fa2911496)

배포 서버에 들어가서 확인해보니 물리적 디스크(xvda)는 16G로 확장된 것을 확인할 수 있다. 이 용량을 실제로 사용하기 위해 파티션(xvda1)을 확장해주어야 한다.

![image](https://github.com/user-attachments/assets/9e811010-9585-4361-8e9b-dac45eb53abb)

`sudo growpart /dev/xvda 1` (`sudo growpart {디스크명} {순서}`)로 xvda 디스크의 첫 번째 파티션인 xvda1을 확장한다. 이때 `/dev/xvda` 는 기본적으로 root 볼륨용으로 사용되는 이름이다.

하지만 이 명령어를 입력해도 위처럼 임시 디렉토리를 만들 공간도 남지 않았다며 오류가 발생했다. 그래서 불필요한 디렉토리를 삭제해주고 다시 시도해주었다.

(우리 프로젝트의 경우 git clone으로 받아놓은 또 하나의 프로젝트 파일들이 있었는데 그걸 지워서 500MB 정도를 확보했다.)

![image](https://github.com/user-attachments/assets/8c05d521-be0c-43d5-b470-e37ffff5cdeb)

공간을 확보하고 다시 시도했더니 성공했다.

![image](https://github.com/user-attachments/assets/20e88e09-2502-420b-aee3-744b63345366)

`lsblk` 를 사용해서 다시 확인해보면 xvda1 파티션의 용량이 7G에서 15G로 바뀐 것을 볼 수 있다.

![image](https://github.com/user-attachments/assets/ec892cf9-5615-4fae-8882-dbdcd8b1863c)

`df -h` 를 사용하여 root 파일 시스템을 확인해보면 아직까지 6.8G인 것을 볼 수 있다. root 파일시스템도 같이 확장해줘야 한다.

![image](https://github.com/user-attachments/assets/27861b24-6179-4781-89d5-a74ea6b7e783)

`sudo resize2fs /dev/xvda1` (`sudo resize2fs {파일시스템명}`)명령어로 확장시켜줬다.

![image](https://github.com/user-attachments/assets/7ae78aaa-237a-414d-85ef-17e699c4169d)

`/dev/root` 사이즈가 15G로 늘어난 것을 볼 수 있다. 이후 CD 과정을 다시 실행시켰더니 CodeDeploy에서 문제없이 성공한 것을 확인할 수 있었다.

### 참고

[https://velog.io/@moongyu1/EC2-인스턴스-볼륨-확장하기](https://velog.io/@moongyu1/EC2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%B3%BC%EB%A5%A8-%ED%99%95%EC%9E%A5%ED%95%98%EA%B8%B0)

# 참고

- https://ymkmoon.github.io/Aws-12-Cicd/
- [https://velog.io/@tt8784/Nextjs를-github-action-EC2-pm2로-CICD-구축하기5](https://velog.io/@tt8784/Nextjs%EB%A5%BC-github-action-EC2-pm2%EB%A1%9C-CICD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B05)
- https://ji5485.github.io/post/2021-06-26/create-env-with-github-actions-secrets/