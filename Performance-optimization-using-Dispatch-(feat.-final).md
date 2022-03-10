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

**자료출처**
https://babbab2.tistory.com/145?category=828998


