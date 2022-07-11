# Equatable

## 1. Int, String 끼리는 비교가 가능한데 구조체, 클래스 인스턴스 끼리는 비교가 안되는 이유가 뭘까?

    let num1 = 3
    let num2 = 3
     
    num1 == num2 ✅ // true
     
    let str1 = "so"
    let str2 = "deul"
     
    str1 == str2 ✅ // false

위처럼 Int나 String은 `==` 연산자를 통하여 비교가 가능하여 원하는 결과를 얻어낼 수 있다.

    struct Human {
        var name = ""
        var age = 0
    }
     
    let human1 = Human.init()
    let human2 = Human.init()
     
    human1 == human2 ❌ // Binary operator '==' cannot be applied to two 'Human' operands

하지만 구조체를 `==` 연산자로 비교하려고 하면 에러가 발생한다.

Int, Double, String은 가장 기본적인 자료형이고,

Equatable 프로토콜이 이미 채택되어 있어 컴파일러가 자동으로 구현해주기 때문이다.

`Equatable란 타입끼리 비교연산을 하기 위해 필수적으로 구현해야하는 프로토콜이다.`

![스크린샷 2022-07-11 오전 9 38 41](https://user-images.githubusercontent.com/46097621/178169016-52c675ce-d4fc-48c9-b003-2e5d3aa6b4a2.png)

`static func ==` 를 볼 수 있는데 타입끼리 `==`을 쓰기 위해서 필수적으로 채택해야 하는게 Equatable라는 프로토콜임을 알 수 있다.

## 2. 구조체, 클랫, 열거형에서 비교 연산을 쓰는 방법

### 2-1 구조체

    struct Human: Equatable {
        var name = ""
        var age = 0
    }
     
    let human1 = Human.init()
    let human2 = Human.init(name: "", age: 19)
     
    human1 == human2 ❌ // false

위 처럼 구조체에 Equatable 프로토콜을 채택해주면 된다.

그러나 위에 설명했던 것처럼 `==`메소드를 구현하지 않았다. 

열거형 내 모든 타입이 기본타입인 String, Int라면 직접 메소드를 구현하지 않아도 

Equatable을 채택해주는 것만으로도 사용이 가능하다.

이렇게 할 경우 구조체 내의 프로퍼티(name, age)가 같아야만 true가 되는 것이다.

만약 name이 같으면 같은 인스턴스로 취급하고 싶다면

    struct Human: Equatable {
        var name = ""
        var age = 0
        
        static func == (lhs: Self, rhs: Self) -> Bool {
            return lhs.name == rhs.name
        }
    }
     
    let human1 = Human.init()
    let human2 = Human.init(name: "", age: 19)
     
    human1 == human2 ✅ // true

위 처럼 구현하면 name에 한정해서 비교를 하기 때문에 age가 달라도 동일하다고 할 수 있다.

### 2-2 클래스

    class Human: Equatable { ❌ // Type 'Human' does not conform to protocol 'Equatable'>
        var name = ""
        var age = 0
    }

클래스의 경우 Equatable을 채택하는 것만으로 자동으로 구현해주지 않는다.

이 경우 직접 `==`메소드를 구현해야 한다.

    class Human {
        var name = ""
        var age = 0
    }
     
    extension Human: Equatable {
        static func == (lhs: Human, rhs: Human) -> Bool {
            return lhs.name == rhs.name && lhs.age == rhs.age
        }
    }
     
    let human1 = Human.init()
    let human2 = Human.init()
    human2.age = 10
     
    human1 == human2 ❌ // false

### 2-3 열거형

`연관값이 없는 열거형의 경우`

    enum Gender {
        case male
    }
     
    let man = Gender.male
    let man2 = Gender.male
     
    man == man2 ✅ // true

Equatable를 채택하지 않아도 자동구현이 가능하다.

`연관값이 있는 열거형의 경우`

    enum Gender: Equatable {
        case male(name: String)
    }
     
    let man = Gender.male(name: "A")
    let man2 = Gender.male(name: "B")
     
    man == man2 ❌ // false

Equatable을 채택해주면 가능하고, `==`메소드 구현은 필요치 않다.

### 자료출처

https://babbab2.tistory.com/148?category=828998