# 웹 서비스 흐름

1. 클라이언트 : 서비스를 이용하기 위해 네트워크를 통해 요청을 보내는 주체 (ex : 크롬 사파리)
2. 웹 서버 : 클라이언트의 요청에 따라 정적 파일(html, css, js 등)을 응답하여 제공 (ex : Nginx, Apache)
3. WAS : 클라이언트 요청에 대해 동적인 처리를 담당, 회원가입이나 로그인, db연동, 보안, 로깅 등 (ex : tomcat, jboss, node.js(웹 서버 or WAS))
4. DB : 정보를 저장, 관리, 검색 (ex : PostgreSQL, MySQL, redis 등)
5. 순서
    
    클라이언트 → 웹 서버 → WAS → DB
    
    DB → WAS → 웹 서버 → 클라이언트
    
<img width="921" alt="order" src="https://github.com/user-attachments/assets/1e21c869-5085-4661-9bea-69f1e92b8ccf">

    

## 웹 서버를 이용하는 이유

1. WAS의 부담을 줄여주기 위해
2. 보안 기능 제공
3. 높은 성능 제공

# Nginx vs Apache

### Nginx

- Event-Drive 구조
- 한 개 또는 고정된 프로세스만 생성하여 사용
- 비동기 방식으로 요청을들 동시에 처리
- 새로운 요청이 들어와도 새로운 프로세스와 쓰레드를 생성하지 않음
- 적은 자원으로 효율적인 운용 가능
- 동적 컨텐츠 처리에 한계 (백엔드 서버나 api에 요청을 전달에 처리하는 방식으로 극복)

<img width="477" alt="nginx" src="https://github.com/user-attachments/assets/a8eba6bb-0d2b-4766-84f6-d3f583ccf337">


### Apache

- 새로운 프로세스 또는 쓰레드를 생성하여 처리
- 요청마다 쓰레드가 생성되므로 사용자가 많으면 cpu와 메모리 자원의 소모가 커진다
- 프로세스를 미리 만들어 놓는 Prefork방식 사용
- 프로세스가 blocking될 때 요청을 처리하지 못하고 처리가 완료될 때까지 대기상태

<img width="478" alt="apache" src="https://github.com/user-attachments/assets/9391572a-4670-44f3-afa8-27c26e1214e6">


# Nginx

## 역할

1. 정적 파일을 처리하는 HTTP 서버로서의 역할
2. 리버스 프록시로서의 역할
    - 리버스 프록시
        
        클라이언트가 가짜 서버에 요청하면 프록시 서버가 리버스 서버로부터 데이터를 가져오는 역할 (프록시 서버 : nginx, 리버스 서버: 웹 서버)
        

## 장점

1. 높은 성능, 적은 메모리
2. 리버스 프록시 사용 가능
3. SSL 지원
4. 데이터 압축
5. 비동기 처리

## 설치

`(AWS EC2에 Nginx 설치)`

- 설치
    
    `sudo apt-get install nginx`
    
- 최상위 디렉토리로 이동하여 Nginx 실행
    
    `cd /` 
    
    `sudo service nginx start`
    
    EC2 퍼블릭 ip주소로 접속하여 다음 화면이 나타나면 설치 완료
    
<img width="410" alt="welcome" src="https://github.com/user-attachments/assets/7bad69cb-7af5-489a-ac4a-58bc58e928ca">

    
- Nginx 프록시 서버 설정
    
    `cd /etc/nginx/sites-enabled` 
    
    `sudo rm default`
    
    `sudo vi default` 
    
    ```jsx
    server {
    	listen 80;
    	// server_name : 도메인 주소, API 주소, IP 주소 등을 작성
    	server_name XXX.example.com;
    	
    	client_max_body_size 20M;
    	
    	// location / : / 경로로 오는 요청 처리
    	// proxy_pass : 최종 경로 지정
    	location / {
    		proxy_pass http://127.0.0.1:3000;
    	}
     
    }
    ```
    
    HTTP는 80, HTTPS는 443번 포트 사용
    
    Nginx가 80번 포트로 접속하면 443번 포트로 리다이렉트 시켜 WAS에 전달 (HTTP로 접속을 하면 HTTPS로 접속하는 효과)
    
    클라이언트가 XXX.example.com으로 요청하면 http:127.0.0.1:3000으로 요청을 대신 보냄
    
    - 확인
    
    `sudo nginx -t` 
    
    `정상이면 아래 문구 출력`
    
    `nginx: the configuration file /etc/nginx/nginx.conf syntax is ok` 
    
    `nginx: configuration file /etc/nginx/nginx.conf test is successful` 
    
    - 재실행
    
    `sudo service nginx restart` 
    

# 적용

1. 리액트 빌드
    
    `cd /Front-End/catch-study/` 
    
    `yarn build` 
    
2. 빌드 파일 복사
    
    `sudo cp -r build/* /var/www/html/` 
    
3. sites-avaiable/default 파일 수정
    
    ```bash
     # ...
     index index.html index.htm;
     
     location / {
           try_files $uri $uri/ /index.html;
       }
    ```
    
4. Nginx 태스트, 재시작
    
    `sudo nginx -t` 
    
    `sudo systemctl restart nginx` 
    
5. 브라우저 확인
    
    공인 ip 접속
    

# 참고

https://blog.naver.com/gi_balja/223028077537

https://whatisthenext.tistory.com/123

https://icarus8050.tistory.com/57

[[https://hstory0208.tistory.com/entry/Nginx란-무엇이고-왜-사용하는가-Apache와-차이점](https://hstory0208.tistory.com/entry/Nginx%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EA%B3%A0-%EC%99%9C-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94%EA%B0%80-Apache%EC%99%80-%EC%B0%A8%EC%9D%B4%EC%A0%90)](https://hstory0208.tistory.com/entry/Nginx%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EA%B3%A0-%EC%99%9C-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94%EA%B0%80-Apache%EC%99%80-%EC%B0%A8%EC%9D%B4%EC%A0%90)