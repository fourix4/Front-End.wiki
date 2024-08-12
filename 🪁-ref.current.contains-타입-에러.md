# 문제

```tsx
useEffect(() => {
  const handleFocus = (e: MouseEvent) => {
    if (
      seatsRef &&
      seatsRef.current &&
      !seatsRef.current.contains(e.target)
    ) {
      setIsClicked(false);
    }
  };

  document.addEventListener('mousedown', handleFocus);

  return () => {
    document.removeEventListener('mousedown', handleFocus);
  };
}, [seatsRef]);
```

특정 영역 이외의 부분을 클릭했을 때의 동작을 지정하고 싶어서 마우스 이벤트를 적용하려고 했는데 `e.target` 에서 오류가 났다.

![image](https://github.com/user-attachments/assets/92f39580-c24f-4ad0-9d77-7311083e8bc5)

# 원인

`seatsRef.current.contains` 메소드에서는 `Node` 혹은 `null` 타입만 인자로 받기 때문에 `EventTarget` 타입인 `e.target` 은 인자로 전달할 수 없다.

# 해결

```tsx
useEffect(() => {
  const handleFocus = (e: MouseEvent) => {
    if (
      seatsRef &&
      seatsRef.current &&
      !seatsRef.current.contains(e.target as HTMLDivElement)
    ) {
      setIsClicked(false);
    }
  };

  document.addEventListener('mousedown', handleFocus);

  return () => {
    document.removeEventListener('mousedown', handleFocus);
  };
}, [seatsRef]);
```

`as` 키워드를 사용하여 `e.target` 이 `HTMLDivElement` 타입이라는 것을 명시해주었다.

# 참고

- [https://velog.io/@tjdus9839/onClick-addEventListener에-타입-지정하는-방법](https://velog.io/@tjdus9839/onClick-addEventListener%EC%97%90-%ED%83%80%EC%9E%85-%EC%A7%80%EC%A0%95%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)