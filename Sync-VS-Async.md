# Sync VS Async

## Synchronous vs Asynchronous

### 1. Synchronous(동기)

사전적인 의미로 `동시 발생하는`이라는 뜻이 있다.

여기서 동시 발생은 작업이 동시 발생 한다는 의미가 아니라 `요청-응답`이 동시에 발생한다는 것이다.

요청에 대한 응답이 동시에 발생해야한다. 즉, 내 작업이 끝나기 전까지 다른 작업을 수행하지 못한다.

![스크린샷 2022-09-28 오후 1 23 40](https://user-images.githubusercontent.com/46097621/192687155-94c0e8b7-b4ce-423a-8180-83011cb6f2d7.png)

위 그림과 같이 선행작업의 시간이 얼마나 걸리든지 상관없이 작업이 마무리 되어야만 다음 작업의 수행이 가능하다.

평소에 별도의 작업 없이 쭉쭊 써내려 갔던 코드가 Synchronous이다.

### 2. Asynchronous(비동기)

Synchronous와는 반대의 개념으로

사전적인 의미로 Synchronous와 같은 `동시에 발생하지 않는` 이라는 뜻이 있다.

하지만 여기서는 `'요청에 대한 응답이 동시에 발생하지 않는다.'`로 이해해야 한다. 

즉, 내 작업이 끝나기 전에 다음 작업을 실행한다. 

![스크린샷 2022-09-28 오후 1 28 14](https://user-images.githubusercontent.com/46097621/192687640-a806d780-93de-446a-84f3-a309b313dedd.png)

별다른 응답이 없는 작업이라도 Async면 다음 작업과 동시에 실행되기 때문에

Async작업이 많아지면 `여러 가지 작업을 동시에 처리`할 수 있다.

Asynchronous에서는 요청에 대한 응답이 나중에 오기 떄문에 보통 `Callback` 함수로 들어온다.

### 3. Synchronousvs Asynchronous

![스크린샷 2022-09-28 오후 1 31 37](https://user-images.githubusercontent.com/46097621/192688021-4fb16530-b1db-4b78-9644-df100037b19c.png)

### 참고 자료

https://babbab2.tistory.com/64?category=831129