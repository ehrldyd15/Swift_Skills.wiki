# 1. 튜플이란?

별거없다.... 리마인드 차원에서 가볍게 가보자

    let testA = (15, 16)
    print(testA) // (15, 16)

    let testB = ("테스트", 16, 25.0)
    print(testB) // ("테스트", 16, 25.0)

괄호 내에 원하는 타입을 나열할 수 있다.

타입은 섞어도 된다.

### 1-1. 튜플에 대한 접근은 .(dot)을 사용한다.

    let testB = ("테스트", 16, 25.0)
    print(testB.0) // "테스트"
    print(testB.1) // 16
    print(testB.2) // 25.0

위의 예제처럼 인덱스로 접근이 가능하다.

### 1-2. 상수와 변수에 따른 형태

    let testA = ("테스트", 16, 25.0)
    testB.0 = "테스트2" // Error
    
    var testB = ("테스트", 16, 25.0)
    testB.0 = "테스트2" // 수정됨

상수로 선언된 튜플은 수정불가

변수로 선언된 튜플은 수정가능

### 1-3. 튜플을 선언한 후엔 자료형 및 멤버의 갯수는 수정할 수 없다.

    var testA = ("테스트", 16, 25.0)
    testB.0 = 100 // 선언을 String으로 했기 때문에 인트값이 들어갈 수 없음

한번 선언한 튜플 내부 인덱스의 타입은 동일해야 한다.

이런식으로 튜플을 사용하게 된다면 해당인덱스의 타입이 무엇인지 모르기 때문에 제대로 사용할 수 없다.

# 2. Named Tuple

    var testA = (name: "테스트", age: 16, weight: 63.5)
    print(testA.name) // "테스트"
    print(testA.age) // 16
    print(testA.weight) // 63.5

튜플 내부 값에 이름을 설정해주어 인덱스가 아닌 이름으로 접근이 가능하다.

# 3. 튜플 분해

    var testA = (name: "테스트", age: 16, weight: 63.5)
    
    let name = testA.name
    let age = testA.age
    let weight = testA.weight

이런식으로 코딩을 하면 코드가 많아지고 지저분해진다. 

    var testA = (name: "테스트", age: 16, weight: 63.5)
    
    let (name, age, weight) = testA
    
    print(name) // 테스트
    print(age) // 16
    print(weight) // 63.5

상수 3개를 차례대로 생성하고 튜플 멤버 값을 순서대로 저장한다.

### 3-1. 튜플의 갯수와 지정할 상수의 갯수는 동일해야 한다

    var testA = (name: "테스트", age: 16, weight: 63.5)
    
    let (name, age, weight) = testA // ("테스트", 16, 63.5)
    
    let (name, age) = testA // Error
    
    let (name, age, weight, height) = testA // Error

튜플 갯수와 지정할 상수의 갯수는 동일해야 한다.

### 3-2. 상수를 생략하고 싶다면 wildcard pattern을 이용한다

    var testA = (name: "테스트", age: 16, weight: 63.5)
    
    let (name, age, _) = testA // ("테스트", 16, 63.5)

# 4. Tuple Matching

Switch문을 사용할떄 Tuple Matching을 지원하기 때문에 유용하게 쓸 수 있다.

### 4-1. Tuple Matching을 지원하는 Switch 문

    let testDouble = (1000.0, 2000.0)
    
    switch testDouble {
    case (1000, 2000):
        print("OK")
    default:
        break
    }

case 조건을 위처럼 Tuple 자료형으로 설정하는것이 가능하다.

### 4-2. Interval Matching

    let testDouble = (1000.0, 2000.0)
    
    switch testDouble {
    case (1000...1500, 2000):
        print("OK")
    default:
        break
    }

### 4-3. wildcard pattern을 이용해 원하는 멤버 값에 대한 조건을 걸 수 있다

    let testDouble = (1000.0, 2000.0)
    
    switch testDouble {
    case (_, 900):
        print("NO")
    case (1000...1500, 2000):
        print("OK")
    default:
        break
    }

### 4-4. value binding을 활용할 수 있다

        let testDouble = (15.0, 10.0)
        
        switch testDouble {
        case let(w, h) where w / h == 15.0 / 10.0:
            print("15:10")
        case (_, 900):
            print("NO")
        case (1000...1500, 2000):
            print("OK")
        default:
            break
        }

튜플의 멤버 값은 상수 w, h에 바인딩해서 조건문을 만드는것이 가능하다.





