Dispatch란 어떠한 메소드를 호출할 것인지 결정하여 그것을 실행한다.

# 1. Static Dispatch & Dynamic Dispatch

Swift에서는 Static Dispatch와 Dynamic Dispatch 두가지 방식이 있다.

### 1-1. Static Dispatch (Direct Call)

Static Dispatch는 '컴파일타임'에 호출될 함수를 결정하며, 런타임때 실행한다.

컴파일타임에 결정이 되기 때문에 성능상 이점이 있음

### 1-2. Dynamic Dispatch

Dynamic Dispatch는 '런타임'에 호출될 함수를 결정한다.

Swift에서는 클래스마다 함수 포인터들의 배열인 vTable(Virtual Dispatch Table)이라는 것을 유지한다.

하위 클래스가 메서드를 호출할 때, 이 vTable 를 참조하여 실제 호출할 함수를 결정한다.

이 과정들이 "런타임"에 일어나기 때문에 성능상 손해를 보게 된다.

# 2. Swift에서의 Dispatch

### 2-1. Reference Type에서의 Dispatch

Reference Type의 Class는 상속의 가능성이 있다.

서브 클래스에서 함수를 호출할 수 있기 때문에, Dynamic Dispatch를 사용한다.

자주 사용하는 Class의 경우 Dynamic Dispatch를 사용한다.

그 이유는 '오버라이딩'의 가능성 때문이다.  



