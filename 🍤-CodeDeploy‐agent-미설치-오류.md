# 문제

![image](https://github.com/user-attachments/assets/09aeec28-65d9-45db-886a-9977aa6e09eb)

CD action이 초록색 체크표시로 바뀌면서 정상적으로 실행되었으나, CodeDeploy 콘솔에 가보니 배포가 실패로 떴다.

![image](https://github.com/user-attachments/assets/8eaa3650-7611-45d4-8dd0-dc1dea9bed27)

배포 ID 클릭

![image](https://github.com/user-attachments/assets/d7d6d48a-e17a-42b1-97f4-387857e5dedf)

배포 수명 주기 이벤트 → View events 클릭

![image](https://github.com/user-attachments/assets/112af9f0-c05f-4d14-b87b-e03c9d162232)

```
CodeDeploy agent was not able to receive the lifecycle event. Check the CodeDeploy agent logs on your host and make sure the agent is running and can connect to the CodeDeploy server.
```

위와 같은 오류가 발생했다고 나와있다.

![image](https://github.com/user-attachments/assets/15840e9a-eb03-4a25-a79c-1fae398d5d6e)

[해당 글](https://github.com/jojoldu/freelec-springboot2-webservice/issues/80)을 보며 codedeploy log를 보려고 `/var/log/aws/codedeploy-agent` 에 접속하려고 했지만, 위와 같이 `/var/log` 에 `aws` 디렉토리가 존재하지 않았다.

# 원인

![image](https://github.com/user-attachments/assets/58aae045-85e6-4f7c-9a5b-1df51ffe243a)

원래는 CodeDeploy Deployment Group을 생성할 때 자동으로 설치된다고 하는데 내 경우에는 자동으로 설치되지 않았던 것 같다. 그래서 수동으로 Agent를 설치해줬다.

# 해결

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

# 참고

- 로그 보기
    - [https://velog.io/@dnwlsrla40/AWS-CodeDeploy-AWS-CodeDeploy를-이용해-자동화-배포-중-Error-발생](https://velog.io/@dnwlsrla40/AWS-CodeDeploy-AWS-CodeDeploy%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-%EC%9E%90%EB%8F%99%ED%99%94-%EB%B0%B0%ED%8F%AC-%EC%A4%91-Error-%EB%B0%9C%EC%83%9D)
    - https://github.com/jojoldu/freelec-springboot2-webservice/issues/80
- CodeDeploy Agent 설치
    - https://ltlkodae.tistory.com/23
    - 공식문서 : https://docs.aws.amazon.com/ko_kr/codedeploy/latest/userguide/codedeploy-agent-operations-install-linux.html
    - https://jinmay.github.io/2020/05/13/aws/how-to-install-code-deploy-agent-ubuntu/