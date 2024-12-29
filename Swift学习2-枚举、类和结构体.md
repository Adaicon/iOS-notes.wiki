# 枚举
定义
```
CompassPoint 中north，south，east 和 west 不会被隐式地赋值为 0，1，2 和 3。
enum CompassPoint {
    case north
    case south
    case east
    case west
}
var directionToHead = CompassPoint.west
directionToHead = .east


enum Planet {
    case mercury, venus, earth, mars, jupiter, saturn, uranus, neptune
}
```
用switch 匹配枚举值
```
不需要break，不会穿透
directionToHead = .south
switch directionToHead {
case .north:
    print("Lots of planets have a north")
case .south:
    print("Watch out for penguins")
case .east:
    print("Where the sun rises")
case .west:
    print("Where the skies are blue")
}
// 打印“Watch out for penguins”
```
枚举值的遍历
```
令枚举遵循 CaseIterable 协议。Swift 会生成一个 allCases 属性，用于表示一个包含枚举所有成员的集合
enum Beverage: CaseIterable {
    case coffee, tea, juice
}
let numberOfChoices = Beverage.allCases.count
print("\(numberOfChoices) beverages available")
// 打印“3 beverages available”

for beverage in Beverage.allCases {
    print(beverage)
}
// coffee
// tea
// juice
```

关联值

给枚举关联一些相关信息，由元组组成
```
enum Shape {
    case circle(radius: Double)
    case rectangle(width: Double, height: Double)
    case square(sideLength: Double)
}
```
```
let myCircle = Shape.circle(radius: 5.0)
let myRectangle = Shape.rectangle(width: 4.0, height: 6.0)

switch myCircle {
case let.circle(radius):
    let area = Double.pi * radius * radius
    print("The area of the circle is \(area).")
case let.rectangle(width, height):
    let area = width * height
    print("The area of the rectangle is \(area).")
case let.square(sideLength):
    let area = sideLength * sideLength
    print("The area of the square is \(area).")
}
```
原始值
```
enum Suit: Int {
    case clubs = 1
    case diamonds
    case hearts
    case spades
}
在这个例子中，diamonds、hearts和spades会自动递增，分别为 2、3、4。可以通过rawValue属性访问原始值：
let mySuit = Suit.hearts
print(mySuit.rawValue) // 输出 3

if let newSuit = Suit(rawValue: 2) {
    print(newSuit) // 输出.diamonds
}
```

递归枚举：关键字 indrect
递归枚举是指枚举成员可以包含自身实例的枚举。Swift 提供了indirect关键字来支持递归枚举。例如，定义一个表示算术表达式的枚举：
```
indirect enum ArithmeticExpression {
    case number(Int)
    case addition(ArithmeticExpression, ArithmeticExpression)
    case multiplication(ArithmeticExpression, ArithmeticExpression)
}
```
```
let five = ArithmeticExpression.number(5)
let four = ArithmeticExpression.number(4)
let sum = ArithmeticExpression.addition(five, four)
let product = ArithmeticExpression.multiplication(sum, ArithmeticExpression.number(2))

func evaluate(_ expression: ArithmeticExpression) -> Int {
    switch expression {
    case let.number(value):
        return value
    case let.addition(left, right):
        return evaluate(left) + evaluate(right)
    case let.multiplication(left, right):
        return evaluate(left) * evaluate(right)
    }
}

print(evaluate(product)) // 输出 18
```

枚举扩展
可以对枚举进行扩展，添加新的功能。例如，为前面的Weekday枚举添加一个方法，用于判断是否是工作日：
```
extension Weekday {
    var isWeekday: Bool {
        switch self {
        case.saturday,.sunday:
            return false
        default:
            return true
        }
    }
}

let isWorkday = today.isWeekday
print(isWorkday) 
```


# 类和结构体
Swift的类和结构体都可以定义属性和方法，而且不需要像OC 那样自己创建一个.h 文件来定义对外的接口，它只有一个单一的文件，直接定义类和结构体就会自动生成外部接口。
类比结构体多的附加功能：
* 类允许继承
* 多态
* 有析构器释放资源
* 引用计数
* 类是引用类型，结构体是值类型

那么在类和结构体之间做选择，就是看如果需要用到以上几点的话用类，否则还是用结构体节省资源。

## 1、定义
```
命名类名和结构体名首字母大写，和属性的首字母小写区分。
struct SomeStructure {
    // 在这里定义结构体
}
class SomeClass {
    // 在这里定义类
}

举个例子：
struct Resolution {
    var width = 0
    var height = 0
}
class VideoMode {
    var resolution = Resolution()
    var interlaced = false
    var frameRate = 0.0
    var name: String? // 自动被赋值为nil
}

类中可以包含结构体
```
## 2、实例

关键词：构造器、默认值

```
都是用构造器语法来创建实例，这样创建的结构体实例，属性会被初始化默认值
let someResolution = Resolution()
let someVideoMode = VideoMode()

对于这个结构体，有一个自动生成的成员逐一构造器：
let vga = Resolution(width: 640, height: 480)
类是没有这样默认的逐一构造器的。

结构体和枚举是值类型，当它被赋值给一个变量、常量、或被传递给一个函数的时候，其值会被拷贝
类是引用类型，所以需要判断两个常量或变量是否引用同一个类实例可以用：
===
！==

if tenEighty === alsoTenEighty {
    print("tenEighty and alsoTenEighty refer to the same VideoMode instance.")
}
```

## 3、属性

关键词：存储属性、计算属性、属性观察器、懒加载

属性访问：可以通过点语法来访问实例的属性

```
print("The width of someResolution is \(someResolution.width)")
print("The width of someVideoMode is \(someVideoMode.resolution.width)")
someVideoMode.resolution.width = 1280
```

属性分为存储属性和计算属性，计算属性可以用于类、结构体、枚举，而存储属性只能用于类和结构体

常量结构体实例的存储属性无法被再修改
```
struct FixedLengthRange {
    var firstValue: Int
    let length: Int
}
let rangeOfFourItems = FixedLengthRange(firstValue: 0, length: 4)
// 该区间表示整数 0，1，2，3
rangeOfFourItems.firstValue = 6
// 尽管 firstValue 是个可变属性，但这里还是会报错
// 属于引用类型的类则不一样。把一个引用类型的实例赋给一个常量后，依然可以修改该实例的可变属性。

```

* 存储属性是存储在类或结构体实例中的变量或常量，可以理解为这个示例的一部分，最常做的就是标记位，简单地给它赋值、读取它的值
* 延时加载存储属性： 就是常说的懒加载，作用就是在调用属性的时候才会去初始化这个属性，常用在耗时的属性上，比如UIView 的初始化;或者当属性的值依赖外部因素只有在构造结束后才能知道的时候需要用懒加载属性。注意：如果一个被标记为 lazy 的属性在没有初始化时就同时被多个线程访问，则无法保证该属性只会被初始化一次。
* 计算属性是在每次调用的时候重新计算值的属性，它通常会有setter 和 getter 方法，
```
var center: Point {
        get {
            let centerX = origin.x + (size.width / 2)
            let centerY = origin.y + (size.height / 2)
            return Point(x: centerX, y: centerY)
        }
        set(newCenter) {
            origin.x = newCenter.x - (size.width / 2)
            origin.y = newCenter.y - (size.height / 2)
        }
}
```
可以简写为： (newValue 是默认的命名)
```
var center: Point {
        get {
            Point(x: origin.x + (size.width / 2),
                  y: origin.y + (size.height / 2))
        }
        set {
            origin.x = newValue.x - (size.width / 2)
            origin.y = newValue.y - (size.height / 2)
        }
}
```
只读计算属性： 就是只有getter 方法的计算属性

属性观察器： 每次设置属性的值的时候都会调用两个方法： willSet 和 didSet ，即使新值和旧值相同也不例外， 分别在设置前和设置后调用，这为我们在设置前和设置后的两个时机提供了入口做一些事情。你可以在以下位置添加属性观察器：自定义的存储属性、继承的存储属性、继承的计算属性
```
var totalSteps: Int = 0 {
        willSet(newTotalSteps) {
            print("将 totalSteps 的值设置为 \(newTotalSteps)")
        }
        didSet {
            if totalSteps > oldValue  {
                print("增加了 \(totalSteps - oldValue) 步")
            }
        }
    }

```
属性包装器：
* 记不住，只能用例子描述：当你的属性需要线程安全检查或需要在数据库中存储它们的基本数据，必须给每个属性添加同样的逻辑代码。使用属性包装器时，只需在定义属性包装时编写一次管理代码，然后应用到多个属性上来进行复用。
* 核心在于属性的set和get方式交给了另一个结构来接管，是对set\get方法的封装，不同的属性可以抽象出相似的set/get 
* 如何使用：1、必须使用属性@propertyWrapper进行定义 2、必须具有wrappedValue属性
```
@propertyWrapper
struct NumberWrapper {
   var wrappedValue: Int
   get {
      wrapperdValue + 1 // 所有属性每读一次就增大1
   }
}
struct Number {
   @NumberWrapper var number1: Int;
   @NumberWrapper var number2: Int;
}
```
如何访问属性包装器：
```
@propertyWrapper
struct Wrapper<T> {
   var wrappedValue: T
   func foo() {print('Foo')}
}

struct HasWrapper {
  @Wrapper var x = 0
  func foo() { _x.foo() } // 这里的_x是包装器的实例，可以调用foo(),但从HasWrapper外部调用就会产生编译错误
}

let a = HasWrapper()
a._x.foo() // X _x默认具有private访问级别，可以用projectedValue 解决

@propertyWrapper
struct Wrapper<T> {
  var wrappedValue: T
  var projectedValue: Wrapper<T> { return self }
  func foo() { print('Foo') }
}
let a = HasWrapper()
a.$x.foo() // prints 'Foo'

```
类型属性
* 和实例属性不同，类型属性是所有实例共享的唯一一份数据，可以是常量也可以是变量
* 存储类型必须制定默认值，因为类型本身没有构造器，不能在初始化时使用构造器赋值
* 无需lazy也是懒加载的属性，即使被多个线程同时访问，系统也会保证只会对其进行一次初始化
```
struct SomeStructure {
    static var storedTypeProperty = "Some value."
    static var computedTypeProperty: Int {
        return 1
    }
}
enum SomeEnumeration {
    static var storedTypeProperty = "Some value."
    static var computedTypeProperty: Int {
        return 6
    }
}
class SomeClass {
    static var storedTypeProperty = "Some value."
    static var computedTypeProperty: Int {
        return 27
    }
    class var overrideableComputedTypeProperty: Int { // 用class 代替static,可支持子类对父类的重写
        return 107
    }
}
print(SomeClass.computedTypeProperty)
```
## 4、继承
在 Swift 中，继承是区分「类」与其它类型的一个基本特征。

1. 语法：
```
父类：
class Vehicle {
    var currentSpeed = 0.0
    var description: String {
        return "traveling at \(currentSpeed) miles per hour"
    }
    func makeNoise() {
        // 什么也不做——因为车辆不一定会有噪音
    }
}

子类：冒号后面指明了自己的超类
class Bicycle: Vehicle {
    var hasBasket = false
}

Bicycle 拥有了父类的所有属性
```

2. 重写: 关键词override
其他的不多介绍，这里介绍下属性的重写和下标的重写
```
属性重写：重写getter 和setter
如果你在重写属性中提供了 setter，那么你也一定要提供 getter。如果你不想在重写版本中的 getter 里修改继承来的属性值，你可以直接通过 super.someProperty 来返回继承来的值
属性重写：重写属性观察器
不可以同时重写setter方法和属性观察器
class AutomaticCar: Car {
    override var currentSpeed: Double {
        didSet {
            gear = Int(currentSpeed / 10.0) + 1
        }
    }
}
let automatic = AutomaticCar()
automatic.currentSpeed = 35.0
print("AutomaticCar: \(automatic.description)")
// 打印“AutomaticCar: traveling at 35.0 miles per hour in gear 4”

```

```
下标重写
class SpecialContainer: Container {
    override subscript(index: Int) -> Int {
        get {
            return super[index]
        }
        set {
            super[index] = newValue * 2
        }
    }
}
class SpecialContainer: Container {
    override subscript(index: Int) -> Int {
        get {
            return super[index]
        }
        set {
            super[index] = newValue * 2
        }
    }
}
```


3. 防止重写: 关键词final
```
只要加上final 都不能重写
final var
final func
final class func
final suscript
```





