## 原理
OC语言在方法调用的时候有一个消息转发机制，经过消息转发机制后才会真正地执行方法的调用。

消息转发机制分为三个过程：消息发送、动态解析、消息转发

这里就需要了解下类对象和元类对象了。
1. 类的每个实例（对象）在内存中的布局：属性值都跟随对象存储，因为它们是每个对象都独有一份，互不干扰；而类属性名、方法列表都是所有对象可以公用的，它们被保存在类对象和元类对象中。
1. 这些对象公用的东西分成两份存储，和实例信息相关的，比如类的实例方法、实例属性之类存储在类对象中，和类信息相关的，比如类方法等存储在元类对象中。
1. 不论是实例对象、类对象、元类对象，它们都有一个_**isa 指针**_，这里面的关系就是我们那张比较经典的图中所展示的：实例对象的isa指针指向对应的类对象，类对象的isa 指针指向对应的元类对象，元类对象的isa 指针指向根元类对象(NSobject的元类对象)。  类对象的_**superClass**_是OC 中的基类NSObject, NSObject的superClass 是nil.  所有类对象的元类对象isa 指针最终都指向根元类对象，根元类对象自己的isa 也指向自己。总之，**根元类对象是一切对象的根元类，NSObject是一切对象的根superClass**

### 第一步：消息转发

比如方法[self function]的调用过程

首先会判断调用者self 是否为nil,是的话直接退出

之后根据self 这个实例对象的isa 指针找到它的类对象，在类对象中查找function方法。
```
tip: 类对象和元类对象中都有方法缓存列表和方法列表，方法缓存列表缓存自己调用过的方法。方法列表中包含类的所有方法（声明且实现），包括分类中的方法
```
首先会在缓存中查找function,没有的话再去方法列表中查找，如果找到了，还会把方法加入缓存列表中。如果没找到则会通过superClass 找到自己的父类，重复上述过程，不过如果这一步在父类中找到了function, 会直接添加到self 的方法缓存列表中，一步到位，而不是存在父类的缓存中。如果一直没找到，且已经遍历到了最上层的父类，则会进入第二步

### 第二步： 动态解析

进入之前要先判断是否已经为这个方法做过动态解析，是的话直接进入第三步。

如果没有做过动态解析，则会调用resolveInstanceMethond这个方法，执行此方法中的代码
```
- resolveInstanceMethond: // 类对象中实例方法的动态解析
+ resolveInstanceMethond: // 元类对象中类方法的动态解析

```
注意：如果能来到这儿，也就证明了一点，这个方法只有声明，没有实现，而这个动态方法解析的resolveInstanceMethond: 方法，就是给你调用的这个方法添加方法实现的，也就是具体的方法实现代码。
之后将这个动态方法解析阶段标记为已经执行过的状态。最后重新回到第一阶段的消息发送阶段

### 第三步： 消息转发
消息转发就是替换执行者self, 看其他哪个类可以执行这个同名的方法
```
class = forwardingTargetForSelector: != nil -> obj_msgSend(class , function) // class 执行function方法
class = methodSignatureForSelector: != nil - > forwardInvocation: // 直接执行这个方法里的逻辑
```
如果这两步都失败就是真的失败了

附加：不执行消息发送的第一阶段和第二阶段，能够直接一上来就直接进入消息转发阶段
那就是你自定义一个类继承自NSProxy，这个类和NSObject一样，是属于OC少有的基类，通过这个类，很特殊，特殊在哪儿呢，你会发现，生成这个类的一个对象时，只有一个alloc方法，并没有init方法，是不是感觉刷新了你对OC语言的认知新高度呢？当然它还有一个特殊点，就在于，一旦你实现了第三阶段的三个方法的时候，调用方法时，就会略过第一阶段和第二阶段，直接进入第三阶段。这样的话，就给消息转发提供了很大的一个捷径

## 应用
### 1、动态解析
功能：动态的提供一个方法的实现，可以看出，它是和某一个class强耦合的，所以业务中应用较多，并不能做成一个通用的框架。在业务中的主要作用是**接口兼容**和**IMP复用**

```
@implementation SDKFunction

- (void)newInterface{
    // your task
}

+ (BOOL)resolveInstanceMethod:(SEL)sel {
    if (sel == @selector(newInterface)) {
        IMP newInterfaceIMP = class_getMethodImplementation(self，@selector(newInterface));
        Method newInterfaceMethod = class_getInstanceMethod(self，@selector(newInterface));
        const char *newInterfaceType = method_getTypeEncoding(newInterfaceMethod);
        
        // 实例方法添加到类的方法列表
        return class_addMethod(self，sel，newInterfaceIMP，newInterfaceType);
    }
    return [super resolveInstanceMethod:sel];
}

+ (BOOL)resolveClassMethod:(SEL)sel {
    if (sel == @selector(newInterface)) {
        IMP newInterfaceIMP = class_getMethodImplementation(self，@selector(newInterface));
        Method newInterfaceMethod = class_getInstanceMethod(self，@selector(newInterface));
        const char *newInterfaceType = method_getTypeEncoding(newInterfaceMethod);
        
        // 类方法添加到元类的方法列表
        return class_addMethod(objc_getMetaClass(class_getName([self class]))，sel，newInterfaceIMP，newInterfaceType);
    }
    return [super resolveInstanceMethod:sel];
}

@end

```