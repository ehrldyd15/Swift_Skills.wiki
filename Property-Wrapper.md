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

Uppercase역시 하나의 struct로 만들어져 있기 때문에

    struct Address {
        @Uppercase(wrappedValue: "earth")
        var town: String
    }
    
    let address = Address()
    print(address.town) // Earth

이런식으로 쓸 수 있다. 하지만 town에 기본값을 할당하는것은 적절치 못하므로 가급적 사용하지 않는다.

기본적으로 연산 프로퍼티는 자기 자신의 값을 바꿀 수 없기 때문에 

private저장 프로퍼티를 하나 두고 그 프로퍼티를 가지고 연산을 했지만 그게 싫으면 아래처럼 코딩이 가능하다.

    @propertyWrapper
    struct Uppercase {
        var wrappedValue: String {
            didSet {
                self.wrappedValue = wrappedValue.uppercased()
            }
        }
        
        init(wrappedValue initialValue: String) {
            self.wrappedValue = initialValue.uppercased()
        }
    }
    
    struct Address {
        @Uppercase var town: String
    }
    
    let address = Address(town: "earth")
    print(address.town) // Earth

didSet은 init시에 호출되지 않으므로 init에서도 uppercased를 호출해줘야 한다.

# 4. 활용법

    class UserManager {
        static var usesTouchID: Bool {
            get {
                return UserDefaults.standard.bool(forKey: "usesTouchID")
            }
            set {
                UserDefaults.standard.set(newValue, forKey: "usesTouchID")
            }
        }
        
        static var myEmail: String? {
            get {
                return UserDefaults.standard.string(forKey: "myEmail")
            }
            set {
                UserDefaults.standard.set(newValue, forKey: "myEmail")
            }
        }
        
        static var isLoggedIn: Bool {
            get {
                return UserDefaults.standard.bool(forKey: "isLoggedIn")
            }
            set {
                UserDefaults.standard.set(newValue, forKey: "isLoggedIn")
            }
        }
    }

get/set 부분이 중복적으로 나오고 있다.

    @propertyWrapper
    struct UserDefault<T> {
        let key: String
        let defaultValue: T
        
        var wrappedValue: T {
            get {
                UserDefaults.standard.object(forKey: self.key) as? T ?? self.defaultValue
            }
            set {
                UserDefaults.standard.set(newValue, forKey: self.key)
            }
        }
    }

위와 같이 선언해 준다.

    class UserManager {
        @UserDefault(key: "usesTouchID", defaultValue: false)
        static var usesTouchID: Bool
        
        @UserDefault(key: "myEmail", defaultValue: nil)
        static var myEmail: String?
        
        @UserDefault(key: "isLoggedIn", defaultValue: false)
        static var isLoggedIn: Bool
    }

이렇게 사용하면 된다.

    @propertyWrapper
    struct UserDefault<T> {
        let key: String
        let defaultValue: T
        let storage: UserDefaults
        
        var wrappedValue: T {
            get {
                self.storage.object(forKey: self.key) as? T ?? self.defaultValue
            } 
            set {
                self.storage.set(newValue, forKey: self.key)
            }
        }
    }
    
    class UserManager {
        @UserDefault(key: "usesTouchID", defaultValue: false, storage: .standard)
        static var usesTouchID: Bool
        
        @UserDefault(key: "myEmail", defaultValue: nil, storage: .standard)
        static var myEmail: String?
        
        @UserDefault(key: "isLoggedIn", defaultValue: false, storage: .standard)
        static var isLoggedIn: Bool
    }

storage를 지정할수도 있다.

standard만 써도 된다면 UserDefault Property Wrapper쪽에 initializer를 따로 놓고 기본값을 넣어주도록 해도 될 것 같다.

    @propertyWrapper
    struct UserDefault<T> {
        let key: String
        let defaultValue: T
        let storage: UserDefaults
        
        var wrappedValue: T {
            get {
                self.storage.object(forKey: self.key) as? T ?? self.defaultValue
            } set {
                self.storage.set(newValue, forKey: self.key)
            }
        }
        
        init(key: String, defaultValue: T, storage: UserDefaults = .standard) {
            self.key = key
            self.defaultValue = defaultValue
            self.storage = storage
        }
    }
    
    class UserManager {
        @UserDefault(key: "usesTouchID", defaultValue: false)
        static var usesTouchID: Bool
        
        @UserDefault(key: "myEmail", defaultValue: nil)
        static var myEmail: String?
        
        @UserDefault(key: "isLoggedIn", defaultValue: false)
        static var isLoggedIn: Bool
    }

이렇게.....

**자료출처**
https://zeddios.tistory.com/1221






