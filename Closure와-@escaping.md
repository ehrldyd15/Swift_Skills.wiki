# Closure와 @escaping

## 1. 클로저에서 @escaping은 언제 붙일까?

    func test(completion: () -> ()) {
        completion()
    }

completion이라는 매개변수의 탕비은 매개변수가 없고, 리턴타입도 없는 () -> ()이라는 함수 타입이다.

파라메터로 클로저를 받을 수 있는 이유는 클로저가 Swift에서 1급 객체이기 때문이다.

변수나 상수에 대입이 가능하며 파라메터 인자로 넘겨주기도 가능하다.

    test {
        print("AAA") // AAA
    }

위 처럼 매개변수로 함수를 넘겨줄 수 있고, 실제로 그 매개변수로 넘겨준 함수가

test란 함수 내부에서 completion이란 매개상수로 저장되어 사용된다.

    func test(completion: () -> ()) {
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
            completion()
        }
    }

위 예제는 completion에 저장된 클로저를 3초 후에 실행시키는 코드이다.

하지만 위 처럼 작업하면 에러가 발생한다.

![스크린샷 2022-07-26 오전 8 35 46](https://user-images.githubusercontent.com/46097621/180892322-aac0dda2-9eb2-42a0-8f29-e4da3c3e7d3e.png)

일반적으로 위 처럼 아무런 키워드 없이 파라메터로 받는 클로저는 모두 `non-escaping closure`이기 떄문이다.

말그대로 탈출이 불가한 클로저이다.

함수의 `흐름`을 탈출하지 않는 클로저란 의미이며 `함수가 종료되고 나서 클로저가 실행될 수 없다`는 것이다.

함수가 종료될 떄 클로저의 사용도 같이 종료되어야 하는 것이다.

그런데 위의 예제에서는 async로 3초 뒤에 클로저를 실행하게 되어있다. 

    func test(completion: () -> ()) {
        print("함수 시작") 
        
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
            print("언제 실행됨?") ✅
        }
        
        print("함수 끝")
    }

    test { }
    print("함수 완전 끝")
    
    // 함수 시작
    // 함수 끝
    // 함수 완전 끝
    // 함수 언제 실행됨?

이렇게 된다.

당장은 completion에 에러가 발생하기 떄문에 print 함수로 살펴보자

함수 내부에서 3초 뒤에 실행되는 `Async Task`를 줬기 때문에

이론상 함수의 생애주기가 완전히 끝났지만 그 이후에는 해당 작업이 실행된다.

이것이 `함수의 흐름을 탈출`한 상황이라 한다.

3초 뒤에 실행되는 Async Task를 completion으로 다시 바꾸면

`completion`은 함수가 끝나기 전에 실행이 모두 종료되어야 하는데 

함수의 흐름을 벗어나 호출되어야 하기 떄문에 이것은 `non-escaping parameter가 아니라고 에러가 발생`하는 것이다.

따라서 

non-escaping closure의 경우

- 함수 내부에서 직접 실행하기 위해서만 사용한다.

- 따라서 파라미터로 받은 클로저는 변수나 상수에 대입할 수 없다.

- 중첩 함수 내부에서 클로저를 사용할 경우, 중첩함수를 리턴할 수 없다.

- 함수의 실행 흐름을 탈출하지 않아, 함수가 종료되기 전에 무조건 실행 되어야 한다.

위와 같은 특징을 가지고 있다.

파라메터로 받은 클로저를 비동기로 사용하거나 함수의 흐름을 탈출하고 싶다면

비로소 `@escaping` 키워드를 쓸 수 있는 것이다.

    func test(completion: @escaping () -> ()) { ✅
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
            completion()
        }
    }

이런 식으로 함수의 타입 선언 전에 @escaping이란 키워드를 붙여주면 

이 클로저는 함수의 실행 흐름에 상관 없이 실행되는 클로저라고 알려주는 것이다.  

    test {
        print("언제 실행됨?")
    }
    
    print("함수 끝")
    
    // 함수 끝
    // 함수 언제 실행됨?

completion이 잘 실행된다.

## 2. 클로저를 Optional Type으로 선언

    func test(completion: @escaping (() -> ())?) {
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
           completion?()
        }
    }

위 처럼 옵셔널 타입으로 감싸서 선언해주면

![스크린샷 2022-07-26 오전 8 59 10](https://user-images.githubusercontent.com/46097621/180894486-1324c4c0-2180-4e55-96b5-06ae25ffd0b7.png)

에러가 발생한다.

`클로저가 이미 escaping이니 @escaping을 삭제하라는 에러다.`

따라서 Fix를 하면

    func test(completion: (() -> ())?) {
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
           completion?()
        }
    }

3초 뒤에 실행되는 클로저임에도 @escaping이 사라졌다.

더욱 자세하게 알아보자.

## 3. 파라메터 타입이 Optional Closure일 경우, 더이상 Closure 파라메터 타입이 아닌 Optional 파라메터 타입이다.

우선 옵셔널 클로저가 아닐 경우 파라메터 completion의 타입을 보면

    func test(completion: () -> ()) {
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
           completion()
        }
    }

![스크린샷 2022-07-26 오전 9 05 40](https://user-images.githubusercontent.com/46097621/180895148-65ca1570-b1fa-4130-9e64-e6e7f0cfcbb9.png)

이떄 completion이라는 매개상수의 파라메터 타입은 `() -> ()`로 함수 타입 즉, `클로저 타입`이다.

그런데 옵셔널을 붙이면

    func test(completion: (() -> ())?) {
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
           completion?()
        }
    }

![스크린샷 2022-07-26 오전 9 05 46](https://user-images.githubusercontent.com/46097621/180895153-a5695a1d-c706-45d6-a93b-b49910fc1787.png)

옵셔널을 붙이는 순간 completion의 타입은 `(() -> ())?`가 되며 더이상 클로저 타입은 아니다.

() -> ()라는 함수 타입을 제네릭 함수의 Type Parameter로 받은 `옵셔널 타입`이다.

함수타입인 ()->()와 이것을 옵셔널로 감싼 (() -> ())?는 서로 완전히 다른 타입이라는 의미이다.

예를 들어

![스크린샷 2022-07-26 오전 9 09 12](https://user-images.githubusercontent.com/46097621/180895420-dab9c4a4-122e-4687-a136-ec86551799d7.png)

옵셔널이라는 포장지가 씌워진 것이기 때문에 더 이상 String 타입이 아닌 Optional<String>타입이다.

따라서 사용할때도 그 포장지를 벗겨줘야 한다.

함수 타입을 제네릭 타입인 옵셔널로 감싸버렸기 때문에, 더이상 함수(클로저) 타입이 아니어서 

기본적으로 파라미터로 받는 클로저는 함수 흐름을 탈출하지 못한다.

위 조건에서 클로저 조건을 벗어나 버렸기 때문에 

`@escaping` 키워드를 붙이지 않아도 Int, String과 같은 자료형을 파라메터로 넘길때 처럼 사용할 수 있는 것이다.

    func test(completion: Int) {
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
           print(completion)
        }
    }

    test(completion: 5)

    // 5

위 에서 Int형을 파라메터로 받아서 함수 흐름을 탈출해서 사용한다고 해도 @escaping을 붙이지 않는다.

Optional<() -> ()> 타입 또한 위 처럼 사욜하면 된다는 의미이다.

## 4. 자동으로 escaping으로 동작하기 때문에, @escaping을 붙이지 않아도 정상 작동한다.

    func test(completion: (() -> ())?) {
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
           completion?()
        }
    }

    test {
        print("completion")
    }

    // completion

위 에서 completion이란 메소드는 함수의 흐름을 탈출하여 실행되지만

@escaping이란 키워드를 붙이지 않아도 된다.

### 참고자료

https://babbab2.tistory.com/164?category=828998