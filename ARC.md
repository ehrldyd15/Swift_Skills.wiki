# ARC (Automatic Reference Counting)

## ARC

코코아(Cocoa)에서 사용하는 메모리 관리 모델에는 MRC와 ARC 두가지가 있다.

`코코아(Cocoa)`는 애플에서 제공하는 어플리케이션 개발 환경을 말한다.

macOS에서는 `Cocoa`, IOS에서는 `Cocoa Touch`라고 부른다.

`스택(Stack)` 메모리에 저장된 데이터는 자동으로 제거가된다. 따라서 특별한 관리가 필요없다.

하지만 `힙(Heap)` 메모리에 저장된 데이터는 필요하지 않은 시점에 제거해야한다. 메모리 관리 모델은 힙에 저장된 데이터를 관리하는 것이다.

## Value Type

Structure, Enumeration, Tuple 등이 Value Type에 해당되며

이것은 스택 메모리에 저장된다.

## Reference Type

Class, Closure등이 Reference Type에 해당되며

이것은 힙 메모리에 저장된다. 

## MRC

MRC는 Manual Reference Counting의 약자로 개발자가 직접 메모리 관리하는 코드를 작성해야 한다. 

인스턴스의 기본 메소드인 retain과 release를 사용한다. 

이렇게 되면 코드양이 많아지고 메모리 오류 가능성이 높아지게 된다.

즉, 프로그램의 안정성이 낮아지게 된다.

Objective-C에서만 사용한다.

## ARC

ARC는 Automatic Reference Counting의 약자로 컴파일러가 알아서 메모리 관리 코드를 삽입해 준다. 

코드의 양은 적어지고 프로그램의 안정성을 높일 수 있게된다. 

ARC가 등장하면서 부터 거의 모든 프로젝트는 ARC를 사용한다고 봐도 무방하다.

Objective-C와 Swift에서 모두 사용된다.

![스크린샷 2022-07-20 오전 8 53 28](https://user-images.githubusercontent.com/46097621/179867261-ee28c14e-ba6f-4f67-b3a7-d8a5b37c8616.png)

## Reference Counting

인스턴스는 하나 이상의 소유자(Owner)가 있는 경우 메모리에 유지된다. 

소유자가 없다면 그 즉시 메모리에서 제거된다. 

제거 시점을 파악하기 위하여 소유자 수를 저장하는데 이것을 `참조 카운트(Reference Count)`라고 한다.

참조 카운트가 1 이상이면 메모리에 유지되고 0 이 되면 메모리에서 제거된다.

클래스 인스턴스를 변수에 저장하면 변수가 소유자가되고 이 때 참조 카운트는 1이 증가하는 방식이다. 

마찬가지로 또 다른 변수에 저장하면 2가 된다. 

코드 레벨로 보자면 해당 인스턴스의 retain 메소드를 호출하는 것과 같다.

인스턴스가 더 이상 필요하지 않다면 소유권을 포기해야하고 이것은 release 메소드와 같다. 

release 하면 참조 카운트가 1 감소하게 되는 것이다. 

결국 0이 되면 즉시 메모리에서 제거 된다.

참조 방식에는 3가지가 있다.

- Strong

- Weak

- Unowned

## Strong Reference

기본적으로 인스턴스와 소유자는 강한 참조로 연결된다. 

대상을 소유할 때마다 카운트가 1씩 증가하고 포기하면 1씩 감소된다는 말과 같다. 

소유자가 존재하면 메모리에서 제거되지 않는다.

아래 예시를 통해 어떻게 메모리 관리가 되고 있는지 알아보자

    class Person {
        let name: String

        init(name: String) {
            self.name = name
            print("\(name) is being initialized")
        }

        deinit {
            print("\(name) is being deinitialized")
        }
    }

name 프로퍼티를 가지고 있는 Person 클래스를 선언하고 Person 클래스로 인스턴스를 만들어 보자

    var person1: Person?
    var person2: Person?
    var person3: Person?

    person1 = Person(name: "John") // 참조 카운트 1 증가 => 총 카운트 1
    // Prints "John is being initialized"

    person2 = person1 // 참조 카운트 1 증가 -> 총 카운트 2
    person3 = person1 // 참조 카운트 1 증가 -> 총 카운트 3

    // nil을 저장하는 것은 소유권을 포기하는 것과 같다.
    // 즉시 강한 참조가 제거된다.
    person1 = nil // 참조카운트 1 감소 -> 총 카운트 2
    person2 = nil // 참조카운트 1 감소 -> 총 카운트 1
    // 아직 1 이므로 여기까지는 인스턴스가 제거되지 않는다.

    person3 = nil // 참조카운트 1 감소 -> 총 카운트 0
    // Prints "John is being deinitialized"
    // 이 때 메모리에서 인스턴스가 해제된다.

## 정리

- 메모리 관리모델에는 MRC와 ARC가 있다.

- 스위프트는 기본적으로 ARC다.

- ARC는 컴파일러가 직접 retain, release 메소드를 넣어준다.

- 참조 카운트는 소유자 수를 의미한다.

- 인스턴스의 메모리 관리는 참조 카운트를 이용한다.

### 참고자료

https://onelife2live.tistory.com/10