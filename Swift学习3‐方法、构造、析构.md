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
        count += amount // 这里不用self.count
    }
    func reset() {
        count = 0
    }
    func isToTheRightOf(x: Double) -> Bool {
      return self.x > x // 指定self.count 主要是用在方法参数名和实例的属性名相同的恶时候，参数名称享有优先权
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







# 析构