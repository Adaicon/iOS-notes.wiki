设置根控制器：https://www.cnblogs.com/jianze/p/14249131.html
测试方式：设置一个VC,当popVC的时候看是否会调用它的dealloc方法，如果调用了则没有造成循环引用。
```
    self.t = [TestBlock new];
    1、这是经典的例子，是会循环引用的，self->testBlock->self
    self.t.testBlock = ^{
        self.view.backgroundColor = UIColor.blueColor;
    };
    2、这样会么？只是打印了下self或self.属性？ 答案是会！
    self.t.testBlock = ^{
        NSLog(@"输出：%@", self);
    };

    3、调用方法的统一都不会
    [self exectWork:^{
        [self.view setBackgroundColor:UIColor.blueColor];
    }];

    [self.t exectWork:^{
        [self.view setBackgroundColor:UIColor.blueColor];
    }];
    [self.t exectWork:^{
        NSLog(@"输出：%@",self);
    }];
    [[TestBlock sharedInstance] exectWork:^{
        [self.view setBackgroundColor:UIColor.blueColor];
    }];

```
开始解决循环引用：（普通的就不说了）
```
   1、能解决！
    __weak typeof(self.t) weakSelfT = self.t;
    weakSelfT.testBlock = ^{
        __strong typeof(self.t) strongSelfT = weakSelfT;
        NSLog(@"输出：%@", strongSelfT);
    };

   2、

```
