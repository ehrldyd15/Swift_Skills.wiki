# JSON Decoded

웹뷰 자바스크립트와 IOS 네이티브간 통신에 필요한 Data를 다루는 법을 알아보자.

## 모델 준비

    import UIKit
    import Foundation

    typealias OnePassParamModel = OnePassParam.ParamResponse.Param

    enum OnePassParam {
        
        enum ParamResponse {
            
            struct Param: Codable { ✅
                var onepassMsg: String?
                var loginId: String?
                var verifyType: String?
                var asyncCallback: String?
                var svcTrId: String?
            }
            
        }
        
    }

위 모델은 자바스크립트에서 넘겨준 JSON 데이터를 파싱하기 위하여 필요한 것이다.

Codable 프로토콜을 준수한다.

## Decode

        let data = """
            {
                "onepassMsg": "지문 인증 등록",
                "loginId": "123",
                "verifyType": "2",
                "asyncCallback": "cbOnePassRegist"
            }
        """

        let jsonData = Data(data.utf8)
        var param = OnePassParamModel() 

        do {
            let decoded = try JSONDecoder().decode(OnePassParamModel.self, from: jsonData) ✅
            param = decoded
            print(decoded) ✅
        } catch {
            print(error.localizedDescription)
        }

        let onePassView = OnePassView()
        onePassView.isSupportOnePass()

        // Param(onepassMsg: Optional("지문 인증 등록"), 
        //          loginId: Optional("123"), 
        //       verifyType: Optional("2"), 
        //    asyncCallback: Optional("cbOnePassRegist"),
        //          svcTrId: nil)

원하는 모델로 Decode하면 된다. 

중요한 점은 데이터 모델이 타입과 JSON의 타입이 맞아야 한다.