_Runtime 是一个库，它提供的功能就是扩展C语言，可以动态地创建对象、修改类和对象的方法，不是在编译、链接的时候决定对象类型、方法调用，而是在运行时才确定。_

# Runtime的应用

runtime 的核心原理就是[消息发送机制](https://github.com/Adaicon/iOS-notes/wiki/%E6%B6%88%E6%81%AF%E5%8F%91%E9%80%81%E6%9C%BA%E5%88%B6)，这里不再赘述，而是主要列举runtime 的应用

## 1、category
category 可以动态地为已有类添加新行为
### 1.1 category 和 extension的区别
extension在编译期决议，它就是类的一部分，在编译期和头文件里的@interface以及实现文件里的@implement一起形成一个完整的类，它伴随类的产生而产生，亦随之一起消亡。extension一般用来隐藏类的私有信息，你必须有一个类的源码才能为一个类添加extension，所以你无法为系统的类比如NSString添加extension。

但是category则完全不一样，它是在运行期决议的。 就category和extension的区别来看，我们可以推导出一个明显的事实，extension可以添加实例变量，而category是无法添加实例变量的（因为在运行期，对象的内存布局已经确定，如果添加实例变量就会破坏类的内部布局，这对编译型语言来说是灾难性的）。

### 1.2 category 的结构
```
typedef struct category_t {
    const char *name; //类的名字（name）
    classref_t cls; // 类
    struct method_list_t *instanceMethods; // 分类的实例方法列表
    struct method_list_t *classMethods; // 分类的类方法列表
    struct protocol_list_t *protocols; //  分类的协议链表
    struct property_list_t *instanceProperties; // 分类的属性
} category_t;
```
### 1.3 使用场景
* 可以把类的实现分开在几个不同的文件里面。这样做有几个显而易见的好处，a)可以减少单个文件的体积 b)可以把不同的功能组织到不同的category里 c)可以由多个开发者共同完成一个类 d)可以按需加载想要的category 等等。
* 声明私有方法
* 模拟多继承
* 把framework的私有方法公开

### 1.4 runtime的应用—— 关联对象

我们知道在category里面是无法为category添加实例变量的。但是我们很多时候需要在category中添加和对象关联的值，这个时候可以求助关联对象来实现。
```
@implementation MyClass (Category1)

@property(nonatomic,copy) NSString *name;

- (void)setName:(NSString *)name
{
    objc_setAssociatedObject(self,"name",name,OBJC_ASSOCIATION_COPY);
}

- (NSString*)name
{
    NSString *nameObject = objc_getAssociatedObject(self, "name");
    return nameObject;
}

@end
```
所有的关联对象都由AssociationsManager管理,AssociationsManager里面是由一个静态AssociationsHashMap来存储所有的关联对象的。这相当于把所有对象的关联对象都存在一个全局map里面。而map的的key是这个对象的指针地址（任意两个不同对象的指针地址一定是不同的），而这个map的value又是另外一个AssociationsHashMap，里面保存了关联对象的kv对

### 1.5 category 如何加载
category 的方法列表会被拼接到原类的方法列表中，需要注意的是：
* category的方法没有“完全替换掉”原来类已经有的方法，也就是说如果category和原来类都有methodA，那么category附加完成之后，类的方法列表里会有两个methodA
* category的方法被放到了新方法列表的前面，而原来类的方法被放到了新方法列表的后面，这也就是我们平常所说的category的方法会“覆盖”掉原来类的同名方法，这是因为运行时在查找方法的时候是顺着方法列表的顺序查找的，它只要一找到对应名字的方法，就会罢休，殊不知后面可能还有一样名字的方法。

## 2、方法交换

最近用到方法交换来hook AudioSession Category 的设置遇到一些问题：

1、开始是新创建一个类，在这个自定义类中定义了系统方法setCategory: options的交换方法，然后在这个类初始化的时候调用了方法交换，但是这样验证了下，代码是走到交换后的方法了，但是实际并没有实现代码的逻辑：
```
class EBLAudioSesssionHelper: NSObject {

 public static let shared = EBLAudioSesssionHelper()
 private override init() {
        super.init()
        EBLAudioSesssionHelper.swizzlingCategoryOptionsMethod()
 }

 private static func swizzlingCategoryOptionsMethod() {
        let original = #selector(AVAudioSession.setCategory(_:options:))
        let swizzled = #selector(AVAudioSession.swizzlingSetCategoryOptions(_:options:))

        guard let originalMethod = class_getInstanceMethod(AVAudioSession.self, original),
              let swizzledMethod = class_getInstanceMethod(AVAudioSession.self, swizzled) else {
            return
        }

        let didAddMethod = class_addMethod(AVAudioSession.self, original, method_getImplementation(swizzledMethod), method_getTypeEncoding(swizzledMethod))
        if didAddMethod {
            class_replaceMethod(AVAudioSession.self, swizzled, method_getImplementation(originalMethod), method_getTypeEncoding(originalMethod))
        } else {
            method_exchangeImplementations(originalMethod, swizzledMethod)
        }
 }

 @objc open func swizzlingSetCategoryOptions(_ category: AVAudioSession.Category, options: AVAudioSession.CategoryOptions) throws {
   EBLAudioSesssionHelper.shared.setCategoryOptions(category, options: options)
 }

 fileprivate func setCategoryOptions(_ category: AVAudioSession.Category, options: AVAudioSession.CategoryOptions) {
        let currentCategory = AVAudioSession.sharedInstance().category
        let currentOptions = AVAudioSession.sharedInstance().categoryOptions
        EBLTracker.devTrack(eventName: EBLAudioSesssionHelper.shared.log, params: ["message": "currentCategory:\(currentCategory), currentOptions:\(currentOptions)"])
        if currentCategory == .playAndRecord && category == .playback {
            return
        }
        guard currentCategory != category || options != currentOptions else {
            return
        }
        try? AVAudioSession.sharedInstance().swizzlingSetCategoryOptions(category, options: options)
        EBLTracker.devTrack(eventName: EBLAudioSesssionHelper.shared.log, params: ["message": "change to category:\(category), options:\(options)"])
  }

}

```

如果改成扩展AudioSession 实现交换的方法，就可以了：
```
extension AVAudioSession {
    @objc open func swizzlingSetCategoryOptions(_ category: AVAudioSession.Category, options: AVAudioSession.CategoryOptions) throws {
        EBLAudioSesssionHelper.shared.setCategoryOptions(category, options: options)
    }
}
```
