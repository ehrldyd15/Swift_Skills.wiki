# Property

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

### 참고자료

https://babbab2.tistory.com/118