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

"옵저버에 대한 구독" 즉, 옵저버에 담긴 이벤트들을 방출(emit)하는 것이 subscribe메소드를 사용하는 것

### 1. observable.subscribe()

사전 작업 : Observable에 요소 추가

        example(of: "subscribe") {
          let one = 1
          let two = 2
          let three = 3
          
          let observable = Observable.of(one, two, three)
        }

구독하기(subscribe)

        observable.subscribe { event in
          print(event)
          
          /*
          --- Example of: subscribe ---
            next(1)
            next(2)
            next(3)
            completed
          */
        }

.subscribe는 정수의 이벤트 객체를 파라미터로 하는 escaping 클로저 형식 메소드, 반환값은 Disposable

<img width="519" alt="스크린샷 2022-05-25 오후 2 48 36" src="https://user-images.githubusercontent.com/46097621/170189063-f0fced96-b800-4193-98b0-0aa932d357cb.png">

### 2. observable.subscribe(onNext:)

next요소만 처리한다는 의미(위에서 그냥 subscribe메소드는 completed까지 출력 했지만 이것은 아닌것을 확인)

        observable.subscribe(onNext: { element in
            print(element)
            
            /* prints
             1
             2
             3
             */
        })

### 3. empty()로 설정된 Observable

subscribe()시, "completed"만 출력

        example(of: "empty") {
            let observable = Observable<Void>.empty()
            
            observable.subscribe(
                
                onNext: { (element) in
                    print(element)
            },
                
                onCompleted: {
                    print("Completed")
            }
            )
        }
        
        /* Prints:
         Completed
        */

### 4. never()로 설정된 Observable

        example(of: "never") {
            let observable = Observable<Any>.never()
            
            observable
                .subscribe(
                    onNext: { (element) in
                        print(element)
                },
                    onCompleted: {
                        print("Completed")
                }
            )
        }

### 5. range()로 설정된 Obervable

클로저에서 인수를 주목 "(i) in"

        example(of: "range") {
            
            let observable = Observable<Int>.range(start: 1, count: 10)
            
            observable
                .subscribe(onNext: { (i) in
                    
                    let n = Double(i)
                    let fibonacci = Int(((pow(1.61803, n) - pow(0.61803, n)) / 2.23606).rounded())
                    print(fibonacci)
                })
        }

## disposing

subscribe가 Observables안에 있는 이벤트들을 방출(emit)하는 것이라면,

disposing은 subscribe를 취소하는 것이다.

### 1. dispose()

지금은 Observable의 이벤트가 3개있어서 3개 출력 후 "completed"를 출력하지만,

Observable의 이벤트가 무한대가 등록되어 있다면 일정 수준에서 dispose()에서 종료후 "completed"출력

        example(of: "dispose") {
            
            let observable = Observable.of("A", "B", "C")
            
            let subscription = observable.subscribe({ (event) in
                
                print(event)
            })
            
            subscription.dispose()
        }

### 2. disposeBag

        example(of: "DisposeBag") {
            
            let disposeBag = DisposeBag()
            
            Observable.of("A", "B", "C")
                .subscribe{
                    print($0)
                }
                .disposed(by: disposeBag) // subscribe로부터 방출된 리턴 값을 disposeBag에 추가
            
            print(disposeBag)
            // prints : RxSwift.DisposeBag
        }

### 3. Observable.create에서의 dispose

completed는 작동하지 않음

        enum MyError: Error {
             case anError
         }
         
         example(of: "create") {
             let disposeBag = DisposeBag()
             
             Observable<String>.create({ (observer) -> Disposable in
                 observer.onNext("1")
                 
                 observer.onError(MyError.anError)
                 
                 observer.onCompleted()
                 
                 observer.onNext("?")
                 
                 return Disposables.create()
             })
                 .subscribe(
                     onNext: { print($0) },
                     onError: { print($0) },
                     onCompleted: { print("Completed") },
                     onDisposed: { print("Disposed") }
             ).disposed(by: disposeBag) // 이 구문이 있는 이유 : 메로리 제거함으로써 메모리 효율확보
         }
         
         /* Prints:
          1
          anError
          Disposed
         */

동기가 아닌 비동기이므로 crete블록과 subscribe블록 동시에 실행이라고 생각해야 한다.

### 4. Obervable.deferred() 

deferred: 연기된

"Obervable Factory" 개념 : lazy var변수와 같이 Obervable.scribe()하는 순간 observable.deferred()가 실행

        example(of: "deferred") {
            let disposeBag = DisposeBag()
            
            var flip = false
            
            let factory: Observable<Int> = Observable.deferred(){
                
                flip = !flip
                
                if flip {
                    return Observable.of(1,2,3)
                } else {
                    return Observable.of(4,5,6)
                }
            }
            
            for _ in 0...3 {
                factory.subscribe(onNext: {
                    print($0, terminator: "")
                })
                    .disposed(by: disposeBag)
                
                print()
            }
        }

## Traits














### 자료 출처

https://ios-development.tistory.com/97?category=916618