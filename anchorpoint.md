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

## 二、anchorpoint 和position、frame 的关系
