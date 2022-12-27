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
# 12、性能调优
# 13、高效绘图
# 14、图像IO
# 15、图层性能