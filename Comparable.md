# Comparable

## Comparable이란?

`>` `<` `>=` `<=` 등의 이러한 것들을 사용하기 위하여 Comparable 프로토콜을 준수해야 하는 것이다.

    let num1 = 10
    let num2 = 20
     
    num1 > num2 ❌ // false
    num1 <= num2 ✅ // true

위 처럼 Int타입을 비교할 수 있었던 이유는 

역시나 기본 자료형은 자동으로 컴파일러가 Comparable을 준수하기 때문이다.

하지만 Int와 Double은 이해를 하는데 String은 어떻게 비교를 할까?

    let str1 = "a"
    let str2 = "A"
    let str3 = "b"
     
    str1 > str2 ✅ // true
    str1 > str3 ❌ // false

String의 경우엔 이 또한 기본 자료형이라 Comparable을 자동채택하고 있어서

별 문제 없이 >를 사용할 수 있지만, 이 때 대소비교에 대한 기준이 되는 것은 

![스크린샷 2022-07-11 오후 3 52 42](https://user-images.githubusercontent.com/46097621/178205644-420ca34e-82ab-43f6-b990-cfe09550bd08.png)

유티코드 값 기준이다.

![스크린샷 2022-07-11 오후 3 53 50](https://user-images.githubusercontent.com/46097621/178205869-74d1e6c1-c401-447a-8e6f-2586a22fb2cd.png)

Comparable을 더 살펴보면 Equatable을 채택하고 있다.

구조체, 클래스, 열거형의 대소 비교연산을 위하여 Comparable을 직접 채택하고, 필요시 직접 구현이 필요하다.  

## 2. 구조체, 클래스, 열거형에서 비교연산

### 2-1 구조체

    struct Person: Comparable {
        var name = ""
        var age = 0
    }
     
    let alpha = Person.init(name: "ABC", age: 28)
    let number = Person.init(name: "123", age: 30)

![스크린샷 2022-07-11 오후 4 14 46](https://user-images.githubusercontent.com/46097621/178208981-d7929b33-c326-450c-ba2b-d898b97a9541.png)

위와 같은 에러가 발생한다.

Comparable의 경우 구조체에서 Comparable을 채택하는 것만으로 사용할 수 없다.

그도 그럴것이....

Equatable이나 Hashable 같은 경우, 따로 구현을 해주지 않으면

"모든 저장 프로퍼티"를 비교하거나 Hash하는 것으로 알아서 구현을 해줬다.

근데 Comparable 같은 경우는,

name이란 글자로 비교를 해야할지, age란 숫자로 비교를 해야할지,

혹은 그 둘 모두로 비교를 해야할지에 대해서 알 수 없기 떄문에

이때는 클래스가 그랬던 것 처럼 구조체도 프로토콜의 메서드를 직접 구현해주어야 한다.

근데 `<` `<=` `>` `>=` 이 네개 언제 다 구현해야한다고 생각할 수 있지만 다행스럽게도..

Swift는 `<` 이 메서드 하나만 작성하면 된다.

    struct Person: Comparable {
        static func < (lhs: Person, rhs: Person) -> Bool {
            return lhs.age < rhs.age
        }
        
        var name = ""
        var age = 0
    }
     
    let alpha = Person.init(name: "ABC", age: 28)
    let number = Person.init(name: "123", age: 30)
     
    alpha = number ❌ // false
    alpha <= number ✅ // true

이런 식으로 하나만 구현해도 다 사용 가능하고, 구현해 놓은 것처럼 age를 통해 대소비교도 가능하다.

### 2-2 클래스 

    import UIKit
     
    class Person: Comparable {
        static func < (lhs: Person, rhs: Person) -> Bool {
            return lhs.age < rhs.age
        }
        
        var name: String
        var age: Int
        
        init(name: String, age: Int) {
            self.name = name
            self.age = age
        }
    }
     
    let alpha = Person.init(name: "ABC", age: 28)
    let number = Person.init(name: "123", age: 30)

위 처럼 구현하면 에러가 발생한다.

![스크린샷 2022-07-11 오후 4 22 34](https://user-images.githubusercontent.com/46097621/178210185-a14671e4-5e12-490f-800f-9340e8cadb35.png)

Equatable에서 봤듯이

    import UIKit
     
    class Person: Comparable {
        static func == (lhs: Person, rhs: Person) -> Bool {
            return lhs.name == rhs.name && lhs.age == rhs.age
        }
        
        static func < (lhs: Person, rhs: Person) -> Bool {
            return lhs.age < rhs.age
        }
        
        var name: String
        var age: Int
        
        init(name: String, age: Int) {
            self.name = name
            self.age = age
        }
    }
     
    let alpha = Person.init(name: "ABC", age: 28)
    let number = Person.init(name: "123", age: 30)
     
    alpha > number ❌ // false
    alpha <= number ✅ // true

이렇게 클래스에서 Comparable을 채택하고 싶다면 `==` `<` 두 가지 메소드를 구현해야 한다.

### 2-3 열거형

열거형의 경우 조건이 있다.

Swift5.3 미만의 경우 Comparable을 채택 & 구현 해야한다.

    enum Number: Int, Comparable {
        static func < (lhs: Number, rhs: Number) -> Bool {
            return lhs.rawValue < rhs.rawValue
        }
        
        case one, two, three
    }
     
    Number.one > Number.two ❌ // false

`(Swift 5.3+) 연관값이 없거나 / 연관값이 모두 Comparable을 채택하고 있는 경우`

이 경우에는 ComParable을 채택 하는 것만으로도 사용이 가능하다.

`(Swift 5.3+)연관값 중 하나라도 Comparable을 채택하지 않은 경우`

이 경우엔 채택 뿐 아니라 < 메소드를 직접 구현 해줘야 한다.

### 참고자료

https://babbab2.tistory.com/150?category=828998