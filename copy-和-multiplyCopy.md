对于NSString、NSArray等容器类型，ios 为它们提供了copy 和 multiplyCopy 两种方法可以进行复制，但对于自己定义的类就没有这样的方法，需要自己去写了
NSObject 是有这两个方法的，但是在这两个方法中没有任何的实现，都是留给子类去重写

## 深拷贝和浅拷贝问题
浅拷贝在拷贝对象的过程中 只拷贝了指向对象内存地址的指针 拷贝后新的指针仍然指向原来的内存地址。
深拷贝在拷贝对象的过程中 不仅拷贝了指向对象内存地址的指针 还会拷贝原指针所指向的内存地址所存储的内容 并且在堆中重新生成一块内存地址来存放所拷贝的内容 然后新的指针会指向新的内存地址。

### 属性修饰符copy、strong、retain 的区别：
* 对于不可变对象，strong和retain 的作用跟copy 没有区别，都是在原引用对象发生变化时，自己的值不受影响
* 对于可变对象，copy 还是使自己的值不受原引用对象的影响，strong和retain 则是会受影响

```
@property (__type__) __array__
             ^          ^ 
             |          |
      copy/strong      NSMultableArray/ NSArray
_array_ = _temp_
            ^
            |
         NSMultableArray/ NSArray

```
问题：经过这样的赋值后，是什么拷贝方式？最后得到的是可变类型还是不可变类型？

* 组合1: NSMultableArray(copy) =  NSArray.  是浅拷贝，得到的是不可变数组 NSArray
* 组合2: NSMultableArray(strong) = NSArray.  是浅拷贝，得到的是不可变数组 NSArray
* 组合3: NSArray(copy) = NSArray. 是浅拷贝，得到的是不可变数组 NSArray
* 组合4: NSArray(strong) = NSArray. 是浅拷贝，得到的是不可变数组NSArray
* 组合5: NSMultable(strong) = NSMultable. 是浅拷贝，得到的是可变数组NSMultableArray
* 组合6: NSMultable(copy) = NSMultable. 是深拷贝，得到的是不可变数组NSArray
* 组合7: NSArray(copy) = NSMultable. 是深拷贝，得到的是不可变数组NSArray
* 组合8: NSArray(strong) = NSMultable. 是浅拷贝，得到的是不可变数组NSArray
* 组合9: NSMultable = NSMultable.multableCopy 是深拷贝，得到的是可变数组NSMultable
* 组合10: NSMultable = NSArray.multableCopy 是深拷贝，得到的是可变数组NSMultable

实际上，只有赋值的是不可变的NSMultable类型，接受赋值的也是不可变类型，才有希望最后得到不可变类型，这种情况的例外就是当用copy 修饰的时候