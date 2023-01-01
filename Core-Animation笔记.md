# 1、图层树
Core Animation是一个复合引擎，它的职责就是尽可能快地组合屏幕上不同的可视内容，这个内容是被分解成独立的图层，存储在一个叫做图层树的体系之中。于是这个树形成了UIKit以及在iOS应用程序当中你所能在屏幕上看见的一切的基础。
## CALayer和UIView 图层和视图
1. 视图在层级关系中可以互相嵌套，一个视图可以管理它的所有子视图的位置。
2. 视图和图层有着平行的层级关系，一个视图对应一个图层，即backing ,图层才是真正在屏幕上显示和做动画的角色，UIView仅仅是对它的一个封装。
3. 为什么要用两套？
职责分离，更好滴在Mac OS 和iOS之间共享代码

4. 什么时候用CALayer，什么时候用UIView?
和UIView最大的不同是CALayer不处理用户的交互。但使用CALayer 也能做一些UIView做不了的事：
* 阴影，圆角，带颜色的边框
* 3D变换
* 非矩形范围
* 透明遮罩
* 多级非线性动画

# 2、寄宿图
图层中包含的图

## contents属性
CALayer有个contents属性，是id类型的，但如果给它设置的不是CGImage,将是一个空白的图层，要想展示出图片来：
```
.contents = (__bridge id)image.CGImage;
```
## contentGravity
CALayer与contentMode对应的属性叫做contentsGravity，但是它是一个NSString类型
## contentsScale
contentsScale属性定义了寄宿图的像素尺寸和视图大小的比例，默认情况下它是一个值为1.0的浮点数。放大会有“马赛克”感觉。
## maskToBounds
默认情况下，UIView仍然会绘制超过边界的内容或是子视图，在CALayer下也是这样的。UIView有一个叫做clipsToBounds的属性可以用来决定是否显示超出边界的内容，CALayer对应的属性叫做masksToBounds
## contentsRect
设置显示图层框显示多大一个寄宿图，默认是{0,0,1,1}
常被用来做图片拼合，设置contentsRect去掉不想显示的部分
## contensCenter
它是一个CGRect,定义了一个固定的边框（红色线框起来的方形部分）和一个在图层上的可拉伸区域（拉伸保证黄色部分大小不变，其他部分可拉伸），需设置contentGravity才有效果。
![](https://github.com/Adaicon/iOS-notes/blob/develop/contencenter.png)

## custom drawing
除了设置一个寄宿图，还可以直接用Core Graphics直接绘制寄宿图，通过继承UIView并实现-drawRect：方法自定义绘制，这个方法没有默认的实现，因为对UIView来说寄宿图不是必须的，而且它会造成CPU资源和内存的浪费。当视图在屏幕上出现的时候、开发者调用了setNeedDisplay方法重新绘制、影响到表现效果的属性值被更改时（如bounds），一些视图类型会被冲毁，drawRect:方法会被调用。

# 3、图层几何学
# 4、视觉效果
# 5、变换
# 6、专有图层
# 7、隐式动画
# 8、显式动画
# 9、图层时间
# 10、缓冲
# 11、基于定时器的动画
## 定时帧
iOS按照每秒60次刷新屏幕，然后CAAnimation计算出需要展示的新的帧，每次屏幕更新的时候同步绘制上去。除了通过自定义缓冲函数，CAKeyFrameAnimation的实例根据需要展示的帧的数组来绘制，所有的Core Animation实际上都是按照一定的序列来显示这些帧，但其实我们自己也可以做到这些。
### NSTimer
如果我们用NSTimer做定时动画，频率调整成每秒更新60次的话，对于一些简单的动画确实可以达到目的，但如果想一次性在屏幕上对很多东西做动画，NSTimer并不是最佳方案，因为它会有延迟：iOS上的每个线程都管理了一个NSRunloop，字面上看就是通过一个循环来完成一些任务列表。但是对主线程，这些任务包含如下几项：
* 处理触摸事件
* 发送和接受网络数据包
* 执行使用gcd的代码
* 处理计时器行为
* 屏幕重绘

如果定时器行为的前边的行为执行了很长时间，定时器行为就会延迟，屏幕重绘频率是一秒60次，但是和NSTimer一样，如果有一个任务执行时间很长，它也会延迟，而且都是随机时长，所以两个时机可能并不是同时的，可以通过一些途径来优化：
* 我们可以用CADisplayLink让更新频率严格控制在每次屏幕刷新之后。
* 基于真实帧的持续时间而不是假设的更新频率来做动画。
* 调整动画计时器的run loop模式，这样就不会被别的事件干扰。
### CADisplayLink
CADisplayLink是Core Animation提供的定时器，总是在屏幕完成一次更新前启动。当然，它也不可能保证每一帧都按计划执行也会丢帧，但相比于NSTimer，CADisplayLink丢失了帧则会直接忽略它们，NSTimer则有机会开启执行。

### 计算帧持续的时间
在每帧开始刷新的时候用CACurrentMediaTime()记录当前时间，然后和上一帧记录的时间比较。通过比较这些时间，就可以得到真实的每帧持续的时间。

### RunLoop 模式
当创建CADisplayLink的时候，需要指定一个run loop和run loop mode，run loop 我们使用主线程的run loop,因为任何用户界面的更新都需要在主线程执行，至于mode 的选择，每个添加到run loop的任务都有一个指定了优先级的模式，为了保证用户界面保持平滑，iOS提供和用户界面相关任务一样的优先级，当UI很活跃的时候会暂停一些别的任务。
例如当UIScrollView滑动的时候，重绘滚动视图的内容比别的任务优先级更高，所以标准的NSTimer和网络请求就不会启动，一些常见的run loop模式如下：
* NSDefaultRunLoopMode - 标准优先级
* NSRunLoopCommonModes - 高优先级
* UITrackingRunLoopMode - 用于UIScrollView和别的控件的动画

如果使用NSRunLoopCommonModes的话，动画若在一个高帧率的情况下运行，一些别的类似于定时器的任务护着类似于滑动的其他iOS动画会暂停，直到动画结束。可以对CADisplayLink指定多个run loop模式，可以同时加入NSDefaultRunLoopMode和UITrackingRunLoopMode来保证它不会被滑动打断，也不会被其他UIKit控件动画影响性能，像这样：
```
self.timer = [CADisplayLink displayLinkWithTarget:self selector:@selector(step:)];
[self.timer addToRunLoop:[NSRunLoop mainRunLoop] forMode:NSDefaultRunLoopMode];
[self.timer addToRunLoop:[NSRunLoop mainRunLoop] forMode:UITrackingRunLoopMode];
```
## 物理模拟

# 12、性能调优
解决动画运行慢的问题

CPU VS GPU
# 13、高效绘图
# 14、图像IO
# 15、图层性能