## 8.1 데이터 요청하기

- fetch : JS에서 HTTP요청을 수행

실습

then - catch를 이용한 방법

```jsx
fetch("https://api.github.com/users/ggsno")
	.then(p => p.json())
	.then(console.log)
	.catch(console.error);
```

async - await를 이용한 방법

```jsx
(async function () {
  try {
    const res = await (
      await fetch("https://api.github.com/users/ggsno")
    ).json();
    console.log(res);
  } catch (error) {
    console.error(error);
  }
})();
```

### +) 구글 크롬 콘솔에서의 error

![error01](https://user-images.githubusercontent.com/46833758/171788726-ff1637ee-72db-4e1b-9e90-b26725314282.png)

- 왜 안됨? [issue#10](https://github.com/Learning-React-42study/Learning-React/issues/10#issue-1259421244)

### 8.1.1 request로 데이터 보내기

- HTTP request 메서드
    - POST : 데이터 생성
    - PUT : 데이터 변경
- fetch함수의 두 번째 인자는 HTTP request를 만들 때 fetch가 사용할 옵션이 담긴 객체

```jsx
// POST 메서드를 사용해 새 사용자를 만드는 예시 코드

fetch("/reate/user", {
	method: "POST",
	body: JSON.stringify({ username, password, bio })
});

// username, password, boi는 request의 body에 문자열로 들어감
```

### 8.1.2 fetch로 파일 업로드하기

- 파일 업로드 시 multipart-formdata라는 다른 HTTP request를 보내야 함
    - 이 유형의 request는 서버에게 request body에 하나 이상의 파일이 들어가 있다고 알려줌
    - multipart-formdata를 JS에서 만들려면 FormData 객체를 request body에 전달해야함

```jsx
// FormData객체를 직접 만들어
// multipart-formdata HTTP request를 보내는 예시코드.
// 실제로는 이렇게 직접 하드코딩하지 않고 폼을 통해 전달받음.

const formData = new FromData();
formData.append("username", "ggsno");
formData.append("fullname", "GangSan O");
formData.append("avatar", imgFile); // imgFile을 import했다고 가정

fetch("/create/user", {
	method: "POST",
	body: formData
});
```

### 8.1.3 권한 요청

- 중요한 정보 조회나 정보 수정이 필요할 땐 권한이 필요

### +) OAuth?

나중에 정리하기 [issue#11](https://github.com/Learning-React-42study/Learning-React/issues/11#issue-1259422507)

### 8.1.4 데이터를 로컬 스토리지에 저장하기

- 웹 스토리지에 데이터 저장, 가져오기, 가져온 데이터 파싱하기, 저장할 대이터 문자열로 만들기 등은 모두 동기적으로 이루어짐
    - 너무 자주 호출하거나 너무 큰 데이터를 다룬다면 성능 문제 야기
- 데이터를 캐시하기 위한 방법으로는 HTTP 캐시를 쓰는 방법도 있음

### +) HTTP 캐시?

- 브라우저 혹은 중간 서버에 저장되는 캐시
- 웹 스토리지와는 다른 저장공간
    
![cache api](https://user-images.githubusercontent.com/46833758/171788755-2a796ffc-36c3-43a7-911e-8ae72795dc52.png)

    
- http 응답과 요청 시 Cache-Control 헤더에 전달되는 정보로 캐시의 유효성을 검사해 사용
- 캐시의 유효기간이 지나지 않았다면 서버로 요청을 보내지 않고 캐시를 사용 status code는 200
    
    
![cached1](https://user-images.githubusercontent.com/46833758/171788785-260cd9da-0716-43dd-b348-df61f5987d06.png)

    
- 캐시 유효기간이 지났다면 서버에 조건부 요청(Conditional request)을 보내 재검증(Revalidation)을 수행
    - 재검증 결과 캐시가 유효하다면 서버가 304 Not Modified 요청을 내려줌
    - 304는 HTTP body를 포함하지 않기 때문에 매우 빠른 응답
- max-age와 s-maxage
    - max-age : 캐시의 유효기간(초 기준).
    - s-maxage : 중간서버에서만 적용되는 max-age값
- no-cache와 no-store
    - no-cache : max-age=0와 동일한 의미로 캐시는 저장하지만 사용하려고 할 때마다 서버에 재검증 요청을 보냄
    - no-store : 캐시 저장을 금지함. 캐시 하면 안되는 리소스일 때 사용
- 예시 :
    
![cache api ex](https://user-images.githubusercontent.com/46833758/171788848-ee536b60-ad94-4aae-ab79-e0ffd5942f13.png)

    

[웹 서비스 캐시 똑똑하게 다루기 - Toss tech](https://toss.tech/article/smart-web-service-cache)

---

## 8.2 렌더 프롭

- 프로퍼티로 전달되는 렌더링 될 컴포넌트
- 비동기 컴포넌트의 재사용성을 극대화하고 싶을 때 유용

```jsx
const studyMember = [
  { name: "go", major: "psychology" },
  { name: "hyewkim", major: "chemistry" },
  { name: "juepark", major: "sculpture" },
];

function List({ data = [], renderItem, renderEmpty }) {
  return !data.length ? (
    renderEmpty
  ) : (
    <ul>
      {data.map((item, i) => (
        <li key={i}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}

function App() {
  return (
    <List
      data={studyMember}
      renderEmpty={<p>no items in list</p>}
      renderItem={({ name, major }) => (
        <>
          {name}, {major}
        </>
      )}
    />
  );
}
```

- 재사용 가능한 컴포넌트를 만든다는 점은 좋지만 컴포넌트가 너무 뼈대만 있다는 단점 → 더 나은 컴포넌트 존재함, 가상화된 리스트에서 알아보자