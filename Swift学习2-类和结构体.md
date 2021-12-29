Swift的类和结构体都可以定义属性和方法，而且不需要像OC 那样自己创建一个.h 文件来定义对外的接口，它只有一个单一的文件，直接定义类和结构体就会自动生成外部接口。
类比结构体多的附加功能：
* 类允许继承
* 多态
* 有析构器释放资源
* 引用计数
* 类是引用类型，结构体是值类型

那么在类和结构体之间做选择，就是看如果需要用到以上几点的话用类，否则还是用结构体节省资源。

1、定义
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
    var name: String?
}

类中可以包含结构体
```
2、实例

关键词：构造器、默认值

```
都是用构造器语法来创建实例，这样创建的结构体实例，属性会被初始化默认值
let someResolution = Resolution()
let someVideoMode = VideoMode()

对于这个结构体，又一个自动生成的成员逐一构造器：
let vga = Resolution(width: 640, height: 480)
类是没有这样默认的逐一构造器的。

类是引用类型，所以需要判断两个常量或变量是否引用同一个类实例可以用：
===
！==

if tenEighty === alsoTenEighty {
    print("tenEighty and alsoTenEighty refer to the same VideoMode instance.")
}
```

3、属性

关键词：存储属性、计算属性、属性观察器、懒加载

属性访问：
print("The width of someResolution is \(someResolution.width)")
print("The width of someVideoMode is \(someVideoMode.resolution.width)")
someVideoMode.resolution.width = 1280

属性分为存储属性和计算属性，计算属性可以用于类、结构体、枚举，而存储属性只能用于类和结构体

存储属性是存储在类或结构体实例中的变量或常量，可以理解为这个示例的一部分，最常做的就是标记位，简单地给它赋值、读取它的值
延时加载存储属性： 就是常说的懒加载，作用就是在调用属性的时候才会去初始化这个属性，常用在耗时的属性上，比如UIView 的初始化
计算属性是在每次调用的时候重新计算值的属性，它通常会有setter 和 getter 方法，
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

属性观察器： 每次设置属性的值的时候都会调用两个方法： willSet 和 didSet ， 分别在设置前和设置后调用，这为我们在设置前和设置后的两个时机提供了入口做一些事情。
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



