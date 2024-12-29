swift方法和OC方法最大的不同在于：swift的类、结构体、枚举都可以定义方法，在OC中，类是唯一能定义为方法的类型
# 实例方法
```
class Counter {
    var count = 0
    var x = 0.0
    func increment() {
        count += 1 // 实例方法能隐式访问它所属类型的所有的其他实例方法和属性
    }
    func increment(by amount: Int) {
        count += amount // 这里不用self.count也能访问到属性count
    }
    func reset() {
        count = 0
    }
    func isToTheRightOf(x: Double) -> Bool {
      return self.x > x // 指定self.count 主要是用在方法参数名和实例的属性名相同的时候，参数名称享有优先权
    }
}
let counter = Counter()
counter.increment(by: 5) // 实例方法不能脱离于现存的实例而被调用 
```
mutating 修饰符的用法
让值类型的属性能在它的实例方法中被修改，这样的方法里做的任何改变都能在方法执行结束时写回到原始结构中，甚至可以把隐含的self给改了
```
struct Point {
    var x = 0.0, y = 0.0
    mutating func moveBy(x deltaX: Double, y deltaY: Double) {
        x += deltaX
        y += deltaY
    }
}
var somePoint = Point(x: 1.0, y: 1.0)
somePoint.moveBy(x: 2.0, y: 3.0)
print("The point is now at (\(somePoint.x), \(somePoint.y))")
// 打印“The point is now at (3.0, 4.0)”
```
```
利用mutating 实现一个开关的状态变化
enum TriStateSwitch {
    case off, low, high
    mutating func next() {
        switch self {
        case .off:
            self = .low
        case .low:
            self = .high
        case .high:
            self = .off
        }
    }
}
var ovenLight = TriStateSwitch.low
ovenLight.next()
// ovenLight 现在等于 .high
ovenLight.next()
// ovenLight 现在等于 .off
```
# 类型方法 
* swift 中类、结构体、枚举都支持类方法，static修饰和class修饰的区别在于：class 修饰时，允许子类重写父类该方法的实现

直接看例子
```
struct LevelTracker {
    static var highestUnlockedLevel = 1
    var currentLevel = 1
    
    static func unlock(_ level: Int) {
        if level > highestUnlockedLevel { highestUnlockedLevel = level }
    }
    
    static func isUnlocked(_ level: Int) -> Bool {
        return level <= highestUnlockedLevel
    }
    
    @discardableResult
    mutating func advance(to level: Int) -> Bool {
        if LevelTracker.isUnlocked(level) {
            currentLevel = level
            return true
        } else {
            return false
        }
    }
}
```
# 构造
构造是指类、结构体、枚举类型的实例化之前的准备过程，swift中构造方法是没有返回值的，类和结构体在构造过程中，存储属性必须设置合适的初始值。
构造的方式有多种：
```
默认构造器
1、构造器：默认是没有任何参数的
init() {
}

2、默认属性值
struct Fahrenheit {
   var temperature = 32.0
   var response: string? // 可选属性类型默认nil
}
3、结构体逐一成员构造器
struct Size {
    var width = 0.0, height = 0.0
}
let twoByTwo = Size(width: 2.0, height: 2.0)
当你调用一个逐一成员构造器（memberwise initializer）时，可以省略任何一个有默认值的属性
let zeroByTwo = Size(height: 2.0)
print(zeroByTwo.width, zeroByTwo.height)
// 打印 "0.0 2.0"

自定义构造器
1、带形参的构造器
struct Celsius {
    var temperatureInCelsius: Double
    init(fromFahrenheit fahrenheit: Double) {
        temperatureInCelsius = (fahrenheit - 32.0) / 1.8
    }
    init(fromKelvin kelvin: Double) {
        temperatureInCelsius = kelvin - 273.15
    }
}

let boilingPointOfWater = Celsius(fromFahrenheit: 212.0)
// boilingPointOfWater.temperatureInCelsius 是 100.0
let freezingPointOfWater = Celsius(fromKelvin: 273.15)
// freezingPointOfWater.temperatureInCelsius 是 0.0

2、值类型的构造器代理：值类型中一个构造器可以调用另一个构造器来完成实例的构造
struct Rect {
    var origin = Point()
    var size = Size()
    init() {}
    
    init(origin: Point, size: Size) {
        self.origin = origin
        self.size = size
    }
    
    init(center: Point, size: Size) {
        let originX = center.x - (size.width / 2)
        let originY = center.y - (size.height / 2)
        self.init(origin: Point(x: originX, y: originY), size: size) // 用的第二个构造器
    }
}
```






# 析构