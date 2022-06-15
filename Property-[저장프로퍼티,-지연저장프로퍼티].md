# Property [저장프로퍼티, 지연저장프로퍼티]

## 저장프로퍼티

클래스와 구조체에서만 사용 가능하며 값을 저장하기위해  선언되는 상수 및 변수

### 1. 클래스에서의 저장 프로퍼티

    class Human {
        let name: String = "unKnown"
        var age: Int = 0
    }

    let myName: Human? = .init() // 지역 상수

    myName?.name = "ABC" ❌ // 상수이니 에러가 발생  
    myName?.age = 12     ✅ // 변수이니 값 변경 가능

위처럼 Human클래스의 age가 var로 선언되었다 하더라도 myName을 let으로 선언했는데 왜 값변경이 가능한 것일까?

<img width="578" alt="스크린샷 2022-06-15 오전 10 05 56" src="https://user-images.githubusercontent.com/46097621/173717437-ffb33e8a-47c5-4cdd-a2cb-da74d3c97038.png">

클래스는 참조타입이기 때문에 위 처럼 저장이 된다.

지역상수 myName은 스택, Human 인스턴스는 힙에 할당된다.

스택에 있는 myName는 힙영역에 있는 인스턴스를 참조하고 있다. 따라서 스택안에는 힙에 할당된 인스턴스의 메모리 주소가 들어가있다.

![스크린샷 2022-06-15 오전 10 36 10](https://user-images.githubusercontent.com/46097621/173717688-9439b24a-452f-472a-b358-ec182033d61f.png)

그런데 myName를 let으로 선언한다는 것은 위 처럼 힙에 저장된 name, age와는 관계없이 스택영역에 저장된 myName안의 주소값이 상수로 설정되는 것이다.

당연히 상수니까 값을 바꿀 수 없다.

따라서 클래스의 경우 인스턴스를 생성할떄 let, var 무엇으로 선언하든 클래스의 저장 프로퍼티에 접근하는것에는 아무런 영햘을 주지 않는다.

myName이란 스택 상수는 0x11111111이란 인스턴스의 값을 가지고 있고, 그 안의 값을 변경하는것에 영향을 준다.

    let myName: Human? = .init()
    myName = nil   ❌ // 에러발생

    let clone: Human? = .init()
    myName = clone ❌ // 에러발생

myName는 상수이기 때문에 옵셔널타입이라도 nil을 할당할 수 없고 다른 Human 인스턴스를 대입할 수도 없다.

그렇다면 var로 선언해보면 어떨까?

    var myName: Human? = .init()

    myName?.name = "ABC"  ❌ // 클래스 인스턴스의 프로퍼티가 let으로 선언되어 에러 발생
    myName?.age = 12      ✅ // 클래스 인스턴스의 프로퍼티가 var로 선언되어 값 변경 가능
    myName = nil          ✅ // 옵셔널 타입이면 nil할당 가능
    myName = Human.init() ✅ // 다른 Human 인스턴스 대입 가능

### 1. 구조체에서의 저장 프로퍼티

    struct Person {
        let name: String = "unKnown"
        var age: Int = 0
    }

    let myName: Person? = .init()

    myName?.name = "unKnown" ❌ // 상수 및 변수의 값 변경 불가능 에러발생
    myName?.age = 12         ❌ // 상수 및 변수의 값 변경 불가능 에러발생

구조체의 프로퍼티를 let, var 어떤것으로 선언하든 값 변경이 불가능하다.

![스크린샷 2022-06-15 오전 10 59 52](https://user-images.githubusercontent.com/46097621/173720282-47569e9f-f5ba-4f2e-9a44-15bdc1644e80.png)

구조체는 값타입이기 때문에 위처럼 메모리에 저장이 된다.

구조체 내부의 저장 프로퍼티들도 모두 스택에 올라간다. (클래스처럼 힙에 할당된 인스턴스를 참조하지 않음)

따라서 myName라는 구조체를 let으로 선언하면

![스크린샷 2022-06-15 오전 11 03 14](https://user-images.githubusercontent.com/46097621/173720643-21feefbb-98a1-49aa-a677-926875d7bc20.png)

위처럼 저장프로퍼티들이 상수이든 변수이든 상관없이 let으로 선언하면 모든 멤버를 변경할 수 없다.

    let myName: Person? = .init()

    myName = nil   ❌ // let으로 선언되어 옵셔널이라도 nil할당 불가능하다.

    let clone: Person? = .init()

    myName = clone ❌ // 다른 구조체의 인스턴스 역시 할당 안됨

클래스와 마찬가지로 let으로 선언되면 nil할당과 타 구조체의 인스턴스도 할당이 안된다.

    var myName: Person? = .init()

    myName?.name = "ABC"   ❌ // 구조체 인스턴스의 프로퍼티가 let으로 선언되어 에러 발생
    myName?.age = 12       ✅ // 구조체 인스턴스의 프로퍼티가 var로 선언되어 값 변경 가능
    myName = nil           ✅ // 옵셔널 타입이면 nil할당 가능
    myName = Person.init() ✅ // 다른 Person 인스턴스 대입 가능

하지만 var로 선언하게되면 var로 선언된 프로퍼티의 값도 변경할 수 있다. (당연히 name은 상수니 변경불가)

## 지연 저장 프로퍼티

프로퍼티가 호출되기 전까지는 선언만 될 뿐 초기화하지 않고, 

프로퍼티가 호출되면 초기화하는 저장 프로퍼티이다.

    class Contacts {
        var email: String = ""
        var address: String = ""
        
        init() { print("초기화 완료") } ✅
    }

    class Human {
        var name: String = "unknown"
        var contacts: Contacts = .init() ✅
    }

    let human: Human = .init()

    // 초기화 완료

human이라는 인스턴스를 만들고 초기화를 하면 Human 인스턴스 내의 모든 프로퍼티들이 초기화 되며

contacts라는 프로퍼티도 초기화된다. 따라서 Contacts 클래스의 초기화 구문이 실행되는 것이다.

    class Contacts {
        var email: String = ""
        var address: String = ""
        
        init() { print("초기화 완료") } ❌ // 실행되지 않음
    }

    class Human {
        var name: String = "unknown"
        lazy var contacts: Contacts = .init() ✅
    }

    let human: Human = .init()

contacts에 lazy키워드가 붙으면 지연되기 떄문에 Contacts를 초기화 하지 않음

    human.contacts.address = "none"
    
    // 초기화 완료 ✅

하지만 contacts라는 변수에 접근하게 되면 이때 contacts란 변수가 초기화되면서 Contacts의 초기화 구문이 실행된다.

    lazy let contacts: Contacts = .init() ❌ // error: 'lazy' cannot be used on a let
    lazy var contacts: Contacts = .init() ✅

참고로 lazy 키워드는 항상 변수로 사용해야 한다. 

    class Contacts {
       var email: [String] = .init(repeating: "", count: 100000)
       var address: String = ""

       init() { print("초기화 완료") }
    }

    class User {
       let name: String = "unknown"
       lazy var contacts: Contacts = .init()
    }

위와 같은 정보가 있다고 생각해보자

만약 절반의 User만 Contacts 정보를 가지고 있다고 할떄 

lazy 키워드를 붙여주지 않는다면 Contacts라는 인스턴스가 100,000개가 생겨버릴것이다. 

(lazy 키워드르 사용하여 Contacts 정보를 가지고 있지 않은 User의 인스턴스는 아예 초기화를 시키지 않아도 되니 성능면에서 좋다..














### 참고자료

https://babbab2.tistory.com/118