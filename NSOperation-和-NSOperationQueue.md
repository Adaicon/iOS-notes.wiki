一、NSOperation：表示与单个任务相关的代码和数据封装的抽象类
* 1、NSOperation只是一个**接口定义**，需要用子类来实现它才能使用。如果不想自定义子类，也可以使用官方的NSInvocationOperation和NSBlockOperation
* 2、一个NSOperation对象是一个**single-shot对象**，也就是说它只能执行一次它的任务
* 3、如果你不搭配NSOperatonQueue就直接执行NSOperation任务虽然是可行的，但是会有一些额外的负担，比如当你start一个不在ready状态下的operation会触发异常。另外直接调用start的话，任务会在当前线程中执行，不会on secondary threads
* 4、操作的依赖：可以用addDependency：方法为一个NSOperation对象增加依赖，默认情况下，具有依赖关系的操作对象在其所有依赖操作对象都已完成执行之前不会被视为就绪。然而，一旦最后一个依赖操作完成，操作对象就准备就绪并能够执行；还可以用removeDependency:方法移除依赖。依赖项是成功完成还是被取消失败后，是否应该继续执行后面的操作由开发者决定，取消操作同样被标记为已完成。
* 5、符合KVO特性：NSOperation
* 6、多核（多线程）注意事项：


1、它是苹果基于GCD封装的一个面向对象的多线程管理方案。
2、
3、NSOperation可以同步或异步调用，对NSInvocationOperation或NSBlockOperation直接调用start, 则只会在当前线程同步执行。
4、如果要利用NSOperation进行多线程任务管理，需要配合NSOperationQueue