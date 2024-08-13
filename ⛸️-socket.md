# Socket의 처리 흐름

## Client Socket

1. **Client socket 생성**
    - 연결 대상의 정보가 들어있지 않은 빈 socket 생성한다.
2. **연결 요청**
    - 연결하고 싶은 대상 (주소) 로 요청을 보낸다.
    - IP 주소와 port 번호로 연결하고 싶은 대상을 특정
    - 요청을 보내고 요청에 대한 결과가 돌아오면 connect의 실행이 끝남
3. **데이터의 송수신 (send, recieve)**
    - 연결 요청과 비슷하게 요청에 대한 결과가 들어와야 실행이 끝남
    - 송신할 때는 데이터를 언제, 얼마나 보낼 지 알 수 있다.
    - 수신할 때는 상대방이 언제, 얼만큼의 데이터를 보낼 것인지 알 수 없다.
    - 수신 api는 별도의 쓰레드에서 진행
4. **socket 닫기**
    - socket을 닫음

## Server Socket

1. **Server Socket 생성**
    - 연결 대상의 정보가 들어있지 않은 빈 socket을 생성
2. **Server Socket 바인딩 (bind)**
    - socket과 port 번호를 바인딩한다.
    - 하나의 프로세스는 같은 port를 가진 socket을 여러개 열 수 있다.
3. **Client 연결 요청 대기 (listen)**
    - client의 연결 요청 대기
    - 요청이 오면 대기 상태를 종료하고 리턴
4. **Client 연결 수립 (accept)**
    - 연결 요청을 받아드리고 socket간의 연결 수립
    - 최종 요청을 받아드리면서 새로운 socket을 생성
    - 연결 요청을 받고 새로 생성된 socket과 client socket을 매핑
    - 역할이 끝나면 대기하거나 닫음
5. **데이터의 송수신**
    - client socket과 같음
6. **socket 닫기**
    - 송수신이 필요없어지면 socket을 닫는다.
    - 기존 socket하나, 새로 만든 socket 두 개를 관리해야함

# Socket 라이브러리

## [socket.io](http://socket.io/)

### 설치

`yarn add socket.io-client`

### 연결

- CORS설정을 해줘야함

```jsx
const socekt = io('https://server-domain.com').connect()
```

### 사용방식

- 기본 사용 방식
    - 클라이언트에서 서버에 연결 요청을 보내면 서버는 `hello` 이벤트를 발생시키고 `world` 메시지를 보냄
    - 클라이언트는 `hello` 이벤트를 수신, 메시지를 콘솔에 출력
    
    ```jsx
    // 서버에서 클라이언트한테 보냄
    
    // server
    io.on("connection", (socket) => {
      socket.emit("hello", "world");
    });
    
    // client
    socket.on("hello", (arg) => {
      console.log(arg); // world
    });
    ```
    
    - on
        - 해당 이벤트를 수신하고 처리하는 역할
    - emit
        - 특정 이벤트를 발생시킴
- 반대 방향
    
    ```jsx
    // 클라이언트에서 서버한테 보냄
    
    // server
    io.on("connection", (socket) => {
      socket.on("hello", (arg) => {
        console.log(arg); // world
      });
    });
    
    // client
    socket.emit("hello", "world");
    ```
    

- 데이터 여러개
    
    JOSN으로 바꿀 필요 없음
    
    ```jsx
    // server
    io.on("connection", (socket) => {
      socket.emit("hello", 1, "2", { 3: '4', 5: Buffer.from([6]) });
    });
    
    // client
    socket.on("hello", (arg1, arg2, arg3) => {
      console.log(arg1); // 1
      console.log(arg2); // "2"
      console.log(arg3); // { 3: '4', 5: ArrayBuffer (1) [ 6 ] }
    });
    ```
    

### 단점

- socket.io를 사용하면 백엔드는 Node.js 서버를 프록시 서버로 설정하거나 Spring Boot에서 socket.io를 지원하는 라이브러리(`netty-socket.io`)를 사용해야함 (구현이 어려움)

---

## sockJS + stompJS

### STOMP

- 텍스트 중심의 프로토콜
- 발행-구독 및 요청-응답 모델
    - `발행-구독` 모델을 통해 메시지의 발행과 구독을 지원
    - `요청-응답` 모델을 통해 메시지의 요청과 응답 처리

### 설치

`yarn add sockjs-client @stomp/stompjs`

### 클래스

- SockJS
    
    ```jsx
    var sockjs = new SockJS(url, _reserved, options);
    ```
    
    `url`  : 필요한 경우 쿼리 문자열 포함 가능
    
    `_reserved` : 대부분 생략, url 경로 지정가능 → 보통은 기본값 사용
    
    `option` : 객체
    
    - server : 생략가능, sockjs 서버의 경로 지정
    - transports : 사용할 전송 방법 명시
    - timeout : 연결 타임아웃 시간 지정
    - devel : 개발 모드에서 추가 로그 활성화
- Client
    
    **`brokerURL`** : STOMP 브로커의 URL을 지정합니다. WebSocket을 사용하는 경우 사용됩니다.
    
    **`webSocketFactory`** : WebSocket 연결을 생성하기 위한 팩토리 함수입니다. SockJS와 함께 사용할 수 있습니다.
    
    **`connectHeaders`** : 연결 시 사용할 STOMP 헤더입니다.
    
    **`reconnectDelay`** : 연결이 끊어졌을 때 재연결 시도 간의 지연 시간입니다. 기본값은 0입니다.
    
    **`heartbeatIncoming`** : 서버로부터의 하트비트 주기(밀리초)입니다.
    
    **`heartbeatOutgoing`** : 클라이언트로부터의 하트비트 주기(밀리초)입니다.
    
    **`debug`** : 디버그 메시지를 출력하는 함수입니다.
    

### 연결

```jsx
const socket = new SockJS('http://localhost:8080/ws')
const stompClient = new Client({
	webSocketFactory: () => socket,
  reconnectDelay: 5000,
  heartbeatIncoming: 4000,
  heartbeatOutgoing: 4000,
})
```

### 사용방식

1. 채팅방 생성 : pub/sub 구현을 위한 topic 생성
2. 채팅방 입장 : topic 구독
3. 채팅방에서 메시지를 송수신 : 해당 topic으로 메시지를 송수신

- 1대1 채팅
    
    구독 경로, 발행 경로를 사용하여 각 사용자에게 메시지를 송수신한다.
    
    각 사용자 쌍은 고유한 큐를 사용하여 메시지를 주고받는다.
    
    <aside>
    💡 유저 A, B, C, D, E가 있다고 가정할 때:
    
    - 유저 A와 B가 1대1 채팅을 할 때:
        - 유저 A는 `/user/B/queue/messages`를 구독합니다.
        - 유저 B는 `/user/A/queue/messages`를 구독합니다.
        - 유저 A는 메시지를 `/app/chat.sendMessage` 경로로 발행하고, 메시지에는 `recipient` 필드에 `B`를 지정합니다.
        - 유저 B는 메시지를 `/app/chat.sendMessage` 경로로 발행하고, 메시지에는 `recipient` 필드에 `A`를 지정합니다.
    - 유저 A와 C가 1대1 채팅을 할 때:
        - 유저 A는 `/user/C/queue/messages`를 구독합니다.
        - 유저 C는 `/user/A/queue/messages`를 구독합니다.
        - 유저 A는 메시지를 `/app/chat.sendMessage` 경로로 발행하고, 메시지에는 `recipient` 필드에 `C`를 지정합니다.
        - 유저 C는 메시지를 `/app/chat.sendMessage` 경로로 발행하고, 메시지에는 `recipient` 필드에 `A`를 지정합니다.
    </aside>
    

- 연결, 구독
    - onConnect : 서버에 연결된 후 호출
    - subscribe : 특정 주제에 대해 메시지 구독
    
    ```jsx
     stompClient.onConnect = (frame) => {
          console.log('Connected: ' + frame);
    
          stompClient.subscribe(`/user/${recipient}/queue/reply`, (message) => {
            setMessages((prevMessages) => [...prevMessages, JSON.parse(message.body)]);
          });
        };
    ```
    
- 오류
    
    stomp 프로토콜 오류가 발생했을 때 오류 처리
    
    ```jsx
    stompClient.onStompError = (frame) => {
      console.error('Broker reported error: ' + frame.headers['message']);
      console.error('Additional details: ' + frame.body);
    };
    
    ```
    
- 활성화, 연결 시작
    
    stomp 클라이언트를 활성화하고 서버와의 연결 시작
    
    ```jsx
    stompClient.activate();
    ```
    
- 연결 해제
    
    stomp 클라이언트를 비활성화하고 서버와의 연결 종료
    
    ```jsx
    stompClient.deactivate();
    ```
    
- 메시지 보내는 함수 예시
    
    ```jsx
      const handleSendMessage = () => {
        const message = {
          sender: username,
          content: newMessage,
          type: 'CHAT',
          recipient: recipient,
        };
        stompClient.publish({ destination: '/app/chat.sendMessage', body: JSON.stringify(message) });
        setNewMessage('');
      };
    ```
    

### 단점

- 자료가 별로 없다

## Websocket

### 설치

`yarn add ws` 

### 단점

- 모바일 크롬에서는 동작을 안함

# 참고

- [socket.io](http://socket.io/)
    
    https://mingule.tistory.com/60
    
    [[https://velog.io/@chanpoong/Socket.io-클라이언트프론트엔드사용법](https://velog.io/@chanpoong/Socket.io-%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C%EC%82%AC%EC%9A%A9%EB%B2%95)](https://velog.io/@chanpoong/Socket.io-%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C%EC%82%AC%EC%9A%A9%EB%B2%95)
    
    https://socket.io/
    
- sockJS
    
    https://github.com/sockjs/sockjs-client
    
    [[https://velog.io/@sarang_daddy/React-채팅하기](https://velog.io/@sarang_daddy/React-%EC%B1%84%ED%8C%85%ED%95%98%EA%B8%B0)](https://velog.io/@sarang_daddy/React-%EC%B1%84%ED%8C%85%ED%95%98%EA%B8%B0)
    
    [[https://velog.io/@along/SockJS-STOMP.JS-사용방법](https://velog.io/@along/SockJS-STOMP.JS-%EC%82%AC%EC%9A%A9%EB%B0%A9%EB%B2%95)](https://velog.io/@along/SockJS-STOMP.JS-%EC%82%AC%EC%9A%A9%EB%B0%A9%EB%B2%95)
    
    [[https://velog.io/@rlawogks2468/React로-Stomp와-Socket을-이용한-채팅방-구현하기](https://velog.io/@rlawogks2468/React%EB%A1%9C-Stomp%EC%99%80-Socket%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%B1%84%ED%8C%85%EB%B0%A9-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)](https://velog.io/@rlawogks2468/React%EB%A1%9C-Stomp%EC%99%80-Socket%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%B1%84%ED%8C%85%EB%B0%A9-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)
    
    [[https://medium.com/@woal9844/stomp-js-를-이용한-websocket-연동-c9f0ef6ab540](https://medium.com/@woal9844/stomp-js-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-websocket-%EC%97%B0%EB%8F%99-c9f0ef6ab540)](https://medium.com/@woal9844/stomp-js-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-websocket-%EC%97%B0%EB%8F%99-c9f0ef6ab540)