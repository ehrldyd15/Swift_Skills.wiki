# 초기화(Initializers) - 구조체

## 초기화(Initializers) 란?

구조체 / 열거형 / 클래스의 인스턴스를 생성하는 것이 초기화로

초기화의 역할은 `모든 프로퍼티를 기본값으로 초기화` 하는 것이다.

인스턴스 내 기본값이 존재하지 않는 프로퍼티가 있을 경우, 초기화에 실패하고 인스턴스는 생성되지 않는다.

초기화가 끝나는 시점에 모든 프로퍼티가 기본 값을 가지고 있지 않다면 초기화 실패로 보며 인스턴스가 생성되지 않는다.

## 구조체(Struct)를 초기화 하는 방법

### 1. 선언과 동시에 프로퍼티에 기본값 넣어주기

        struct Human {
            let name: String = "AAA"
            let age: Int = 28
        }

### 2. 프로퍼티의 타입을 옵셔널(Optional) 타입으로 설정하기

        struct Human {
            let name: String?
            let age: Int?
        }

위 처럼 name, age 값을 옵셔널 타입으로 설정하는 것 또한 초기화를 진행해 준 것이다.

초기화를 할 떄 옵셔널 타입인 name, age는 자동으로 nil값으로 초기화가 된다.

### 3. init 함수에서 값을 설정하기

        struct Human {
            let name: String
            let age: Int
            
            init(name: String) {
                self.name = name
                self.age = 28
            }
        }

초기화를 진행 하는 함수를 init함수라고 한다. (생성자)

생성자 안에서 해당 프로퍼티들을 초기화 시킬 수 있는 것이다.

init(초기화) 함수가 종료되기 전까진 모든 프로퍼티가 기본 값을 가져야 한다.

위처럼 init 함수에서 파라미터를 직접 받아서 초기화를 진행할 수 있다.

## 지금까지 구조체 만들 때 기본값 초기화도 안 하고, init 함수 안 만들고 썼다고?

        struct HumanStruct {
            let name: String
            let age: Int
        }
         
        class HumanClass { ❌ // Class 'HumanClass' has no initializers
            let name: String
            let age: Int
        }

초기화는 모든 프로퍼티가 값을 가져야먄 초기화에 성공해서 인스턴스를 생성한다고 했는데

위와같이 초기화 하지 않은 구조체와 클래스를 만들 경우 클레스에서만 에러가 발생한다.

또한, 초기값을 갖기 위해서는 선언과 동시에 기본값을 갖거나, 옵셔널 타입으로 선언되어야 하는데 옵셔널 타입도 아니다.

따라서 이 경우 init 함수를 작성해서 해당 함수 안에서라도 반드시 프로퍼티 초기화를 지정해야한다.

## 구조체(Struct)에서만 제공하는 Memberwise Initializers

구조체가 자동으로 제공하는 생성자로, 파라메터를 통해 모든 프로퍼티의 초기화를 가능하게 한다.

구조체의 경우에는 프로퍼티의 초기화를 따로 지정하지 않을 경우,

초기화되지 않은 프로퍼티를 초기화할 수 있는 init함수를 자동으로 제공해준다.

![스크린샷 2022-09-16 오후 2 26 10](https://user-images.githubusercontent.com/46097621/190563021-24badfe9-d8f2-4ac2-b5c5-f50bb9a79f1a.png)

위 처럼 프로퍼티를 모두 초기화할 수 있는 Initializers를 자동으로 제공해준다.

## memberwise initializers 생성자는, 프로퍼티가 선언된 순서와 갯수에 맞추어 생성된다. 이때 파라미터의 이름은 프로퍼티의 이름으로 설정된다.

        struct Human {
            let name: String
            let age: Int
        }

        Human.init(name: "AAA", age: 28)
        Human.init(age: 28, name: "AAA") ❌ // error!!!

초기화되지 않은 프로퍼티의 갯수가 2개(name, age)이니 파라메터로 2개의 값을 받는 것이다.

순서도 name과 age 순이다.

## 프로퍼티가 let으로 선언 되어 있고, 이미 초기화가 되어있는 상태면 생성자 목록에서 제외된다.

        struct Human {
            let name: String = "AAA"
            let age: Int
        }
         
        Human.init(age: 28)

위 처럼 name이란 프로퍼티가 let으로 선언되어 있고, 초기값을 가지고 있는 경우에 생성자의 파라미터에서 제외된다.

let으로 선언될 경우, 이미 초기값을 가진 경우 값을 수정할 수 없기 때문에

memberwise initializers를 통해 파라미터로 값을 받아도 name이란 프로퍼티의 값을 변경할 수 없다.

## 프로퍼티가 var로 선언 되어 있고, 이미 초기화가 되어있는 상태면 해당 프로퍼티를 초기화 하는 생성자와, 제외된 생성자 두 개를 제공한다.

        struct Human {
            var name: String = "AAA"
        }
            
        Human.init()                 // name이 제외된 생성자
        Human.init(name: "AAA")      // name을 초기화 시킬 수 있는 생성자

var로 선언되어 있기 때문에 초기값을 갖더라도 이니셜라이저를 통해 값을 변경할 수 있어서

name이란 프로퍼티를 초기화 할 수 있는 생성자 한 개와 초기화 하지 않아도 되는 생성자 한개가 각각 제공된다.

        struct Human {
            var name: String = "AAA"
            var age: Int
            var alias: String = "BBB"
        }
            
        Human.init(age: 28)
        Human.init(name: "ABC", age: 28)
        Human.init(age: 28, alias: "BVB")
        Human.init(name: "ASD", age: 28, alias: "QWE")

위 처럼 프로퍼티를 선언할 경우 다양한 memberwise initializers가 제공 된다.

## 생성자를 `직접` 생성한 경우, memberwise initializers는 더이상 제공 되지 않는다.

![스크린샷 2022-09-16 오후 2 52 30](https://user-images.githubusercontent.com/46097621/190566258-22b04b7e-4c06-4375-889a-00b5f36ff507.png)

구조체 내부에 init함수를 직접 선언해 줄 경우 더 이상 memberwise initializers는 제공되지 않는다.

그러나 init 함수도 구현하고 싶고, memberwise initializers도 사용하고 싶다면 `extension`을 활용해 보자

        struct Human {
            var name: String
            var alias: String
        }
         
        extension Human {
            init(name: String) {
                self.name = name
                self.alias = name
            }
        }
         
        Human.init(name: "AAA")
        Human.init(name: "AAA", alias: "BBB")

직접 구현한 init함수를 extension으로 뺄 경우, 정의된 init과 memberwise initializers 모두 사용할 수 있다.

### 참고 자료

https://babbab2.tistory.com/167?category=828998