# 문제

```tsx
<img src={seatingChart} className='min-w-800 w-full h-full object-none'/>
```

서버에서 받아온 이미지 주소를 `src` 속성에 적용했지만 아래와 같이 이미지가 정상적으로 나오지 않았다.

![image](https://github.com/user-attachments/assets/01e386db-579c-4772-b672-55421ad2e0f0)

서버에서 받아온 이미지 주소는 다음과 같다.

```
https://postfiles.pstatic.net/MjAyNDA3MjlfMjk2/MDAxNzIyMjYzMjg1Mjc3.wz8CEjjnhqBOBM_VEhS1mIxl_q-Ncz4ftLGlpq3DNJUg.KbucfgXhJGlNA_kwpvPd6TDVH6wrQ4LxFSb5dmLe9RYg.PNG/seatchart.png?type=w773
```

해당 링크를 들어갔을 때 이미지가 잘 나오는 것을 볼 수 있다. 서버에서 이미지를 받아오는 데에는 문제가 없다는 뜻이다.

# 원인

개발 서버는 `http://localhost:3000` 을 사용하고 있다. 하지만 이미지는 `https` 를 사용하고 있다.

HTTP 요청을 할 때 민감한 정보들이 노출되는 것을 방지하기 위해 Referer Policy가 적용되는데, 이 정책 때문에 외부 이미지 소스를 가져올 수 없는 것이다.

# 해결

```tsx
<img src={seatingChart}
	**referrerPolicy='no-referrer'**
	className='min-w-800 w-full h-full object-contain'
/>
```

위처럼 `referrerPolicy` 를 `no-referrer` 로 설정하여 해결했다.

![image](https://github.com/user-attachments/assets/10682280-66a0-432b-ba7c-3c597edda909)

# 참고

- https://ormakway.tistory.com/26
- [https://velog.io/@sejinkim/Referrer-Policy의-이해](https://velog.io/@sejinkim/Referrer-Policy%EC%9D%98-%EC%9D%B4%ED%95%B4)
- https://kku-jun.tistory.com/48
- https://scshim.tistory.com/168