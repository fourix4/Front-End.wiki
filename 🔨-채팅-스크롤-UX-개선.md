## 스크롤 UX 개선

### `내가 보낸 채팅`

- useEffect안에 isSending이 true일 떄 항상 아래로 스크롤 하도록 하였다.

```jsx
 const handleSendMessage = (e: React.FormEvent<HTMLFormElement>) => {
		// ...
		
    setIsSending(true);
};

useEffect(() => {
  if (isAtBottom || isSending) {
    scrollToBottom();
    setIsSending(false);
  }
}, [chatting]);
```

### `상대방이 보낸 채팅`

1.  화면 아래쪽을 보고 있을 때

```jsx
const checkIfAtBottom = () => {
  if (messagesEndRef.current && chatContainerRef.current) {
    const messagesEndRect = messagesEndRef.current.getBoundingClientRect();
    const chatContainerRect =
      chatContainerRef.current.getBoundingClientRect();
    const isBottom = messagesEndRect.top <= chatContainerRect.bottom + 450;

    setIsAtBottom(isBottom);
    if (isBottom) {
      setHasNewMessage(false);
    }
  }
};

useEffect(() => {
  if (isAtBottom || isSending) {
    scrollToBottom();
    setIsSending(false);
  }
}, [chatting]);
```

`messagesEndRef:` 채팅 맨 아래쪽에 위치된 요소

`chatContainerRef`: 보여지는 채팅방 요소

두 ref의 top, bottom 값을 계산해서 지금 보고있는 화면이 아래쪽인지 아닌지를 판단해서 isAtBottom값을 변경시킨다.

isAtBottom이 true일 때 스크롤 시켜준다.

1. 화면 위쪽을 보고있을 때 (채팅을 스크롤해서 위쪽의 채팅을 보고있을 때)

```jsx
client.onConnect = (frame: Frame) => {
	
	// ...

  if (!isAtBottom) {
    setHasNewMessage(true);
  }
};
```

새로운 메시지가 왔다는 hasNewMessage값을 true로 바꾼다.

```jsx
{hasNewMessage && !isAtBottom && (
  <div
    onClick={() => scrollToBottom('smooth')}
    className='fixed px-8 py-4 text-white transform -translate-x-1/2 cursor-pointer rounded-default text-10 bottom-77 left-1/2 bg-blue'
  >
    새로운 메시지
  </div>
)}
```

입력 input 위에 새로운 채팅이 있고 아래쪽을 보고있지 않을 때 새로운 메시지라는 알림을 띄워준다.

<img width="731" alt="new chat" src="https://github.com/user-attachments/assets/3fb4fa6f-719f-4219-8147-2c62e5164991">



알림을 클릭하면 아래쪽으로 스크롤된다.