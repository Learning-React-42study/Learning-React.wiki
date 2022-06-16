# 서스펜스

## Suspense on the server
* React 18의 새로운 기능 중 하나
* 느린 부분에 대한 솔루션

## 기존의 클라이언트 사이드 렌더링 방식
* fetch 해오는 데이터가 있는 경우 아래와 같은 방식으로 진행됨
* 따라서 화면을 보여주는 데에 시간이 걸림
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c3501a2c-d952-4a16-b36d-de639c01345f/Screen_Shot_2021-12-21_at_3.19.07_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220616%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220616T044354Z&X-Amz-Expires=86400&X-Amz-Signature=7a9169e431c4e56fca61136863905d2d12aed51344276cb9bea71ef8c3bad980&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Screen%2520Shot%25202021-12-21%2520at%25203.19.07%2520PM.png%22&x-id=GetObject)
* 사용자가 빈 화면만 보게 될 가능성

## 서버 사이드 렌더링 방식
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/9b02bc9e-64b2-45de-bc13-670036efc02c/Screen_Shot_2021-12-21_at_3.21.30_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220616%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220616T044500Z&X-Amz-Expires=86400&X-Amz-Signature=2f551d5ba3efc3b87c5c4260c5901a88d5b26dacd70fc3a0206ce9208def2105&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Screen%2520Shot%25202021-12-21%2520at%25203.21.30%2520PM.png%22&x-id=GetObject)
* 그러나 모든 것을 해결해주는 것은 아님
* bare html 문제 => 리액트가 코드를 로드하고, render하는 동안 html은 동작하지 않음(이 과정을 hydration이라고 함)
* 이 문제를 해결하는 방법은 여러가지가 있다.
1. hydration이 완료되지 않은 컨포넌트 자리를 비워두기 => 완전하지 않은 구성
2. bare html로 두기 => 사용자 입장에서는 완성된 화면처럼 보이므로, 인터랙티브한 요소가 동작하지 않으면 불편함을 초래함
3. fallback을 이용하여 로딩중을 표시 => 사용자 경험을 더 낫게 함 
* React 18에서는 화면이 완성되지 않아도 다른 화면으로 이동할 수 있음
* 사용자가 hydration 대기 중인 요소를 클릭하면, 다른 요소의 hydration를 멈추고 우선적으로 클릭된 요소를 먼저 hydration함

## 적용방법
### Suspense로 응용 프로그램의 느린 부분을 감쌀 수 있음
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/1823d540-e169-43f6-af0c-f4dfeff66713/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-20_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_7.02.05.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220616%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220616T043416Z&X-Amz-Expires=86400&X-Amz-Signature=c48ddb2c5ac9b8a50c7da9303d497946300c9023708c06a3863e03805c93ec70&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202021-12-20%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%25207.02.05.png%22&x-id=GetObject)
- Comments가 로드되는 동안 Spinner를 보여줄 수 있음
- 먼저 도착한 조각을 먼저 보여줄 수 있고, 사용자는 점진적으로 로드되는 화면을 볼 수 있음

## 그러니까 서스펜스란?
- 대규모의 앱에서 겪은 문제를 해결하기 위한 솔루션

## 실습예제(에러 바운더리와 서스펜서의 비교)









---
* 참고
[리액트 컨퍼런스 2021](https://www.youtube.com/watch?v=8dUpL8SCO1w&t=2937s&ab_channel=ReactConf2021)