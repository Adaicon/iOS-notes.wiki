import UIKit

下面是一段OC的代码，如果要用Swift实现它，需要学习一些基础语法
```
 NSUInteger wordSum = 0;
 NSUInteger scoreSum = 0;
 for (int i = 0; i < self.readResult.count; i++) {
     for (int j = 0; j < self.readResult[i].evaluateWords.count; j++) {
         if (self.readResult[i].evaluateWords[j].hasRead && self.readResult[i].evaluateWords[j].isChineses) {
             scoreSum += 1;
         }
         if (self.readResult[i].evaluateWords[j].isChineses) {
             wordSum += 1;
         }
     }
 }
```
##  1、变量和常量
```
//变量 var
var maxCacheSize = 100  //声明的时候赋值自动推断出类型
var typeAnnotation:String // 声明的时候不赋值，需要给一个类型注释。但如果你还要错误赋值...

var xPosition = 0.0,yPosition = 0.0,zPosition = 0.0
var spaceRule = 2+3

//typealias <#type name#> = <#type expression#>
// 可能和你的想法不符的一些推断
var meaningOfLife = 42 //Int 而不是 浮点型
var pi = 3.14159 // Double 而不是 Float
var anotherPi = 3 + 0.14159 //Double
var max = Int8.max //+ 1
```

```
//常量 let 一旦设定值后就不能再改变

let decimalInteger = 17
let binaryInteger = 0b10001       // 二进制的17
let octalInteger = 0o21           // 八进制的17
let hexadecimalInteger = 0x11     // 十六进制的17

let decimalDouble = 12.1875
let exponentDouble = 1.21875e1
let hexadecimalDouble = 0xC.3p0   // 12.3* 2^0

let oneMillion = 1_000_000
let justOverOneMillion = 1_000_000.000_000_1

let _ = "匿名"
```

```
//类型：
var a:Int = 1
var b:Double = 1.0
var c:Bool = (true && false)
var d:Float = 2.0
var e:String = "Hello, playground"
var f:Character = "f"

var aa:Int
var bb:Double
var cc:Bool
var dd:Float
var ee:String
var ff:Character
```

```
//元组

//可选类型
//用处是处理值缺失，OC可以用nil表示缺少一个合法的对象，但是对于其他类型比如枚举、结构体是没有一个特定的值表示缺失，只能约定一个特殊值标记需要特殊处理之类的，但在Swift中用这个可选类型可处理任何类型的值缺失。
// 枚举

```
##  2、数组及集合类型 Array/Set/Dictionary
// 不需要修改时常量化，需要它们可变时变量化
### 2.1数组
```
var someInts: [Int] = []
var someDoubles = Array<Double>()
var twoDArray = Array<Array<Int>>()
var anotherTwoDArray:[[Int]] = []
var threeDoubles = Array(repeating: 0.0, count: 3)
var anotherThreeDoubles = Array(repeating: 2.5, count: 3)
var sixDoubles = threeDoubles + anotherThreeDoubles
var shoppingList = ["Eggs", "Milk"]
//访问和修改数组
someInts.append(3)
if shoppingList.isEmpty {
    print("The shopping list is empty.")
} else {
    print("the count is \(shoppingList.count)")
}
sixDoubles += anotherThreeDoubles
var firstItem = shoppingList[0]
shoppingList.insert("Maple Syrup", at: 0)
shoppingList[1...2] = ["Bananas", "Apples"]
let mapleSyrup = shoppingList.remove(at: 0)
print(shoppingList)
for (index, value) in shoppingList.enumerated() {
    print("Item \(String(index + 1)): \(value)")
}
let sortResults = sixDoubles.sorted()
```
### 2.2集合
```
var letters = Set<Character>()
var favoriteGenres: Set<String> = ["Rock", "Classical", "Hip hop"]
var favoriteGenres2: Set = ["Rock", "Classical", "Hip hop"]
//访问和修改
letters.insert("a")
letters = []// letters 现在是一个空的 Set，但是它依然是 Set<Character> 类型
// count、isEmpty、insert、remove和数组一样
if favoriteGenres.contains("Rock") {
    print("I get up on the good foot.")
}
for genre in favoriteGenres.sorted() {
    print("\(genre)")
}
//Swift 的 Set 类型没有确定的顺序，为了按照特定顺序来遍历一个集合中的值可以使用 sorted() 方法，它将返回一个有序数组，这个数组的元素排列顺序由操作符 < 对元素进行比较的结果来确定。
let oddDigits: Set = [1, 3, 5, 7, 9]
let evenDigits: Set = [0, 2, 4, 6, 8]
let singleDigitPrimeNumbers: Set = [2, 3, 5, 7]

oddDigits.union(evenDigits).sorted()
// [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] 并
oddDigits.intersection(evenDigits).sorted()
// [] //交
oddDigits.subtracting(singleDigitPrimeNumbers).sorted()
// [1, 9] // 差
oddDigits.symmetricDifference(singleDigitPrimeNumbers).sorted()
// [1, 2, 9]//对称差
/*
 使用“是否相等”运算符（==）来判断两个集合包含的值是否全部相同。
 使用 isSubset(of:) 方法来判断一个集合中的所有值是否也被包含在另外一个集合中。
 使用 isSuperset(of:) 方法来判断一个集合是否包含另一个集合中所有的值。
 使用 isStrictSubset(of:) 或者 isStrictSuperset(of:) 方法来判断一个集合是否是另外一个集合的子集合或者父集合并且两个集合并不相等。
 使用 isDisjoint(with:) 方法来判断两个集合是否不含有相同的值（是否没有交集）。
*/
```
### 2.3字典





## 3、字符串和字符
```
let singleLineString = "These are the same."
//多行 \续行符
let softWrappedQuotation = """
The White Rabbit put on his spectacles.  "Where shall I begin, \
please your Majesty?" he asked.

"Begin at the beginning," the King said gravely, "and go on \
till you come to the end; then stop."
"""
print(softWrappedQuotation)
```

//看图

![](https://github.com/Adaicon/iOS-notes/blob/6f893d04cd974651a91eb55fb786581d30474240/multilineStringWhitespace_2x.png)

```
// 转义符的使用
let threeDoubleQuotes = """
Escaping the first quote \"""
Escaping all three quotes \"\"\"
"""
print(threeDoubleQuotes)
```

```
//换行
let badStart = """
one
two
"""
let end = """
three
"""
print(badStart + end)
// 打印两行:
// one
// twothree

let goodStart = """
one
two

"""
print(goodStart + end)
// 打印三行:
// one
// two
// three
```

```
var emptyString = ""               // 空字符串字面量
var anotherEmptyString = String()  // 初始化方法
let catCharacters: [Character] = ["C", "a", "t", "!", "🐱"]
let catString = String(catCharacters) //用字符来初始化
```

```
emptyString += " and carriage"
if emptyString.isEmpty {
    print("")
} else {
    print(emptyString.count)
}
emptyString.append("#")
```
注意：结构体、字符串、枚举都是值类型


##  4、基本运算符
// 4.1 = 不再有返回值
let (x, y) = (1, 2)
//if x = y {
//    // 此句错误，因为 x = y 并不返回任何值
//}
//4.2 +-*/ 默认不允许出现溢出， &+ 有这种专门的溢出运算符
//a % b = a %（-b）
//4.3 除了==  != > < >= <=  用于判断同一对象实例的 === 和 !==
//如果两个元组的元素相同，且长度相同的话，元组就可以被比较。比较元组大小会按照从左到右、逐值比较的方式，直到发现有两个值不等时停止。如果所有的值都相等，那么这一对元组我们就称它们是相等的。例如：
(1, "zebra") < (2, "apple")   // true，因为 1 小于 2
(3, "apple") < (3, "bird")    // true，因为 3 等于 3，但是 apple 小于 bird
(4, "dog") == (4, "dog")      // true，因为 4 等于 4，dog 等于 dog
//Swift 标准库只能比较七个以内元素的元组比较函数。如果你的元组元素超过七个时，你需要自己实现比较运算符。


## 5、控制流
### 5.1 for in 方式遍历数组和字典
```
let names = ["Anna", "Alex", "Brian", "Jack"]
for name in names {
    print("Hello, \(name)!")
}
let numberOfLegs = ["spider": 8, "ant": 6, "cat": 4]
for (animalName, legCount) in numberOfLegs {
    print("\(animalName)s have \(legCount) legs")
}
let base = 3
let power = 10
var answer = 1
// for _ in 1..<minutes
for _ in 1...power {
    answer *= base
}
print("\(base) to the power of \(power) is \(answer)")
```
### 5.2 while 循环
```
var condition:Bool = false
while condition {
    //statements
}
repeat {
    //statements
} while condition
```
### 5.3 if
```
var temperatureInFahrenheit = 40
if temperatureInFahrenheit <= 32 {
    print("It's very cold. Consider wearing a scarf.")
} else if temperatureInFahrenheit > 35 {
    print("It's not that cold. Wear a t-shirt.")
}
// API 可用性检查
if #available(iOS 10, macOS 10.12, *) {
    // 在 iOS 使用 iOS 10 的 API, 在 macOS 使用 macOS 10.12 的 API
} else {
    // 使用先前版本的 iOS 和 macOS 的 API
}
```
### 5.4 guard
```
func greet(person: [String: String]) {
    guard "name" != nil else {
        return
    }
}
```
### 5.5 switch (有隐式的break)
```
let someCharacter: String = "cde"
switch someCharacter {
//case "dd":
case "a", "A":
    print("The first letter of the alphabet")
case "z","Z":
    print("The last letter of the alphabet")
case "b"..<"z":
    print("medie")
    fallthrough // 贯穿  // 控制转移语句：continue、break、fallthrough
default:
    print("Some other character")
}
```

```
let somePoint = (1, 1)
switch somePoint {
case (0, 0):
    print("\(somePoint) is at the origin")
case (_, 0):
    print("\(somePoint) is on the x-axis")
case (0, _):
    print("\(somePoint) is on the y-axis")
case (-2...2, -2...2):
    print("\(somePoint) is inside the box")
default:
    print("\(somePoint) is outside of the box")
}
```
```
let anotherPoint = (2, 0)
switch anotherPoint {
case (let x, 0):
    print("on the x-axis with an x value of \(x)")
case (0, let y):
    print("on the y-axis with a y value of \(y)")
case let (x, y):
    print("somewhere else at (\(x), \(y))")
}
// 输出“on the x-axis with an x value of 2”
// 分支完备，连默认分支都不需要了
```
```
let yetAnotherPoint = (1, -1)
switch yetAnotherPoint {
case let (x, y) where x == y:
    print("(\(x), \(y)) is on the line x == y")
case let (x, y) where x == -y:
    print("(\(x), \(y)) is on the line x == -y")
case let (x, y):
    print("(\(x), \(y)) is just some arbitrary point")
}
// 输出“(1, -1) is on the line x == -y”
```
### 语句带标签
```
//label name: while condition {
//    statements
//}

//var i:String = ""
//var erro = (i = "ss")
//print(erro)
//
//let i = 1
//if i {
//    // 这个例子不会通过编译，会报错
//}
```

## // 6、函数
```
func funcName(param1:String) -> Int {
    return param1.count;
}

//变型1：没有参数
func sayHelloWorld() -> String {
    return "hello, world"
}

//变型2：多个参数
func greet(person: String, alreadyGreeted: Bool) -> String {
    return ""
}

//变型3：没有返回值
func greet(person: String) {
    print("Hello, \(person)!")
}

//变型4：多个返回值
//变型5：返回可选类型,表示可能整个元组都没有值
func minMax(array: [Int]) -> (min: Int, max: Int)? {
    if array.isEmpty { return nil }
    var currentMin = array[0]
    var currentMax = array[0]
    for value in array[1..<array.count] {
        if value < currentMin {
            currentMin = value
        } else if value > currentMax {
            currentMax = value
        }
    }
    return (currentMin, currentMax)
}
print(minMax(array: []))
//需要注意的是，元组的成员不需要在元组从函数中返回时命名，因为它们的名字已经在函数返回类型中指定了。

//变型6：参数标签  标签是标签，参数名是参数名，名字是独一无二的
func greet(person: String, from hometown: String) -> String {
    return "Hello \(person)!  Glad you could visit from \(hometown)."
}
print(greet(person: "Bill", from: "Cupertino"))//如果一个参数有一个标签，那么在调用的时候必须使用标签来标记这个参数。
//参数标签在调用函数的时候使用；调用的时候需要将函数的参数标签写在对应的参数前面。参数名称在函数的实现中使用。默认情况下，函数参数使用参数名称来作为它们的参数标签。
func someFunction(_ firstParameterName: Int, secondParameterName: Int) {
}
someFunction(1, secondParameterName: 2)

//变型7：设置默认参数值，有默认值的放后面
//变型8：可变参数：零个或多个值
func arithmeticMean(_ numbers: Double...) -> Double {
    var total: Double = 0
    for number in numbers {
        total += number
    }
    return total / Double(numbers.count)
}
arithmeticMean(1, 2, 3, 4, 5)
arithmeticMean(3, 8.25, 18.75)
//一个函数能拥有多个可变参数。可变参数后的第一个行参前必须加上实参标签。实参标签用于区分实参是传递给可变参数，还是后面的行参。
//https://swifter.tips/variadic/
//变型8:输入输出参数
func swapTwoInts(_ a: inout Int, _ b: inout Int) {
    let temporaryA = a
    a = b
    b = temporaryA
}
var someInt = 3
var anotherInt = 107
swapTwoInts(&someInt, &anotherInt)

//函数指针
// 参数类型+返回值类型 定义了一种函数类型，可以做变量和常量、可以作为参数类型、返回类型
func stepForward(_ input: Int) -> Int {
    return input + 1
}
func stepBackward(_ input: Int) -> Int {
    return input - 1
}
func chooseStepFunction(backward: Bool) -> (Int) -> Int {
    return backward ? stepBackward : stepForward
}

//嵌套函数 可以把函数定义在另一个函数体中。
func chooseStepFunction2(backward: Bool) -> (Int) -> Int {
    func stepForward(input: Int) -> Int { return input + 1 }
    func stepBackward(input: Int) -> Int { return input - 1 }
    return backward ? stepBackward : stepForward
}
```
## 7、闭包

