# Async / await

Async/await는 Swift5.5부터 사용 가능하다.

기존 Swift에서 Closure 및 Completion handlers를 사용하는 asynchronous(비동기) 프로그래밍을 주로 했다.

많은 비동기 작업 / 오류 처리 / 비동기 호출간의 제어 흐름이 복잡할 때 문제가 발생한다.

## 문제점

### 1. 많은 비동기 작업

    func processImageData1(completionBlock: (_ result: Image) -> Void){
        loadWebResource("dataprofile.txt") { dataResource in
            loadWebResource("imagedata.dat") { imageResource in
                decodeImage(dataResource, imageResource) { imageTmp in
                    dewarpAndCleanupImage(imageTmp) { imageResult in
                        completionBlock(imageResult)
                    }
                }
            }
        }
    }
    
    processImageData1 { image in
        display(image)
    }

일련의 비동기 작업에는 deeply-nested closure가 필요하다.

### 2. 오류 처리

    func processImageData2c(completionBlock: (Result<Image, Error>) -> Void) {
        loadWebResource("dataprofile.txt") { dataResourceResult in
            switch dataResourceResult {
                case .success(let dataResource):
                loadWebResource("imagedata.dat") { imageResourceResult in
                    switch imageResourceResult {
                        case .success(let imageResource):
                        decodeImage(dataResource, imageResource) { imageTmpResult in
                            switch imageTmpResult {
                                case .success(let imageTmp):
                                dewarpAndCleanupImage(imageTmp) { imageResult in
                                    completionBlock(imageResult)
                                }
                            case .failure(let error):
                                completionBlock(.failure(error))
                            }
                        }
                    case .failure(let error):
                        completionBlock(.failure(error))
                    }
                }
                case .failure(let error):
                completionBlock(.failure(error))
            }
        }
    }
    
    processImageData2c { result in
        switch result {
            case .success(let image):
            display(image)
            case .failure(let error):
            display("No image today", error)
        }
    }

콜백은 오류처리를 어렵고 코드르 ㄹ장활하게 만든다.

Swift.Result가 Swift 5.0에서 추가되면서 ..error를 처리하는게 더 쉬워졌지만 여전히 closure중첩 문제는 남아있다.

### 3. 비동기 호출간의 제어 흐름이 복잡할 때

예를들어 이미지를 얻은 후 "swizzle"해야한다고 할 때,

이미지가 있으면 바로 swizzle하고 없으면 decode후 swizzle 하는 로직이 있다고 가정하자

    func processImageData3(recipient: Person, completionBlock: (_ result: Image) -> Void) {
        let swizzle: (_ contents: Image) -> Void = {
            // ... continuation closure that calls completionBlock eventually
        }
        
        if recipient.hasProfilePicture {
            swizzle(recipient.profilePicture)
        } else {
            decodeImage { image in
                swizzle(image)
            }
        }
    }

위와 같은 코드가 필요하다. 

이 함수를 구조화 하는 방법은 위 코드와 같이 completion handler에서 swizzle 코드를 작성하는 것이다.

이러한 패턴은 함수의 자연스러운 하양식 구성을 반전시킨다.

또한 swizzle closure가 completion handler에서 사용되므로 capture에 대해 신중하게 생각해야 한다.

조건부로 실행되는 비동기 함수의 수가 증가하면 본질적으로 반전된 파멸의 피라미드가 생성된다.

### 4. 잦은 실수

    func processImageData4a(completionBlock: (_ result: Image?, _ error: Error?) -> Void) {
        loadWebResource("dataprofile.txt") { dataResource, error in
            guard let dataResource = dataResource else {
                return // ⚠️ <- forgot to call the block
            }
            
            loadWebResource("imagedata.dat") { imageResource, error in
                guard let imageResource = imageResource else {
                    return // ⚠️ <- forgot to call the block
                }
                
                ...
            }
        }
    }

completionBlock을 호출하지 않고 그냥 return하고 잊어버리면 디버깅하기 어렵다.

만약 잊지않고 completionBlock을 호출했다고 쳐도

    func processImageData4b(recipient: Person, completionBlock: (_ result: Image?, _ error: Error?) -> Void) {
        if recipient.hasProfilePicture {
            if let image = recipient.profilePicture {
                completionBlock(image) // ⚠️ <- forgot to return after calling the block
            }
        }
        ...
    }

completionBlock호출하고 나서 return을 호출하는 것도 까먹을 수 있다.

(guard는 return을 하지 않으면 컴파일에러를 주긴 하지만..항상 guard를 쓰는건 아니니까...)

## 해결 

위와같은 문제를 해결하기 위해 async-await proposal은 Swift에 코루틴(coroutine) 모델을 도입했다.

 ➞ 비동기 함수의 semantics 정의 But 동시성을 제공하지는 않음. 

### 비동기함수(async/await)를 사용하면?

1. 비동기 코드를 마치 동기 코드인 것 처럼 작성할 수 있다. (프로그래머가 동기 코드에서 사용할 수 있는 동일한 언어 구조를 최대한 활용 가능하다.)

2. 자연스럽게 코드의 의미 구조를 보존한다. (언어에 대한 최소한 3가지 교차 개선에 필요한 정보를 제공)

- 비동기 코드의 성능 향상

 (better performance for asynchronous code)

- 코드를 디버깅, 프로파일링 및 탐색하는 동안 보다 일관된 경험을 제공하기 위한 더 나은 도구 

 (better tooling to provide a more consistent experience while debugging, profiling, and exploring code)

- 작업 우선 순위 및 취소와 같은 동시성 기능을 위한 기반

 (a foundation for future concurrency features like task priority and cancellation)

## 예제

    func processImageData1(completionBlock: (_ result: Image) -> Void){
        loadWebResource("dataprofile.txt") { dataResource in
            loadWebResource("imagedata.dat") { imageResource in
                decodeImage(dataResource, imageResource) { imageTmp in
                    dewarpAndCleanupImage(imageTmp) { imageResult in
                        completionBlock(imageResult)
                    }
                }
            }
        }
    }
    
    processImageData1 { image in
        display(image)
    }

위에 예시로 봤던 코드를 async/await로 피랙토링 해보면

    func loadWebResource(_ path: String) async throws -> Resource
    func decodeImage(_ r1: Resource, _ r2: Resource) async throws -> Image
    func dewarpAndCleanupImage(_ i: Image) async throws -> Image
    
    func processImageData() async throws -> Image {
        let dataResource = try await loadWebResource("dataprofile.txt")
        let imageResource = try await loadWebResource("imagedata.dat")
        let imageTmp = try await decodeImage(dataResource, imageResource)
        let imageResult = try await dewarpAndCleanupImage(imageTmp)
        
        return imageResult
    }

위처럼 마치 동기적으로 일어나는 것 처럼 코드를 작성할 수 있다.

## 활용하기

### 1. 콜백지옥 

    override func viewDidLoad() {
        super.viewDidLoad()
        
        self.getData { data in
            self.decode(data: data) { contents in
                print(contents) // "<!doctype html>~~~~
            }
        }
    }
    
    func getData(completion: (Data) -> Void) {
        let url = URL(string: "https://google.com")!
        let data = try! Data(contentsOf: url)
        
        completion(data)
    }
    
    func decode(data: Data, completion: (String) -> Void) {
        let contents = String(data: data, encoding: .utf8)!
        
        completion(contents)
    }

위 코드를 async/await로 바꿔보자

### 2. completion을 return으로 바꿈 

    func getData() -> Data {
        let url = URL(string: "https://google.com")!
        let data = try! Data(contentsOf: url)
        
        return data
    }
    
    func decode(data: Data) -> String {
        let contents = String(data: data, encoding: .utf8)!
        
        return contents
    }

### 3. 메소드에 async 키워드를 추가 한다.

    func getData() ✅ async ✅ -> Data {
        let url = URL(string: "https://google.com")!
        let data = try! Data(contentsOf: url)
        
        return data
    }
    
    func decode(data: Data) ✅ async ✅ -> String {
        let contents = String(data: data, encoding: .utf8)!
        
        return contents
    }

### 4. 사용하는 쪽에서 await와 함께 호출해준다.

    func process() async {
        let data = ✅ await ✅ self.getData()
        let contents = ✅ await ✅ self.decode(data: data)
        
        print(contents)
    }

### 5. process 호출

    override func viewDidLoad() {
        super.viewDidLoad()
        Task {
            await self.process() // <!doctype html>~~~~
        }
    }

## async

함수를 비동기 함수를 만든다.

    protocol SomeDelegate {
        func process() async
    }

프로토콜에서도 요구 가능하다.

    func getData() ✅ async throws ✅ -> Data {
        let url = URL(string: "https://google.com")!
        let data = try Data(contentsOf: url)
        
        return data
    }

주의할 점은 반드시 async 키워드가 throws키워드 보다 먼저 선언되어야 한다. 

## await

비동기 함수 호출시 potential suspension point(잠재적인 일시 중단 지점) 지정

    func process() async {
        let data = await self.getData()
        let contents = await self.decode(data: data)
        
        print(contents)
    }

예를들어, getData(), decode()를 호출하는 동안 작업이 일시중단 되어야 한다.

왜냐하면 data를 다 가져올때 작업을 더 진행해서는 안되기 때문임

따라서 각 비동기 함수 호출 지점에는 potential suspension point(잠재적인 일시 중단 지점)가 있어야 하고,

그것을 await로 쓸 수 있다.

만약 비동기 함수가 에러를 던질 수 있다면 아래처럼 쓸 수 있다.

    func getData() async ✅ throws ✅ -> Data {
        let url = URL(string: "https://google.com")!
        let data = try Data(contentsOf: url)
        
        return data
    }
    
    func decode(data: Data) async ✅ throws ✅ -> String {
        let contents = String(data: data, encoding: .utf8)!
        
        return contents
    }
    
    func process() async {
        do {
            let data = ✅ try ✅ await self.getData()
            et contents = ✅ try ✅ await self.decode(data: data)
            
            print(contents)
        } catch {
            
        }
    }

await 역시 try와 함께 쓴다.

**자료출처**

https://zeddios.tistory.com/1230