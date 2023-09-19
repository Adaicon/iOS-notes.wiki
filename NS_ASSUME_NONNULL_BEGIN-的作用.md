## 背景： 

从Xcode 10开始，新建一个OC类发现头文件中多了两个宏：

NS_ASSUME_NONNULL_BEGIN

NS_ASSUME_NONNULL_END

## 说明

> 一句话概述： 这两个宏之间的属性都是__nonull的，除非显示带上__nullable

2014 年的 Apple WWDC 发布了强语言 swift ，必须要指定一个对象是否为空。为了迎合swift，OC中增加了 __nullable 和 ___nonnull 用于指定对象是否为空。
每个属性、方法都指定 ___nonnull 和 __nullable 是一件非常繁琐的事。为了减轻开发工作量，苹果提供了两个宏：NS_ASSUME_NONNULL_BEGIN 和 NS_ASSUME_NONNULL_END 。这两个宏之间的代码里的所有简单指针对象都被默认为 ___nonnull，我们只需要去指定 __nullable 的指针。
