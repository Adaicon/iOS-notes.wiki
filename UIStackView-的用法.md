> 我们在布局的时候除了想到frame、自动布局外，还有一个重要的StackView，iOS9开始引入了UIStackView。它提供了高效的接口用于布局一行或一列。

## 一、属性介绍
使用时我们只需定义好UIStackView的位置,大小如果没有设置可以由内部views 撑开。三个重要的属性alignment、spacing、distribution见下图

![](https://github.com/Adaicon/iOS-notes/blob/develop/4010043-f45a1c8361ee6b40.png)

* axis: 定义stackView 有水平和垂直两种
* alignment: 定义subViews的对齐方式。
* spacing:  如果设置了spacing,可以理解为这是最小可以容忍的spacing,而不是说spacing一定要这么大。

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
* distribution 定义分布形式
```
fill: 表示要填满stackView.为了实现这个目标，会扩大其中一个view来填充额外的区域，该view有着最低的水平内容紧靠优先级（lowest horizontal content hugging priority），如果所有的view的优先级相等，那么会扩大第一个view.
如果设置了spacing，那么这些 arrangedSubviews 之间的间距就是spacing。如果减去所有的spacing，所有的arrangedSubview的固有尺寸(intrinsicContentSize)不能填满或者超出stackView的尺寸，那还是会按照Hugging或者 CompressionResistance的优先级来拉伸或压缩一些 arrangedSubview。如果出现优先级相同的情况，就按排列顺序来拉伸或压缩。

fill equally: 这种就是stackView的尺寸减去所有的spacing之后均分给 arrangedSubviews，每个 arrangedSubview的尺寸是相同的。

fill proportionally: 这种跟FillEqually差不多，只不过这个不是将尺寸均分给arrangedSubviews，而是根据 arrangedSubviews的intrinsicContentSize按比例进行分配。

equal spacing: 等间距排列，会先根据子view的intrinsicContentSize撑开，然后看是否满足设置的spacing,不满足的话再按优先级压缩或扩展

equal centering: 在布局方向上居中的 subviews等间距排列。这种是使 arrangedSubview的中心点之间的距离相等，这样每两个 arrangedSubview之间的spacing就有可能不是相等的，但是这个spacing仍然是大于等于 StackView设置的spacing的，不会是小于。这个类型布局仍然是如果 StackView有多余的空间会均分给 arrangedSubviews之间的spacing，如果空间不够那就按照 CompressionResistance的优先级压缩arrangedSubview。
```