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

Human 클래스를 참조해야 할지,

혹은 오버라이딩 한 하위 클래스에서 참조해야 할지를 

런타임 시점에 vTable이란 것을 통해 찾아야 해 오버헤드(overhead)가 발생한다고 했음!

 

이처럼, Swift에서 클래스는 상속을 지원하기 때문에 오버라이딩의 가능성이 있어서

Dynamic Dispatch로 동작함

 

내가 근데 지금껏 메서드에 대해서만 말해왔지만,

사실 Property 또한 오버라이딩이 가능하기 때문에

Property도 같이 Dynamic Dispatch로 동작함ㅎㅎ
