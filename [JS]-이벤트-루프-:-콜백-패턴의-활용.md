# 비동기

- 동기
    - 요청과 결과가 동시에 일어남 → 요청한 자리에서 결과가 주어져야함
    - 순차적으로 진행되기 때문에 설계가 간단하고 직관적임
    - 요청의 결과가 주어질 때까지 아무것도 하지 않고 대기하기 때문에 비 효율적일 수 있음
- 비동기
    - 요청과 결과가 동시에 일어나지 않음 → 요청한 자리에서 결과가 주어지지 않음
    - 요청의 결과가 주어질 때까지 대기하지 않고 다른 작업을 할 수 있음

[동기와 비동기의 개념과 차이](https://private.tistory.com/24)

## 싱글 스레드 방식에서 비동기 처리하기

- 자바스크립트는 한 번에 하나씩 일을 처리하는 싱글 스레드 방식으로 작동함
    - 코드 한 줄을 실행할 때 다음 줄의 코드는 이전 코드가 끝날 때까지 대기함
    - 만약 앞부분에 무거운 작업이 있다면 그 이후의 작업들은 먼저 있는 무거운 작업이 끝날 때까지 대기해 비효율을 야기 → 비동기로 처리하면 어떨까
- 자바스크립트를 비동기적으로 처리하려면 싱글 스레드 방식의 자바스크립트 엔진만으로는 불가능함
    - 이를 해결하기 위해 자바스크립트 엔진은 콜백 패턴을 사용

# 콜백 패턴

- 콜백(콜백함수) : 매개변수로 전달되는 함수
- 자바스크립트 엔진은 비동기 처리를 하기 위해 콜백과 호출 스케줄링을 엔진 외부로 전달함
    - 이 때 엔진 외부는 호스트 환경(브라우저 혹은 nodejs)에 따라 달라질 수 있음
    - 브라우저 환경은 엔진 외부가 WebAPI이고 이곳에 콜백과 호출 스케줄링이 전달됨
    - 호출 스케줄링 : 콜백이 언제 호출(실행)되어야 할지 계산하는 작업
- 자바스크립트 엔진은 콜백을 엔진 외부에 전달 한 뒤 해당 함수를 즉시 콜 스택에서 pop하고 다음 코드를 실행함
    - 호출 스케줄링 작업은 콜 스텍의 작업과는 별개로 독립적으로 실행되기 때문에 비동기적으로 처리됨
    - 호출 스케줄링 작업이 종료된, 즉, 실행되어야 하는 콜백은 테스크 큐에 들어감

## 태스크 큐와 이벤트 루프

- 호출 스케줄링 작업이 끝나고 콜백함수가 불려야 할 시기가 되었을 때 WebAPI는 태스크 큐에 콜백을 push
    - 태스크 큐(task queue) : 호출할 시기가 된 콜백들이 대기하는 곳
- 콜백도 결국 자바스크립트 함수이기 때문에 자바스크립트 엔진, 즉 콜 스택에서 실행되어야 함
    - 태스크 큐에서 콜 스텍으로 콜백이 전달 되어야 하는데 이 때 이벤트 루프가 그 역할을 함
    - 이벤트 루프 : 콜 스택이 완전히 비어있는지 확인 후 태스크 큐에서의 우선순위에 따라 콜백을 콜 스택에 올리는 역할을 수행
        - 태스크 큐의 우선순위는 크게 두 가지로 마이크로 태스크 큐와 매크로 태스크 큐가 있음
        - 마이크로 태스크 큐는 ES6부터 나온 프로미스 객체의 콜백 함수들의 대기 공간
        - 마이크로 태스크 큐가 매크로 태크스 큐 보다 우선순위가 높음
    - 콜백 함수는 결국 콜 스택이 모두 종료 된 후에 실행됨 → 이러한 과정 때문에 호출 스케줄링에서의 시간은 최소 지연 시간만을 보장할 뿐 정확한 호출 시간을 보장하진 않음

[이벤트 루프와 매크로·마이크로태스크](https://ko.javascript.info/event-loop)

애니메이션으로 이해하는 이벤트루프

[What the heck is the event loop anyway? | Philip Roberts | JSConf EU](https://www.youtube.com/watch?v=8aGhZQkoFbQ&ab_channel=JSConf)

## 콜백 패턴 활용

- js는 무거운 작업이 있을 때 해당 작업이 끝날 때 까지 다른 작업은 할 수 없음
- 이를 block된다고 표현하는데 non-block을 위해 비동기 방식을 사용할 수 있음
- 무거운 작업을 작게 쪼개 작은 단위의 작업을 콜 스택에서 수행하고 나머지 작업을 콜백으로 넘김
- 콜백으로 넘어갔기 때문에 콜 스택에서 대기하고 있는 나머지 작업들을 수행할 수 있게 됨

### Use case 1 : 무거운 작업 중간에 인터랙션 받기

- 무거운 작업

```jsx
let i = 0;

let start = Date.now();

function count() {

  // CPU 소모가 많은 무거운 작업을 수행
  for (let j = 0; j < 1e9; j++) {
    i++;
  }

  alert("처리에 걸린 시간: " + (Date.now() - start) + "ms");
}

count();
```

- 개선 1 : 작업 중간에 인터랙션을 받을 수 있게 콜백 끼워넣기

```jsx
let i = 0;

let start = Date.now();

function count() {

  // 무거운 작업을 쪼갠 후 이를 수행 (*)
  do {
    i++;
  } while (i % 1e6 != 0);

  if (i == 1e9) {
    alert("처리에 걸린 시간: " + (Date.now() - start) + "ms");
  } else {
    setTimeout(count); // 새로운 호출을 스케줄링 (**)
  }

}

count();
```

- 개선 2 : 스케줄링 코드를 무거운 작업 앞으로 보냄으로써 호출 스케줄링 시간을 절약

```jsx
let i = 0;

let start = Date.now();

function count() {

  // 스케줄링 코드를 함수 앞부분으로 옮김
  if (i < 1e9 - 1e6) {
    setTimeout(count); // 새로운 호출을 스케줄링함
  }

  do {
    i++;
  } while (i % 1e6 != 0);

  if (i == 1e9) {
    alert("처리에 걸린 시간: " + (Date.now() - start) + "ms");
  }

}

count();
```

### Use case 2 : progress bar

- 렌더링은 콜스텍에 있는 코드가 모두 실행된 이후에 되므로 작업 중간 결과물을 볼 수 없음

```jsx
<div id="progress"></div>

<script>

  function count() {
    for (let i = 0; i < 1e6; i++) {
      i++;
      progress.innerHTML = i;
    }
  }

  count();
</script>
```

- 작업 중간에 콜백을 전달함으로써 콜 스택이 한 번 빌 때마다 렌더링됨 (← 맞나..?)

```jsx
<div id="progress"></div>

<script>
  let i = 0;

  function count() {

    // 무거운 작업을 쪼갠 후 이를 수행
    do {
      i++;
      progress.innerHTML = i;
    } while (i % 1e3 != 0);

    if (i < 1e7) {
      setTimeout(count);
    }

  }

  count();
</script>
```

### Use case 3 : 이벤트 처리 끝난 이후에 작업하기

```jsx
menu.onclick = function() {
  // ...

  // 클릭한 메뉴 내 항목 정보가 담긴 커스텀 이벤트 생성
  let customEvent = new CustomEvent("menu-open", {
    bubbles: true
  });

  // 비동기로 커스텀 이벤트를 디스패칭
  setTimeout(() => menu.dispatchEvent(customEvent));
};
```

## 연습 문제 : 콜스텍, 매크로 테스크큐, 마이크로 테스크큐

- 다음 코드에서 로그는 어떤 순서로 찍힐까?

```jsx
console.log(0);

setTimeout(() => {
  console.log(1);
});

new Promise((resolve, reject) => {
  console.log(2);
	setTimeout(() => {
		console.log(3);
	})
  resolve(4);
}).then(
  (resolved) => {
    console.log(resolved);
  }
);

console.log(5);
```