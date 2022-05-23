# 클로저(Closure)란?

- 클로저는 사용자의 코드 안에서 전달되어 사용할 수 있는 로직을 가진 중괄호“{}”로 구분된 코드의 블럭이며, 일급 객체의 역할을 할 수 있다.

- 일급 객체는 전달 인자로 보낼 수 있고, 변수/상수 등으로 저장하거나 전달할 수 있으며, 함수의 반환 값이 될 수도 있다.

- 참조 타입이다.

- 함수는 클로저의 한 형태로, 이름이 있는 클로저이다.

## 클로저 표현

    let reverseNames = names.sorted(by: { (s1: String, s2: String) -> Bool in return s1 > s2})

위의 형태의 클로저는 함수로 따로 정의된 형태가 아닌 인자로 들어가 있는 인라인 클로저라고 부른다.

## 클로저 축약

1. 타입 생략

위의 예제에서 sorted(by:)의 경우는 이미 (string, string) -> Bool 타입의 인자가 들어와야 하는지 알고 있기 때문에

클로저에서 타입을 명시하는 것을 생략 할 수 있다.

    let reverseNames = names.sorted(by: {s1, s2 in return s1 > s2})

하지만 코드를 알아보기 힘들고 가시성이 없어서 타입 정도는 명시하는것이 좋음

2. 반환타입 생략

반환 키워드를 생략하는것이 가능하다.

let reverseNames = names.sorted(by: {s1, s2 in s1 > s2})

3. 인자이름 생략

인자 값을 축약해서 사용할 수 있다. (인자의 표기는 $0부터 순서대로)

    let reversedNames = names.sorted(by: { $0 > $1 })

4. 연산자 메소드

연산자를 사용할 수 있는 타입은 연산자만 남길 수 있다.

    let reversedNames = names.sorted(by: > )

5. 후행클로저

인자로 클로저를 넣기가 길다면 후행 클로저를 사용하여 함수의 뒤에 표현 가능

    let reversedNames = names.sorted() { $0 > $1 }

함수의 마지막 인자가 클로저이고, 후행 클로저를 사용하면 괄호"()"를 생략할 수 있다.

    let reversedNames = names.sorted { $0 > $1 }
    let reversedNames = names.sorted { (s1: String, s2: String) -> Bool in return s1 > s2 }


### 참고자료

https://medium.com/@jgj455/%EC%98%A4%EB%8A%98%EC%9D%98-swift-%EC%83%81%EC%8B%9D-closure-aa401f76b7ce