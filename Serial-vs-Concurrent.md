# Serial vs Concurrent

## Serial vs Concurrent

Serial과 Concurrent는 sync와 async랑은 전혀 다른개념이다.

### 1. Serial

사전적 의미로는 `순차적인` 이라는 뜻이 있다.

Sync도 선행작업이 끝나야 다음작업이 진행되니까 순차적인 것이 아니냐 라는 의문이 생길 수 있다. 

하지만 Sync는 선행작업과 다음작업에 연관성이 없다는 것이다.

Sync는 "나는 내 요청에 대한 답을 받을 때까지 기다릴 것이다."라는 `단일작업`에 대한 특성을 지칭한다.

따라서 선행작업이 Sync라 해도, 다음 작업은 Async일 수도 있다. 

여기서 이 선행작업과 다음 작업을 `순차적`으로 실행시킬지 말지 정하는것이 바로 `Serial & Concurrent`의 개념이다.

이 Serial은 보통 GCD를 사용할 떄 SerialQueue... 이런 식으로 사용한다. 

대표적으로 우리가 사용하는 Main Queue가 SerialQueue가 되는 것이다. 

(Queue는 여러 작업들을 FIFO하는 것이다.)

따라서 Serial은 "내 Queue에 들어온 작업들을 순차적으로 실행 시킨다." 라는 의미이다.

Sync는 단일 작업의 특성 중 하나이고, 이런 단일 작업들을 순차적으로 하나씩 실행하는 것이 Serial이다.

왜냐하면 `SerialQueue는 한번에 하나의 Task만 실행`시킬 수 있기 때문이다. 

![스크린샷 2022-09-28 오후 2 22 09](https://user-images.githubusercontent.com/46097621/192694245-8dd78368-13cf-4d06-acc1-0b0efedf13c6.png)

위 그림에서 Async 작업이 있다 해도 Serial Queue는 1개의 Task만 실행할 수 있다는 것이 포인트이다.

예를들어,

        print("start") 
        
        DispatchQueue.main.async {
            for _ in 0...5 {
                print("async")
            }
        }
        
        for _ in 0...5 {
            print("sync")
        }
        
        print("end")

위의 예제가 있을떄 결과 값은 아래와 같다. 

![스크린샷 2022-09-28 오후 2 32 49](https://user-images.githubusercontent.com/46097621/192695679-033e8d7e-9b0a-4aa6-bbde-25090d030012.png)

`한번에 하나의 Task밖에 실행할 수 없다는 것`을 바로 위 결과로 확인 가능하다.

따라서 sync인 'start 프린트' 작업이 먼저 실행되고,

그 다음에 'async 프린트' 작업이 async라서, 그 다음 작업인 'sync 프린트 작업'과 동시에 실행이 되어야 할 것 같지만,

`Serial Queue는 하나의 Task밖에 작업을 못해서` 'sync 프린트', 'end 프린트' 작업을 다 하고 나서야 'async 프린트' 작업이 실행 된 것이다.

![스크린샷 2022-09-28 오후 2 35 43](https://user-images.githubusercontent.com/46097621/192696144-5c70f671-98b0-4c74-b92f-09eb225d773f.png)

Async가 중간에 껴서 실행 순서가 바뀌었지만 위처럼 하나씩 실행된다.

만약 Sync로만 이러우져있었으면 순서에 맞춰서 실행됐을 것이다.

### 2. Concurrent

사전적인 의미로는 `동시에발생`이라는 뜻을 가지고 있다.

이 또한 Async와 다른 개념으로,

Async가 "나는 내 요청에 대한 답을 기다리지 않겠다." 라는 `단일 작업`에 대한 특성을 지칭한다면

Concurrent는 "내 Queue에 들어온 작업들을 동시다발적으로 실행 시키겠다."라는 의미이다.

`한번에 여러 개의 Task를 실행`시킬 수 있다.

![스크린샷 2022-09-28 오후 2 41 20](https://user-images.githubusercontent.com/46097621/192696895-69aaee5c-b1a8-4806-9c2f-2f9b6d4ffd4e.png)

위와 같은 그림이다.

예를 들어 

        let concurrentQueue = DispatchQueue.init(label: "SodeulQueue", attributes: .concurrent)
        
        concurrentQueue.sync  { print("start") }
        concurrentQueue.async { for _ in 0...5 { print("async") }}
        concurrentQueue.sync  { for _ in 0...5 { print("sync") } }
        concurrentQueue.sync  { print("end") }

실행 결과는 아래와 같다. 

![스크린샷 2022-09-28 오후 2 44 53](https://user-images.githubusercontent.com/46097621/192697417-71f14f29-f3a1-4dfe-8f0e-0f29ff40ce67.png)

`한번에 여러 가지 Task를 실행한다.`라는 것을 바로 위 결과로 확인 가능하다.

sync인 start 프린터 함수가 먼저 찍히고,

그 다음에 'async 프린트' 작업이 async라서, 그 다음 작업인 'sync 프린트 작업'과 '동시에' 실행이 되는 것이다.

왜냐하면 Serial과 달리 한번에 여러 Task를 실행시킬 수 있기 때문이다.

따라서 'sync 프린트' 작업, end 작업과 'async 프린트' 작업이 동시에 실행되는 것이다.

![스크린샷 2022-09-28 오후 2 48 10](https://user-images.githubusercontent.com/46097621/192697874-a8bf364d-5c92-4c60-98a0-0aeaac362890.png)

추가적으로

Concurrent Queue가 "동시 실행"이긴 하지만,

Sync로 실행한 경우는 현재 작업이 끝날 때까지 다음 Sync 작업을 실행하지 않는 것 같다....

### 참고 자료

https://babbab2.tistory.com/64?category=831129