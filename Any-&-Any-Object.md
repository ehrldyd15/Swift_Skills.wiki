# Any & Any Object

## 1. Any & Any Object

타입 캐스팅을 수행할 때 일반적으로 상속 관계에 있는 클래스끼리만 캐스팅이 가능하지만,

Any와 AnyObject 타입을 사용할 경우, 상속 관계에 있지 않아도 타입 캐스팅을 할 수 있다.

### 1-1 Any: 모든 타입을 저장

        var nums: [Int] = []
         
        nums.append(1) ✅
        nums.append(1.0) ❌ // Cannot convert value of type 'Double' to expected argument type 'Int'
        nums.append("sodeul") ❌ // Cannot convert value of type 'String' to expected argument type 'Int'
        nums.append(false) ❌ // Cannot convert value of type 'Bool' to expected argument type 'Int

당연하겠지만 배열을 Int타입으로 선언했으면 Int타입 이외에는 에러가 발생한다.

        var things: [Any] = []
         
        things.append(1)
        things.append(1.0)
        things.append("AAA")
        things.append(false)
        things.append(Human.init()))
        things.append({ print("I am AAA!") })

하지만 Any로 선언하면 모든 타입이 가능하다.

Any 타입엔 Value 타입(구조체, 열거형), Reference 타입(클래스, 클로저)이건 상관 없이 모두 저장이 가능하다.

### 1-2 AnyObject: 모든 클래스 타입을 저장한다

AnyObject로 선언될 경우, `클래스 타입`만 저장할 수 있다.

        var things: [AnyObject] = []
         
        things.append(1) ❌ // Argument type 'Int' expected to be an instance of a class
        things.append(1.0) ❌ // Argument type 'Double' expected to be an instance of a class
        things.append("sodeul") ❌ // Argument type 'String' expected to be an instance of a class
        things.append(false) ❌ // Argument type 'Bool' expected to be an instance of a class
        things.append(Teacher.init())) ✅
        things.append({ print("I am Sodeul!") }) ❌ // Argument type '()->()' expected to be an instance of a class

클래스 타입인 Teacher 인스턴스를 제외하고는 모두 에러가 발생한다.

다만 저장하려는 타입이 클래스이면 그만이라 

        things.append(Teacher.init()))
        things.append(Student.init()))   

위처럼 Human이고 Teacher이고 상관없이 모든 클래스 객체를 저장할 수 있다.

## 2. Any & AnyObejct의 타입 캐스팅

### 2-1 as를 이용한 패턴 매칭(switch)

as는 업캐스팅 혹은 `패턴매칭`에 쓰인다.

        for thing in things {
            switch thing {
            case _ as Int:
                print("Int Type!")
            case _ as Double:
                print("Double Type!")
            case _ as String:
                print("String Type!")
            case _ as Human:
                print("Human Type")
            case _ as () -> ():
                print("Closure Type")
            default:
                print("something else")
            }
        }

switch문을 활용해서 해당 타입일 경우(캐스팅에 성공했을때) case문이 실행될 수 있다.

### 2-2 as? as!를 이용한 다운캐스팅(Downcasting)

Any & AnyObject가 모든 타입을 저장할수는 있지만 단점도 있다. 

        var name: Any = "AAA"

이런 식으로 Any로 선언 했다고 해도 결국에는 String 타입이다. 하지만 name에 대고 String의 메소드나 프로퍼티에 접근하려고 하면

![스크린샷 2022-07-07 오전 11 06 26](https://user-images.githubusercontent.com/46097621/177674675-58a221d9-59fa-4c59-b874-68b54fe89fb0.png)

자동완성이 나오지 않는다. 여기서 억지로 String에서 제공해주는 함수를 쓰려고 해도

![스크린샷 2022-07-07 오전 11 07 15](https://user-images.githubusercontent.com/46097621/177674771-33b4ea74-581f-4124-8765-0cf6c8543ce5.png)

에러가 발생한다.

Any나 AnyObject는 런타임 시점에 타입이 결정되기 때문에,

컴파일 시점에 위와 같이 해당 타입에 대해 알 수 없다. 

때문에 해당 타입의 멤버에도 접근할 수 없음

따라서, 만약 Any 타입인 name을 String으로 사용하고 싶다면,

        if var name = name as? String {
            name.append("123")
        }

위 처럼 as나 as?를 통해, 다운캐스팅 한 후에 사용해야 한다.

## 3. Any와 AnyObject를 남용하면 안된다.

Swift는 타입에 민감한 언어이다. 

Any와 AnyObject는 그런 Swift의 컨셉에 어긋나는 타입이다.

런타임 시점에 타입이 결정되기 떄문에 오류가 발생하면 런타임 오류에 빠지게 된다.

또한, 타입캐스팅 하기 전까진 2번과 같이 매우 사용이 불편하다. 

### 참고자료 

https://babbab2.tistory.com/128?category=828998