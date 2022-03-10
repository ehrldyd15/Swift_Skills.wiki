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

final 키워드가 붙은 프로퍼티(name), 메서드(sayHello)는 오버라이딩이 불가하여 Static Dispatch로 동작한다.

final 키워드가 붙지 않은 프로퍼티(age), 메서드(sayHo)는 오버라이딩이 가능하므로 Dynamic Dispatch로 동작한다.



