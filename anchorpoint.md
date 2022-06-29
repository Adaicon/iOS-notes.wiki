## 一、anchorpoint 是什么

每一个UIView内部都关联一个CALayer,
UIView有frame、bounds和center三个属性:
```
open var frame: CGRect
open var bounds: CGRect \\ bounds可以视为x坐标和y坐标都为0的frame
open var center: CGPoint
```
CALayer也有类似的属性，分别为frame、bounds、position、anchorPoint:
```
    /* The bounds of the layer. Defaults to CGRectZero. Animatable. */
    
    /** Geometry and layer hierarchy properties. **/
    open var bounds: CGRect**

    
    /* The position in the superlayer that the anchor point of the layer's
     * bounds rect is aligned to. Defaults to the zero point. Animatable. */
    
    open var position: CGPoint**

    
    /* The Z component of the layer's position in its superlayer. Defaults
     * to zero. Animatable. */
    
    open var zPosition: CGFloat**

    
    /* Defines the anchor point of the layer's bounds rect, as a point in
     * normalized layer coordinates - '(0, 0)' is the bottom left corner of
     * the bounds rect, '(1, 1)' is the top right corner. Defaults to
     * '(0.5, 0.5)', i.e. the center of the bounds rect. Animatable. */
    
    open var anchorPoint: CGPoint**

    
    /* The Z component of the layer's anchor point (i.e. reference point for
     * position and transform). Defaults to zero. Animatable. */
    
    open var anchorPointZ: CGFloat**
```
好了，前缀有点多，上面的内容只是概括一下anchorpoint的一个位置或角色。有博客中把anchorpoint比如一个图钉，而layer(也可以理解是view)是一张纸，图钉把纸钉在父view上，子view的平移、缩放、旋转都围绕这个图钉进行了。因此，anchorpoint就是view 做变换的支点。如图

![](https://github.com/Adaicon/iOS-notes/blob/develop/1925101-2262816d570b00fc.jpg)

在iOS中，anchorPoint点的值是用一种相对bounds的比例值来确定的，在白纸的左上角、右下角，anchorPoint分为为(0,0), (1, 1)。白纸的中心点、左下角和右上角的anchorPoint为(0.5,0.5), (0,1), (1,0)。Defaults to'(0.5, 0.5)'即中心点。可以记住横轴为x,竖轴为y

## 二、anchorpoint 和position、frame 的关系

那我们平常说的position 是什么呢？看官方注释中：一个layer 的position 是这个layer 的anchorpoint在layer 的superLayer的实际位置，举个例子：

![](https://github.com/Adaicon/iOS-notes/blob/develop/1925101-ce637e5ee253544d.jpg)

左边的图是默认情况，anchorpoint在中心，view的frame 是（10，10，40，50），bounds是（0，0，40，50），从左边到右边的操作是设置anchorpoint = CGPoint(0,0)。这个操作后，view layer的相对于父layer 的那个点是不会变的，即position 是不会变的。但是这个点对于新frame 的view 坐标是（0，0）

position.x = frame.origin.x + anchorPoint.x * bounds.size.width；  
position.y = frame.origin.y + anchorPoint.y * bounds.size.height； 

所以，修改anchorPoint或position互不影响，受影响的只有frame。

在实际情况中，可能还有这样一种需求，我需要修改anchorPoint而不想移动layer，在修改anchorPoint后再重新设置一遍frame就可以达到目的，这时position就会自动进行相应的改变。
```
- (void) setAnchorPoint:(CGPoint)anchorpoint forView:(UIView *)view{
  CGRect oldFrame = view.frame;
  view.layer.anchorPoint = anchorpoint;
  view.frame = oldFrame;
}
```