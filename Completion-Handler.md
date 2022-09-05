# Completion Handler

서로 다른 클래스에서 발생한 이벤트에 대한 결과값을 Completion Handler를 통하여 전달할 수 있다.

이는 원하는 시점에 데이터를 전달할 수도 있다.

![스크린샷 2022-09-05 오전 10 25 37](https://user-images.githubusercontent.com/46097621/188343062-6f2c6952-3f0e-4a6b-b415-836eefc971d3.png)

우선 이벤트가 발생하는 클래스에서 completion을 선언 해준다.

전달되는 데이터 타입은 원하는대로 정의할 수 힜다.

![스크린샷 2022-09-05 오전 10 33 00](https://user-images.githubusercontent.com/46097621/188343547-e828536f-b524-4c0d-88cf-a514175cb58c.png)

원하는 시점에 데이터를 타입에 맞게 구성해서 completion을 통하여 전달한다.

그렇게 되면 

![스크린샷 2022-09-05 오전 10 38 16](https://user-images.githubusercontent.com/46097621/188343806-28a2425f-3f0a-489e-936f-2580b084e564.png)

동기적인 흐름과 관계 없이 dic을 통하여 전달된 데이터를 받을 수 있다.

