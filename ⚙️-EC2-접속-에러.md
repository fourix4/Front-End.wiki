# 문제

EC2 인스턴스에 개인키를 통해 접속할 때 문제

<img width="468" alt="ec2 key" src="https://github.com/user-attachments/assets/ae4bba46-e447-4687-9909-d9d6297cbfad">


- SSH 개인키 파일`(.pem)`의 권한이 개방적으로 설정되어 있어서 문제
- 다른 사용자에게 접근 권한을 허용하면 안됨

# 해결방법

터미널에서 읽기 권한 외 모든 권한을 막아준다.

`chmod 400 ./example/pem` 

권한 변경이 완료되면 정상적으로 접속