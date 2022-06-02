# 핵심내용

## 3교시 (1:07:46 ~ )

### Marvel을 보면서 Operator를 이해해 보자

### Just

<img width="502" alt="스크린샷 2022-06-02 오전 9 30 00" src="https://user-images.githubusercontent.com/46097621/171523276-3c893f3a-6123-482c-99af-948597e6e2ec.png">

Data를 Just라는 Operator에 넣으면 Observable이 생성되고 Complete(세로짝대기)된다.

### From

<img width="527" alt="스크린샷 2022-06-02 오전 9 34 10" src="https://user-images.githubusercontent.com/46097621/171523491-147e8c8d-4bb4-4db5-8caa-bc9a98f60305.png">

배열 Data를 From에 넣으면 배열안에 있는 오브젝트들이 하나씩 순서대로 나오고나서 Complete된다.

### Map

<img width="517" alt="스크린샷 2022-06-02 오전 9 50 06" src="https://user-images.githubusercontent.com/46097621/171524762-1e609e37-a9d8-4773-8abf-9d6c3143fd2a.png">

Map은 위 아래 다 Observable이다

Map은 처음부터 쓸 수 있는게 아니라 기존 Observable이 있어야 다음 Observable과 연결해서 쓸 수 있다.


**참고자료**

git: https://github.com/iamchiwon/RxSwift_In_4_Hours

youtube: https://www.youtube.com/watch?v=iHKBNYMWd5I