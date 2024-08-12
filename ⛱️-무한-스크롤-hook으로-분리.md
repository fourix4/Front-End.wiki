# 리팩토링을 결심한 이유

메인 페이지와 마이 페이지에서 같은 방식으로 무한 스크롤 기능을 사용한다. 많은 부분의 코드가 겹치고 가독성을 해치기 때문에 훅으로 빼기로 결정했다.

# 이전 코드

```tsx
// src/components/StudyCafeList/StudyCafeList.tsx

interface StudyCafeListPropTypes {
  filter: CityFilterTypes;
  studycafeClick: (
    e: React.MouseEvent<HTMLDivElement, MouseEvent>,
    id: number,
    name: string,
  ) => void;
}

const StudyCafeList: React.FC<StudyCafeListPropTypes> = ({
  filter,
  studycafeClick,
}) => {
  const [studycafeList, setStudycafeList] = useState<StudyCafeListTypes[]>([]);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(false);
  const elementRef = useRef(null);

  // 4. 관찰 대상이 관찰되었을 경우 데이터 불러오기
  const fetchGetStudycafe = async () => {
    const rawData = await getStudycafeList(filter, page);
    const data = getStudycafeListData(rawData);

    if (data.length === 0) {
      setHasMore(false);
      return;
    }

    setStudycafeList(prev => [...prev, ...data]);
    setPage(prev => prev + 1);
  };

  // 3. 관찰 대상이 관찰되었을 경우 실행하는 함수
  const observerCallback = (entries: Array<IntersectionObserverEntry>) => {
    const firstEntry = entries[0];

    if (firstEntry.isIntersecting && hasMore) {
      fetchGetStudycafe();
    }
  };

  // 2. intersectionObserver 선언, 관찰 시작/실행/종료
  useEffect(() => {
    const observer = new IntersectionObserver(observerCallback);

    if (elementRef.current) {
      observer.observe(elementRef.current);
    }

    return () => {
      if (elementRef.current) {
        observer.unobserve(elementRef.current);
      }
    };
  }, [hasMore, page]);

  // 1. 초기 데이터 받아오기, hasMore를 true로
  useEffect(() => {
    const { city, country, town } = filter;

    if (city === '시' && country === '군/구' && town === '동') {
      return;
    }

    (async () => {
      const rawData = await getStudycafeList(filter, page);

      setStudycafeList(getStudycafeListData(rawData));
    })();

    setHasMore(true);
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
            className='flex items-center p-20 border-b studycafe h-140 border-light-gray'
          >
            <img className='mr-20 w-100 h-100' src={cafeImage} />
            <div>
              <div className='mb-10 text-16'>{cafeName}</div>
              <div className='text-12'>{address}</div>
            </div>
          </div>
        ),
      )}
      {hasMore && (
        <div ref={elementRef}>
          <img src={loading} className='w-50 h-50 m-middle'></img>
        </div>
      )}
    </div>
  );
};

export default StudyCafeList;
```

```tsx
// src/pages/MyPage/MyPage.tsx

interface UserInfoTypes {
  userName: string;
  email: string;
}

const MyPage: React.FC = () => {
  ...
  const [history, setHistory] = useState<BookingHistoryTypes[]>([]);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(false);
  const elementRef = useRef(null);
  
  // 4. 관찰 대상이 관찰되었을 경우 데이터 불러오기
  const fetchGetHistory = async () => {
    const rawData = await getBookingHistorySelectDate(startTime, endTime, page);
    const data = getDateHistory(rawData);

    if (data.length === 0) {
      setHasMore(false);
      return;
    }

    setHistory(prev => [...prev, ...data]);
    setPage(prev => prev + 1);
  };

  // 3. 관찰 대상이 관찰되었을 경우 실행하는 함수
  const observerCallback = (entries: Array<IntersectionObserverEntry>) => {
    const firstEntry = entries[0];

    if (firstEntry.isIntersecting && hasMore) {
      fetchGetHistory();
    }
  };

  // 2. intersectionObserver 선언, 관찰 시작/실행/종료
  useEffect(() => {
    const observer = new IntersectionObserver(observerCallback);

    if (elementRef.current) {
      observer.observe(elementRef.current);
    }

    return () => {
      if (elementRef.current) {
        observer.unobserve(elementRef.current);
      }
    };
  }, [hasMore, page]);

  ...

  // 1. 초기 데이터 받아오기, hasMore를 true로
  const dateSearchClick = async (
    e: React.MouseEvent<HTMLButtonElement, MouseEvent>,
  ) => {
    e.preventDefault();

    if (!startTime.year || !endTime.year) {
      return;
    }

    if (
      +`${startTime.year}${startTime.month}${startTime.date}` >
      +`${endTime.year}${endTime.month}${endTime.date}`
    ) {
      alert('유효한 범위를 입력해주세요');
      return;
    }

    const rawData = await getBookingHistorySelectDate(startTime, endTime, page);
    const data = getDateHistory(rawData);

    setHistory(data);
    setIsDateSearch(true);
    setHasMore(true);
  };

  return (
    <>
      <Topbar />
      <div>
	      ...
        <div className='min-h-300 h-600 overflow-y-auto'>
          {history.map((historyData, i) => (
            <BookingHistory key={i} historyData={historyData} />
          ))}
          {hasMore && (
            <div ref={elementRef}>
              <img src={loading} className='w-50 h-50 m-middle'></img>
            </div>
          )}
        </div>
        ...
      </div>
    </>
  );
};

export default MyPage;

```

`page` , `hasMore` , `elementRef` , `observerCallback` , `useEffect(()=>{}, [hasMore, page])` 부분이 겹친다.

# 리팩토링 계획

## 1차 리팩토링 계획

1. useInfiniteScroll 훅에 `elementRef` , fetch 실행함수를 전달해준다.
2. useInfiniteScroll은 받아온 매개변수들로 옵저버를 실행시킨다.
3. `page` 와 `hasMore` , `setHasMore` 를 반환한다.

```tsx
// src/pages/MyPage/MyPage.tsx

const [page, hasMore, setHasMore] = useInfiniteScroll(
  elementRef,
  fetchGetHistory,
);

async function fetchGetHistory() {
  const rawData = await getBookingHistorySelectDate(startTime, endTime, page);
  const data = getDateHistory(rawData);

  if (data.length === 0) {
    setHasMore(false);
    return;
  }

  setHistory(prev => [...prev, ...data]);
}
```

처음에는 위와 같이 코드를 작성했으나, `fetchGetHistory` 가 선언되기 전에 `useInfiniteScroll` 의  파라미터로 사용된다는 문제가 발생했다. 그렇다고 `fetchGetHistroy` 를 위로 올리자니, `fetchGetHistory` 함수 안에서 `page` 를 사용하기 때문에 올릴 수도 없었다.

그래서 `page` 와 `hasMore` 은 컴포넌트에서 관리하고, 훅에 파라미터로 넘겨주기로 했다.

## 2차 리팩토링 계획

1. useInfiniteScroll 훅에 `elementRef` , fetch 실행함수, `page` , `hasMore` 을 전달해준다.
2. useInfiniteScroll은 받아온 매개변수들로 옵저버를 실행시킨다.

# 이후 코드

```tsx
// src/pages/MyPage/MyPage.tsx

interface UserInfoTypes {
  userName: string;
  email: string;
}

const MyPage: React.FC = () => {
  ...
  const [history, setHistory] = useState<BookingHistoryTypes[]>([]);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(false);
  const elementRef = useRef(null);

  // 4. 관찰 대상이 관찰되었을 경우 데이터 불러오기
  const fetchGetHistory = async () => {
    const rawData = await getBookingHistorySelectDate(startTime, endTime, page);
    const data = getDateHistory(rawData);

    if (data.length === 0) {
      setHasMore(false);
      return;
    }

    setHistory(prev => [...prev, ...data]);
    setPage(prev => prev + 1);
  };

  useInfiniteScroll(elementRef, fetchGetHistory, page, hasMore);

  ...
	
  // 1. 초기 데이터 받아오기, hasMore를 true로
  const dateSearchClick = async (
    e: React.MouseEvent<HTMLButtonElement, MouseEvent>,
  ) => {
    e.preventDefault();

    if (!startTime.year || !endTime.year) {
      return;
    }

    if (
      +`${startTime.year}${startTime.month}${startTime.date}` >
      +`${endTime.year}${endTime.month}${endTime.date}`
    ) {
      alert('유효한 범위를 입력해주세요');
      return;
    }

    const rawData = await getBookingHistorySelectDate(startTime, endTime, page);
    const data = getDateHistory(rawData);

    setHistory(data);
    setIsDateSearch(true);
    setHasMore(true);
  };

  return (
    <>
      <Topbar />
      <div>
	      ...
        <div className='min-h-300 h-600 overflow-y-auto'>
          {history.map((historyData, i) => (
            <BookingHistory key={i} historyData={historyData} />
          ))}
          {hasMore && (
            <div ref={elementRef}>
              <img src={loading} className='w-50 h-50 m-middle'></img>
            </div>
          )}
        </div>
        ...
      </div>
    </>
  );
};

export default MyPage;

```

```tsx
// src/hooks/useInfiniteScroll.ts

import { useEffect } from 'react';

const useInfiniteScroll = (
  elementRef: React.MutableRefObject<null>,
  fetchCallback: () => Promise<void>,
  page: number,
  hasMore: boolean,
) => {
  // 3. 관찰 대상이 관찰되었을 경우 실행하는 함수
  const observerCallback = (entries: Array<IntersectionObserverEntry>) => {
    const firstEntry = entries[0];

    if (firstEntry.isIntersecting && hasMore) {
      fetchCallback();
    }
  };

  // 2. intersectionObserver 선언, 관찰 시작/실행/종료
  useEffect(() => {
    const observer = new IntersectionObserver(observerCallback);

    if (elementRef.current) {
      observer.observe(elementRef.current);
    }

    return () => {
      if (elementRef.current) {
        observer.unobserve(elementRef.current);
      }
    };
  }, [hasMore, page]);
};

export default useInfiniteScroll;
```