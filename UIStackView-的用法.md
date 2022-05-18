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

## 二、使用实操

```
初始化时可以设置arragedSubview,也可以后面加
public convenience init(arrangedSubviews views: [UIView])
open func addArrangedSubview(_ view: UIView)
open func insertArrangedSubview(_ view: UIView, at stackIndex: Int)

移除
open func removeArrangedSubview(_ view: UIView)

设置属性
 /* A stack with a horizontal axis is a row of arrangedSubviews,
    and a stack with a vertical axis is a column of arrangedSubviews.
     */
open var axis: NSLayoutConstraint.Axis**

    
    /* The layout of the arrangedSubviews along the axis
     */
open var distribution: UIStackView.Distribution**

    
    /* The layout of the arrangedSubviews transverse to the axis;
     e.g., leading/trailing edges in a vertical stack
     */
open var alignment: UIStackView.Alignment**

    
    /* Spacing between adjacent edges of arrangedSubviews.
     Used as a strict spacing for the Fill distributions, and
     as a minimum spacing for the EqualCentering and EqualSpacing
     distributions. Use negative values to allow overlap.
     
     On iOS 11.0 or later, use UIStackViewSpacingUseSystem (Swift: UIStackView.spacingUseSystem) 
     to get a system standard spacing value. Setting spacing to UIStackViewSpacingUseDefault 
     (Swift: UIStackView.spacingUseDefault) will result in a spacing of 0.
     
     System spacing between views depends on the views involved, and may vary across the 
     stack view.
     
     In vertical stack views with baselineRelativeArrangement == YES, the spacing between 
     text-containing views (such as UILabels) will depend on the fonts involved.
     */
open var spacing: CGFloat**
    /* Set and get custom spacing after a view. 
     
     This custom spacing takes precedence over any other value that might otherwise be used 
     for the space following the arranged subview.
     
     Defaults to UIStackViewSpacingUseDefault (Swift: UIStackView.spacingUseDefault), where 
     resolved value will match the spacing property.
     
     You may also set the custom spacing to UIStackViewSpacingUseSystem (Swift: UIStackView.spacingUseSystem),
     where the resolved value will match the system-defined value for the space to the neighboring view, 
     independent of the spacing property.
     
     Maintained when the arranged subview changes position in the stack view, but not after it
     is removed from the arrangedSubviews list.
     
     Ignored if arrangedSubview is not actually an arranged subview.
     */
    @available(iOS 11.0, *)
open func setCustomSpacing(_ spacing: CGFloat, after arrangedSubview: UIView)**

```
注意：
1、要移除stackView中的subview，需要调用removeArrangedSubview:和removeFromSuperview。移除arrangedSubview只是确保Stack View不再管理其约束，而非从视图层次结构中删除，理解这一点非常重要，而调用removeFromSuperview才是真正的去除。

2、属性subViews和arrangedSubvies属性的不同。如果想为stackView添加子视图，应该调用addArrangedSubview:或insertArrangedSubview:atIndex:，arrangedSubviews数组是subviews属性的子集等方法

3、stackView会根据视图被添加、去除、插入到arrangedSubviews来动态更新布局，或者设置被管理视图的isHidden属性来控制布局，也可以更新布局方向（axis），这一点非常有用，能够很好的动态适配内容进行显示。
