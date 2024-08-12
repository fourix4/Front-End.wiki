# 문제

```tsx
{seats.map(seat => (
  <button
    key={seat.seat_number}
    onClick={e => seatClick(e, seat.seat_id, SEAT_TYPE.SEAT)}
    className={`absolute w-50 h-50 left-[${SEATINGCHART[cafeId][seat.seat_number].x}px] top-[${SEATINGCHART[cafeId][seat.seat_number].y}px] border-[1px] ${isClicked && selectedSeat.id === seat.seat_id && selectedSeat.type === SEAT_TYPE.SEAT ? 'bg-dark-gray' : ''}`}
  >
    {seat.seat_number}
  </button>
))}
```

위와 같이 className에 `left-[${SEATINGCHART[cafeId][seat.seat_number].x}px]` 과 `top-[${SEATINGCHART[cafeId][seat.seat_number].y}px]` 를 작성했다. x, y 좌표값을 가져와서 해당 위치에 버튼을 놓는 코드이다.

![image](https://github.com/user-attachments/assets/908cfea5-e30d-4737-83b1-d2610ee8e311)
실행된 화면을 보면 `4A` 가 `3A` 와 `5A` 사이에 있는 칸에 들어가야 하는데 제대로 들어가지 않았다.

![image](https://github.com/user-attachments/assets/e202c4a5-50f5-499c-9c12-0d9e6c27ef5f)

개발자 도구를 이용하여 봤을 때는 각각 `50px`, `350px` 로 제대로 들어가 있었다. 

```tsx
{seats.map(seat => (
  <button
    key={seat.seat_number}
    onClick={e => seatClick(e, seat.seat_id, SEAT_TYPE.SEAT)}
    className={`absolute w-50 h-50 left-[${SEATINGCHART[cafeId][seat.seat_number].x}px] **top-[350px]** border-[1px] ${isClicked && selectedSeat.id === seat.seat_id && selectedSeat.type === SEAT_TYPE.SEAT ? 'bg-dark-gray' : ''}`}
  >
    {seat.seat_number}
  </button>
))}
```

위와 같이 `top` 을 `350px` 로 변경하고 저장한 후(**로 표시)

![image](https://github.com/user-attachments/assets/fb08e92b-9dd1-4e97-b5a4-26cd8fd8e247)

실행된 화면을 보면 모든 버튼 요소들에 `top-[350px]` 이 적용되었다.

```tsx
{seats.map(seat => (
  <button
    key={seat.seat_number}
    onClick={e => seatClick(e, seat.seat_id, SEAT_TYPE.SEAT)}
    className={`absolute w-50 h-50 left-[${SEATINGCHART[cafeId][seat.seat_number].x}px] top-[${SEATINGCHART[cafeId][seat.seat_number].y}px] border-[1px] ${isClicked && selectedSeat.id === seat.seat_id && selectedSeat.type === SEAT_TYPE.SEAT ? 'bg-dark-gray' : ''}`}
  >
    {seat.seat_number}
  </button>
))}
```

그리고 다시 맨 처음 코드로 변경하고 저장 버튼을 누르면

![image](https://github.com/user-attachments/assets/98b09395-5b2a-4550-b0bf-89aa7381d803)

**`4A` 가 갑자기 제대로 된 위치로 찾아간다.** 중간에 임의의 값으로 바꾸고, 다시 원래의 코드로 돌아온 것 뿐이다. 코드의 변화가 없는데도 왜 아까는 안 되고 지금은 되는 걸까?

```tsx
<button className='absolute w-50 h-50 left-[50px] top-[500px] border-2'></button>
```

임의의 버튼을 하나 만들고, 변수가 아닌 상수값을 넣어주어 확인해보았다.

![image](https://github.com/user-attachments/assets/5254289a-2d73-42b8-b01c-e0c359a1d21d)

맨 밑에 있는 검은색 테두리의 빈 칸이 임의의 버튼이다. 이 버튼에는 `left` 와 `top` 이 제대로 적용되었다. 달라진 건 변수이냐 상수이냐의 차이이기 때문에 **tailwind의 임의 값(arbitrary value)과 관련한 오류라고 생각했다.**

# 원인

[공식문서](https://v2.tailwindcss.com/docs/just-in-time-mode#arbitrary-value-support)를 참고했다.

![image](https://github.com/user-attachments/assets/0e5820ca-7681-46d7-8eef-7b01588b7f5f)

tailwind에서는 클래스를 올바르게 감지할 수 있도록 클래스가 완전한 문자열로 존재해야 한다고 한다.

![image](https://github.com/user-attachments/assets/11bde5ee-b469-462f-9a81-7caf213b70de)

또, tailwind에서는 클라이언트 런타임이 포함되지 않으므로, 빌드 시 정적으로 추출 가능해야 하며 임의의 동적 값에 의존할 수 없다고 한다.

![image](https://github.com/user-attachments/assets/ced903ab-5fcd-40e7-a172-a4dae15e4aee)

이럴 때는 인라인 스타일을 사용하거나 CSS-in-JS 방식을 사용하면 된다.

- 인라인 스타일 : `<p style=”color: red; background-color: yellow”></p>`
- CSS-in-JS : styled-component, emotion

# 해결

나의 경우 인라인 스타일로 해결했다.

```tsx
{seats.map(seat => (
  <button
    key={seat.seat_number}
    onClick={e => seatClick(e, seat.seat_id, SEAT_TYPE.SEAT)}
    style={{
      top: `${SEATINGCHART[cafeId][seat.seat_number].y}px`,
      left: `${SEATINGCHART[cafeId][seat.seat_number].x}px`,
    }}
    className={`absolute w-50 h-50  border-[1px] ${isClicked && selectedSeat.id === seat.seat_id && selectedSeat.type === SEAT_TYPE.SEAT ? 'bg-dark-gray' : ''}`}
  >
    {seat.seat_number}
  </button>
))}
```

![image](https://github.com/user-attachments/assets/b8800b50-a317-4863-a062-0d2eee77ce9e)

모든 버튼들이 정확한 위치에 그려졌다.

# 참고

- https://stackoverflow.com/questions/70584680/problem-with-arbitrary-values-on-tailwind-with-react
- 공식 문서 : https://v2.tailwindcss.com/docs/just-in-time-mode#arbitrary-value-support