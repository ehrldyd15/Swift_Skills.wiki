# Observavles

## Observavles관련 용어 및 기능

- Observable이란 여러 이벤트들을 생성(="emit")할 수 있는 대상

- sequence란?

- Observables == Observables sequence == sequence

- "observable"을 "sequence"라고 부르는 이유?

<img width="489" alt="스크린샷 2022-05-25 오후 2 06 28" src="https://user-images.githubusercontent.com/46097621/170183986-22e47d2d-6449-4fa1-8d02-551700e6f68d.png">

### 1. next

구성요소를 계속해서 방출시킬 수 있는 기능 (=observable 구독자에게 데이터 전달)

### 2. completed

이벤트를 종료시킬 수 있는 기능(=observable구독자에게 완료되었음을 알림)

<img width="491" alt="스크린샷 2022-05-25 오후 2 11 05" src="https://user-images.githubusercontent.com/46097621/170184501-874a022f-2728-4d8b-ab44-aa7ba9fadc1b.png">

### 3. error

이벤트에 오류가 있음을 알고 중간에 종료시킬 수 있는 기능(observable구독자에게 오류를 알림)

<img width="481" alt="스크린샷 2022-05-25 오후 2 11 11" src="https://user-images.githubusercontent.com/46097621/170184513-72adf541-ef42-4f60-b0d1-055d8d970548.png">














