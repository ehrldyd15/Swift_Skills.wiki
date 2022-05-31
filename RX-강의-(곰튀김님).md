# 핵심내용

## 1교시 (00:00 ~ 54:00)

### Observable의 생명주기

1. Create
2. Subscribe
3. onNext

------끝------

4. onCompleted / on Error
5. Disposed

**코드 예시 **

    func downloadJson(_ url: String) -> Observable<String?> {
        return Observable.create() { emitter in
            let url = URL(string: url)!
            let task = URLSession.shared.dataTask(with: url) { (data, _, err) in
                guard err == nil else {
                    emitter.onError(err!)
                    return
                }
                
                if let dat = data, let json = String(data: dat, encoding: .utf8) {
                    emitter.onNext(json)
                }
                
                emitter.onCompleted()
            }
            
            task.resume()
            
            return Disposables.create() {
                task.cancel()
            }
        }
    }

    @IBAction func onLoad() {
        self.editView.text = ""
        self.setVisibleWithAnimation(self.activityIndicator, true)
        
        _ = downloadJson(MEMBER_LIST_URL)
            .subscribe { event in  //이 시점에서 Observable의 dataTask가 동작한다.
                switch event {
                case .next:
                    break
                case .error:
                    break
                case .completed:
                    break
                }
            } // 이 클로저 안에서는 작업이 끝나면 dispose()가 실행되기 때문에 순환참조가 발생하지 않음
    }

비동기적으로 생기는 데이터를 리턴값으로 전달하기 위해서 

나중에생기는 데이터 즉, Observable이라는 클래스로 감싸서 전달하는 것

## 2교시 (54:00 ~ )

1교시에서 배운 내용들을 보면 코드가 너무 조잡하고 길다... 

이것들을 좀더 간결하고 세련되게 바꿔보는 시간을 가져보자

### Sugar API






### 참고자료

git: https://github.com/iamchiwon/RxSwift_In_4_Hours

youtube: https://www.youtube.com/watch?v=iHKBNYMWd5I