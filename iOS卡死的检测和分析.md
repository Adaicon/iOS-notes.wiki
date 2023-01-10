# APP卡死是什么
## 丢帧、卡顿、卡死
卡顿，就是APP在使用过程中出现了一段时间的阻塞，使得用户在这一段时间内无法进行操作，屏幕上的内容也没有任何变化。按阻塞的时间长短可以分为几个等级：
1、丢帧：动画、滑动列表不流畅，一般卡住十几道几十毫秒
2、卡顿：短时间操作无反应，恢复后能继续使用，几百毫秒到几秒
3、卡死：如果卡住的时间超过一定的时间，会触发系统保护机制，最终被导致进程被强制结束产生崩溃
## watchdog
watchdog（watchdogtimer）是集成电路或者软件中用于检测和恢复计算机故障的一种定时器，当系统长时间异常时，中断系统运行。
ios中的watchdog是：Apple为了保障APP可以快速启动、及时响应用户输入而对APP进行的监控。当APP在某个场景运行阻塞超出一定的时间，watchdog将会终止APP进程，并生成相应的崩溃日志。watchdog崩溃即卡死。这个时间阈值：

watchdog 崩溃日志像这样：





# 卡死的检测
## 卡死检测方案
不同于Android的卡死问题，iOS系统APP发生的卡死崩溃问题并无成熟的解决方案，原因有：
* iOS系统生态封闭，APP没有权限拿到卡死崩溃的日志
* 一般发生卡死用户可能提前直接杀掉进程，这种场景不会产生崩溃日志

因此，现在的卡死监控方案主要是基于卡顿监控，当用户APP页面响应时间超过一定的时间判定为一次卡顿，然后抓去当时现场的调用栈上报分析。
## 卡顿监测原理
### 卡顿的原因
* 死锁：主线程拿到锁 A，需要获得锁 B，而同时某个子线程拿了锁 B，需要锁 A，这样相互等待就死锁了。
* 抢锁：主线程需要访问 DB，而此时某个子线程往 DB 插入大量数据。通常抢锁的体验是偶尔卡一阵子，过会就恢复了。
* 主线程大量 IO：主线程为了方便直接写入大量数据，会导致界面卡顿。
* 主线程大量计算：算法不合理、死循环，导致主线程某个函数占用大量 CPU。
* 大量的 UI 绘制：复杂的 UI、图文混排等，带来大量的 UI 绘制。

针对这些问题，如果我们能够捕获得到卡顿当时应用的主线程堆栈，那么问题就迎刃而解了。有了堆栈，就可以知道主线程在什么函数哪一行代码卡住了，是在等什么锁，还是在进行I/O操作，或者是进行复杂计算。有了堆栈，就可以对问题进行针对性解决。

### 两种方案
卡顿监测通常有两种方案：
* FPS监控：通过一段连续的FPS计算丢帧率来衡量当前页面绘制的质量
* 主线程卡顿监控：通过开辟一个子线程来监控主线程的RunLoop,当两个状态区域之间的耗时大于阈值时，就记为一次卡顿。

这两种方案中，第二种是主流的监测方案，引用：[如何利用 RunLoop 原理去监控卡顿？](https://time.geekbang.org/column/article/89494?utm_campaign=guanwang&utm_source=baidu-ad&utm_medium=ppzq-pc&utm_content=title&utm_term=baidu-ad-ppzq-title)：FPS是每秒显示的帧数，如果按照动画片来说，动画片的 FPS 就是 24，是达不到 60 满帧的。也就是说，对于动画片来说，24 帧时虽然没有 60 帧时流畅，但也已经是连贯的了，所以并不能说 24 帧时就算是卡住了。

不过，即使 使用第二种方案，也存在一些问题如：
* 以什么规则来判断主线程发生的是卡顿
* 监测的子线程要以什么频率检测，如果处理不好，会带来明显的性能损耗
* 堆栈上报的频率、规则，如何在问题跟进和节省流量之间平衡

### 业界解决方案：
1. 微信[Matrix](https://cloud.tencent.com/developer/article/1427933)
2. 美团移动端性能监控方案[Hertz](https://tech.meituan.com/2016/12/19/hertz.html)
3. 微信读书[Bugly](https://github.com/aozhimin/iOS-Monitor-Platform)
4. 字节(https://www.infoq.cn/article/vib28kwpz5mszplfeycp)


## 卡死case分析
### 死循环
这种问题反而是比较常发生的，有自己call自己的，还有互相调对方的。
```
// 自己调自己
    func startPrint(_ i: Int) {
        print("this is \(i), thread is \(Thread.current)")
        startPrint(i + 1)
    }
```
```
// 互相调用
func A() {
   B()
}
func B() {
    A()
}
A()
```
死循环的堆栈特点是：主线程占用高还在持续running，如果没有 IO 或者别的一眼耗时 API，那就往死循环上考虑吧！


### 主线程死锁
**1、同一线程重复获取不可重入锁**
[更多锁](https://github.com/pro648/tips/tree/master/sources)

递归锁（Recursive Lock）也称为可重入互斥锁（reentrant mutex），是互斥锁的一种，同一线程对其多次加锁不会产生死锁。递归锁会使用引用计数机制，以便可以从同一线程多次加锁、解锁，当加锁、解锁次数相等时，锁才可以被其他线程获取。
1. 互斥锁：NSLock(mutex type为PTHREAD_MUTEX_NORMAL 的pthread_mutex_t，不可重入，也有的文章说它不检查死锁是一个意思)
2. 递归锁：NSRecursiveLock（mutex type为PTHREAD_MUTEX_RECURSIVE 的pthread_mutex_t,可重入）
3. 读写锁：pthread_rwlock_t（读操作可并发重入，写操作是互斥的）
4. 信号量锁：dispatch_semaphore（0）（不可重入）
5. @synchronized（objc_sync_enter）：（可重入）

用NSLock举例
```
    func startPrint(_ i: Int) {
        lock.lock()
        print("this is \(i), thread is \(Thread.current)")
        startPrint(i + 1)
        lock.unlock()
    }
    startPrint(0)
// 打印完0就停在startPrint(i + 1) 这一行了，因为startPrint(i + 1)中要重入
```
**2、子线程和主线程共用锁**


**3、优先级反转**


### 主线程I/O密集
主线程进行文件I/O：主线程上出现了FileManager
主线程读写sqlite：主线程出现了FMDB、Sqlite、WCDB



