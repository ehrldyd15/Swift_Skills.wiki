# 1. Swift의 메모리 관리

Swift의 메모리는 주로 ARC(Automatic reference counting)에 의해 관리된다.

클래스의 객체를 가리키는 각각의 reference는 강한참조 입니다. 하나의 강한참조가 있는 한 이 객체의 메모리는 해제되지 않는다.

만약 객체에 대한 강한참조가 없다면 메모리에서 해제된다.


    class TestClass {
        init() {
            print("init")
        }
        
        deinit {
            print("deinit")
        }
    }
    
    var testClass: TextClass? = TestClass() // init
    testClass = nil                         // deinit

위의 예제에서 변수 testClass로 TestClass에 대한 강한참조가 생겼습니다.

다음 코드에서 nil로 할당하면서 강한참조가 사라져서 TestClass 객체는 메모리에서 사라졌다.

# 2. Retain cyle

ARC의 동작으로 대부분의 경우 개발자가 직접 메모리를 관리할 필요가없다.

하지만 ARC가 작동하지않는 상황이 존재하기 때문에 그것을 알아보도록 하겠다.

    class TestClass {
        var testClass: TestClass? = nil
        init() {
            print("init")
        }
        
        deinit {
            print("deinit")
        }
    }
    
    var testClass1: TestClass? = TestClass()
    var testClass2: TestClass? = TestClass()
    
    testClass1?.testClass = testClass2
    testClass2?.testClass = testClass1

    testClass1 = nil
    testClass2 = nil
    
    //init
    //init

TestClass 클래스의 객체를 두 개 생성하였고, 각각의 객체 내의 인스턴스가 서로를 가리키고 있다.

두 객체에 전부 nil을 할당하여 강한참조가 하나씩 없어졌다.

하지만 내부적으로 한개씩 참조를 더 가지고 있으므로 메모리가 헤제되지 않는다.

또한, 코드에서 각각에 대한 참조가 존재하지 않기 때문에 더이상 메모리를 해제할 수 없다.

이런 경우를 Memory Leak라고 한다. 이는 결국 앱이 죽는 현상을 야기시키며 weak 키워드로 해결할 수 있다.

# 3. Weak 키워드

weak로 참조를 선언하면 이것은 강한참조가 되지 않는다.

    class TestClass {
        weak var testClass: TestClass? = nil // 약한 참조
        init() {
            print("init")
        }
        
        deinit {
            print("deinit")
        }
    }
    
    var testClass1: TestClass? = TestClass() // init
    var testClass2: TestClass? = TestClass() // init
    
    testClass1?.testClass = testClass2
    testClass2?.testClass = testClass1

    testClass1 = nil // deinit
    testClass2 = nil // deinit
  
weak reference는 참조는 할 수 있지만 Reference Count가 되지 않는다.

다만 weak로 선언하기 위해서는 반드시 optional 타입이어야 한다.

객체의 메모리가 해제된 후 해당 변수는 자동으로 nil값으로 할당된다.

이때 약한참조가 가리키는 변수는 이미 메모리가 해제된 객체의 영역을 가리키고 있다면 runtime exception을 발생시킨다.

그래서 optional타입만이 nil값을 가질 수 있기 때문에 모든 weak 참조 변수는 반드시 optional타입이어야 한다.

# 4. Retain cycle in Delegate

Retain cycle이 흔하게 일어나는 경우중 하나는 Delegate사용이다.

TableView와 Cell의 관계로 예를들어 TableView를 ParentVC, Cell을 ChildVC라고 할때 ParentVC에선 ChildVC의 정보를 얻기 위해

스스로 본인을 자식VC의 대리자로 설정하게 된다.

    class ParentVieController: UIViewController, ChildViewControllerProtocol {
        let childViewController = ChildViewController()
        childViewController.delegate = self
    }
    
    protocol ChildViewControllerProtocol {
        // 버튼 눌렸을 때의 정보 등
    }
    
    class ChildViewController: UIViewController {
        var delegate: ChildViewControllerProtocol?
    }

위의 예시대로 작성을 하게된다면 ParentVieController가 pop된 이후에 발생하는 Retain cycle로 인해 Memory Leak이 발생한다.

따라서 delegate 프로퍼티를 반드시 weak로 선언해야한다.

    class ParentVieController: UIViewController, ChildViewControllerProtocol {
        let childViewController = ChildViewController()
        childViewController.delegate = self
    }
    
    protocol ChildViewControllerProtocol {
        // 버튼 눌렸을 때의 정보 등
    }
    
    class ChildViewController: UIViewController {
        weak var delegate: ChildViewControllerProtocol?
    }

UITableView의 정의를 보게되면 delegate와 dataSource 프로퍼티가 weak로 선언된것을 확인할 수 있다.

# 5. Retain cycle in Closures

Closures또한 Retain cycle이 발생하는 경우 중 하나이다.

    class TestClass {
        var aBlock: (() -> ())? = nil
        var aConstant = 5

        init() {
            print("init")
            aBlock = {
                print(self.aConstant)
            }
        }
        
        deinit {
            print("deinit")
        }
    }
    
    var testClass: TestClass? = TestClass()
    testClass = nil
    
    //init

정상적으로 TestClass 객체의 메모리가 해제되지 않았다. 

TestClass 객체 내부에서 Closure로, Closure에서 TestClass객체로 강한참조를 하고 있기 때문이다.

Closure 역시 Class와 마찬가지로 Reference Type이다.

이것은 [weak self]를 capture해줌으로써 해결할 수 있다.

    class TestClass {
        var aBlock: (() -> ())? = nil
        var aConstant = 5

        init() {
            print("init")
            aBlock = { [weak self]
                print(self?.aConstant)
            }
        }
        
        deinit {
            print("deinit")
        }
    }
    
    var testClass: TestClass? = TestClass()
    testClass = nil
    
    //init
    //deinit

이런식으로.... 해결 가능

다만 Closure를 사용한다고 해서 항상 Retain cycle이 발생하는것은 아니고, Closure 블록을 locally하게만 사용한다면 

굳이 self를 weak하게 사용할 필요가 없다.

그 이유는 Closure 블록에 대한 강한 참조가 존재하지 않기 때문이다.

블록 자체는 블록 내부에서 self, 즉 TestClass객체를 강하게 참조하지만 Closure 자체는 메소드 지역 안에 존재하기 때문에

메소드가 return되면 메모리에서 해제된다. 이와 같은 예제는 UIView.animateWithDuration에서 찾아볼 수 있다.

만약 Closure 블록에 대한 강한참조가 존재하지 않는다면 Retain cycle은 존재할 수 없다.

    class TestClass {
        var aConstant = 5

        init() {
            print("init")
        }
        
        deinit {
            print("deinit")
        }
        
        func doSomething() {
            UIView.animate(withDuration: 5) {
                let aconstant = self.aConstant
                
                // 애니메이션 코딩
            }
        }
    }
    
    var testClass: TestClass? = TestClass()  // init
    
    testClass?.doSomething()
    testClass = nil // deinit

결론은 강한참조는 지양하고 특히나 Delegate, Closure 사용시 주의해야겠다.

VC호출시 VC가 pop한다면 Log가 제대로 찍히는지도 확인해야겠다.

**자료출처**
https://wodyios.tistory.com/8




