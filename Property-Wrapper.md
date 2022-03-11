# 1. 필요성

    struct Address {
        private var _town: String = ""
        
        var town: String {
            get {
                self._town.uppercased()
            }
            set {
                self._town = newValue
            }
        }
        
        init(town: String) {
            self.town = town
        }
    }
    
    struct Person {
        private var _name: String = ""
        
        var name: String {
            get {
                self._name.uppercased()
            }
            set {
                self._name = newValue
            }
        }
        
        init(name: String) {
            self.name = name
        }
    }

핵심 로직은 uppercased()이다.

town이나 name을 직접 가져와서 uppercased()를 사용할 수 있지만 get할때 실행하는것으로 한다.

다만 위 코드에서는 같은 로직(get, set)이 중복된다.

이러한 중복요소를 프로퍼티 자체에 연결하여 코드의 재사용성을 높여보자

# 2. 정의

@propertyWrapper는 프로퍼티를 가질 수 있는타입(class, struct, enum) 앞에 붙일 수 있다.

    @propertyWrapper
    struct Uppercase {
        
    } // Error (Property wrapper type 'ViewController.Uppercase' does not contain a non-static property named 'wrappedValue')

wrappedValue가 없어서 오류가 발생한다.

    @propertyWrapper
    struct Uppercase {
        private var value: String = ""
        
        var wrappedValue: String {
            get {
                self.value
            }
            set {
                self.value = newValue.uppercased()
            }
        }
        
        init(wrappedValue initialValue: String) {
            self.wrappedValue = initialValue
        }
    }

wrappedValue 값과 로직을 넣어주면 오류가 해결된다.

이 타입은 프로퍼티를 Uppercase로 만들어주도록 하는 Wrapper이기 때문에

위의 Address, Person에서 해준것처럼 get/set을 지정하고 초기값도 지정해준다.

# 3. 사용법

    struct Address {
        @Uppercase var town: String
    }
    
    let address = Address(town: "earth")
    print(address.town) // Earth

town이라는 프로퍼티 자체에 로직들을 연결할 수 있다.







