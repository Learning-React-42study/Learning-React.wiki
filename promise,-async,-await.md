# Promise
- 비동기 연산으로 프로미스 객체를 생성.
- 프로미스 객체 생성 시 인자로 executor 콜백 함수를 받으며 이 함수는 객체 생성 후 자동으로 실행.
- executor에선 상황에 따라 인수로 넘겨준 콜백 중 하나를 반드시 호출.

## executor's callback function
- resolve(value): 일이 성공적으로 끝난 경우 그 결과를 나타내는 value와 함께 호출
- reject(error): 에러 발생 시 에러 객체를 나타내는 error와 함께 호출
```
function delayPromise(value){
   return new Promise((resolve, reject)=>{
     // resolve or reject 함수 반드시 실행
  })
}
```
## promise객체 property
- PromiseState: 처음엔 "pending"(보류)이었다 resolve가 호출되면 "fulfilled", reject가 호출되면 "rejected"로 변합니다.
- PromiseResult: 처음엔 undefined이었다 resolve(value)가 호출되면 value로, reject(error)가 호출되면 error로 변합니다.

```
function makePromise(value){
    return new Promise((resolve, reject)=> resolve(value))
}
makePromise('hi');
// return 값
Promise {<fulfilled>: 'hi'}
[[Prototype]]: Promise
[[PromiseState]]: "fulfilled"
[[PromiseResult]]: "hi"
```

```
function makePromise2(value){
    return new Promise((resolve, reject)=> reject(new Error('error')))
}
makePromise2('hi')
//return 값
Promise {<rejected>: Error: error
    at <anonymous>:2:51
    at new Promise (<anonymous>)
    at makePromise2 (<anonymo…}[[Prototype]]: Promise[[PromiseState]]: "rejected"[[PromiseResult]]: Error: error
    at <anonymous>:2:51
    at new Promise (<anonymous>)
    at makePromise2 (<anonymous>:2:12)
    at <anonymous>:1:1
```
## then
- Promise객체의 method, onFulfilled와 onRejected 콜백 함수를 인자로 받음
- onFulfilled: promise가 resolved되었을 때 실행되는 콜백 함수, 인자는 resolve의 return값
- onRejected: promise가 rejected되었을 때 실행되는 콜백 함수, 인자는 reject의 return 값

# Async
- 프로미스 객체를 생성하지 않아도 프로미스를 return한다.
- 에러 발생 시 throw로 처리해야함.

# Await
- async 함수 내에서 사용
- 프라미스가 처리될 때까지 함수 실행을 대기시킴.
- 프라미스가 처리되길 기다리는 동안엔 엔진이 다른 일(다른 스크립트를 실행, 이벤트 처리 등)을 할 수 있기 때문에, CPU 리소스가 낭비되지 않습니다.