# 예외처리 (throws, do-catch, try)

## 오류의 종류 정의

    enum 오류종류이름 : Error {
         case 종류1
         case 종류2
           .
           .
           .
    }

오류 종류는 enum로 정의한다. 

    enum TestError : Error {
         case outOfRange                  // 일반적인 케이스
         case invalidInput(testNum : Int) // 파라메터를 받는 케이스
    }

예외사항이 많아질수록 케이스가 늘어난다. 

하지만 이것은 선택사항일 뿐 굳이 케이스별로 오류를 처리하지 않아도 된다.

간단하게 에러만 출력할 수 있다.

## 발생한 오류 던지기

오류는 throws를 이용하여 처리해주는 곳으로 전달해준다.

    func printNumber(_ number: Int) -> Int {
        var text = ""
      
        guard number > 0 else { return }
        
        return text
    }

위의 메소드의 중간에 guard문을 썼다는 것은 오류가 발생할 수 있다는 의미다.

그래서 thorws를 통해서 오류를 전달해주어야 한다.

총 두 군데에 써줘야 하는데

    func printNumber(_ number: Int) throws -> Int { ✅
        var text = ""
        
        guard number > 0 else {
            throw TestError.outOfRange ✅
        }
        
        return text
    }

`throws`는 오류가 발생할 가능성이 있는 메소드 제목 옆에 써준다.

`throw('s'없음)`은 오류가 발생할 구간에 써준다.

변수가 없는 오류의 경우 위 처럼 작성해 주지만

변수가 있는 경우

    func printNumber(_ number: Int) throws -> Int { ✅
        var text = ""
        
        guard number > 0 else {
            throw TestError.invalidInput(testNum: number) ✅
        }
        
        return text
    }

위 처럼 작성해준다.

## 전달한 오류를 처리하기

오류의 처리는 try와 do-catch로 한다.

    func printNumber(_ number: Int) throws -> Int { ✅
        var text = ""
        
        guard number > 0 else {
            throw TestError.outOfRange ✅
        }
        
        return text
    }

위의 경우 thrwo로 예외를 전달했다.

이 예외를 받는곳은 printNumber()메소드를 사용하는 곳이다.

예를 들어,

    class Object {
        func printNumber(_ number: Int) throws -> Int {
            
            .......
        }
    }

printNumber() 메소드가 클래스 Object안에 있다고 가정해보자

우선 Object 인스턴스를 만들고, printNumber() 메소드를 호출하자

    let object = Object()
    let resultNumber = object.printNumber(-20) 

하지만 변수로 음수값을 넣어줬기 때문에 오류가 발생할 것이다.

이때 오류가 발생하는 메소드는 try를 써준다. 

    let resultNumber = try object.printNumber(-20) 

위 처럼 try를 넣어준다.

    func printNumber(_ number: Int) throws -> Int { }

printNumber 뒤에 throws를 써줬다는 것은 이 함수에서 오류를 전달한다는 의미다.

`try`는 "이 함수가 오류가 발생할 수 있지만 시도를 해보겠다는 의미"이다.

하지만 여기서 끝이 아니라 do-catch로 감싸줘야 비로소 처리가 가능하다.

    do {
        let resultNumber = try object.printNumber(-20)
    } catch {
        print(error)
    }

앞서 오류의 정의는 선택사항이라고 했다. 

오류를 정의하지 않아도 기본적으로 이렇게 에러 출력이 가능하다. 

심지어 catch 생략도 가능하다.

    do {
        let resultNumber = try object.printNumber(-20)
    }

하지만 오류케이스를 나누었을 경우의 활용방법을 알아보자

    do {
        let resultNumber = try object.printNumber(-20)
    } catch TestError.outOfRange {
        // print("양수가 아니야!")
    } catch TestError.invalidInput(let testNumber) {
        // print("부적절한 숫자 \(testNumber)")
    }

이미 정의된 오류 케이스별로 처리를 해준다.

케이스별로 처리하기 때문에 switch문으로도 쓸 수 있다.

    do {
        let resultNumber = try object.printNumber(-20)
    } catch {
        switch error {
        case TestError.outOfRange:
            // 오류처리
        case TestError.invalidInput(let number):
            // 오류처리
        }
    }

## 추가적으로..

`try?`

    let resultNumber = try? object.printNumber(20)
    
    print("\(resultNumber)") // Optional("20") 또는 nil

printNumber()에서 오류가 발생할 수 있다는 의미이다. 

Swift에서는 `?`는 옵셔널을 의미한다.

따라서 resultNumber가 리턴값을 옵셔널 타입 또는 nil로 받을 수 있게된다.

`try!`

    let resultNumber = try! object.printNumber(-20)
    
    print("\(resultNumber)") // "20"

printNumber()에서 절대로 오류가 발생하지 않는다는 확신이 있을떄 쓴다.

하지만 오류가 발생했을 경우 `Runtime Error`가 발생하고 강제종료된다.

### 참고 자료

https://twih1203.medium.com/swift-%EC%98%88%EC%99%B8%EC%B2%98%EB%A6%AC-throws-do-catch-try-%ED%95%98%EA%B8%B0-c0f320e61f62