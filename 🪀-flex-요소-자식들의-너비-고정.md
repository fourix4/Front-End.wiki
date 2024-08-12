# 문제

이미지 슬라이더를 구현하던 중, display를 flex로 설정한 요소의 자식 요소들이 내가 설정한 `width` 대로 설정되지 않는 문제가 발생했다.

![이미지 슬라이더](https://github.com/user-attachments/assets/00b92913-c245-4099-8573-0a67e252a674)


# 이전 코드

```tsx
<div className='relative mb-20'>
  <div className='overflow-hidden bg-black w-400 h-150 m-middle'>
    <div className='flex' style={style}>
      {imageList.map((image, i) => (
        <img
          key={i}
          src={image}
          className='object-contain w-400 h-150 '
        />
      ))}
    </div>
  </div>
</div>
```

세 번째 `div` 요소에 `flex` 를 주고 그 그 아래 `img` 태그의 너비를 400px로 설정했지만 제대로 설정되지 않았다.

# 해결 방법

부모 요소가 `flex` 인 경우, 자식 요소의 너비를 지정해주어도 기본적으로 내용물에 맞게 조정된다. 자식 요소의 너비를 원하는 픽셀로 고정하고 싶다면 자식 요소에 `flex-shrink: 0` 을 사용하거나 `min-width` 혹은 `max-width` 를 함께 사용하여 자식 요소의 너비를 제한하면 된다.

# 이후 코드

```tsx
<div className='relative mb-20'>
  <div className='overflow-hidden bg-black w-400 h-150 m-middle'>
    <div className='flex' style={style}>
      {imageList.map((image, i) => (
        <img
          key={i}
          src={image}
          className='object-contain **min-w-[400px]** h-150 '
        />
      ))}
    </div>
  </div>
</div>
```

코드에서는 `min-width` 를 400px로 지정했지만, 이 대신 `flex-shirink-0` 을 넣어도 된다.

![이미지 슬라이더6](https://github.com/user-attachments/assets/acbc434c-1648-4dc9-aad3-7b7e22febf8d)


# 참고

- [https://velog.io/@ch9eri/css-display-flex-사용시-크기-줄어드는-것-방지하기](https://velog.io/@ch9eri/css-display-flex-%EC%82%AC%EC%9A%A9%EC%8B%9C-%ED%81%AC%EA%B8%B0-%EC%A4%84%EC%96%B4%EB%93%9C%EB%8A%94-%EA%B2%83-%EB%B0%A9%EC%A7%80%ED%95%98%EA%B8%B0)
- https://wonkang.tistory.com/16