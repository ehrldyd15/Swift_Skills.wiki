# 1. Swift의 메모리 관리

Swift의 메모리는 주로 ARC(Automatic reference counting)에 의해 관리된다.

클래스의 객체를 가리키는 각각의 reference는 강한참조 입니다. 하나의 강한참조가 있는 한 이 객체의 메모리는 해제되지 않는다.

만약 객체에 대한 강한참조가 없다면 메모리에서 해제된다.


    class TestClass {
        init() {
            print("init")
        }
        
        deinit() {
            print("deinit")
        }
    }
    
    var testClass: TextClass? = TestClass() // init
    testClass = nil                         // deinit

위의 예제에서 변수 testClass로 TestClass에 대한 강한참조가 생겼습니다.
다음 코드에서 nil로 할당하면서 강한참조가 사라져서 TestClass 객체는 메모리에서 사라진다.





