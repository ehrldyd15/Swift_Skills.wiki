# Swift_Algorithms

## Chain

### 예시 1

        let names1 = ["Jane", "Elizaneth", "Mary", "Kitty"]
        let names2 = ["Daphne", "Eloise", "Francesca", "Hyacinth"]
        
        for name in names1 + names2 {
            print(name)
        }
        
        위의 경우 name1과 name2를 합친 새로운 배열을 하나 만들어야 한다.
        지금은 작은배열이지만 배열이 커질수록 낭비가 심하다.
        
        for name in chain(names1, names2) {
            print(name)
        }
        
        chain을 쓰면 새로운 배열을 할당하여 만들지 않고 두 배열을 연결하여 시퀀스를 생성하여 효율적이다.
        
### 예시 2

        let tooLow = 0...20
        let tooHigh = 80...100
        let outOfBounds = chain(tooLow, tooHigh)
        
        let value = 35
        print(outOfBounds.contains(value)) //false

### 예시 3

        let reservedSeats = 0...50
        let unavailableSeats = [61, 68, 75, 76, 77, 92]
        let disallowed = chain(reservedSeats, unavailableSeats)
        
        let requestedSeat = 39
        print(disallowed.contains(requestedSeat)) //true
        
## Chunk
        
        struct Student {
            let name: String
            let grade: String
        }
        
        let result = [
            Student(name: "Taylor", grade: "A"),
            Student(name: "Sophie", grade: "A"),
            Student(name: "Bella", grade: "B"),
            Student(name: "Rajesh", grade: "C"),
            Student(name: "Tony", grade: "C"),
            Student(name: "Theresa", grade: "D"),
            Student(name: "Boris", grade: "F")
        ]  
        
위의 지초자료가 있다고 가정하고 서로 다른 예시를 살펴보자
        
### 예시 1   

        let studentsByGrade = result.chunked(on: \.grade)
        
        for (grade, students) in studentsByGrade {
            print("Grade: \(grade)")
            
            for student in students {
                print("\t\(student.name)")
            }
            
            print()
        }
        
        
        결과 값
        
        Grade: A
            Taylor
            Sophie

        Grade: B
            Bella

        Grade: C
            Rajesh
            Tony

        Grade: D
            Theresa

        Grade: F
            Boris
        
        
grade로 chunk를 시도하면 학점별로 그룹화가 진행되기 때문에 문제가 없다.

하지만 name으로 시도한다면 서로다른 맨앞 문자열을 기준으로 그룹화가 진행되기에 chunk가 깨진다.
        
### 예시 2   
        
        let studentsByGrade = result.sorted { $0.name < $1.name }.chunked(on: \.name.first!)
        
        for (firstLetter, students) in studentsByGrade {
            print(firstLetter)
            
            for student in students {
                print("\t\(student.name)")
            }
            
            print()
        }
        
        결과 값
        
        B
            Bella
            Boris

        R
            Rajesh

        S
            Sophie

        T
            Taylor
            Theresa
            Tony
        
name의 맨 앞글자를 기준으로 같은 문자열을 가진 name별로 그룹화가 된다.
        
### 예시 3  
        
        let pairs = result.chunks(ofCount: 2)
        
        for pair in pairs {
            let names = ListFormatter.localizedString(byJoining: pair.map(\.name))
            print(names)
        }
        
        결과 값
        
        Taylor 및 Sophie
        Bella 및 Rajesh
        Tony 및 Theresa
        Boris
        
위 코드에서 조금 더 나아가서

        let pairs = result.chunks(ofCount: 2)
        
        for pair in pairs {
            if pair.count == 2 {
                print("\(pair[0].name) and \(pair[1].name) are working together")
            } else {
                print("\(pair[0].name) is working alone")
            }
        }
        
        결과값
        
        Error
        hread 1: Fatal error: Index out of bounds
        
배열을 반환하는것이 아니라 배열 슬라이스를 반환 하는 것이기 때문에 인덱스를 읽으려 하면 에러가 발생한다.
        
        let pairs = result.chunks(ofCount: 2).map(Array.init)
        
        for pair in pairs {
            if pair.count == 2 {
                print("\(pair[0].name) and \(pair[1].name) are working together")
            } else {
                print("\(pair[0].name) is working alone")
            }
        }

        결과값

        Taylor and Sophie are working together
        Bella and Rajesh are working together
        Tony and Theresa are working together
        Boris is working alone
        
배열 슬라이스 보다 배열을 반환하도록 하면 정상적으로 동작한다.

## Random Sample

### 예시 1

        let lottertyBalls = 1...50
        let winningNumbers = lottertyBalls.randomSample(count: 7)
        print(winningNumbers)
        
        결과 값
        
        [31, 27, 40, 21, 38, 47, 46]

        let winningNumbers2 = lottertyBalls.randomSample(count: 70)
        print(winningNumbers2)

        결과 값
        
        [50, 33, 1, 21, 25, 22, 14, 5, 35, 47, 46, 4, 16, 39, 11, 8, 34, 28, 
         2, 12, 24, 32, 43, 15, 36, 13, 31, 40, 37, 27, 44, 10, 18, 26, 42, 
         45, 6, 30, 9, 7, 23, 48, 19, 41, 29, 20, 49, 38, 3, 17]

        let people = ["chidi", "Eleanor", "Json", "Tahani"]
        let selected = people.randomStableSample(count: 2)
        print(selected)
        
        결과 값
        
        ["chidi", "Json"]

마지막 코드인 people의 경우 배열 내부에서는 중복이 되는 것은 아니지만 순서를 유지하기 때문에 부정행위가될 소지가 있다.

## Stride

### 예시 1

        let numbers = 1...1000
        let oddNumbers = numbers.striding(by: 2)

        for oddNumber in oddNumbers {
            print(oddNumber)
        }
        
        결과 값

        1 3 5 ... 999 // 홀수만 출력
        
        let numbers = 1...1000
        let oddNumbers = stride(from: numbers.lowerBound, through: numbers.upperBound, by: 2)

        for oddNumber in oddNumbers {
            print(oddNumber)
        }
        
        결과 값

        1 3 5 ... 999 // 홀수만 출력
        
        let inputString = "a1b2c3d4e5"
        let letters = inputString.striding(by: 2)
        
        for letter in letters {
            print(letter)
        }
        
        결과 값

        a b c d e
        
## Unique        

### 예시 1

        let allNumbers = [3, 7, 8, 8, 7, 67, 8, 7, 13, 8, 3, 7, 31]
        let uniqueNumbers = allNumbers.uniqued().sorted()
        
        for number in uniqueNumbers {
            print("\(number) is a lucky number")
        }
        
        결과 값
        
        3 is a lucky number
        7 is a lucky number
        8 is a lucky number
        13 is a lucky number
        31 is a lucky number
        67 is a lucky number

기존에 중복되는 숫자를 뽑으려면 새 배열을 만들어서 중복되는 숫자를 삽입하는 복잡한 로직을 사용했다면 uniqued 함수로 쉽게 출력이 가능하다.

### 예시 2

        struct City {
            let name: String
            let country: String
        }
        
        let destinations = [
            City(name: "Hamburg", country: "Germany"),
            City(name: "Kyoto", country: "Japan"),
            City(name: "Osaka", country: "Japan"),
            City(name: "Naples", country: "Italy"),
            City(name: "Florence", country: "Italy")
        ]
        
        let selectedCities = destinations.uniqued(on: \.country)
        
        for city in selectedCities {
            print("Visit \(city.name) in \(city.country)")
        }
        
        결과 값
        
        Visit Hamburg in Germany
        Visit Kyoto in Japan
        Visit Naples in Italy

여러 옵션의 첫 번째 고유한 요소를 자동으로 반환하므로 같은 나라라도 Kyoto와 Naples가 출력 되는 것이다.

## CompactMap 

### 예시 1

        let numbers = [10, nil, 20, nil, 30]
        let safeNumbers = numbers.compactMap { $0 }
        
        print(safeNumbers.count)
        
        결과 값
        
        3
        
        let numbers = [10, nil, 20, nil, 30]
        let safeNumbers = numbers.compacted() // 이게 더 간단해보임
        
        print(safeNumbers.count)
        
        결과 값
        
        3

선택적 결과의 래핑을 풀고 모든 nil을 버리고 숫자만으로 압축을 한다.

래핑되지 않은 동작을 선택적으로 제공하므로 안전하게 숫자의 카운트를 출력할 수 있다.

## product 

### 예시 1

        let people = ["Sophie", "Charlotte", "Maddie", "Sennen"]
        let games = ["Mario Kart", "Boomerang Fu"]
        
        let allOptions = product(people, games)
        
        for option in allOptions {
            print("\(option.0) will play \(option.1)")
        }
        
        결과 값
        
        Sophie will play Mario Kart
        Sophie will play Boomerang Fu
        Charlotte will play Mario Kart
        Charlotte will play Boomerang Fu
        Maddie will play Mario Kart
        Maddie will play Boomerang Fu
        Sennen will play Mario Kart
        Sennen will play Boomerang Fu
        
### 예시 2
        
        let range = 1...12
        let allMultiples = product(range, range)
        
        for pair in allMultiples {
            print("\(pair.0) x \(pair.1) is \(pair.0 * pair.1)")
        }
        
        결과 값
        
        1 x 1 is 1
        1 x 2 is 2
        1 x 3 is 3
        ...
        12 x 11 is 132
        12 x 12 is 144
        
        모든 배수를 출력
        
        let range = 1...12
        let questionCount = 20
        let allMultiples = product(range, range).shuffled().prefix(questionCount)
        // let allMultiples = product(range, range).randomSample(count: questionCount) //동일한 결과지만 이게 더 나아보임
        
        for pair in allMultiples {
            print("\(pair.0) x \(pair.1) is \(pair.0 * pair.1)")
        }
        
        결과 값

        12 x 1 is 12
        10 x 11 is 110
        ...
        11 x 10 is 110
        12 x 5 is 60
        
        임의의 20개의 배수를 출력
        
        
### 예시 3

        let suspects = ["Colonel Mustard", "Professor Plum", "Mrs White"]
        let locations = ["kitchen", "library", "study", "hall"]
        let weapons = ["candlestick", "dagger", "lead pipe", "rope"]
        let guesses = product(product(suspects, locations), weapons)
        
        for guess in guesses {
            print("Was it \(guess.0.0) ni \(guess.0.1) with the \(guess.1)?")
        }
        
        결과 값
        
        Was it Colonel Mustard ni kitchen with the candlestick?
        Was it Colonel Mustard ni kitchen with the dagger?
        Was it Colonel Mustard ni kitchen with the lead pipe?
        Was it Colonel Mustard ni kitchen with the rope?
        Was it Colonel Mustard ni library with the candlestick?
        ...
        Was it Mrs White ni study with the rope?
        Was it Mrs White ni hall with the candlestick?
        Was it Mrs White ni hall with the dagger?
        Was it Mrs White ni hall with the lead pipe?
        Was it Mrs White ni hall with the rope?
        
복잡한 다단계 배열의 경우의수를 출력할 수 있다
        
## AdjacentPairs        
        
### 예시 1

        let numbers = (1...100).adjacentPairs()
        
        for pair in numbers {
            print("Pair \(pair.0) and \(pair.1)")
        }
        
        결과 값
        
        Pair 1 and 2
        Pair 2 and 3
        Pair 3 and 4
        ...
        Pair 98 and 99
        Pair 99 and 100
        
        let numbers = (1...100).windows(ofCount: 5)
        
        for group in numbers {
            let strings = group.map(String.init)
            print(ListFormatter.localizedString(byJoining: strings))
        }

        결과 값

        1, 2, 3, 4 and 5
        2, 3, 4, 5 and 6
        3, 4, 5, 6 and 7
        ...
        95, 96, 97, 98 and 99
        96, 97, 98, 99 and 100
        
## Min        
        
### 예시 1
        
        let scores = [42, 4, 23, 8, 16, 15]
        let threeLowest = scores.min(count: 3)
        
        print(threeLowest)
        
        결과 값
        
        [4, 8, 15]
        
# 총평       

스위프트 알고리즘은 내부적으로 순서를 정렬한 다음 접두사 또는 접미사를 최대 또는 최소한의 결과를 얻지만
        
10%정도의 자원을 사용하여 총시퀀스에서 카운트가 임시보다 작으면 최적화된 버전을 사용하므로 나머지 부분과 마찬가지로
        
최대 성능을 위해 자동으로 올바른 작업을 수행한다.
        
(영어 번역한거라 뭔말인지 모르겠네... 암튼 좋다..)