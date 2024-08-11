# HTTPS

## HTTPS란?

HyperText Transfer Protocol Secure의 약자로, 웹 브라우저와 웹 사이트 간 데이터를 전송하는 데에 사용되는 기본 프로토콜인 HTTP의 보안버전이다. 서버와 클라이언트 사이의 모든 통신 내용이 암호화 된다.

HTTPS는 공개키 암호화 방식과 대칭키 암호화 방식을 함께 사용한다. 공개키 방식으로 대칭키를 전달하고, 서로 공유된 대칭키를 가지고 통신한다. 

## SSL/TLS

HTTPS는 SSL(Secure Sockets Layer) 또는 TLS(Transport Layer Security) 프로토콜을 사용하여 데이터를 암호화한다. 기본 TCP/IP 포트는 443이고, SSL 프로토콜 위에서 HTTPS 프로토콜이 동작한다.

# HTTPS 적용하기

HTTPS를 적용하는 순서의 개요는 다음과 같다.

1. SSL 인증서 발급받기
2. 80 포트로 접속 시 443 포트로 리다이렉트 처리하기
3. Nginx restart

## 1. SSL 인증서 발급받기

이 프로젝트에서는 CertBot을 이용하여 무료로 TLS 인증서를 발급받았다.

### Let’s Encrypt

Let’s Encrypt는 무료로 TLS 인증서를 발급해주는 비영리기관이다. 무료인 대신 만료기한이 90일이다.

### CertBot

CertBot은 Let’s Encrypt 인증서를 사용하여 HTTPS를 적용할 수 있게 하는 오픈 소스 툴이다.

CertBot이 인증서를 발급하는 과정은 다음과 같다.

1. CertBot 인증서 요청
2. 요청한 도메인 소유주 확인
3. 인증서 발급

그리고 요청한 도메인의 소유주가 자신임을 인증하는 방법은 세 가지가 있다.

1. standalone : 가상 웹 서버를 가동하여 도메인 소유주 확인
2. webroot : 자신의 웹 서버가 제공하는 특정 파일로 도메인 소유주 확인
3. dns : dns 레코드에 특정 값을 작성하여 도메인 소유주 확인

이 프로젝트에서는 Nginx라는 웹 서버를 사용하고 있기 때문에 **2번, 그중에서도 Nginx를 사용하여 인증**해보도록 하겠다.

### Nginx를 사용해서 인증서 발급받기

1. apt를 업데이트한 후 certbot을 설치한다.
    
    ```bash
    sudo apt-get update
    apt-get install python3-certbot-nginx
    ```
    
2. 설치된 certbot을 이용하여 도메인에 대한 SSL 인증서를 받는다.
    
    ```bash
    sudo certbot certonly --nginx -d [도메인 주소]
    ```
    
    - `certonly` : `certbot` 명령어로 인증서를 다운 받고 설치까지 진행되면 자동으로 설정되기 때문에, 설정을 추후에 진행하기 위해 추가하는 옵션이다.
    - `--nginx` : 어떤 웹 서버로 도메인 소유주를 인증할지 표시하는 플러그인이다. nginx에 대한 인증서 취득 및 설치가 자동으로 이루어진다.
    
    ![image](https://github.com/user-attachments/assets/276b31c7-b216-4a9d-894a-0789cb9d7acf)
    
3. 잘 설치되었는지 확인한다.
    
    ![image](https://github.com/user-attachments/assets/ed3d21c3-12ff-4780-81a0-d61cc60aec95)
    
    `sudo certbot certificate` 명령어로 인증서가 발급되었는지 확인한다.
    
    ![image](https://github.com/user-attachments/assets/ead5d11f-0463-4277-b89b-de4a4467f5ee)
    
    잘 발급되었다면 `/etc/letsencrypt/live/[도메인 주소]` 경로에 4개의 pem파일과 README가 생성되었을 것이다.
    

## 2. 리다이렉트 처리

Nginx 설정 파일에서 리다이렉트 처리를해줘야 한다.

이 프로젝트에서는 `/etc/nginx/nginx.conf` 파일이 `/etc/nginx/sites-enabled` 디렉토리 안에 있는 포든 설정파일을 포함하고 있고, 해당 디렉토리 안에는 `default` 파일이 존재한다. 이 파일은 `/etc/nginx/sites-available/default` 파일과 심볼릭 링크로 연결되어 있기 때문에 `sites-available` 디렉토리 안에 있는 `default` 파일을 변경할 것이다.

1. 80번 포트(HTTP)로 들어오는 요청을 443번 포트(HTTPS)로 리다이렉션한다.
    
    ```
    server {
            if ($host = www.catch-study.kro.kr) {
                    return 301 https://catch-study.kro.kr$request_uri;        
            }
    
            if ($host = catch-study.kro.kr) {
                    return 301 https://$host$request_uri;
            }
    
            listen 80;
            server_name catch-study.kro.kr;
                    return 404;
    }
    ```
    
    여기서 `$host` 는 `catch-study.kro.kr` 이다.
    
    - 첫 번째 if문 : 만약 **`http://www**.catch-study.kro.kr` 로 요청이 오면 **`https**://catch-study.kro.kr$request_uri` 형식으로 301 리다이렉션한다.
    - 두 번째 if문 : 만약 **`http**://catch-study.kro.kr` 로 요청이 오면 **`https**://catch-study.kro.kr$request_uri` 형식으로 301 리다이렉션한다.
    - 이외에 HTTP 기본 포트인 80번으로 요청이 오면 404를 반환한다.
2. 443번 포트로 들어오는 요청에 SSL을 적용한 뒤 path에 맞는 처리를 해준다.
    
    ```
    server {
            listen 443 ssl;
            server_name catch-study.kro.kr www.catch-study.kro.kr;
    
    	    # SSL 인증서 적용
            ssl_certificate /etc/letsencrypt/live/catch-study.kro.kr/fullchain.pem;
            ssl_certificate_key /etc/letsencrypt/live/catch-study.kro.kr/privkey.pem;
            include /etc/letsencrypt/options-ssl-nginx.conf;
            ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
    
            root /var/www/html;
            index index.html index.htm;
    
    	    # 라우팅을 위해 추가
            location / {
                    try_files $uri $uri/ /index.html;
            }
    
    	    # /api로 시작하는 path로 접근할 때 API 서버 주소에 접근하도록 설정
            location /api {
                    proxy_pass [API 배포 서버주소];
                    proxy_set_header Host $host;
                    proxy_set_header X-Real-IP $remote_addr;
                    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                    proxy_set_header X-Forwarded-Proto $scheme;
                    proxy_redirect off;
            }
    }
    ```
    
    이 프로젝트에서 `/api` 로 시작하는 path는 API서버에 대한 요청이다. 그래서 현재 서버에 `/api` 로 시작하는 path로 접근할 시 API 서버 주소에 접근하도록 설정한다. 그러면 실제 사용자는 8080포트에 접근하지 않았지만 8080 포트에 접근한 것과 동일한 효과가 발생한다.
    
    - `proxy_pass` : API 서버 주소를 넣어준다.
    - `Host $host` : HTTP Request의 `Host` 헤더 값을 클라이언트가 요청한 호스트 주소로 설정한다.
    - `X-Real-IP $remote_addr` : HTTP Request의 `X-Real-IP` 를 클라이언트 IP 주소로 설정한다.
    - `X-Forwarded-For $proxy_add_x_forwarded_for` : 클라이언트 IP 주소를 식별하기 위한 설정이다.
    - `X-Forwarded-Proto $scheme` : 클라이언트와 `reserved proxy` 접속 시 사용하는 프로토콜을 설정한다.

**전체적인 코드는 다음과 같다.**

```
server {
        listen 443 ssl;
        server_name catch-study.kro.kr www.catch-study.kro.kr;

        ssl_certificate /etc/letsencrypt/live/catch-study.kro.kr/fullchain.pem;   
        ssl_certificate_key /etc/letsencrypt/live/catch-study.kro.kr/privkey.pem; 
        include /etc/letsencrypt/options-ssl-nginx.conf;
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

        root /var/www/html;
        index index.html index.htm;

        location / {
                try_files $uri $uri/ /index.html;
        }

        location /api {
                proxy_pass [API 서버 주소];
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;      
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_redirect off;
        }
}

server {
        if ($host = www.catch-study.kro.kr) {
                return 301 https://catch-study.kro.kr$request_uri;
        }

        if ($host = catch-study.kro.kr) {
                return 301 https://$host$request_uri;
        }

        listen 80;
        server_name catch-study.kro.kr;
        return 301 https://$host$request_uri;
}
```

## 3. Nginx restart

`sudo service nginx restart` 명령어를 입력하여 Nginx를 재시작한다.

![image](https://github.com/user-attachments/assets/a7b74f84-75ec-47dc-bf88-3a31468a8082)

HTTPS를 적용하기 전에는 안전하지 않다는 문구가 떠있었다.

![image](https://github.com/user-attachments/assets/d2feb0a7-ae78-4ef8-b9bb-f525ab538a02)

HTTPS를 적용한 후에는 안전하지 않다는 문구가 사라졌다.



또 이전에는 lighthouse에서 ‘권장사항’ 항목에서 매우 낮은 점수가 나왔는데,



HTTPS를 적용한 후 100점을 받을 수 있었다.

# 트러블 슈팅

## 1. 디렉토리 접근 오류

### **문제**



`/etc/letsencrypt/live/` 디렉토리가 접근되지 않았다.

### **해결**

`sudo chmod 777 live/`

접근 권한을 설정하여 해결했다.

## 2. Nginx 재시작 오류

### **문제**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7206a908-a24f-498d-8baf-907ce06eec82/e0fbaeff-dcc6-4070-931d-64a21d13e7df/Untitled.png)

> Job for nginx.service failed because the control process exited with error code. See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.
> 

`/etc/nginx/sites-available/default` 파일을 수정하고 nginx를 재시작했더니 제대로 시작되지 않고 나왔던 오류이다.

오류 해결을 위해 에러에 나와있는 대로 `systemctl status nginx.service` 와 `journalctl -xeu nginx.service` 를 쳐봤는데, 보기 힘들어서 `nginx -t` 로 확인했더니 아래와 같은 에러 메시지가 출력되었다.

> 2024/08/07 09:13:24 [emerg] 144392#144392: invalid URL prefix in /etc/nginx/sites-enabled/default:116
> 

invalid URL 에러라고 한다.

### **원인 & 해결**

`proxy_pass` 에 API 서버 주소를 잘못 입력해서 발생한 오류였다. API 서버 주소를 정상적으로 입력했더니 해결되었다.

## 3. 502 Bad Gateway 에러

### **문제**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7206a908-a24f-498d-8baf-907ce06eec82/7257216c-76e1-46b9-a0b0-24c9838c9263/Untitled.png)

마찬가지로 `proxy_pass` 를 잘못 적은 경우 발생했던 오류였다. `proxy_pass` 를 `localhost:3000` 으로 적고 nginx를 재시작했더니 502 Bad Gateway 페이지가 떴다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7206a908-a24f-498d-8baf-907ce06eec82/3930aff3-8f6c-4d32-af22-882bb43eefe1/Untitled.png)

> 2024/08/07 12:56:16 [error] 144597#144597: *108 connect() failed (111: Connection refused) while connecting to upstream, client: 121.172.210.98, server: [catch-study.kro.kr](http://catch-study.kro.kr/), request: "GET /favicon.ico HTTP/1.1", upstream: "http://127.0.0.1:3000/favicon.ico", host: "[[catch-study.kro.kr](http://catch-study.kro.kr/)](http://catch-study.kro.kr/)", referrer:
"https://catch-study.kro.kr/"
> 

에러 로그를 확인했을 때 `Conection refused` 에러 메시지가 출력되었다. (nginx 에러 로그 위치는 `/var/log/nginx/error.log` 이다.)

### **원인 & 해결**

2번 트러블슈팅과 마찬가지로 `proxy_pass` 를 제대로 적어주지 않아서 생긴 문제였다. 추가로 if 문 뒤에 띄어쓰기를 하지 않아서 발생한 오류이기도 했다.

`proxy_pass` 에 API 서버 주소를 넣어주고, if문 뒤에 띄어쓰기를 넣어 해결했다.

## 4. Mixed Content 에러

### 문제

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7206a908-a24f-498d-8baf-907ce06eec82/9479c2de-8c31-480a-9360-47778ef11ed4/Untitled.png)

모든 설정 파일을 입력하고 nginx를 재시작한 후, 요청했을 때 발생한 문제이다.

### 원인

Mixed Content란 HTTP 콘텐츠와 HTTPS 콘텐츠가 함께 로드되어 동일한 페이지를 표시하는 것을 의미한다. HTTPS는 HTTPS 콘텐츠만 요청할 수 있기 때문에 발생한 오류였다.

### 해결

많은 블로그들에서 `<meta http-equiv="Content-Security-Policy" content="upgrade-insecure-requests">` 를 추가하여 HTTP 콘텐츠를 자동으로 HTTPS로 변환하여 로딩하는 방식으로 해결했으나, 이 프로젝트의 경우 서버가 HTTPS를 제공하지 않아 제대로 요청을 받아오지 못했다.(`https://[API 서버 도메인]` 이 주소 자체가 존재하지 않았다.)

그래서 백엔드 분들게 HTTPS를 적용해달라고 요청드렸다. 그 후 `proxy_server` 에 HTTPS가 적용된 API 서버 주소를 적용했더니 해결되었다.

## 5. 404 Not Found 에러

### 문제

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7206a908-a24f-498d-8baf-907ce06eec82/8a83ba8f-d856-462a-878e-8520da1a7b2c/Untitled.png)

이 프로젝트는 카카오 로그인 후 `/oauthkakao` 페이지로 라우팅된다. 하지만 이 페이지에서 404 Not Found 페이지가 떴다. 주소를 보면 accessToken은 잘 가져오는 것을 볼 수 있다. 서버 문제는 아니고 nginx 문제 같다고 생각했다.

### 원인

그래서 `tail -f /var/log/nginx/error.log` 로 에러를 확인했다.(파일 마지막 10 라인을 실시간으로 출력)

> 2024/08/08 10:47:00 [error] 150107#150107: *43 open() "/var/www/html/oauthkakao" failed (2: No such file or directory), client: 121.172.210.98, server: [[catch-study.kro.kr](http://catch-study.kro.kr/)](http://catch-study.kro.kr/), request: "GET /oauthkakao?accessToken=[~~~] HTTP/1.1", host: "[[catch-study.kro.kr](http://catch-study.kro.kr/)](http://catch-study.kro.kr/)", referrer: "https://catch-study.kro.kr/"
> 

`/var/www/html/oauthkakao` 폴더가 없다는 에러였다.

이 프로젝트는 SPA라 `/var/www/html` 에 `index.html` 파일 하나밖에 없다. 하지만 nginx는 정적 파일 호스팅을 기본적으로 지원하지 않기 때문에 `/oauthkakao` 같은 path가 붙으면 `/var/www/html/oauthkakao` 폴더에서 `index.html` 파일을 찾고 있었던 것이다. 하지만 `/var/www/html/oauthkakao` 라는 디렉토리를 찾을 수 없기 때문에 `No such file or directory` 에러가 발생했다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7206a908-a24f-498d-8baf-907ce06eec82/e672e0e1-6924-47ca-a92a-9f96089001c1/Untitled.png)

로그인 버튼을 눌러 라우팅 했을 때 로그인 페이지로 잘 이동하지만

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/7206a908-a24f-498d-8baf-907ce06eec82/feaa556c-f959-413b-9cc3-17e5be7b7cb5/Untitled.png)

해당 페이지에서 새로고침을 하면 404 Not Found 페이지가 뜬다. 그리고 아래와 같은 에러 로그가 출력된다.

> 2024/08/08 11:19:25 [error] 150107#150107: *74 open() "/var/www/html/login" failed (2: No such file or dir (2: No such file or directory), client: 121.172.210.98, server: catch-study.kro.kHTTP/1.1", host: "catch-r, request: "GET /login HTTP/1.1", host: "[[catch-study.kro.kr](http://catch-study.kro.kr/)](http://catch-study.kro.kr/)"
> 

마찬가지로 `/var/www/html/login` 디렉토리를 찾을 수 없기 때문에 발생한 오류이다.

### 해결

```
server {
        listen 443 ssl;
        server_name catch-study.kro.kr www.catch-study.kro.kr;

        ssl_certificate /etc/letsencrypt/live/catch-study.kro.kr/fullchain.pem;   
        ssl_certificate_key /etc/letsencrypt/live/catch-study.kro.kr/privkey.pem; 
        include /etc/letsencrypt/options-ssl-nginx.conf;
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

        root /var/www/html;
        index index.html index.htm;

        **location / {
                try_files $uri $uri/ /index.html;
        }**

        location /api {
                proxy_pass [API 서버 주소];
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;      
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_redirect off;
        }
}
```

`/etc/nginx/sites-available/default` 파일에 `location /`  블록을 추가했다.

root 폴더 내에 uri에 다른 폴더가 있는지 찾아보고, 없다면 `index.html` 파일을 제공한다는 의미이다.

ex) https://catch-study.kro.kr/login 

root폴더는 `/var/www/html` 이고 uri는 `/login` 이다. 따라서 `/var/www/html/login` 디렉토리가 없으면 `index.html` 을 제공한다.

# 참고

- HTTPS
    - https://www.cloudflare.com/ko-kr/learning/ssl/what-is-https/
    - https://rachel-kwak.github.io/2021/03/08/HTTPS.html
    - [[https://velog.io/@ajm0718/HTTPS란-무엇인가](https://velog.io/@ajm0718/HTTPS%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80)](https://velog.io/@ajm0718/HTTPS%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80)
    - https://f-lab.kr/insight/https-and-ssl-tls?gad_source=1&gclid=Cj0KCQjwtsy1BhD7ARIsAHOi4xYUZYPBHKvt8r_AcZ4e8eA3vKl9MjGDFW31Gb61JZ7zJ966YTQdm_EaAkwlEALw_wcB
- 인증서 발급
    - https://www.vompressor.com/tls1/
- 인증서 발급, nginx 설정
    - https://velog.io/@haru/certbot
    - [[https://velog.io/@coastby/Nginx-SSL-적용하기](https://velog.io/@coastby/Nginx-SSL-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)](https://velog.io/@coastby/Nginx-SSL-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)
    - https://hippocode.tistory.com/10
    - [[https://velog.io/@twkim8548/Nginx에서-SSL-적용해서-Https-로-접속-되게-해볼까](https://velog.io/@twkim8548/Nginx%EC%97%90%EC%84%9C-SSL-%EC%A0%81%EC%9A%A9%ED%95%B4%EC%84%9C-Https-%EB%A1%9C-%EC%A0%91%EC%86%8D-%EB%90%98%EA%B2%8C-%ED%95%B4%EB%B3%BC%EA%B9%8C)](https://velog.io/@twkim8548/Nginx%EC%97%90%EC%84%9C-SSL-%EC%A0%81%EC%9A%A9%ED%95%B4%EC%84%9C-Https-%EB%A1%9C-%EC%A0%91%EC%86%8D-%EB%90%98%EA%B2%8C-%ED%95%B4%EB%B3%BC%EA%B9%8C)
    - https://narup.tistory.com/240
- 리버스 프록시 관련
    - https://architectophile.tistory.com/12
    - https://icerabbit.tistory.com/116
    - [[https://velog.io/@april_5/proxy-웹서버-nginx-reverse-proxy](https://velog.io/@april_5/proxy-%EC%9B%B9%EC%84%9C%EB%B2%84-nginx-reverse-proxy)](https://velog.io/@april_5/proxy-%EC%9B%B9%EC%84%9C%EB%B2%84-nginx-reverse-proxy)
    - https://itchipmunk.tistory.com/540
- 디렉토리 접근 오류 : [[https://velog.io/@suhongkim98/Lets-Encrypted-certbot으로-와일드카드-인증서-발급받기](https://velog.io/@suhongkim98/Lets-Encrypted-certbot%EC%9C%BC%EB%A1%9C-%EC%99%80%EC%9D%BC%EB%93%9C%EC%B9%B4%EB%93%9C-%EC%9D%B8%EC%A6%9D%EC%84%9C-%EB%B0%9C%EA%B8%89%EB%B0%9B%EA%B8%B0)](https://velog.io/@suhongkim98/Lets-Encrypted-certbot%EC%9C%BC%EB%A1%9C-%EC%99%80%EC%9D%BC%EB%93%9C%EC%B9%B4%EB%93%9C-%EC%9D%B8%EC%A6%9D%EC%84%9C-%EB%B0%9C%EA%B8%89%EB%B0%9B%EA%B8%B0)
- nginx 에러 로그 확인 : https://annajinee.tistory.com/17
- Mixed Content : https://play-with.tistory.com/48
- 404 Not Found 에러
    - [[https://velog.io/@pinot/nginx-포트포워딩에-대하여-알아보자](https://velog.io/@pinot/nginx-%ED%8F%AC%ED%8A%B8%ED%8F%AC%EC%9B%8C%EB%94%A9%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90)](https://velog.io/@pinot/nginx-%ED%8F%AC%ED%8A%B8%ED%8F%AC%EC%9B%8C%EB%94%A9%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90)
    - https://partnerjun.tistory.com/73
    - https://stackoverflow.com/questions/45858957/deploy-single-page-application-angular-404-not-found-nginx
    - [[https://velog.io/@seesaw/Nginx를-통한-SPA-앱-배포-시-주의-및-설정법-404-핸들링](https://velog.io/@seesaw/Nginx%EB%A5%BC-%ED%86%B5%ED%95%9C-SPA-%EC%95%B1-%EB%B0%B0%ED%8F%AC-%EC%8B%9C-%EC%A3%BC%EC%9D%98-%EB%B0%8F-%EC%84%A4%EC%A0%95%EB%B2%95-404-%ED%95%B8%EB%93%A4%EB%A7%81)](https://velog.io/@seesaw/Nginx%EB%A5%BC-%ED%86%B5%ED%95%9C-SPA-%EC%95%B1-%EB%B0%B0%ED%8F%AC-%EC%8B%9C-%EC%A3%BC%EC%9D%98-%EB%B0%8F-%EC%84%A4%EC%A0%95%EB%B2%95-404-%ED%95%B8%EB%93%A4%EB%A7%81)