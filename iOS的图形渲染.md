本文主要解决问题：APP中一个视图或一个像素点从添加到完成渲染，iOS系统都做了些什么？

UIKit是常用的视图框架，显示、动画都通过Core Animation

iOS渲染视图的核心是Core Animation,渲染层次依次为：图层树->呈现树->渲染树
Core Animation在RunLoop中注册了一个observer,监听beforeWaiting和Exit事件，当一个触摸事件到来，RunLoop被唤醒，APP中的代码会执行一些操作，如创建和调整视图层级，设置UIView的frame，修改CALayer的透明度、为视图添加一个动画。这些操作最终都会被CALayer捕获，并通过CATransaction提交到一个中间状态去。当上面所有操作结束后，RunLoop即将进入休眠（或退出）时，关注该事件的Observer都会得到通知，这时Core Animation注册的那个Observer就会在回调中，把所有状态合并提交到GPU去显示，如果此处有动画，Core Animation会通过DisplayLink等机制多次触发相关流程。

```
SetupThisRunLoopRunTimeoutTimer(); // by GCD timer
//通知即将进入runloop__CFRUNLLOP_IS_CALLING_OUT_TO_AN_OBSERVER_CALLBACK_FUNCTION__(KCFRunLoopEntry);
do {
     __CFRunLoopDoObservers(kCFRunLoopBeforeTimers);
     __CFRunLoopDoObservers(kCFRunLoopBeforeSources);

     __CFRunLoopDoBlocks();  //一个循环中会调用两次，确保非延迟的NSObject PerformSelector调用和非延迟的dispatch_after调用在当前runloop执行。还有回调block
     __CFRunLoopDoSource0(); //例如UIKit处理的UIEvent事件

     CheckIfExistMessagesInMainDispatchQueue(); //检查GCD dispatch main queue

     __CFRunLoopDoObservers(kCFRunLoopBeforeWaiting); //即将进入休眠，会重绘一次界面
     var wakeUpPort = SleepAndWaitForWakingUpPorts();
     // mach_msg_trap，陷入内核等待匹配的内核mach_msg事件
     // Zzz...
     // Received mach_msg, wake up
     __CFRunLoopDoObservers(kCFRunLoopAfterWaiting);
     // Handle msgs
     if (wakeUpPort == timerPort) {
          __CFRunLoopDoTimers();
     } else if (wakeUpPort == mainDispatchQueuePort) {
          //GCD当调用dispatch_async(dispatch_get_main_queue(),block)时，libDispatch会向主线程的runloop发送mach_msg消息唤醒runloop，并在这里执行。这里仅限于执行dispatch到主线程的任务，dispatch到其他线程的仍然是libDispatch来处理。
          __CFRUNLOOP_IS_SERVICING_THE_MAIN_DISPATCH_QUEUE__()
     } else {
          __CFRunLoopDoSource1();  //CADisplayLink是source1的mach_msg触发？
     }
     __CFRunLoopDoBlocks();
} while (!stop && !timeout);

//通知observers，即将退出runloop
__CFRUNLOOP_IS_CALLING_OUT_TO_AN_OBERVER_CALLBACK_FUNCTION__(CFRunLoopExit); 
```

Core Animation底层依赖Core Craphics做CPU渲染，OpenGL ES做GPU渲染。
CPU计算好显示内容提交到GPU,GPU渲染完成后将渲染结果放入帧缓冲区，随后视频控制器会按照VSync信号，逐行读取帧缓存区的数据，经过数模转换传递给显示器显示。
CPU资源消耗：

1、对象创建：分配内存、读取文件
使用轻量的CALayer代替UIView、对象尽量复用。

2、对象调整：View属性修改、视图层次调整、添加和移除视图

3、对象销毁

4、布局计算、自动布局

5、文本计算、文本渲染

6、图片解码

7、图片绘制


GPU资源消耗：

1、纹理的渲染

2、视图的混合

3、图形的生成

