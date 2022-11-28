当一个Timer 被注册到RunLoop后，RunLoop会在重复的时间点注册好事件，定点触发。线程和RunLoop 之间一一对应，主线程的RunLoop 默认开启，但子线程不是，所以如果想让子线程上的Timer 跑起来，就需要手动运行RunLoop：
```
DispatchQueue.global().async {
   self.timer = Timer(timeInterval: 1, repeats: true, block: { _ in
                print("timer is run at Thread: \(Thread.current)")
   })

   // 如果不设置runloop 这个timer是不会启动的
   RunLoop.current.add(self.timer ?? Timer(), forMode: .common)

   // 注意这句代码就是一个死循环！如果不停止运行循环，不会执行添加到此句之后的任何代码，所以“runLoop end”是不会打印的
   RunLoop.current.run()
   print("runLoop end")

}

```

如何停下timer呢
这是在全局并行队列中起的timer，我在主线程中调用：
```
 timer?.invalidate()
 timer = nil

```
timer 是可以正常停下来的, 但不会打印runLoop end，所以这样runLoop 并没有停下来。另外，据[线程安全](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/Multithreading/ThreadSafetySummary/ThreadSafetySummary.html) NSTimer 是线程安全的
或者就在当前位置停下：
```
var num = 0
DispatchQueue.global().async {
  self.timer = Timer(timeInterval: 1, repeats: true, block: { _ in
      print("timer is run at Thread: \(Thread.current)")
      num += 1
      if num > 9 {
         self.timer?.invalidate()
         self.timer = nil
      }
 })

 RunLoop.current.add(self.timer ?? Timer(), forMode: .common)
 RunLoop.current.run()
 print("runLoop end") // 当定时器结束后，会被打印出来。RunLoop 启动前内部必须要有至少一个 Timer/Observer/Source，一个都没有的话就停了

```
事实证明，自定义并行队列的表现是一致的。

如果换成是在自定义的串行队列中执行呢？
```
private let queue = DispatchQueue(label: "com.test")
    @objc func startTimer() {
        var num = 0
        queue.async {
            self.timer = Timer(timeInterval: 1, repeats: true, block: { _ in
                print("timer is run at Thread: \(Thread.current)")
                num += 1
                if num > 9 {
                    self.timer?.invalidate()
                    self.timer = nil
                }
            })

            RunLoop.current.add(self.timer ?? Timer(), forMode: .common)
            RunLoop.current.run()
            print("runLoop end") // 不会打印出来的
        }
    }

    @objc func endTimer() {
        timer?.invalidate()
        timer = nil
    }


```

