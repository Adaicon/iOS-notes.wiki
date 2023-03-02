# 概念：
- 1、进程/线程
一个任务就是一个进程，一个浏览器是一个任务，开一个word也是一个任务。每个任务中又可以同时执行多个子任务，比如word 可以一边打字，一边检查拼写错误，每个子任务就是一个线程。所以一个进程可以包括多个线程，且至少包括一个线程。多进程的优点是一个进程崩溃不会影响其他进程，但一个线程崩溃，则整个进程都不能运行；多线程的优点是开销小，通信灵活，只需修改同一个变量就可以达到。
- 2、串行/并发/并行
串行就是一个CPU一个任务执行完再执行下一个任务；并发是一个CPU多个任务同时执行；并行是多个CPU同时执行多个任务。
- 3、同步/异步
同步是必须等任务执行完才会继续进行下一步，异步是无需等待任务执行完，而是让任务执行完主动汇报。
- 4、阻塞/非阻塞
阻塞任务是不执行成功就不会回调，非阻塞任务是无论是否成功都会回调。
* 随意六连问：
并发系统一定是多线程的么？
异步系统一定是多线程的么？
使用多线程的系统一定是并发系统么？
使用多线程的系统一定是异步系统么？
并发系统一定存在并行么？
使用多线程一定存在并行么？

# iOS 实现一个多线程的例子 （线程管理）
NSThread
``` 
  NSThread *first = [[NSThread alloc] initWithTarget:self selector:@selector(run) object:nil];
  [first setName:@"thread-1"];
  [first start];
  if ([[NSThread currentThread].name isEqualToString:@"thread-1"]) {
      [NSThread sleepForTimeInterval:0.1];
  }
  [NSThread exit];
```
  
# 保护线程安全
如果多个线程访问同一资源，不论如何进行线程交替执行，不需要我们去做任何同步的操作，都能得到我们设想的结果，才是线程安全的。
竞争和原子操作、同步和锁、可重入、过度优化
1、互斥锁
线程要使用公共资源，必须先获取锁。通过对资源进行加锁、解锁，可以同一时间保证只有一个线程在操作资源。这种方式可能会造成死锁：1、两次调用加锁，自己等自己 2、常见的互相等待
pthread_mutex    NSLock 是对pthread_mutex 的面向对象的封装
2、信号量机制
dispatch_semaphore
如果互斥锁是BOOL 型，那信号量就是Unsigned int 型，允许多个线程共同执行。如果是二元的信号量，就和互斥锁的功能一样了。
3、条件变量
NSCondition
条件变量总是习惯和一个互斥锁配合使用，用在这样的场景中：不满足条件时阻塞线程，直到某一刻满足了条件，发送信号唤醒阻塞的线程。
4、@synchonized   一种递归锁 
递归锁也就是可重入锁，同一个线程可以重复获取递归锁，不会死锁; 同一个线程重复获取非递归锁，则会产生死锁。递归锁内部维护Lock次数，来实现可重入。只有当次数为0时，才是真正的加锁或解锁。
5、自旋锁
OSSpinLock (已经废弃)线程反复检查锁变量是否可用。它的问题在于优先级反转。iOS10以上已经废弃了。

iOS 中多线程的使用

![](https://github.com/Adaicon/iOS-notes/blob/99e0e9a588b8ba00616baa5101e6e57c973625e4/1abc466d-a27a-4879-886f-bd717c9c92a9.png)

GCD和NSOperation的一些对比：

![](https://github.com/Adaicon/iOS-notes/blob/develop/GCDvsNSOperationQueue.png)