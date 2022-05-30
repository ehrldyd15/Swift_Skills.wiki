# RXSwift [Subjects]

## Subjects란? 

(실제 앱 구동시) runtime시에 Observable에 값을 추가하여 emit이 발생하게끔 해주는 대리인

Observable에 값을 추가하는 대상은 Observer라 부르며(추상적인 개념), 

Observable과 Observer 기능을 둘 다 하는 것이 바로 Subjects.(subscriber가 아님을 주의)

ex) PublishSubjects는 일종의 출판사와 같은 작업

-> 출판사에서 "Is Anyone Listening?"이란 내용 받음(.onNext)

-> 구독(.subscribe)

-> 현재 벌어진 일만 emit함(.subscribe했을 경우 "Is anyone listening?"은 과거에 발생했던 일이라 emit하지 않음)

-> 뒤에 1과 2 이벤트 추가시(현재 벌어진 일), 이것들은 emit함

        example(of: "PublishSubject") {
        
            let subject = PublishSubject<String>()

            subject.onNext("Is anyone listening?")

            let subscriptionOne = subject
                .subscribe(onNext: { (string) in
                    print(string)
                })

            subject.on(.next("1")) //Print: 1
            subject.onNext("2")    //Print: 2
        }


















### 참고 자료

https://ios-development.tistory.com/98?category=916618