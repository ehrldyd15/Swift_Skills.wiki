# Swift Regex (WWDC 2022)

Swift Regex API는 IOS 16부터 사용 가능하다.

## Regex를 만드는 방법들

### 1. String

init(String) throws를 사용

        let regex = try Regex(#"Hi, WWDC\d{2}!"#)

`#"..."#` 패턴을 사용하면 string에 escaping을 따로 작성하지 않아도 된다.

### 2. //

`//` 내에 정규표현식을 사용하면 컴파일러가 Regex 타입으로 바꿔준다.

        let regex = /Hi, WWDC\d{2}!/

`/.../` 패턴을 Regex Literal 이라 부른다.

### 3. RegexBuilder

        @available(macOS 13.0, iOS 16.0, watchOS 9.0, tvOS 16.0, *)
        extension Regex {
            public init<Content>(@RegexComponentBuilder _ content: () -> Content) where Output == Content.RegexOutput, Content : RegexComponent
        }

RegexBuilder 모듈 내에는 위와 같은 extension이 있다.

(참고: https://developer.apple.com/documentation/RegexBuilder)

따라서 RegexBuilder를 import하면 RegexBuilder를 이용하여 DSL 방식으로 정규표현식을 작성할 수 있다.

        import RegexBuilder

        let regex = Regex {
            "Hi, WWDC"
            Repeat(.digit, count: 2)
            "!"
        }

문법을 잘 몰라도 코드로 바로 작성이 가능하다. 

복잡한 표현식을 위하여 복잡한 코드를 작성할 필요도 없이

![스크린샷 2022-09-27 오후 3 32 22](https://user-images.githubusercontent.com/46097621/192450299-75691a61-f07e-49b2-91b2-51b8dd82c68d.png)

body에 Regex literal을 바로 포함시킬 수 있다.

![스크린샷 2022-09-27 오후 3 34 50](https://user-images.githubusercontent.com/46097621/192450759-825d12fb-e6f2-43d2-8a22-d3e950b8b037.png)

위 처럼 친숙한 regex literal을 포함하는 식으로 써도 된다.

![스크린샷 2022-09-27 오후 3 36 46](https://user-images.githubusercontent.com/46097621/192451183-2ff5e688-09f7-4e96-b44c-6875f449893b.png)

## matching 되는 strings 찾기

![스크린샷 2022-09-27 오후 3 40 53](https://user-images.githubusercontent.com/46097621/192452304-5f5df261-77b3-40f8-9640-7542183c223c.png)

그조가 위 처럼 되어 있어서 

Regex에서 제공하는 메소드를 사용해도 되고 Foundation에서 제공하는 메소드들을 사용해도 된다.

예를들어, 첫번째로 매칭되는 것을 찾고 싶을 때

Regex의 메소드인 firstMatch(in:)을 사용하거나

BidirectionalCollection (Int, String, Array 등이 컨펌하는 프로토콜)에 있는 firstMatch(of:)를 사용해도 된다.

        import RegexBuilder

        let regex = Regex {
            "Hi, WWDC"
            Repeat(.digit, count: 2)
            "!"
        }

        let input = "Hi, WWDC21! Hi, WWDC22! Hi Hello"

        let match1 = try regex.firstMatch(in: input)?.output // Hi, WWDC21!
        let match2 = input.firstMatch(of: regex)?.output // Hi, WWDC21!

참고로 Regex에서 제공하는 메소드들은 string만 받을 수 있고, 

WWDC에서는 Foundation 메소드들을 기반으로 설명한다.

### 1. FirstMatch / WholeMatch / Matches

`firstMatch`: 첫번째로 regex와 매칭되는 문자열 리턴

`wholeMatch`: 전체 문장이 모두 regex와 매칭되는 문자열 리턴

`matches`: 매칭되는 모든 문자열 collection 리턴

        import RegexBuilder

        let regex = Regex {
            "Hi, WWDC"
            Repeat(.digit, count: 2)
            "!"
        }

        let input = "Hi, WWDC21! Hi, WWDC22! Hi Hello"

        let firstMatch: Regex.Match? = input.firstMatch(of: regex)
        print("First Matched: \(firstMatch?.output)")
        // First Matched: Optional("Hi, WWDC21!")
        
        let wholeMatch: Regex.Match? = input.wholeMatch(of: regex)
        print("Whole Matched: \(wholeMatch?.output)")
        // Whole Matched: nil
        
        let matches: [Regex.Match] = input.matches(of: regex)
        print("Matched: \(matches.map { $0.output })")
        // Matched: ["Hi, WWDC21!", "Hi, WWDC22!"]

리턴 타입인 Regex.Match은 매칭 결과를 담고 있으며 output과 range를 제공한다.

### 2. Capture

RegexBuilder의 Capture를 사용하면 원하는 문자열을 캡쳐할 수 있다.

        import RegexBuilder

        let regex = Regex {
            "Hi, WWDC"
            Capture {
                Repeat(.digit, count: 2)
            }
            "!"
        }

        let input = "Hi, WWDC21! Hi, WWDC22! Hi Hello"

        if let firstMatch = input.firstMatch(of: regex) {
            let (firstMatched, digits) = firstMatch.output
            print(firstMatched) // Hi, WWDC21!
            print(digits) // 21
        }

### 참고 자료

https://brunch.co.kr/@eunjin3786/281