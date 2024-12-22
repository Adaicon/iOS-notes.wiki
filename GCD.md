# Grand Central Dispatch（GCD）
## 基础使用
GCD的应用主要理解两种队列和两种任务提交方式，下面是一个形象的比喻

应用提供了两种任务队列：串行队列和并发队列，向队列末尾加入新的任务，每次执行任务则是从队首取。两种执行方式：同步和异步。由此排列组合。如果将任务比做箱子，队列可以比做传送箱子的传送带通道，线程可以比做是包装箱子的工人。串行队列是所有的箱子都只在一个传送带上传输；而并行队列则是箱子通过多个传送带在传送。同步是只有一个工人在包装，异步就是多个工人同时在包装箱子。

```
* 串行队列：按任务添加顺序一个个执行
* 并行队列：可以同时执行多个任务，执行顺序不一定和添加顺序一致
* 同步：会阻塞当前线程，直到提交的任务在队列中执行完成。在主队列中同步提交任务可能会导致死锁，而在自定义队列中一般不会
* 异步：不会阻塞当前线程，将任务添加到队列后，当前线程可以继续执行其他任务，而提交的任务会在队列合适的时候执行
```

看下面几个例子可更快理解

串行队列中比较特殊的一个就是主队列，提交到主队列的任务要在主线程执行。

    NSLog(@"1");
    dispatch_sync(dispatch_get_global_queue(0, 0), ^{
        NSLog(@"2");
        dispatch_sync(dispatch_get_global_queue(0, 0), ^{
            NSLog(@"3");
        });
        NSLog(@"5");
    });
    NSLog(@"4");
原文链接：https://blog.csdn.net/a690993211/article/details/113988374

打印顺序：12354   因为是同步执行，也就是只有一个工人，只能等任务执行结束后才能执行后面的任务。

```
NSLog(@"1");
dispatch_async(dispatch_get_global_queue(0, 0), ^{
    NSLog(@"2");
    dispatch_async(dispatch_get_global_queue(0, 0), ^{
        NSLog(@"3");
    });
    NSLog(@"5");
});
NSLog(@"4");
```

打印顺序：14253    异步执行的任务加到队列末尾后就继续执行后边的任务了，所以是4先打印再执行异步block 中的任务。
```
    dispatch_queue_t queue = dispatch_get_global_queue(0, 0);
    NSLog(@"1");
    dispatch_sync(dispatch_get_main_queue, ^{
        NSLog(@"2");
        dispatch_sync(dispatch_get_main_queue(), ^{
            NSLog(@"3");
        });
        NSLog(@"5");
    });
    NSLog(@"4");
```

死锁，原因是主队列是和主线程关联的，假设当前主线程正在执行一段代码，在这段代码中，又向主队列中同步添加一个任务。同步添加任务的操作会阻塞当前线程（也就是主线程），直到这个新添加的任务执行完成。但是这个新任务又要等待主线程空闲才能执行，因为主队列的任务是在主线程中执行的。这样就造成了主线程等待新任务执行，新任务等待主线程空闲的相互等待的死锁局面。   
但是放到非主队列的串行队列就不会死锁。因为同步提交到自定义串行队列的任务阻塞的是提交的线程，而这个线程可以等待串行队列对应的线程执行完前面的任务再执行它的任务，没有相互等待的步骤。

## GCD的高级api：
### 1、dispatch_barrier_sync & dispatch_barrier_async
Barrier翻译为栅栏，所谓栅栏可以说是挡板，比如任务A、B、C并发执行的时候，如果需要AB先并发执行完，再执行C, 就用栅栏把AB和C 遮挡住。
注意：它起作用的条件是这些任务在同一个对列中
```
- (void)barrier {
    dispatch_queue_t queue = dispatch_queue_create("QueueName", DISPATCH_QUEUE_CONCURRENT);
    dispatch_async(queue, ^{
        for (int i=0; i<10; i++) {
            NSLog(@"---%d", i);
        }
    });
    dispatch_async(queue, ^{
        for (int i=0; i<10; i++) {
            NSLog(@"===%d", i);
        }
    });
    dispatch_barrier_async(queue, ^{
        for (int i=0; i<5; i++) {
            NSLog(@"Barrier:%d", i);
        }
    });
    dispatch_async(queue, ^{
        NSLog(@"End of line");
    });
}
```
 输出：

![](https://github.com/Adaicon/iOS-notes/blob/d06bd4079fb521d0cca860a8619a0da598f6efb7/e0697e4b-91e9-48aa-92e2-59dbc51dba0a.png)

项目中的应用：处理缓存操作时，写缓存都是dispatch_async 到一个自定义的串行队列中，而清除缓存时是使用dispatch_barrier_async 将删除缓存数据放到该串行队列中，这样保证所有的写操作都写完后再清除，这样就不会发生执行完删除缓存后还会再写。
https://juejin.cn/post/6844903647315230733

注意：dispatch_barrier_async 只能针对一个队列中的任务做barrier，而且这个队列应该是自己通过dispatch_queue_create函数创建的。如果你传的是全局并发队列，这个函数等同于dispatch_async。

```
  dispatch_queue_t cQueue = dispatch_get_main_queue();//dispatch_queue_create("chuanqing", DISPATCH_QUEUE_SERIAL);
  dispatch_async(cQueue, ^{
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(2 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
      NSLog(@"djq--------task1");
    });
  });
  dispatch_async(cQueue, ^{
    for(int i=0; i<10; i++) {
      NSLog(@"djq====%d",i);
    }
  });
  dispatch_barrier_async(cQueue, ^{
    for (int i = 0; i<3; i++) {
      NSLog(@"djq--barrier--%d",i);
    }
  });
  dispatch_async(cQueue, ^{
    NSLog(@"djqvev");
  });
```

这个时候task1 不会被拦在barrier 后执行的。
```
dispatch_after
  dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(0.2 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{

  });
```
### dispatch_group 队列组

**dispatch_group_create // create a dispatch group**
```
dispatch_group_t dispatch_group_create(void); 
eg: dispatch_group_t group = dispatch_group_create();
```

**dispatch_group_async // add work to the group**
```
void dispatch_group_async(dispatch_group_t group, dispatch_queue_t queue, dispatch_block_t block);
eg: 
dispatch_group_async(group, dispatch_get_main_queue(), ^{
        for (NSInteger i = 0; i < 2; i++) {
            NSLog(@"group-02 - %@", [NSThread currentThread]);
        }
 });
dispatch_group_t的group直到block运行完才会被系统释放。
```
**dispatch_group_notify // add a completion handler**
```
void dispatch_group_notify(dispatch_group_t group, dispatch_queue_t queue, dispatch_block_t block);
```
**dispatch_group_wait // wait for task to finish executing**
```
intptr_t dispatch_group_wait(dispatch_group_t group, dispatch_time_t timeout);
```
**// update the group manually**

**dispatch_group_enter **

**dispatch_group_leave**


### dispatch_after


### dispatch_once

### dispatch_apply

### dispatch_semaphore
可以控制并发数量，创建的时候可以设置最大允许的并发线程数量
dispatch_semaphore_t  semaphore = dispatch_semephore_create(value);
这个value 不可以小于0 ，否则semaphore将被赋值为null
dispatch_semaphore_wait(semaphore, dispatch_time_t timeout);  （P操作）
dispatch_semaphore_signal(semaphore);  (V操作)
信号量是PV 操作的载体，P操作尝试将value 减去1，如果减去1后不小于0就返回0，表示成功。否则就会将线程阻塞，或者到了超时时间返回非0表示失败。V 操作尝试将value 加1，其实按对称的思路，看加1后会不会超value 的初始值就好了，不过好多博客都说的是看有没有阻塞的线程，有的话就把它释放了，或者说唤醒了，它就可以执行被保护的代码了，V操作返回非0，表示失败。如果没有阻塞的线程的话，就是返回0，表示它成功了。
看项目中的应用，一个很普遍的用法是把它改造成了一个互斥锁。
```
属性  ：dispatch_semaphore_t lock  = dispatch_semaphore_create(1);
#define   Lock  dispatch_semaphore_wait(self.lock, forever);
#define  UnLock dispatch_semaphore_signal(self.lock);
dispatch_group_create
dispatch_group_t group = dispatch_group_create();
dispatch_group_enter(group);
Doing tasks contains  dispatch_sync or  dispatch_async;
dispatch_group_leave(group);// 可以拦住异步任务
disoatch_group_notify(group,queue,block);
```
如果任务不包含dispatch_sync or dispatch_async  则可以直接使用dispatch_group_async();
dispatch_group 提供不局限于一个队列的barrier 

搜罗了一些常问的问题：
1，明白这些线程安全的方法，包括互斥锁，自旋锁，无锁编程的适用的业务场景是什么？从OS和硬件角度说说原理是怎么样的？开销在哪里？
2、能在现场借助cas操作，风险指针实现无锁的数据结构，比如无锁栈，无锁环形队列。无锁排序链表
3. 了解常用的多线程设计范式，比如读写锁（Reader/Writer Lock，非常经典的范式，有偏向读和写的不同变形，至少被要求写过3次），生产消费范式（写过2次），一些常用容器的实现，比如BlockingQueue（写过3次）或者concurrentHashmap（写过2次）。如果是主Java的话可以看看JDK的实现。熟悉一下一些算不上多线程设计模式的小技巧，比如传递只读对象可以避免加锁，或者Copy传递以防外部修改之类的（讨论环节被问过）。另外值得特别一提的一个小细节是，Singleton的线程安全是个很有意思而且容易出错的话题，值得一看（只被问过一次，不过我答挂了，所以印象及其深）。还有可能会问的是一些有趣的小场景让你实现一些功能需要线程安全，无法特别准备，但是你能了解上面说的这些范式，不傻的话大多数都能想出来。
