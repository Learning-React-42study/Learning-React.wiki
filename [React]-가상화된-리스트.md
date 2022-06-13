# 지난 시간 복습 | 렌더 프롭

- 모든 요청은 3가지 상태(성공, 로딩, 에러 상황)를 처리해야함 → 재사용 가능
- 재사용의 방법으로는 hook이나 컴포넌트, 서스펜스 등으로 처리할 수 있는데 이 때 렌더 프롭이라는 개념이 나옴
- 렌더 프롭이란 프로퍼티로 전달되는 렌더링될 컴포넌트
    - 특정 조건이 만족될 때 렌더링 됨 (ex. 성공시 렌더링, 에러시 렌더링, 로딩시 렌더링)
    - 비동기 컴포넌트의 재사용성을 극대화 하고싶을 때 사용
- 렌더 프롭을 이용해 재사용 가능한 List컴포넌트를 만들었음
    - 뼈대는 만들어 봤으니 더 나은 것을 만져보자

# 가상화된 리스트

- 리스트의 크기가 매우 클 때
    - 구글 검색 결과
    - 에어비엔비 숙소 목록
- 화면에 볼 수 있는 요소(+ 위아래로 여유분을 오프스크린으로 렌더링)만을 렌더링
    - 스크롤 시 이미 보여준 결과를 언마운트
    - 이런 기법을 윈도잉(windowing)이나 가상화(virtualization)라고 함
- 가상화된 리스트 컴포넌트로 유명한 것은 react-window와 react-virtualized가 있음
- 리액트 네이티브에도FlatList라는 가상화된 리스트가 포함되어 있음
- 직접 가상화된 리스트를 구현할 일은 잘 없지만 사용하는 방법은 알아둬야함

## 대용량 리스트를 렌더링

### 한번에 모두 렌더링하기

```jsx
// 대용량 더미데이터 라이브러리 faker 설치
yarn add @faker-js/faker --dev
```

```jsx
// App.js
import { faker } from "@faker-js/faker";
import List from "./List";

const bigList = [...Array(5000)].map(() => ({
  name: faker.name.findName(),
  email: faker.internet.email(),
  avatar: faker.internet.avatar(),
}));

export default function App() {
  const renderItem = (item) => (
    <div style={{ display: "flex" }}>
      <img src={item.avatar} art={item.name} width={50} />
      <p>
        {item.name} - {item.email}
      </p>
    </div>
  );
  return (
    <List
      data={bigList}
      renderEmpty={<p>no items in list</p>}
      renderItem={renderItem}
    />
  );
}
```

- 리액트와 최신 브라우저의 성능 향상으로 어느정도수준까지는 짧은 시간안에 렌더링되지만 윈도잉을 사용하는 것이 더 효율적

### FixSizeList 컴포넌트를 이용한 윈도잉(가상화)

```jsx
// 가상화된 리스트를 렌더링할 때 사용할 수 있는 컴포넌트 제공하는 라이브러리
yarn add react-window
```

```jsx
import { faker } from "@faker-js/faker";
import { FixedSizeList } from "react-window";

const bigList = [...Array(5000)].map(() => ({
  name: faker.name.findName(),
  email: faker.internet.email(),
  avatar: faker.internet.avatar(),
}));

export default function App() {
  const renderRow = ({ index, style }) => (
    <div style={{ ...style, ...{ display: "flex" } }}>
      <img src={bigList[index].avatar} art={bigList[index].name} width={50} />
      <p>
        {bigList[index].name} - {bigList[index].email}
      </p>
    </div>
  );
  return (
    <FixedSizeList
      height={window.innerHeight}
      width={window.innerWidth}
      itemCount={bigList.length}
      itemSize={50}
    >
      {renderRow}
    </FixedSizeList>
  );
}
```

- List 컴포넌트를 사용했을 때와는 다르게 렌더프롭을 children으로 전달함(이 패턴도 자주 사용한다고 함)
- 렌더링 속도가 리스트의 크기에 크게 영향 받지 않음

## 재사용 고도화 | fetch hooks 만들기

```jsx
import { useState, useEffect } from "react";

export default function useFetch(uri) {
  const [data, setData] = useState();
  const [error, setError] = useState();
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (!uri) return;
    fetch(uri)
      .then(rawdata => rawdata.json)
      .then(setData)
      .then(() => setLoading(false))
      .catch(setError);
  }, [uri]);

  return { loading, data, error };
}
```

## 재사용 고도화 | fetch component 만들기

- 자주 반복되는 렌더링 패턴이 있거나 일관성 있는 로딩,에러 처리를 위해 컴포넌트 생성

```jsx
import React, { useState, useEffect } from "react";

function useFetch(uri) {
  const [data, setData] = useState();
  const [error, setError] = useState();
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (!uri) return;
    fetch(uri)
      .then(rawdata => rawdata.json)
      .then(setData)
      .then(() => setLoading(false))
      .catch(setError);
  }, [uri]);

  return { loading, data, error };
}

export default function Fetch({
  uri,
  renderSuccess,
  loadingFallback = <p>loading...</p>,
  renderError = error => <pre>{JSON.stringify(error, null, 2)}</pre>
}) {
  const { loading, data, error } = useFetch(uri);
  if (loading) return loadingFallback;
  if (error) return renderError(error);
  if (data) return renderSuccess({ data });
}
```

- 추상화를 구축하는데에 드는 비용과 추상화가 주는 효과 사이에서 적절한 타협 필요

# 여러 요청 처리

## 폭포수(waterfall) 요청

- 여러 요청중에서 이전 요청이 완료되어야 다음 요청이 시작됨
- 구글크롬 개발자도구 에서 네트워크 속도를 제한해 테스트 할 수 있음

<img width="1075" alt="Screen Shot 2022-06-13 at 2 24 30 PM" src="https://user-images.githubusercontent.com/46833758/173285507-dc58a7f4-8f3f-4006-9c25-6d6afa2fd29e.png">


- 각 컴포넌트를 서로 내포하는 대신 서로 같은 수준에서 이웃하게 만들어 병렬 요청으로 바꿀 수 있음

## 병렬 요청

- 모든 요청을 병렬로 부를 수 없으므로 폭포수 요청과 함께 사용됨

### 요청 취소하기

- useRef를 이용해 컴포넌트가 마운트 되어있는지 확인

```jsx
// /src/hooks/useMountRef.js

import { useEffect } from "react";

export default function useMountedRef() {
  const mounted = useRef();
  useEffect(() => {
    mounted.current = true;
    return () => (mounted.current = false);
  });
  return mounted;
}
```

- useFetch에 적용한 모습
```jsx
// /src/hooks/useFetch.js

import { useState, useEffect } from "react";
import useMountedRef from "./useMountedRef";

export default function useFetch(uri) {
  const [data, setData] = useState();
  const [error, setError] = useState();
  const [loading, setLoading] = useState(true);
  const mounted = useMountedRef();

  useEffect(() => {
    if (!uri) return;
    if (!mounted.current) return;
    setLoading(true);
    fetch(uri)
      .then(res => {
        if (!mounted.current) throw new Error("component is not mounted");
        return res;
      })
      .then(res => res.json)
      .then(setData)
      .then(() => setLoading(false))
      .catch(error => {
        if (!mounted.current) return;
        setError(error);
      });
  }, [uri]);

  return { loading, data, error };
}
```