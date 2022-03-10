# 1. Dynamic Dispatch의 성능상 문제점

앞서 Dispatch에 대해 설명할 때 Dynamic Dispatch는 

런타임 시에 vTable을 찾아 메소드를 실행하기 때문에 성능상 손해를 본다는것을 알았다.

그럼 가장 대표적으로 Dynamic Dispatch로 동작하는 Class의 경우에는 오버라이딩의 가능성 때문에 Dynamic Dispatch로 동작한다.

    class Human {
        func callHello() {
            print("Hello Human!")
        }
    }
    
    class Teacher: Human { }

    var human: Human = Teacher()
    human.callHello() // Hello Human!

human이란 변수는 Human 타입임에도 불구하고 callHello()란 메소드를 실행할 때

Human 클래스를 참조해야 할지, 혹은 오버라이딩 한 하위 클래스에서 참조해야 할지를 

런타임 시점에 vTable이란 것을 통해 찾으므로 오버헤드(overhead)가 발생한다.

이처럼, Swift에서 클래스는 상속을 지원하기 때문에 오버라이딩의 가능성이 있어서 Dynamic Dispatch로 동작한다.

사실 Property 또한 오버라이딩이 가능하기 때문에 Property도 같이 Dynamic Dispatch로 동작한다.

따라서 성능이 중요한 코드에서 Dynamic Dispatch는 사실 바람직하지 않을 수 있다.

만약 상속 가능성이 없는 클래스나, 오버라이딩이 되지 않는 프로퍼티와 메소드의 경우, 굳이 Dynamic Dispatch로 동작할 필요가 없으니

이를 Static Dispatch로 바꿔주는 방법을 아래에서 설명하기로 한다.

# 2. Static Dispatch를 이용한 성능 최적화 방법

### 2-1. 상속, 오버라이딩 될 필요가 없는 클래스, 메소드, 프로퍼티에 final 키워드 입력

swift에서 final은 클래스, 메소드, 프로퍼티 앞에 붙일 수 있는 키워드이다.

final이 붙은 클래스의 경우 상속이 불가하고, 메소드, 프로퍼티에 붙을 경우 더이상 하위 클래스에서 오버라이딩을 할 수 없게 된다.

    final class Human {
        var name: String = ""
        
        func callHello() {
            print("Hello Human!")
        }
    }
     
    class Teacher: Human { } // error! Inheritance from a final class 'Human'

위와 같이 Human 자체가 상속이 불가능 하기 때문에 클래스 내의 모든 프로퍼티(name), 메소드(callHello)가 Static Dispatch로 동작한다.

만약 프로퍼티, 메소드에 한해 final을 붙인다면

    class Human {
        final var name: String = ""
        
        var age: Int = 0
        
        final func callHello() {
            print("Hello Human!")
        }
        
        func callGoodbye() {
            print("Goodbye Human!")
        }
    }

final 키워드가 붙은 프로퍼티(name), 메소드(callHello)는 오버라이딩이 불가하여 Static Dispatch로 동작한다.

final 키워드가 붙지 않은 프로퍼티(age), 메소드(callGoodbye)는 오버라이딩이 가능하므로 Dynamic Dispatch로 동작한다.

### 2-2. 접근이 현재 파일로 제한되는 경우 private 키워드 붙이기

private 키워드를 붙일 경우, 참조할 수 있는 곳이 현재 파일로 제한된다.

따라서 컴파일러는 private 키워드가 참조될 수 있는 곳에서 오버라이딩이 되는지 안 되는지를 알아서 판단하게 된다.

그리고 만약 오버라이딩 되는 곳이 없다면 스스로 final 키워드를 추론해서 Static Dispath로 동작한다.

    class Human {
        private var name: String = ""
        private var alias: String = ""
        
        var age: Int = 0
        
        class human: Human {
            override var name: String {
                didSet {
                    print("이름 바꼈다!")
                }
            }
        }
    }

여기서 private 키워드가 붙은 name, alias는 컴파일러가 오버라이딩이 될 수 있는지를 알아서 판단한다.

따라서 name이란 프로퍼티는 참조될 수 있는 곳(human)에서 오버라이딩을 하고 있으며 이때는 Dynamic Dispatch로 동작하고

alias란 프로퍼티는 참조될 수 있는 곳에서 오버라이딩을 하고 있지 않으니 이때는 Static Dispatch로 동작한다.

private 키워드가 붙지 않은 age는 당연히 Dynamic Dispatch로 동작하게 된다.

그런데 name이란 키워드는 private가 붙어서 외부에서 호출을 못하는데 

오버라이딩 하는 거랑 Dynamic Dispatch로 동작하는 거랑 무슨 연관이 있을까?

    class Human {
        private var name: String = ""
        private var alias: String = ""
        
        var age: Int = 0
     
        class Human2: Human {
            override var name: String {
                didSet {
                    print("이름 바꼈다!")
                }
            }
        }
     
        func resetName() {
            name = ""
        }
    }
     
    var human: Human = .init()
    human.resetName() // (Human의 name 호출)
     
    human = Human.Human2.init()
    human.resetName() // "이름 바꼈다!" (Human2의 name 호출)

이렇게 private으로 선언된 프로퍼티나 메소드를 더 상위 접근 제어자를 가진 곳인 resetName에서 사용할 경우,

resetName란 메서드를 호출했을 때 name이란 프로퍼티가 참조되어야 하는 타입이 다르기 때문에

Dynamic Dispatch로 동작하게 된다.

### 2-3. WMO(Whole Module Optimization) 사용하기

WMO란 Xcode build Settings에 보면 Compliation Mode에 Release가 Whole Module로 되어 있다.

이건 따로 설정하지 않아도 Xcode8 부터 Release 일 때 자동으로 켜져 있다. 

모듈 전체를 하나의 덩어리로 컴파일 하여 internal level 에 대해서 오버라이딩이 되는지 안 되는지를 추론 할 수있게 되고

오버라이딩이 되지 않을 경우, 내부적으로 final을 붙힌다.

Swift는 기본적으로 컴파일을 할 때 모듈 내의 파일들을 하나 하나씩 컴파일 한다.

따라서 A라는 파일에서 Human이란 클래스를 정의하고, B라는 파일에서 Human이란 클래스를 상속받는 Teacher 클래스를 정의했을 때

A라는 파일을 컴파일 할 때, Human 클래스가 B라는 파일에서 상속이 되는지 안되는지를 컴파일 시점에 알 수 없다. 

따라서, 만약 다른 파일에서 상속받지 않을 경우 자동으로 final로 동작하고 싶어도

파일을 하나씩 컴파일 하기 때문에 다른 파일에서 어떻게 쓰여질지에 대해 알 수 없다.

그러나 이를 극복한 것이 WMO인데 이것은 하나의 모듈을 컴파일 할 때 파일 하나하나씩이 아니라, 모듈 전체를 확인하며 컴파일 하는 것이다.

따라서, A라는 파일에서 Human 클래스를 정의했다면, 모듈 전체 파일을 확인하며 Human 클래스를 상속받는 클래스 혹은

해당 클래스의 메소드, 프로퍼티를 오버라이딩 하는  클래스가 있는지를 알아서 확인하고,

만약 아무곳에서도 상속(오버라이딩)하지 않으면 내부적으로 final을 붙여서 Static Dispatch로 동작하게끔 하는 것이다.

그러나 이것은 Swift 클래스의 기본 접근 제어자가 internal이기 때문에 가능한 것이고

만약 public, open 키워드를 붙일 경우, 외부 모듈에서도 접근할 수 있기 때문에

이때는 WMO를 사용하여도 Dynamic Dispatch로 동작한다고 한다.

    open class Human {
        open var name: String = ""
        internal var alias: String = ""
    }

접근 제어자가 open인 name 프로퍼티는 외부 모듈에서 오버라이딩 할 가능성이 있어

WMO를 켜도 Dynamic Dispatch로 동작하고, internal로 선언된 프로퍼티 alias은 WMO를 켤 경우 

내부적으로 오버라이딩 되지 않으면 알아서 final이 붙어 Static Dispatch로 동작한다.

참고로 swift2일 때는 public이 지금의 open이랑 같아서 public이 안된다고 한다....

**자료출처**

https://babbab2.tistory.com/145?category=828998


