# 초기화(Initializers) - 클래스 

초기화 시점에 모든 프로퍼티들은 기본 값을 가지고 있어야 한다.

만약 기본 값이 없는 프로퍼티가 있을 경우, 초기화에 실패하여 인스턴스가 생성되지 않는다.

## 클래스를 초기화 하는 방법

### 1. 선언과 동시에 프로퍼티에 기본값 넣어주기

        class Human {
            let name: String = "AAA"
            let age: Int = 28
        }

### 2. 프로퍼티 타입을 옵셔널(Optional) 타입의 변수로 설정한다

        class Human {
           var name: String?
           var age: Int?
        }

만약 값이 있을지도 없을지도 모를 경우에는 위처럼 옵셔널 타입으로 설정하여 자동으로 nil로 초기화가 되도록 한다.

그러나 상수의 경우

        class Human {
            let name: String?
            let age: Int? ❌ // error! Class 'Human' has no initializers
        }

위 코드처럼 에러가 발생한다.

초기값이 없는 name, age를 initializers를 통해 초기화 해야 하는데 initializers가 없기 때문이다.

### 3. init 함수에서 값을 설정해주기

        class Human {
            var name: String?
            let nickName: String = "AAA"
            let age: Int
            
            init(name: String) {
                self.age = 28
            }
        }

만약 하나의 프로퍼티라도 기본 값을 지니지 않거나, 옵셔널 타입의 변수가 아니라면 init함수(생성자)를 통하여 초기화를 해줘야 한다.

중요한 것은 `init(초기화) 함수가 종료되기 전까진 모든 프로퍼티가 기본 값을 가져야 한다.`

## 구조체는 기본값 초기화도 안 하고, init 함수도 안 만들어도 에러가 발생하지 않지만 클래스는 다르다.

        struct HumanStruct {
            let name: String
            let age: Int
        }
         
        class HumanClass { ❌ // Class 'HumanClass' has no initializers
            let name: String
            let age: Int
        }

똑같이 프로퍼티 name, age를 초기화 하지 않은 구조체와 클래스를 만들었을 경우,

클래스만 initializers를 갖지 않는다면서 에러가 발생한다.

구조체의 경우 초기화되지 않은 프로퍼티를 초기화 시킬 수 있도록

`Memberwise Initializers`라는 생성자가 자동으로 제공된다.

하지만 클래스는 제공하지 않는다.

## 클래스의 Initializers

클래스는 initializers를 총 두 가지를 가지고 있다.

### 1. 지정 생성자(Designated Initializers)

클래스의 모든 프로퍼티를 초기화 하는 생성자

init키워드 등의 모든 생성자의 풀 네임은 `지정 생성자(Designated Initializers)`이다.

        class Human {
            let name: String
            let age: Int
            
            init(name: String) {
                self.name = name
                self.age = 28
            }
        }

위와 같이 썻던 init 함수가 실제로는 `Designated Initializers`인 것이다.

그리고 이것의 핵심은 두 가지다.

**첫째, 해당 생성자 메소드가 종료되기 전까지, 생성자 안에 모든 프로퍼티는 "초기값"을 지니고 있어야 한다.** 

**둘째, 반드시 super 클래스의 생성자를 호출해야 한다.**

        class Human {
            let name: String
            
            init(name: String) {
                self.name = name
            }
        }
         
        class A: Human {
            let alias: String
            
            init(alias: String) { ❌ // error! 'super.init' isn't called on all paths before returning from initializer
                self.alias = alias
            }
        }

상속 받은 서브 클래스에서 Designated Initializers를 작성할 경우, 반드시 슈퍼 클래스의 Initializers를 호출해야 한다.

만약 위처럼 내 프로퍼티만 모두 초기화 시키는 init 함수를 작성할 경우,

부모(슈퍼) 클래스의 프로퍼티 중 만약 기본값이나 옵셔널 타입의 변수가 아니라서 초기값을 가지지 않았다면 초기화가 안된다.

        class Human {
            let name: String
            
            init(name: String) {
                self.name = name
            }
        }
         
        class A: Human {
            let alias: String
            
            init(alias: String) {
                super.init(name: alias)
                self.alias = alias
            }
        }

따라서 이렇게 슈퍼 클래스의 생성자를 init에서 직접 호출해줘서 부모클래스의 초기화도 진행해주어야 한다.

### 2. 편의 생성자(Convenience Initializers)

모든 프로퍼티를 초기화 할 필요 없는 생성자로, 반드시 다른 초기화를 호출시켜야 한다.

이때 슈퍼 클래스의 생성자는 호출 시킬 순 없고,

같은 클래스 내에 있는 Convenience Initializers나 Designated Initializers를 호출 시켜야 한다.

최종적으론 같은 클래스 내의 Designated Initializers가 호출되어야 한다.

좀 더 간단하게 정리해 보자면...

모든 프로퍼티를 초기화 해주는 Designated Initializers를 "도와주는 역할"이다.

Designated Initializers의 파라미터 중 원하는 값을 기본값으로 설정해 주는 것이다.

        class A {
            var name: String
            var nickName: String
            
            init(name: String, nickName: String) {
                self.name = name
                self.nickName = nickName
            }
            
            convenience init(name: String) {
                self.init(name: name, nickName: "unknown")
            }
        }

핵심은 반드시 같은 클래스(슈퍼 클래스X)에 있는 "다른 초기화" 클래스를 또 호출 시켜야 한단 것이다.

Convenience Initializers는 Designated Initializers를 "보조"하는 역할이기 때문에

최종적으로는, 같은 클래스 내에 있는 Designated Initializers를 호출 시켜야 한다.

![스크린샷 2022-09-17 오후 3 09 52](https://user-images.githubusercontent.com/46097621/190843193-b18f4135-2724-4a55-ac4e-bee2c1b81a38.png)

Convenience Initializers는 "보조" 생성자이기 때문에, 굳이 모든 프로퍼티를 초기화 할 필요가 없다.

만약 초기화가 안 된 프로퍼티가 있다면?

그건 최종적으로 같은 클래스 내에 있는 Designated Initializers를 호출 시키기 때문에 문제가 없다.

왜냐하면 Designated Initializers는 `모든 프로퍼티를 초기화` 시키기 때문이다.

Convenience init은 지네끼리 호출하고 난리쳐도 결국 마지막엔 Designated로 귀결 된다.

![스크린샷 2022-09-17 오후 3 14 35](https://user-images.githubusercontent.com/46097621/190843360-3fedd783-5a79-463f-9c5d-f2a28a26aa6d.png)

convenience init이 또 다른 convenience init을 호출하고,

그 convenience init에선 결국 최종적으로 designated init을 호출한다.

따라서,  Convenience init을 사용하려면, 그 전에 먼저 Designated initializers가 필히 구현 되어 있어야 한다.

만약 최종적으로 Designated initializers를 호출하지 않으면

![스크린샷 2022-09-17 오후 3 16 43](https://user-images.githubusercontent.com/46097621/190843420-c5e1d48a-5578-4c56-89a2-a1f4bbf4491d.png)

위 처럼 에러가 발생한다.

추가적으로

Convenience Initializers에서는 프로퍼티 값을 설정하려고 하면

![스크린샷 2022-09-17 오후 3 17 42](https://user-images.githubusercontent.com/46097621/190843452-c045acb9-2be8-4cd7-b5d6-b23f898ad6c1.png)

이러가 발생 할 것인데

![스크린샷 2022-09-17 오후 3 17 45](https://user-images.githubusercontent.com/46097621/190843456-f7ed8d05-678d-4292-8364-495cf6879fd5.png)

Designated Initializer가 호출된 후에 접근하면 해결된다.

## 정리

생성자의 역할은, 모든 프로퍼티의 값들을 초기화 하는 것이다.

클래스의 생성자는 총 두 가지의 종류가 있다.

`Designated Initializers`

우리가 아무렇지 않게 init 하고 썼던 초기화로

init 함수가 끝나기 전엔 모든 프로퍼티의 값이 초기화 되어 있어야 한다.

(모든 프로퍼티가 기본 값을 갖거나 옵셔널 타입의 변수로 선언된 경우엔 작성하지 않아도 된다.)

`Convenience Initializers`

Designated Initializers의 초기화를 "보조"해주는 역할의 초기화다.

Designated Initializers의 파라미터 중 일부를 기본값으로 설정해서 호출할 수 있다/

이 Convenience Initializers는 반드시 다른 초기화 메소드를 호출시켜주어야 하는데,

이때 다른 초기화 메소드란, 

Convenience / Designated든 상관 없이 같은 클래스 내에 있는 초기화 메서드기만 하면 된다.

다만, 최종적으론 반드시 같은 클래스(계층) 내에 있는 Designated Initializers가 호출되어야 한다.

### 참고 자료

https://babbab2.tistory.com/168?category=828998