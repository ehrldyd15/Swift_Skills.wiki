# GCD

## Main Thread / Global Thread

### 1. Main Thread

iOS에서 Main Thread는 오직 한 개만 존재한다.

우리가 평소에 아무렇지 않게 작성하는 코드들이 바로 Main Thread에서 동작하데

이 작성된 코드가 Cocoa에서 실행될 때, Main Thread에서 호출하기 때문이다.

이 Main Thread는 Interface Thread라고도 불리는데, 

그 이유는 UI와 관련된 작업은 모두 이 Main Thread에 붙기 때문에, UI와 관련된 작업은 반드시 Main Thread에서 작성해야 한다.

만약 그렇지 않으면 

![스크린샷 2022-09-28 오후 3 15 10](https://user-images.githubusercontent.com/46097621/192701958-0c918dfd-672a-47e1-a9dc-2f788a369720.png)

위와 같은 오류를 보게될 것이다.

그런데 이 Main Thread에서 시간이 걸리는 작업을 실행하게 되면 그동안 어플 화면이 정지된 것처럼 멈춰있게 된다.

Main Thread는 Main Queue에서 실행되는데 이 Main Queue가 Serial Queue라서, `한번에 한 개의 Task밖에 실행`하지 못하기 때문이다.

따라서 UI를 실행하는 데에 영향을 줄만한 코드들은 Main Thread에서 실행하면 안 되고 Global Thread로 실행시켜 줘야 한다.

### 2. Global Thread (Background Thread)

Background Thread라고도 불리는데 iOS에서의 Framework들은 모두 Background에서 구동된다.

몸체는 Background에 있지만, 가끔 필요할 때 Main Thread에게 손(Delegate)을 뻗는 구조이다.

예를들어, 우리가 어플에서 음악을 재생하려고 하면 음악 재생에 필요한 Framework를 쓸 것인데

이때 음악 재생에 필요한 Framework 작업들은 모두 Background에서 실행되고,

필요에 따라 "음악 재생 성공했다." 같은 것을 알려줄 때 Delegate, Completion Handler 등을 통해 Main Thread에게 알려 통제할 수 있는 것이다.

만약 iOS Framework 작업이 모두 Main Thread에서 작동한다면 앱의 화면은 계속 멈춰있을 것이다. 

근런데 자동으로 Background에서 실행되는 것 외에도 

코드 실행이 오래 걸리는 작업은 직접 Background Thread로 실행시켜 주어야 한다.

## NSOperation / GCD

iOS에서 Multi Threading할떄 두 가지 방법을 사용하는데 그것이 NSOperation과 GCD이다.

### 1. NSOperation

Objective-C언어 기반의 고수준 API이다.

하지만 고수준 API인 만큼, GCD엔 없는 기능들을 사용할 수 있다는 장점을 가지고 있다.

작업취소, KVO, 작업 재사용 등등이다.

NSOperation 동작 방식은 작업 단위인

NSOperation을 NSOperationQueue에 추가하여 실행시키는 방법인데,

이때 NSOperation Queue는 Concurrent Queue로 동작한다. 

### 2. GCD (Grand Central Dispatch)

C언어 기반의 저수준 API이다.

GCD는 C언어 기반이기 때문에 NSOperation보다 가볍고 성능면에서 좋다.

또한, Block(Closure)로 구현되어 있어 코드 가독성면에서 좋고 간단하게 사용가능 하지만,

작업취소, KVO, 재사용 등등은 직접 만들어줘야 한다는 점에서 번거롭기도 하다.

이 GCD는 `Dispatch Queue`라는 것을 사용해서 Multi Threading을 지원한다.

**Dispatch Queue 란?**

NSOperation에서 NSOperationQueue를 이용해 작업을 관리 했다면,

GCD에선 이 Dispatch Queue라는 것을 이용해 작업을 관리하는 것이다.

Dispatch Queue는 두 가지가 있다.

**1) Serial Queue**

![스크린샷 2022-09-28 오후 3 39 48](https://user-images.githubusercontent.com/46097621/192706305-4478e1a2-67ca-43c6-ba16-b8ce42a6ad12.png)

Task(작업)들을 순차적으로 처리하며, 한 번에 한 개의 Task 밖에 처리하지 못한다.

**2) Concurrent Queue**

![스크린샷 2022-09-28 오후 3 40 29](https://user-images.githubusercontent.com/46097621/192706419-1eb6943c-fbfc-4ec2-b2c5-35266ed6a464.png)

동시에 여러 개의 Task들을 처리한다.

또한, Dispatch Queue는 App이 실행함과 동시에 구조적으로 2가지 Queue가 자동생성되는데,

처음에 언급했던 Main / Global Thread와 관련된 내용이다.

`Main Queue (Serial Queue)` 

![스크린샷 2022-09-28 오후 3 45 09](https://user-images.githubusercontent.com/46097621/192707294-09471248-1286-4629-bd5d-4db7292d2c2e.png)

Main Thread에서 사용되는 Queue로 Serial Queue이고, 당연히 UI 관련 작업은 이곳에서 처리되어야 한다.

Main Queue에 작업을 추가하고 싶다면, 다음과 같이 해주면 된다.

        DispatchQueue.main.async {
            //원하는 작업
        }

DispatchQueue 중 main queue에 async로 추가하겠다. 라는 의미이다.

참고로, Main Queue에는 절대 절대 Sync Task를 추가할 수 없다.

![스크린샷 2022-09-28 오후 4 00 46](https://user-images.githubusercontent.com/46097621/192710316-3e4c9cfc-ea47-41e6-8734-f17d3a4934c8.png)

컴파일 시에는 문제가 없지만 런타임 에러가 발생하니 Async만 사용하도록 한다.

`Global Queue (Concurrent Queue)`

![스크린샷 2022-09-28 오후 4 01 49](https://user-images.githubusercontent.com/46097621/192710500-9b80786e-26a0-4b8f-85bf-6f14872e6010.png)

Global Queue는 편의상 사용할 수 있게 만들어 놓은 Concurrent Queue이고,

정의에서 보다 싶이 Qos라는 것을 지원한다.

이 Qos는 Priority(우선 순위)인데, 이 우선 순위를 우리가 직접 명시해줄 수 있다.

![스크린샷 2022-09-28 오후 4 03 02](https://user-images.githubusercontent.com/46097621/192710758-a33f22b6-ef00-4bb0-81a2-fd2ec0bfad4b.png)

이 Qos를 잘 활용하면 에너지 효율성이 좋아진다고 한다.

        DispatchQueue.global().sync {
            //원하는 작업
        }
        
        DispatchQueue.global().async {
            //원하는 작업
        }

sync, async를 지정해서 위와 같이 호출해주면 되고,

Qos를 딱히 지정하지 않으면 .Default로 지정된다.

만약, Qos를 지정하고 싶다면 

        DispatchQueue.global(qos: .userInteractive).sync {
            //원하는 작업
        }

위와 같이 작업한다.

이렇게 자동 생성되는 Queue 외에도 직접 Queue를 만들 수 있는데

        let myQueue = DispatchQueue.init(label: "myQueue", qos: .background attributes: .concurrent)
        myQueue.async {
            //원하는 작업
        }

이렇게 사용자 지정 큐를 만들 수 있다.

### 참고 자료

https://babbab2.tistory.com/65?category=831129