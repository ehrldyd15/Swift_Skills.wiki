# Observavles

## Observavles관련 용어 및 기능

- Observable이란 여러 이벤트들을 생성(="emit")할 수 있는 대상

- sequence란?

- Observables == Observables sequence == sequence

- "observable"을 "sequence"라고 부르는 이유?

<img width="489" alt="스크린샷 2022-05-25 오후 2 06 28" src="https://user-images.githubusercontent.com/46097621/170183986-22e47d2d-6449-4fa1-8d02-551700e6f68d.png">

### 1. next

구성요소를 계속해서 방출시킬 수 있는 기능 (=observable 구독자에게 데이터 전달)

### 2. completed

이벤트를 종료시킬 수 있는 기능(=observable구독자에게 완료되었음을 알림)

<img width="491" alt="스크린샷 2022-05-25 오후 2 11 05" src="https://user-images.githubusercontent.com/46097621/170184501-874a022f-2728-4d8b-ab44-aa7ba9fadc1b.png">

### 3. error

이벤트에 오류가 있음을 알고 중간에 종료시킬 수 있는 기능(observable구독자에게 오류를 알림)

<img width="481" alt="스크린샷 2022-05-25 오후 2 11 11" src="https://user-images.githubusercontent.com/46097621/170184513-72adf541-ef42-4f60-b0d1-055d8d970548.png">

## Observables(sequence) 생성

### 1. Observables.just()

오직 하나의 요소를 포함하는 sequence 생성

        example(of: "just, of, from") {
          // 1
          let one = 1
          let two = 2
          let three = 3
          
          // 2
          let observable = Observable<Int>.just(one)
        }

참고로 [one, two, three]처럼 하나의 배열로도 삽입 가능하다.

example 메소드

        public func example(of description: String,
                            action: () -> Void) {
            print("\n--- Example of:", description, "---")
            action()
        }

### 2. Observables.of()

타입 추론을 이용하여 secuence 생성

        let observable2_1 = Observable.of(one, two, three)

3개의 integer값에 대한 sequence 생성

        let observable3_1 = Observable.of([one, two, three])
        let observable3_2 = Observable.just([one, two, three])

.of()로 단일요소 만들기 (.just()와 동일한 결과)

[one, tow, three]와 (one, two, three)의 차이를 주의(단일 요소인 배열, 배열이 아닌 다중 요소)

### 3. Observable.from()

오직 array타입만 처리하며 각각 요소들을 하나씩 "emit"하는 기능

       let observable4 = Observable.from([one, two, three])

### 4. Observable.create()

클로저 형식이며 다양한 값(onNext, onCompleted, ...)을 생성할 수 있음

        example(of: "create") {
            let disposeBag = DisposeBag()
            
            let observable = Observable<String>.create({ (observer) -> Disposable in

                observer.onNext("1")
                
                observer.onCompleted()
                
                observer.onNext("?")
                
                return Disposables.create()
            })

            observable.subscribe{(event) in
                print(event)
            }
            
            /* prints
                next(1)
                completed
             */
        }

        // 위 Disposeables와 subscribe 내용은 뒤에서 계속

## Observables subscribing




