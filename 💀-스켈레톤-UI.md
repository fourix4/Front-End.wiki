# 스켈레톤 UI

스켈레톤 UI란 데이터가 로드되는 동안 사용자에게 보이게 될 화면을 대략적으로 보여주는 빈 레이아웃을 의미한다.

스켈레톤 UI는 실제 콘텐츠의 구조와 유사해야 한다. 사용자가 실제 콘텐츠가 어떻게 표시될지 대략적으로 예상할 수 있도록 해야 한다.

## 스켈레톤 UI를 적용하는 이유

스켈레톤 UI는 사용자에게 기다린다는 인식을 줄여주는 역할을 한다. 단순히 흰색 화면만 보여주게 된다면 사용자는 콘텐츠를 기다리다가 쉽게 지치고 지루함을 느끼므로 이탈률이 증가하게 될 것이다. 이를 방지하기 위해 스켈레톤 UI를 적용한다.

# lazy와 Suspense

스켈레톤 UI를 적용하기 위해 React의 lazy함수와 Suspense를 이용할 것이다. 이에 대한 학습 내용은 따로 정리해두었다.

[[🥱 React lazy와 Suspense]]

# 스켈레톤 UI 적용하기

우리 프로젝트에 스켈레톤 UI를 적용하는 과정의 개요는 다음과 같다.

1. 애니메이션이 적용된 스켈레톤 컴포넌트 생성
2. 만들어놓은 스켈레톤 컴포넌트를 사용하여 실제 콘텐츠의 구조와 유사한 구조의 스켈레톤 컴포넌트 생성
3. lazy 함수와 Suspense 컴포넌트로 스켈레톤 컴포넌트 적용

## 적용 전

![스켈레톤 UI](https://github.com/user-attachments/assets/382d7b1e-9e9f-451e-8cae-84a35367a4de)

짧은 시간이지만 빈 화면에서 바로 스터디카페 목록이 표시된다.

```tsx
// src/components/StudyCafeList/StudyCafeList.tsx

...

const StudyCafeList: React.FC<StudyCafeListPropTypes> = ({
  filter,
  studycafeClick,
}) => {
  const [studycafeList, setStudycafeList] = useState<StudyCafeListTypes[]>([]);
  
  ...

  useEffect(() => {
    // filter가 바뀔 때마다 데이터 요청,
    // setStudycafeList 함수를 사용하여 studycafeList 상태 변경
  }, [filter]);

  return (
    <div>
      {studycafeList.map(
        (
          { cafe_id: id, cafe_name: cafeName, address, cafe_image: cafeImage },
          i,
        ) => (
          <div
            key={i}
            onClick={e => studycafeClick(e, id, cafeName)}
            className='flex justify-center border-b cursor-pointer h-140 border-light-gray'
          >
            <div className='flex items-center w-full p-20 sm:w-smWeb lg:w-lgWeb'>
              <img
                className='mr-20 w-100 h-100'
                src={cafeImage}
                referrerPolicy='no-referrer'
              />
              <div>
                <div className='mb-10 text-16'>{cafeName}</div>
                <div className='text-12'>{address}</div>
              </div>
            </div>
          </div>
        ),
      )}
      
      ...
      
    </div>
  );
};

export default StudyCafeList;
```

## 1. Skeleton 컴포넌트 생성

```tsx
// src/skeletons/Skeleton.tsx

interface SkeletonPropTypes {
  width: string;
  height?: string;
  rounded?: 'rounded-default' | 'rounded-none' | 'rounded-full' | 'rounded-sm';
  className?: string;
}

const Skeleton = ({
  width,
  height = 'h-20',
  rounded = 'rounded-default',
  className = '',
}: SkeletonPropTypes) => {
  return (
    <div
      className={`bg-bright-gray animate-pulse ${width} ${height} ${rounded} ${className}`}
    ></div>
  );
};

export default Skeleton;
```

애니메이션이 적용된 `Skeleton` 컴포넌트를 생성한다. props로 높이, border-radius(rounded), 그 외의 스타일을 전달받는다.

## 2. 실제 콘텐츠의 구조와 유사한 구조의 스켈레톤 컴포넌트 생성

```tsx
// src/skeletons/StudyCafeSkeleton.tsx

import Skeleton from './Skeleton';

const StudyCafeSkeleton = () => {
  return (
    <div className='flex items-center justify-center h-140'>
      <div className='flex items-center w-full p-20 sm:w-smWeb lg:w-lgWeb'>
        <Skeleton
          width='w-100'
          height='h-100'
          rounded='rounded-none'
          className='mr-20'
        />
        <div>
          <Skeleton width='w-100' className='mb-10' />
          <Skeleton width='w-150' />
        </div>
      </div>
    </div>
  );
};

export default StudyCafeSkeleton;
```

1번에서 만들어놓은 `Skeleton` 컴포넌트를 이용하여 실제 콘텐츠 구조와 유사한 구조의 스켈레톤 컴포넌트를 생성한다. 해당 컴포넌트의 모습은 다음과 같다.(실제 화면에서는 하얀색으로 깜빡이는 애니메이션이 적용된다.)

![image](https://github.com/user-attachments/assets/63665ed4-38df-4228-8a5c-40399e2f235e)

## 3. lazy 함수와 Suspense 컴포넌트로 스켈레톤 컴포넌트 적용

1. 하위 코드를 컴포넌트로 분리
    
    ```tsx
    // src/components/Studycafe/Sutdycafe.tsx
    
    ...
    
    const Studycafe: React.FC<StudycafePropTypes> = ({
      studycafeClick,
      studycafeList,
    }) => {
      return (
        <>
          {studycafeList.map((cafe, i) => (
            <div
              key={i}
              onClick={e => studycafeClick(e, cafe.cafe_id, cafe.cafe_name)}
              className='flex justify-center border-b cursor-pointer h-140 border-light-gray'
            >
              <div className='flex items-center w-full p-20 sm:w-smWeb lg:w-lgWeb'>
                <img
                  className='mr-20 w-100 h-100'
                  src={cafe.thumbnail}
                  referrerPolicy='no-referrer'
                />
                <div>
                  <div className='mb-10 text-16'>{cafe.cafe_name}</div>
                  <div className='text-12'>{cafe.address}</div>
                </div>
              </div>
            </div>
          ))}
        </>
      );
    };
    
    export default Studycafe;
    ```
    
    이전 코드에서 Array.map 으로 return되는 태그들을 `Studycafe` 라는 컴포넌트로 분리해주었다.
    
2. lazy 함수로 `Studycafe` 컴포넌트 불러오기
    
    ```tsx
    // src/components/StudyCafeList/StudyCafeList.tsx
    
    ...
    
    // 1. lazya 함수로 동적 import
    const Studycafe = lazy(() => import('../Studycafe/Studycafe'));
    
    const StudyCafeList: React.FC<StudyCafeListPropTypes> = ({
      filter,
      studycafeClick,
    }) => {
      const [studycafeList, setStudycafeList] = useState<StudyCafeListTypes[]>([]);
    
      ...
    
      useEffect(() => {
        // filter가 바뀔 때마다 데이터 요청,
        // setStudycafeList 함수를 사용하여 studycafeList 상태 변경
      }, [filter]);
    
      return (
        <div>
          {/* 2. Studycafe 컴포넌트 적용 */}
          {studycafeList.length !== 0 && (
            <Studycafe
              studycafeClick={studycafeClick}
              studycafeList={studycafeList}
            />
          )}
    
          ...
          
        </div>
      );
    };
    
    export default StudyCafeList;
    ```
    
3. Suspense fallback 속성으로 `StudyCafeSkeleton` 컴포넌트 주기
    
    ```tsx
    // src/components/StudyCafeList/StudyCafeList.tsx
    
    ...
    
    const Studycafe = lazy(() => import('../Studycafe/Studycafe'));
    
    const StudyCafeList: React.FC<StudyCafeListPropTypes> = ({
      filter,
      studycafeClick,
    }) => {
      const [studycafeList, setStudycafeList] = useState<StudyCafeListTypes[]>([]);
    
      ...
    
      useEffect(() => {
        // filter가 바뀔 때마다 데이터 요청,
        // setStudycafeList 함수를 사용하여 studycafeList 상태 변경
      }, [filter]);
    
      return (
        <div>
          {/* Suspense 적용 */}
          {studycafeList.length !== 0 && (
            <Suspense fallback={<StudyCafeSkeleton />}>
              <Studycafe
                studycafeClick={studycafeClick}
                studycafeList={studycafeList}
              />
            </Suspense>
          )}
    
          ...
          
        </div>
      );
    };
    
    export default StudyCafeList;
    ```
    

## 적용 후

![스켈레톤 UI 2](https://github.com/user-attachments/assets/fd607755-4b0c-4b17-b0fd-ecc7ffbd0377)

로딩되는 동안 회색 스켈레톤 UI가 표시된다.

```tsx
// src/components/StudyCafeList/StudyCafeList.tsx

...

const Studycafe = lazy(() => import('../Studycafe/Studycafe'));

const StudyCafeList: React.FC<StudyCafeListPropTypes> = ({
  filter,
  studycafeClick,
}) => {
  const [studycafeList, setStudycafeList] = useState<StudyCafeListTypes[]>([]);

  ...

  useEffect(() => {
    // filter가 바뀔 때마다 데이터 요청,
    // setStudycafeList 함수를 사용하여 studycafeList 상태 변경
  }, [filter]);

  return (
    <div>
      {studycafeList.length !== 0 && (
        <Suspense fallback={<StudyCafeSkeleton />}>
          <Studycafe
            studycafeClick={studycafeClick}
            studycafeList={studycafeList}
          />
        </Suspense>
      )}

      ...
      
    </div>
  );
};

export default StudyCafeList;
```

# 참고

- https://designbase.co.kr/dictionary/skeleton-ui/
- https://velog.io/@tech-hoon/skeleton-ui