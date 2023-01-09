# Type Conversion

## 1. UserDefault에 모델객체 저장하거나 가져오기

    static func getAppSetting() -> String {
        let appSetting = UserDefaults.standard.appSetting
           
        if appSetting == nil {
            let appSettingDefault = AppSettingModel(calendar: "on",
                                                    schedule: "on",
                                                    birthday: "on",
                                                    nextInsuranceAge: "on",
                                                    the15americaAge: "on",
                                                    the13th: "on",
                                                    maturityDate: "on",
                                                    performanceReview: "on",
                                                    lead: "on",
                                                    notice: "on",
                                                    googleCalendar: "off",
                                                    naverCalendar: "off",
                                                    callBackId: "getAppSetting")
            
            let encoder = JSONEncoder()
            
            // ✅ 구조체를 UserDefault에 저장할 떄는 데이터타입으로 변환해서 저장해야 함
            if let encoded = try? encoder.encode(appSettingDefault) {
                UserDefaults.standard.appSetting = encoded
            }
        }
        
        // ✅ UserDefault에 저장된 구조체를 가져올떄는 구조체 모델로 디코딩 해서 가져온다.
        if let savedData = UserDefaults.standard.appSetting as? Data {
            let decoder = JSONDecoder()
            
            if let savedObject = try? decoder.decode(AppSettingModel.self, from: savedData) {
                do {
                    // ✅ 구조체를 서버에 보낼떄는 JSON 형식에 맞춰서 String값으로 보내준다.
                    let jsonData = try JSONEncoder().encode(savedObject)
                    let jsonString = String(data: jsonData, encoding: .utf8)!
                    log.d("appSetting JSON String: \(jsonString)")
                    
                    return jsonString
                } catch {
                    log.e("error: \(error.localizedDescription)", error: error as NSError)
                }
            }
        }
        
        return UIConstant.empty
    }

## 2. JSON String -> 모델객체 변환

    extension Dictionary {
        // MARK: [String:Any] -> JSON String 변환
        var jsonStringRepresentaiton: String? {
            guard let theJSONData = try? JSONSerialization.data(withJSONObject: self,
                                                                options: [.prettyPrinted]) else {
                return nil
            }
            
            return String(data: theJSONData, encoding: .ascii)
        }
    }

    static func setAppSetting(data: [String: Any]?) {
        // WKUserContentController에 들어온 message.body의 값을 우선 JSON String으로 변환해준다.
        guard let data = data else { return }
        let json = data.jsonStringRepresentaiton // ✅
        
        guard let jsonData = json?.data(using: .utf8) else { return } // ✅ JSON String을 Data 타입으로 변환해준다.
        
        if let incommingSettingData = try? JSONDecoder().decode(AppSettingModel.self, from: jsonData) { // ✅ 변환된 Data타입으로 모델객체로 변환
            ....
        }
    }

## 3. 모델객체 -> Dictionary 변환

    var dictionary: [String: Any]? {
        guard let data = try? JSONEncoder().encode(self) else { return nil }
        
        return (try? JSONSerialization.jsonObject(with: data, options: .allowFragments)).flatMap { $0 as? [String: Any] }
    }

## 4. 모델객체 -> Mirror 변환 

모델객체가 for-loop를 돌게 하려면 Mirror로의 변환이 필요하다.

    // 데이터타입의 구조체를 모델객체로 변환한다.
    if let savedSettingObject = try? decoder.decode(AppSettingModel.self, from: savedData) {
        // for-loop를 돌 수 있게 모델객체를 딕셔너리로 변환한다. (3번 참고)
        var appSettingDic = savedSettingObject.dictionary
        // 처음에 들어온 JSON String을 모델객체로 변환한다.
        if let incommingSettingData = try? JSONDecoder().decode(AppSettingModel.self, from: jsonData) {
            // ✅ 변경된 값의 모델객체가 for-loop를 돌 수 있게 Mirror로 교체
            let mirror = Mirror(reflecting: incommingSettingData)

            for child in mirror.children {
                // ✅ value값은 String으로 타입캐스팅 한 후에 nil체크를 한다.
                let value = child.value as? String

                if value != nil {
                    // ✅ label과 딕셔너리의 키값과 매칭하여 value값을 바꿔준다.
                    guard let key = child.label else { return }

                    appSettingDic?["\(key)"] = value
                }
            }
        }
    }