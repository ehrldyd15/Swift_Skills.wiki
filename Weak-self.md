# [weak self]의 활용 및 필요성

## Automatic Reference Counting

Swift의 메모리 관리는 ARC(Automatic Reference Counting)에 의해 처리된다.

ARC는 더 이상 필요하지 않은 클래스 인스턴스에서 사용하는 메모리를 해제하기 위해 작동한다. 

ARC는 대부분 자체적으로 작동하지만 때로는 객체 간의 관계를 명확히 하기 위해 추가 정보를 제공해야 한다.

예를 들어, 속성(property)에 Parent Controller에 대한 참조(reference)를 저장하는 Child Controller가 있는 경우 

순환 참조(Retain Cycle)를 방지하기 위해 해당 속성(property)을 weak 키워드로 표시해야 한다.

메모리 누수(Memory Leak)가 의심되는 경우 다음 작업을 수행 할 수 있다.

- 객체가 해제(dismissed)된 후 deinitializer callback 찾기.
- Optional 객체가 있는 경우 해제(dismissed) 후 객체가 nil인지 확인.
- 앱 메모리 사용량을 관찰하여 꾸준히 증가하는지 확인.
- Leaks and Allocations Instruments 사용.

## 1. [unowned self]와 [weak self]중 어떤것을 써야할까?

### [unowned self]

클로저는 정의된 컨텍스트에서 모든 상수 또는 변수를 강력하게 캡쳐할 수 있다. 

예를 들어, 클로저 내에서 self를 사용하는 경우 클로저 범위(scope)의 수명 기간 동안 self에 대한 strong reference를 유지한다. 

self가 이 클로저에 대한 참조를 유지하는 경우(미래 어느 시점에 호출하기 위해) strong reference cycle을 갖게 된다.

unowned은 위와 같은 순환 참조를 피하기 위해 사용할 수 있는 방법 중 하나이다.

unowned은 순환 참조를 피할 수 있게 하는 과정에서 self를 강제로 unwrapping하고 할당이 해제된 후에도 내용에 액세스하려고 시도한다.

따라서 안전하지 않은 방법이다.

### [weak self]

weak는 순환 참조를 피할 수 있게 하는 과정에서 self를 Optional로 만든다. 

Optional Chaining(ex: self?.)을 사용할 수도 있지만 더 널리 사용되고 있는 방식은 

guard let 구문을 사용해 클로저 시작 시 self에 대한 임시 강한 참조를 만드는 것이다.

        // Example
        guard let self = self else { return }
        // Swift 4.2부터, guard let self = self 구문에 대한 공식 지원이 추가되어 이것이 가능해졌다.

Optional 처리를 피하기 위해 weak보다 unowned를 사용하고 싶다면 클로저 실행 중에 참조가 절대 nil이 되지 않을 것이라고 확신할 때만 unowned를 사용해야 한다.

unowned는 optional을 강제로 unwrapping하는 것과 같으며, nil이 되면 충돌이 발생한다. 

따라서 [weak self]가 훨씬 더 안전한 대안이다.


















### 자료 출처 

https://velog.io/@haanwave/Article-You-dont-always-need-weak-self