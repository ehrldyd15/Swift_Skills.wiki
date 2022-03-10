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

