一、NSOperation：表示与单个任务相关的代码和数据封装的抽象类

[引用：NSOperation的进阶使用和简单探讨](https://juejin.cn/post/6844903721097248782)

* 1、NSOperation只是一个**接口定义**，需要用子类来实现它才能使用。如果不想自定义子类，也可以使用官方的NSInvocationOperation和NSBlockOperation
* 2、一个NSOperation对象是一个**single-shot对象**，也就是说它只能执行一次它的任务
* 3、如果你不搭配NSOperatonQueue就直接执行NSOperation任务虽然是可行的，但是会有一些额外的负担，比如当你start一个不在ready状态下的operation会触发异常。
* 4、**操作的依赖**：可以用addDependency：方法为一个NSOperation对象增加依赖，默认情况下，具有依赖关系的操作对象在其所有依赖操作对象都已完成执行之前不会被视为就绪。然而，一旦最后一个依赖操作完成，操作对象就准备就绪并能够执行；还可以用removeDependency:方法移除依赖。依赖项是成功完成还是被取消失败后，是否应该继续执行后面的操作由开发者决定，取消操作同样被标记为已完成。
* 5、**符合KVO特性**：NSOperation的多个属性符合KVC和KVO:
```
isCancelled- 只读

isAsynchronous- 只读

isExecuting- 只读

isFinished- 只读

isReady- 只读

dependencies- 只读

queuePriority- 可读可写

completionBlock- 可读可写
```
* 6、多核（多线程）注意事项：
NSOperation本身是多线程安全的，无需创建额外的锁来同步对象的访问。但是当你子类化NSOperation时，必须保证任何被override的方法仍然可以安全地从多个线程调用。

* 7、同步和异步
如果你计划手动执行一个操作对象，而不是将它添加到队列中，你可以设计你的操作来执行在同步或异步方式。默认情况下，操作对象是同步的。在同步操作中，操作对象不会创建单独的线程来运行其任务。

* 8、取消任务
你可以调用cancel方法取消操作对象本身，或调用NSOperationQueue 的cancelAllOperations方法取消一个任务。取消任务不会立即强制停止它正在做的事情，如果你在一个任务调用start之前取消了，则会exit start并不会start找个任务。在macOS10.6及以上，如果你取消了一个在operation queue里的任务，这个任务还有没完成的依赖任务，那这些依赖都会被忽略，允许操作start的调用，以便在不调用main的情况下从队列中删除。

使用：

