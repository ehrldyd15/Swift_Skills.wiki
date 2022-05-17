# Dependency Injection

## 의존성이란?

서로 다른 객체 사이에 의존 관계가 있다는 것을 의미한다. 즉, 의존하는 객체가 수정되면, 다른 객체도 영향을 받음

    import UIKit

    struct Eat {
        func coffee() {
            print("아메리카노")
        }

        func meal() {
            print("피자")
        }
    }

    struct Person {
        var todayEat: Eat // Eat에 대한 의존성이 생긴다.
        
        func coffee() {
            todayEat.coffee()
        }
        
        func meal() {
            todayEat.meal()
        }
    }

Person객체는 Eat객체를 인스턴스로 사용하고 있으므로, Eat객체에 의존성이 생긴다.

만약 이때, Eat 객체에 중요한 수정이나 오류가 발생한다면, Person 객체도 영향을 받을 수 있다. 

의존성을 가지는 코드가 많아진다면, 재활용성이 떨어지고 매번 의존성을 가지는 객체들을 함께 수정해 주어야 한다는 문제가 발생한다.

이러한 의존성을 해결하기 위해 나온 개념이 바로 Dependency Injection, 의존성 주입이다.
















