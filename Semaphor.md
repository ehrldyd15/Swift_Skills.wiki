# Semaphor

Semaphor를 활용한 비동기 구문의 동기화방법에 대하여 알아보자

## 1. 비동기구문이란?

기본적인 프로그램의 절차지향적 흐름에 따르지 않는 구문.

    func set() {
        print("1")
        비동기구문()
        print("2")
        print("3")
    }

위와 같은 예제가 있을때 "1"이 출력되고 비동기구문이 실행된다고 예상할 것이다.

하지만 프로그램은 비동기 구문이 실행 완료될때까지 기다리지 않는다.

비동기구문을 실행만 시켜두고 다음구문을 실행시킨다.

따라서 비동기 구문은 "2"가 출력되고 나올 것인지 "3"이 출력되고 나올 것인지 아무도 예측이 불가능하다.

이러한 비동기 구문은 대체로 실행 완료까지 시간이 걸리기에 프로그램 실행순서의 마지막에 결과가 나오는 것이 대부분이다.

## 2. Semaphore(세마포어)

세마포어는 이러한 비동기 구문을 동기화해주기 위한 객체이다.

동기화가 되면 프로그램은 기동기 구문의 실행을 기다려주기 때문에, 비동기 구문을 사용하더라도 규칙적인 프로그램 개발이 가능하다.

  let semaphore = DispatchSemaphore(value: 0)

초기값을 0으로 가지는 세마포어를 생성한다.

    semaphore.wait()

위 함수는 세마포어를 대기시키는 구문이다.

wait()중에는 value값이 감소되어 value값만큼 대기를 시킨다.

value값이 0이면 영원히 대기....

    semaphore.signal()

위 함수는 세마포어의 value값을 1씩 증가시킨다.

초기값이 0이었던 세마포어는 위 함수를 통해 value값이 1인 세마포어가 되므로 대기중에 활성화되는 기능을 한다.

## 3. 예제

세마포어를 이용한 비동기 구문의 동기화는 dataTask를 이용한 네트워크 통신에서 유용하게 쓰인다.

dataTask의 네트워크 통신은 비동기식이기 때문에, 프로그램이 네트워킹하는 동안 기다려주지 않고 다른 프로그램 구문을 

실행시켜버리므로 수신받은 네트워킹 결과에 따른 기능을 처리해줄 수 없다.

    func ServerConnect(api: Stringm, params: String) -> NSDictionary {
        let apiUrl = url + api
        
        var request = URLRequest(url: URL(string: apiUrl)!)
        request.httpMethod = "POST"
        request.httpBody = params.data(using: String.Encoding.utf8)
        
        var json: NSDictionary!
        
        let task = URLSession.shared.dataTask(with: request, completionHandler: { data, response, error in
            if error != nil {
                print("error: \(error)")
                
                return
            }
            
            print("Success Request, params: \(params)")
            
            let responseString = String(data: data!, encoding: .utf8)
            print("responseString = \(responseString)")
            
            json = ParsingJSON(data: data!) // data를 JSON(NSDictionary)형태로 바꾸는 함수
        })
        
        task.resume()
        
        print("resultJSON: \(json)")
        
        return json
    }

위 코드는 세마포어를 활용하지 않은 dataTask를 통한 네트워킹이다.


task.resume()을 통해 네트워킹이 시작되지만, 비동기식이기 때문에 네트워킹이 끝나기도 전에 print("resultJSON: \(json)") 구문과

return json구문이 실행된다.

따라서 위 코드를 실행시키면 네트워킹이 끝나기도 전에 json이 사용되기 떄문에, 

print되는 json과 return되는 json의 값은 nil이 되어 오류가 발생한다.

    func ServerConnect(api: Stringm, params: String) -> NSDictionary {
        let apiUrl = url + api
        
        var request = URLRequest(url: URL(string: apiUrl)!)
        request.httpMethod = "POST"
        request.httpBody = params.data(using: String.Encoding.utf8)
        
        var json: NSDictionary!
        let semaphore = DispatchSemaphore(value: 0) ✅ // 세마포어 선언
        
        let task = URLSession.shared.dataTask(with: request, completionHandler: { data, response, error in
            if error != nil {
                print("error: \(error)")
                
                return
            }
            
            print("Success Request, params: \(params)")
            
            let responseString = String(data: data!, encoding: .utf8)
            print("responseString = \(responseString)")
            
            json = ParsingJSON(data: data!) // data를 JSON(NSDictionary)형태로 바꾸는 함수
            
            semaphore.signal() ✅ // 네트워크가 끝나면 신호를 보낸다.
        })
        
        task.resume()
        
        semaphore.wait() ✅ // 네트워크가 끝날떄까지 대기
        
        print("resultJSON: \(json)")
        
        return json
    }
    
위 코드는 세마포어를 활용한 네트워킹으로, 비동기식으로 작동하는 dataTask의 네트워킹이 완료될떄까지 기다리기 때문에

print되는 json과 return되는 json의 값은 nil값이 아닌 서버로부터 수신받은 정확한 값이 된다.

세마포어는 비동기식 구만때문에 발생하는 복잡한 프로그램 로직을 동기화하여, 규틱적이고 정확한 프로그래밍을 가능하게 해주는 유용한 기능이다.

**자료출처**

https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=wlsdml1103&logNo=221027677847





