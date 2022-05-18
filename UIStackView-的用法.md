> 我们在布局的时候除了想到frame、自动布局外，还有一个重要的StackView，iOS9开始引入了UIStackView。它提供了高效的接口用于布局一行或一列。

## 一、属性介绍
使用时我们只需定义好UIStackView的位置,大小如果没有设置可以由内部views 撑开。三个重要的属性alignment、spacing、distribution见下图

![](https://github.com/Adaicon/iOS-notes/blob/develop/4010043-f45a1c8361ee6b40.png)

* axis: 定义stackView 有水平和垂直两种
* alignment: 定义subViews的对齐方式。
```
如果是水平布局，则垂直方向上对齐方式有：
fill: 子视图填充StackView
leading
center
trailling
如果是垂直布局，则水平方向上的对齐方式有：
fill: 子视图填充StackView
top
center
bottom
first Baseline: 按照第一个子视图中文字的第一行对齐
last Baseline:按照最后一个子视图中文字的最后一行对齐
```
