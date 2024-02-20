# Compare Date

## 날짜로 비교해보자

        let afterAWeekDateStr: String = Date().convertDateToString(date: Calendar.current.date(byAdding: .weekOfYear, value: 1, to: Date()) ?? Date())
        let currentDateStr: String = Date().convertDateToString(date: Date())
        let dateFormatter: DateFormatter = .init()
        
        dateFormatter.dateFormat = "yyyy-MM-dd HH:mm:ss"
        
        if let currentDate: Date = dateFormatter.date(from: currentDateStr),
           let afterDate: Date = dateFormatter.date(from: afterAWeekDateStr) {
            switch currentDate.compare(afterDate) {
            case .orderedSame: 
                print("동일한 날짜입니다.")
                
            case .orderedDescending:
                print("current보다 이전 입니다.")
                
            case .orderedAscending:
                print("current보다 이후 입니다.")
                
            }
        }

## 아래는 추가 익스텐션

extension Date {
    
    func convertDateToString(date: Date) -> String {
        let dateFormatter = DateFormatter()
        
        dateFormatter.dateFormat = "yyyy-MM-dd HH:mm:ss"
        
        return dateFormatter.string(from: date)
    }
    
}