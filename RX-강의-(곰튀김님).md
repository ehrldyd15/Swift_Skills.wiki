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









### 참고자료

git: https://github.com/iamchiwon/RxSwift_In_4_Hours

youtube: https://www.youtube.com/watch?v=iHKBNYMWd5I