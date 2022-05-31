# ECMAScript의 소스코드 구분과 실행컨텍스트
## 실행컨텍스트란?
* 자바스크립트의 동작 원리를 담고 있는 핵심개념
   - 코드가 실행되기 위해 필요한 환경, 추상적인 개념임
   - context: 문맥
   - 즉, 코드가 실행되는 문맥에 대한 것
   - 실행컨텍스트를 알면 코드가 평가되고 실행되는 모든 과정에 대해서 알 수 있음

## 관련 개념 복기
* Q. **클로저**
   A. 함수가 생성된 당시의 외부의 변수를 기억하여 생성 이후에도 계속해서 접근가능한 함수  
* Q. **스코프체인**
   A. 변수에 접근할때 스코프 단위로 하는데, 해당 스코프에 식별자가 없을때 상위 스코프로 올라가는 연결구조

```js
+-----------+
|    x, y   | : 최상위 스코프(전역 스코프)
+-----------+
      ↑
+-----------+
| outer_num |
+-----------+
      ↑
+-----------+
| inner_num | : 하위 스코프(검색은 하위 스코프부터 이뤄짐)
+-----------+
```

## 소스코드 구분
* 전역 코드: 전역에 존재하는 소스코드(함수, 클래스의 내부코드는 포함x)
* 함수 코드: 함수 내부의 소스 코드(해당 함수의 중첩 함수, 클래스의 내부 코드는 포함x)
* eval 코드: 빌트인 전역 함수인 eval함수에 인수로 전달되어 실행되는 소스코드
* 모듈 코드: 모듈 내부에 존재하는 소스코드
<img width="400" alt="image" src="https://user-images.githubusercontent.com/54441505/169676621-9d7fbf7e-cf25-4f3c-a8d6-5db83d02729a.png">


## 소스 코드에 따라 생성되는 실행컨텍스트 (실행 컨텍스트는 해당 코드가 평가되는 시점에 생성됨)
* 전역코드 => 전역 실행 컨텍스트 
   - 전역 스코프 생성
   - var 키워드로 선언된 전역 변수 -> 전역 객체의 프로퍼티로 바인딩 (let, const로 선언한 경우 해당x)
   - 함수 선언문으로 정의된 전역 함수 -> 전역 객체의 메서드로 바인딩 (함수 표현식의 경우는 해당x)
* 함수 코드 => 함수 실행 컨텍스트
   - 지역 스코프 생성
   - 지역 변수, 매개변수, arguments 객체를 관리
   - 생성한 지역 스코프를 전역 스코프의 체인의 일원으로 연결
* eval 코드 => eval 실행 컨텍스트
   - 독자적인 스코프를 생성
* 모듈 코드 => 모듈 실행 컨텍스트
   - 독립적인 모듈 스코프 생성

## 소스코드 평가와 실행
* 소스 코드는 평가과정을 거치며 실행하기 위한 준비를 한다.
<img width="500" alt="image" src="https://user-images.githubusercontent.com/54441505/169676283-0a0f688b-22c8-4c41-b0f5-9f8cd9d67045.png">

## 실행 컨텍스트의 역할

<img width="800" alt="image" src="https://user-images.githubusercontent.com/54441505/169676920-f95b348b-e38f-412d-a5d1-93bd64d3126b.png">

1. 식별자 관리(스코프를 구분하여 등록), 상태 변화 관리
2. 스코프 체인 형성
3. 실행중인 코드의 실행 순서 변경

* 식별자의 관리는 렉시컬 스코프의 실체인 렉시컬 환경으로 하고, 코드의 실행 순서는 실행 컨텍스트 스택으로 함
<img width="500" alt="image" src="https://user-images.githubusercontent.com/54441505/169677428-4f54ae97-33de-4f79-b81d-687f1bc973fd.png">

## 실행 컨텍스트 스택(stack)
<img width="500" alt="image" src="https://user-images.githubusercontent.com/54441505/169677753-1b1660c7-7330-4bbc-a7ad-a9322455dc7d.png">
   
* pop, push를 하는 것은 자바스크립트 엔진임  
* 실행 컨텍스트 스택의 최상위 실행 컨텍스트를 실행 중인 실행 컨텍스트라고 부름   

# 렉시컬 환경(렉시컬 스코프의 실체)
* 실행 컨텍스트를 구성하는 컴포넌트
* 스코프와 식별자를 관리함
* 키-밸류 쌍으로 된 객체 형태의 **스코프**를 생성하여 관리함

## 렉시컬 환경의 구성
|key|value|
|:---:|:---:|
|환경 레코드(EnviromentRecord)|...|
|외부 렉시컬 환경에 대한 참조(OuterLexicalEnviromentReference)|...|

## 실행컨텍스트 생성과 식별자 검색 과정
### 전역객체생성
* 전역객체는 전역코드 평가 이전에 생성됨
* 포함항목
   - 빌트인 전역 프로퍼티, 빌트인 전역 함수, 표준 빌트인 객체
* object.prototype을 상속받음
   - 전역객체도 프로토타입 체인의 일원임
### 코드의 평가와 실행 순서에 따른 실행 컨텍스트 생성
* 소스코드 로드가 되면 자바스크립트 엔진이 전역 코드를 평가함

1. 전역 실행 컨텍스트와 전역 렉시컬 환경

* 비어있는 실행 컨텍스트 스택에 전역 실행 컨텍스트를 생성하여 푸쉬 

<img width="500" alt="image" src="https://user-images.githubusercontent.com/54441505/169680153-9b9532fa-a47e-46b4-af63-d5aa2f55fd1c.png">     
  
* 전역 렉시컬 환경 구성

![스크린샷 2022-05-22 오후 5 41 07](https://user-images.githubusercontent.com/54441505/169686267-f1601a46-7055-4193-a659-af5aa61437c1.png)      

* ES6이전   

![스크린샷 2022-05-22 오후 5 41 21](https://user-images.githubusercontent.com/54441505/169686276-b76f0bc6-7981-4746-a826-aeaaabee0070.png)      


2. 함수 실행 컨텍스트와 함수 렉시컬 환경 생성

![스크린샷 2022-05-22 오후 5 44 10](https://user-images.githubusercontent.com/54441505/169686390-f3637b47-15ca-408d-beec-7a79a7e86a0d.png)

---
## 참고

### eval 함수 관련한 내용
* 인자가 값으로 평가되는 표현식인 경우에 런타임에 평가하여 값을 생성하고
* 그렇지 않은 경우 런타임에 실행함
* 호출되면 함수가 속한 스코프를 동적으로 수정함(strict mode에서는 독자적인 스코프 생성)
* 자바스크립트 엔진이 코드를 최적화할때 포함되지 않으므로 처리 속도가 느림 
* **크로스 사이트 스크립팅**
   - `untrusted data`
   - 악의적으로 사이트에 스크립트를 주입하는 것(개인 정보 탈취 등의 목적)
   - [관련 아티클](https://nordvpn.com/ko/blog/xss-attack/), [관련 블로그 글](https://4rgos.tistory.com/18)
   - 관련된 함수: [eval](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/eval), [innerHtml](https://developer.mozilla.org/ko/docs/Web/API/Element/innerHTML) 

### 키워드와 함께 선언하지 않은 전역 프로퍼티의 호이스팅
```js
console.log(y); // => undefined (호이스팅 O)
// console.log(x); // => Reference error (호이스팅 X)

x = 2; // 전역 프로퍼티이지만 호이스팅의 대상이 아님
var y = 2; // 전역 프로퍼티이자 전역 변수이기 때문에 delete로 삭제할 수 없음

console.log(delete x); // => true
// console.log(x); // => x is undefined

console.log(delete y); // => false
``` 

* [delete 연산자](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/delete)