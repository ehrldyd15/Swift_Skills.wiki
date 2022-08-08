# WKWebView 개념

## WKWebView가 나온 배경

- iOS8 아래 버전에서는 UIWebView를 사용했지만 deprecated 되었고, WKWebView를 사용하게끔 애플에서 정의한다.

- UIWebView는 iOS2 부터 WKWebView는 iOS8 부터 도입됐다.

![스크린샷 2022-08-08 오전 8 53 54](https://user-images.githubusercontent.com/46097621/183316106-37ef3fe0-df42-43a3-bda7-76d90c868940.png)

- WKWebView가 개발된 이유는 HTML의 컨텐츠를 표출하기 위함이다.

## WKWebView와 UIWebView의 차이점

![스크린샷 2022-08-08 오전 8 58 21](https://user-images.githubusercontent.com/46097621/183316225-5846d5a5-9ea1-43fe-ad97-aeac8e383c04.png)

## WKWebView를 이해하는데 필요한 기본 지식

- `AJAX(Asynchronous Javascript And XML)`: Javascript를 이용해 서버와 브라우저가 `비동기 방식`으로 데이터를 교환할 수 있는 통신 기능

   * 비동기 방식: AJAX로 호출한 동안 웹 페이지가 멈추어 있지 않게 하기 위함

- 브라우저가 가지고 있는 XHR 객체를 이용해서 전체 페이지를 새로 고치지 않고도 페이지의 일부만을 위한 데이터를 로드하는 형식

   * `XHR(XMLHttpRequest)`: AJAX요청을 생성하는 Javascript API, XHR의 메서드로 브라우저와 서버간의 네트워크 요청을 전송할 수 있는 request 형식

- 캐시(cache) vs 쿠키(cookie)

![스크린샷 2022-08-08 오전 9 16 31](https://user-images.githubusercontent.com/46097621/183316900-a59516c8-98bc-4ee4-a756-a97f939ed8f9.png)

## WKWebView의 단점

- 앱이 종료될 경우, HTML5 로컬 저장소가 삭제

- UIWebView는 쿠키가 HTTPCookieStorage에 저장되어 공통으로 관리되지만, WKWebView는 웹뷰에서 독립적으로 쿠키가 관리되므로 쿠키를 직접 전달해야 하는 단점 존재

![스크린샷 2022-08-08 오전 9 19 06](https://user-images.githubusercontent.com/46097621/183317088-5118f315-080d-45ca-8acc-02d2435bbff8.png)

### 참고 자료

https://ios-development.tistory.com/700