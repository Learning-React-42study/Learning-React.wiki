# useReducer
## 리듀서란?
* 상태를 받아서 새 상태를 반환하는 함수

### 예시
1. 상태 토글 예시
* 이벤트의 발생에 따라 상태(state)를 바꿀 때
* 즉, flag로 기능할 때 아래처럼 짜는 경우가 있음 => 이는 하드 코딩에 가까움

```js
onChange={() => setChecked(checked => !checked)}
```

2. 추상화(리듀서 함수)
* 아래와 같이 toggle 함수를 따로 만들어 처리하는 것이 더 분명함
* toggle 함수

```js
function toggle() {
   setChecked(checked => !checked);
}
```

* 추상화되어 코드가 훨씬 단순해짐, 어떤 역할인지 한눈에 예측가능함 

```js
onChange={toggle}
```

3. 컴포넌트에 useState 대신 useReducer를 사용

```js
const [checked, toggle] = useReducer(checked => !checked, false);
```

   - 매개변수: 초기화 값, 인자(여러개를 받을 수 있음)를 받아 하나의 값을 만들어 내는 함수

### 커스텀 useReducer
[코드링크](https://github.com/Learning-React-42study/Learning-React/blob/main/myReact/myReact.js)

# 컴포넌트 성능 개선 
* 순수 컴포넌트: 같은 프로퍼티에 대해 항상 같은 출력으로 렌더링 되는 컴포넌트
   - memo를 이용하면 조건을 줘서 렌더링을 컨트롤 할 수 있음

* React.memo는 새로운 기법이지만 새로운 개념은 아니다.
   - 클래스형 컴포넌트 시절: shouldComponentUpdate(라이프 사이클 메소드) => SCU로 줄여부름
      - 컴포넌트를 다시 렌더링하기 위해 어떤 프롭이나 상태가 바뀌어야 하는지 묘사
      - 사용예시
```js
 shouldComponentUpdate(nextProps, nextState, nextContext) {
    if (this.state.value !== nextState.value) return true; // 다르면 렌더링
    else return false; // 같으면 렌더링 하지 않음
  }
```
   - SCU의 기능을 함수형 컴포넌트에서는 memo가 하는 것

## 최적화가 필요한 경우 => React.memo는 다음과 같은 상황에서 사용을 권장함
1. Pure Functional Component에서
2. Rendering이 자주일어날 경우
3. re-rendering이 되는 동안에도 계속 같은 props값이 전달될 경우
4. UI element의 양이 많은 컴포넌트의 경우

## 과도한 최적화는 오히려 비효율적이다
* 코드의 증대 => 무조건 다 최적화하면 코드가 증가함
* 비교하는 작업의 증가
* 최적화 코드로 인해 복잡성이 증가하면 실수 확률을 높임 => `DX`가 나빠짐
* DX: Developer Experience
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/576d644d-4fb9-44f2-ac2a-dec2c6570c0d/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-30_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.54.08.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220530%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220530T121010Z&X-Amz-Expires=86400&X-Amz-Signature=ff061d04653c4aa2bad35fe8c784c2a18e79b4d1470f289139adf8457d04a181&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202021-12-30%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%25202.54.08.png%22&x-id=GetObject)


## 조금만 기다리자, React Forget이 memo 없는 React를 가능하게 해줄지도
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/617f6a75-2c90-4b94-a757-29584e8ff852/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-30_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.18.03.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220530%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220530T121225Z&X-Amz-Expires=86400&X-Amz-Signature=70fa7a5c87e696ae931841b78f1c8285a285a61a92e6263b28e1398f100ddec4&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202021-12-30%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%25203.18.03.png%22&x-id=GetObject)
- 개발자가 잊은 메모이제이션을 대신 해줌
- 연구 프로젝트임
- 많은 메모이제이션과 종속성 관리를 대체하려고 함
- 아직 생산 단계가 아님
- 이제 메타 스케일에서 테스트하려고 함
출처: 리액트 컨퍼런스 2021

- [커뮤니티 반응](https://www.reddit.com/r/reactjs/comments/rcn5ks/react_forget_compiler_automated_memoization_react/)

- 공식문서
> useMemo는 성능 최적화를 위해 사용할 수는 있지만 의미상으로 보장이 있다고 생각하지는 마세요. 가까운 미래에 React에서는, 이전 메모이제이션된 값들의 일부를 “잊어버리고” 다음 렌더링 시에 그것들을 재계산하는 방향을 택할지도 모르겠습니다. 예를 들면, 오프스크린 컴포넌트의 메모리를 해제하는 등이 있을 수 있습니다. useMemo를 사용하지 않고도 동작할 수 있도록 코드를 작성하고 그것을 추가하여 성능을 최적화하세요.

---
# 참고
* 책에 나온 [prompt](https://developer.mozilla.org/ko/docs/Web/API/Window/prompt)

