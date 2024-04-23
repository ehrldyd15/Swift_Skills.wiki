# Privacy Manifest

## 2024년 5월 1일부로 심사를 올리는 프로젝트는 Required Reason API를 사용한 이유를 설명하지 않은 앱들은 업데이트를 허용하지 않는다.

[공식문서](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api) 를 참고

친절하게도 fernando님이 Privacy-scanner를 만들어 배포해주셨다. 

https://github.com/techinpark/ios_privacy_manifest_scanner

사용법을 알아보자

## 설치

### mint 설치

$ brew install mint

### privacy-scanner 설치하기

$ mint install techinpark/ios_privacy_manifest_scanner

## 사용방법

1. 프로젝트 경로에서 실행하면 전체 파일을 스캔

   $ privacy_scanner [flags]

2. 불필요한 Pods스캔을 생략

   $ privacy_scanner --exclude_dir Pods

3. 다른 위치에 있는 프로젝트를 스캔하고 싶다면 

   $ privacy_scanner --path ~/Documents/projectFolder --exclude_dir Pods

## 기타

실행이 안되면서 zsh: command not found: privacy_scanner 에러가 발생할 수 있다.

1. 현재 사용중인 셸 확인

   $ echo $SHELL

2. vim 에디터 실행

   $ vim ~/.zshrc

3. vim 에디터에서 i를 눌러 모드 진입

   $ i

4. insert 모드에서 아래의 PATH 추가

   export PATH="$HOME/.mint/bin:$PATH"

5. ESC를 눌러서 insert 모드 → noaml 모드 진입 → ":"를 이용하여 command-line 모드 진입. 

   command-line 모드에서 저장 후 종료 (:wq) 를 한 뒤, // ESC 눌러서 nomal mode인 상태

:q    // 종료
:w    // 저장
:wq   // 저장 후 종료
:q!   // 저장하지 않고 종료
:wq!  // 강제로 저장 후 종료

6. 업데이트 한 내용을 적용하기 위해 source 명령어 사용.

   source ~/.zshrc



### 참고자료

https://fernando.kr/develop/2024-04-07-ios-privacy-manifest-scanner/

https://velog.io/@hannabananah/vi-.zshrc
