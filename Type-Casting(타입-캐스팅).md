# Type Casting(타입 캐스팅)

## 1. 타입 캐스팅이란?

타입 캐스팅은 인스턴스의 `타입`을 확인하거나 해당 인스턴스를 슈퍼클래스나 하위클래스로 취급하는 방법이다.

타입캐스팅을 사용하여 타입이 프로토콜에 적합한지 여부도 확인할 수 있다.

## 2. is

표현식 `is` 

타입을 체크하는 연산자로 런타임 시점에 실제 체크를 하며 표현식 Type과 동일하거나, 

표현식이 Type의 서브 클래스인경우 true 그 이외에는 false를 반환한다.

        let char: Character = "A"
         
        char is Character // true
        char is String // false
         
        let bool: Bool = true
         
        bool is Bool // true
        bool is Character // false

내가 원하는 타입인지 확인이 가능하다.

        class Human { }
        class Teacher: Human { }
         
        let teacher: Teacher = .init()
        
        teacher is Teacher // true
        teacher is Human // true

teacher 인스턴스는 Human 클래스의 `서브클래스` 이기 때문에

Human으로 타입 체크를 해도 true가 된다.

        class Human {
            let name: String
            init(name: String) {
                self.name = name
            }
        }

        class Teacher: Human { }
        class Student: Human { }
         
        let people: [Human] = [
            Teacher.init(name: "선생"),
            Student.init(name: "A제자"),
            Student.init(name: "B제자")
        ]

좀 더 뒤에서 알아볼 `업캐스팅`으로 인하여 서로 다른 두개의 인스턴스를 저장이 가능한 것이다.

        for human in people {
            if human is Teacher {
                print("나는 선생님 : \(human.name)")
            } else if human is Student {
                print("나는 제자  : \(human.name)")
            }
        }
        
        // 나는 선생님 : 선생
        // 나는 제자 : A제자
        // 나는 제자 : B제자

위처럼 타입 캐스팅을 통해 조건문을 분기할 수 있다.

## 3. as

표현식 `as` / `as?` / `as!`

표현식(의 타입)이 변환할 Type과 호환된다면, 변환할 Type으로 캐스팅된 인스턴스를 반환한다.

상속 관계인 업캐스팅(Upcasting)과 다운캐스팅(Downcasting)에서 사용한다.

Any와 AnyObject 타입을 사용할 경우, 상속 관계가 아니어도 예외적으로 사용할 수 있다.

### 3-1 업캐스팅(Upcasting)

서브 클래스 인스턴스를 `슈퍼 클래스의 타입`으로 참조한다.

업 캐스팅은 항상 성공한다.

as 연산자를 사용해서 할 수도 있다. (컴파일 시점에 캐스팅 가능 여부를 결정한다.)

        class Human {
            let name: String
            init(name: String) {
                self.name = name
            }
        }
        
        class Teacher: Human { }
        class Student: Human { }
         
        let people: [Human] = [
            Teacher.init(name: "선생"),
            Student.init(name: "A제자"),
            Student.init(name: "B제자")
        ]

위에서 설명했듯이 people이란 배열 안에 Human타입의 인스턴스만 들어갈 수 있는데 

업캐스팅으로 인하여 Teacher와 Student라는 타입의 인스턴스가 들어갈 수 있다.

그 이유는 `부모클래스가 같기 때문`이다.

        class Human {
            let name: String = "A"
        }
        
        class Teacher: Human {
            let subject: String = "English"
        }
        
        class Student: Human {
            let grade: Int = 1
        }

위의 예제를 가정하고

        let human = Teacher.init() as Humann

해당 코드를 작성해보자

이 코드의 의미는 Teacher 타입의 인스턴스를 생성하지만 이를 Human 타입으로 업캐스팅해서 human으로 저장하겠다는 것이다.

실제로 human의 타입은 업캐스팅된 Human의 타입이다.

하지만 Human 인스턴스의 멤버만 메모리에 올라가는 것이 아니라

먼저 Teacher이란 인스턴스를 만들었기 때문에 Teacher이란 인스턴스가 메모리에 온전히 올라가게 된다.

다만 human이 Teacher이란 서브클래스를 Human이란 슈퍼클래스 타입으로 참조하는 "업캐스팅"을 한 것이기에 human의 접근범위가 Human 멤버로 한정된다.

        human.name ✅ // A
        human.subject ❌ // Value of type 'Human' has no member 'subject'

위 처럼 Human 클래스의 멤버인 name엔 접근할 수 있지만,

서브 클래스 Teacher의 멤버인 subject에는 접근할 수 없다.

이렇게 서브클래스의 인스턴스를 슈퍼클래스의 타입으로 참조하는 것을 `업캐스팅` 이라 한다.

업캐스팅은 항상 성공하기 때문에 as를 써서 해도되고, 직접 타입을 명시해도 된다.

        // 1. as를 사용한 업캐스팅
        let human1 = Teacher.init() as Human
         
        // 2. Type Annotation을 사용한 업캐스팅
        let human2: Human = Teacher.init()

### 3-2 다운캐스팅(Downcasting)

슈퍼 클래스 인스턴스를 `서브 클래스의 타입`으로 참조한다.

업캐스팅된 인스턴스를 다시 원래 서브 클래스 타입으로 참조할 때 사용한다.

다운 캐스팅은 실패할 수있기에 as?, as! 연산자를 이용한다.

        human.name ✅ // A
        human.subject ❌ // Value of type 'Human' has no member 'subject'

업캐스팅에서 봤던 예제이다. 

human은 실제 Teacher이란 인스턴스를 생성했지만 업캐스팅을 통하여 Human 멤버이만 접근이 가능하게 제한된 것이다.

그 제한된 Teacher이런 서브클래스의 subject 멤버에 접근하고 심다면 `다운캐스팅`을 쓰면된다. 

        var teacher: Teacher = human as! Teacher

이렇게 다운캐스팅은 as연산자를 통해서 Human 타입으로 업캐스팅된 human 변수를 다시 하위 클래스인 Teacher 타입으로 변환해서 넣어준 것이다. 

        teacher.subject ✅ // "English"

이제서야 Teacher 클래스의 멤버인 subject에도 접근이 가능해진다.

다운캐스팅은 실패할 수 있다.

        let human: Human = Teacher.init()

위의 변수는 human이란 변수가 슈퍼클래스인 Human 인스턴스로 업캐스팅 한 것이다. (업캐스팅은 항상 성공)

이 human 변수를 다시 원래 형식인 Teacher 클래스로 다운캐스팅 하는 것 까지는 문제가 없다.

하지만 Teacher가 아닌 Student로 다운캐스팅을 한다면

`런타임 시점에서 다운캐스팅에 실패하여 에러가 발생한다.`

        var student: Student = human as! Student ❌ // 애러

하지만 옵셔널을 활용하면 

`런타임 시점에서 다운캐스팅을 하며 실패할 경우 nil을 반환한다.`

        var student: Student = human as? Student ✅ // nil 반환

as를 이용한 다운ㅇ캐스팅의 다른 예제를 보자

        for human in people {
           if let teaher = human as? Teacher {
                print("나는 선생 : \(teacher.name)")
            } else if let student = human as? Student {
                print("나는 제자  : \(student.name)")
            }
        }

위 처럼 if let 바인딩을 통해 사용할 수 있다.

        // 나는 선생님 : 선생
        // 나는 제자 : A제자
        // 나는 제자 : B제자

결과도 잘 나온다.

### 참고자료 

https://babbab2.tistory.com/127?category=828998