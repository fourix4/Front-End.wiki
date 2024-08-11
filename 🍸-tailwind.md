# 설치

`yarn add -D tailwindcss postcss autoprefixer`

# 설정

`yarn tailwind init -p`

→ `postcss.config.js` 파일과 `tailwind.config.js` 파일 생성

```jsx
// pstcss.config.js

module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

```jsx
// tailwind.config.js

/** @type {import('tailwindcss').Config} */

module.exports = {
  content: ['./src/**/*.{ts,tsx,js,jsx,html}'],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

```css
/* src/index.css */

@tailwind base;
@tailwind components;
@tailwind utilities;
```

`index.css` 파일을 `index.tsx` 파일에 import해주면 된다.

# 확장, 플러그인

- Tailwind CSS IntelliSense : 자동완성을 도와주는 VSC 확장
- HeadWind : 중복된 CSS 작성을 방지하기 위해 스타일의 카테고리 순으로 정렬해주는 플러그인

# 적용

[공식 문서](https://tailwindcss.com/docs/installation)를 참고하여 `className` 속성에 적어주면 된다.

## 임의값 지정(arbitrary values)

tailwind는 `w-1.5` , `h-3` 처럼 크기를 나타내는 값들은 주로 사용되는 숫자만 모아둔다. 이외의 크기를 지정하고 싶을 때에는 대괄호(`[]`)를 이용하여 arbitrary values를 작성한다.

```html
<!-- 변경 전 -->
<header className='w-[393px] h-[60px]'></header>
```

하지만 임의 값들이 많아지면 가독성이 매우 저하될 것 같았다. 그래서 찾아보니, 이 임의 값들을 최소화하는 방법이 있었다.

```jsx
// tailwind.config.js

module.exports = {
  content: ['./src/**/*.{ts,tsx,js,jsx,html}'],
  theme: {
    extend: {
      width: {
        max: '393px',
      },
      height: {
        topbar: '80px',
      },
    },
    colors: {},
  },
  plugins: [],
};
```

`tailwind.config.js` 파일을 이용하여 `theme.extend` 에 사용할 값들을 넣어주었다.

```html
<!-- 변경 후 -->
<header className='w-max h-topbar'>Topbar</header>
```

이전보다 가독성이 훨씬 나아졌다.

<aside>
💡 `theme.colors` 를 추가하면 기존 tailwind css에서 제공해주는 색상을 안 쓰겠다는 의미이다. 그래서 `theme.colors` 가 존재하면 `bg-black` 같은 색이 적용되지 않는다.

</aside>

## 스타일 재사용(@layer)

```html
<button className='bg-alarm w-28 h-28 bg-no-repeat bg-center mr-20 '></button>
<button className='bg-menu w-28 h-28 bg-no-repeat bg-center'></button>
```

버튼의 경우 위와 같이 중복되는 스타일이 적용될 가능성이 높다. 이런 중복을 줄여주는 방법이 있지 않을까?

```css
/* index.css */

@tailwind base;
@tailwind components;
@tailwind utilities;

.button-icon {
  width: 28px;
  height: 28px;
  background-position: center;
  background-repeat: no-repeat;
}
```

위처럼 CSS파일에 사용자 정의 CSS를 추가하여 스타일을 재사용할 수 있다.

또는 아래와 같이 `@layer` 문을 사용하여 tailwind base, components, utilities 레이어에 스타일을 추가할 수 있다.

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .button-icon {
    width: 28px;
    height: 28px;
    background-position: center;
    background-repeat: no-repeat;
  }
}
```

### **tailwind가 base, components, utilities 레이어로 나누는 이유**

```css
<div className="text-red-400">
  <div className="text-blue-400">Hello World</div>
</div>
```

위와 같은 경우 `Hello World` 는 `text-blue-400` 에 의해 파란색으로 표시된다.

```css
<div className="text-red-400 text-blue-400 text-black">Hello world</div>
```

하지만 위와 같은 코드에서는 제일 앞에 있는 `text-red-400` 에 의해 빨간색으로 표시된다.

이런 경우를 관리하기 위해 tailwind는 3개의 레이어로 구분한다.

- `base` 레이어는 리셋 규칙이나 HTML 요소의 기본 스타일을 위한 레이어이다.
- `components` 레이어는 유틸리티로 재저의할 수 있는 클래스 기반 스타일을 위한 레이어이다.
- `utilities` 레이어는 다른 스타일보다 우선으로 하는 소규모 단일 목적 클래스를 위한 레이어이다.

`@layer` 문을 사용하면 선언 순서를 제어하고 특정 클래스를 추가하여 사용할 수 있다. 빌드 시 크기를 줄이기 위해 선언되지 않는 유틸리티 클래스는 제거된다.

1. **base layser**
    
    ```css
    @tailwind base;
    @tailwind components;
    @tailwind utilities;
     
    @layer base {
      h1 {
        @apply text-red-400;
      }
     
      h2 {
        color: red;
      }
    }
    ```
    
    특정 요소에 대한 기본 스타일을 추가할 때 사용되는 레이어이다.
    
    `@apply` 를 사용하면 tailwind 기존 유틸리티 클래스를 사용할 수 있다.
    
2. **components layer**
    
    ```css
    @tailwind base;
    @tailwind components;
    @tailwind utilities;
     
    @layer components {
    	.button-icon {
        @apply w-30 h-30 bg-center bg-no-repeat;
      }
      .button-default {
        @apply w-full h-70;
      }
    }
    ```
    
    카드, 버튼과 같이 재사용성이 높은 유틸리티 클래스를 만들 때 사용되는 레이어이다. 단순히 코드가 깨끗해보이기 위해 사용하는 것보다, 재사용성이 가능한 경우에만 사용을 권장한다.
    
3. **utilities layer**
    
    ```css
    @tailwind base;
    @tailwind components;
    @tailwind utilities;
     
    @layer utilities {
      .content-auto {
        content-visibility: auto;
      }
    }
    ```
    

    tailwind가 제공하지 않은 유틸리티 클래스를 만들 때 사용되는 레이어이다.

- 더 알아보면 좋을 것
    
    twin.macro 동작 원리
    

## Preflight

tailwind를 적용하다보면 브라우저에서 기본적으로 설정하는 스타일과 충돌이 발생할 수 있는데, 이를 피하고자 브라우저에서 기본적인 스타일을 무효화한다. 이러한 코드는 `base` 레이어에 저장되며, config 파일을 통해 비활성화할 수 있다.

```jsx
// tailwind.config.js

module.exports = {
  corePlugins: {
    preflight: false,
  }
}
```

# 참고

- [공식문서](https://tailwindcss.com/docs/installation)
- arbitrary values
    - https://fe-developers.kakaoent.com/2022/220303-tailwind-tips/
    - https://www.youdad.kr/a-basic-guide-to-tailwind-css/
- @layer
    - [https://leesangwondev.vercel.app/tailwind-css-똑똑하게-사용하기](https://leesangwondev.vercel.app/tailwind-css-%EB%98%91%EB%98%91%ED%95%98%EA%B2%8C-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)