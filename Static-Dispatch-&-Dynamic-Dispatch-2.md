# 1. Value Type "확장(extension)"에서의 Dispatch

상속의 가능성이 없기 때문에, 확장(extension)을 해도 Static Dispatch로 동작한다.

    struct Human {
        func callHello() {
            print("Hello Human!")
        }
    }
     
    extension Human {
        func callGoodBye() {
            print("GoodBye Human!")
        }
    }
     
    let human: Human = .init()
    
    human.callHello() //Hello Human!
    human.callGoodBye() //GoodBye Human!

# 2. Reference Type "확장(extension)"에서의 Dispatch

기본적으로 Class를 확장(extension)하여 메소드를 추가한 경우

하위클래스에서 오버라이딩이 불가능하다.

    class Human {
        func callHello() {
            print("Hello Human!")
        }
    }

    extension Human {
        func callGoodbye() {
            print("Goodbye Human!")
        }
    }

    class Teacher: Human {
        override func callGoodbye() { // error! Overriding non-@objc declarations from extensions is not supported
            
        }
    }

@objc를 붙여주면 오버라이딩이 가능하긴하다. 

    let human: Human = .init()
    human.callHello() // Dynaimc Dispatch
    human.callGoodbye() // Static Dispatch

callGoodbye 메소드는 무조건 Human클래스의 extension메소드를 호출하는것을 보장하기 때문에 Static Dispatch로 동작한다.

# 3. Protocol "확장(extension)"에서의 Dispatch

### 3-1. Protocol에 선언만 되어있는 메서드를 extension을 통해 default 메소드를 구현한 경우

    protocol Human {
        func callHello()
    }
     
    extension Human {
        func callHello() {
            print("Hello Human!")
        }
    }
     
    class Student: Human { }

    class Teacher: Human {
        func callHello() {
            print("Hello Teacher!")
        }
    }



protocol에 선언된 callHello라는 메서드는 보통 채택하는 클래스에서 필수적으로 구현해야 하지만,

extension을 통해서 default로 구현을 해놓을 수도 있다.

extension을 통해 default 구현을 해놓은 경우, 해당 프로토콜을 채택해도 해당 메서드에 대한 구현이 필수적이지 않다.

만약 구현이 안 되어 있는 상태에서 해당 메서드를 호출할 경우, extension에 작성된 default 메서드가 호출된다.

    var human: Human = Student.init()
    human.callHello() // Hello Human!
     
    human = Teacher.init()
    human.callHello() // Hello Teacher!

따라서 Student 같이 직접 callHello 구현하지 않은 경우 extension에 작성된 callHello가 호출된다.

Teacher과 같이 callHello를 직접 클래스 내에서 구현한 경우,

extension보다 직접 구현한 메서드가 우선순위가 높아 Teacher 클래스 안의 callHello가 불리게 된다.

이때 해당 클래스에 정의된 메소드가 호출되어야 하기 때문에 어느 한타입에서만 호출된다고 단정할 수 없어서 Dynamuc Dispatch로 동작한다.

### 3-2. Protocol에 선언되어있지 않은 메서드를 추가로 구현한 경우

    protocol Human { }
     
    extension Human {
        func callHello() {
            print("Hello Human!")
        }
    }
     
    class Student: Human { }

    class Teacher: Human {
        func callHello() {
            print("Hello Teacher!")
        }
    }

만약 Human 프로토콜에 아무것도 선언되어있지 않은데

callHello 메소드를 extension을 통해 구현한 경우에

    var human: Human = Student.init()
    human.callHello() // Hello Human!
     
    human = Teacher.init()
    human.callHello() // Hello Human!

Student 클래스에는 callHello란 메소드가 없으니 extension에서 구현한 callHello가 호출되지만

Teacher이란 클래스는 callHello란 메소드를 자기 클래스 내에서 구현 했음에도 불구하고

현재 human이란 변수의 타입이 Human이란 프로토콜의 타입이기 때문에

해당 프로토콜의 extension에서 구현된 callHello 메소드가 실행된다.

이처럼 Protocol에 선언되지 않은 메소드를 추가로 extension으로 구현한 경우에 해당 클래스 내에서 똑같은 메서드를 작성하더라도,

"해당 프로토콜 타입"에선 무조건 extension으로 구현된 메소드만 호출되기 때문에 이때는 Static Dispatch로 동작한다.

    var human: Teacher = .init()
    human.callHello() // Hello Teacher!

만약 위와같이 변수 human의 타입이 Teacher이면 정상적으로 "Hello Teacher!"이 출력된다.





**자료출처**
https://babbab2.tistory.com/144