> 最近工作中遇到一个写法，注意它的参数是NSError * __autoreleasing *，对这种修饰符产生了些疑问，在这篇中梳理下这个用法。
```
- (BOOL)performOperationWithError:(NSError * __autoreleasing *)error
{
    // 方法执行发生错误
    *error = [NSError errorWithDomain:@"domain.com" code:1001 userInfo:nil];
    NSLog(@"%@", *error);

    return NO;
}

```
## 1、__autoreleasing的作用

在使用 MRC 时，我们可以对对象调用 autorelease 方法，将对象注册到最近的 autoreleasepool 中，但是到了 ARC，autorelease 方法连同 retain, release 方法，一起变禁止直接调用了。那我们要怎样来使用 autoreleasepool，将对象注册到其中呢？答案就是 __autoreleasing 修饰符。对象赋值给附有 __autoreleasing 修饰符的变量等价于在 MRC 下调用对象的 autorelease 方法，即对象被注册到 autoreleasepool。

赋值对象指针时，所有权修饰符必须一致，也就是说：
```
NSError *error = nil; // 默认修饰符是 __strong
NSError *__strong* pError = &error;

```
但我们例子中函数参数却是__autoreleasing,但并没有报错，实际上是因为编译器帮助了我们，编译器会自动将源码转化成：
```
NSError *error = nil;
NSError __autoreleasing *tmp = error;
BOOL result = [obj performOperationWithError:&tmp];
error = tmp;
```
那为什么还要将函数参数写成是__autoreleasing 而不是strong呢？其实这违背了内存管理的原则，只有作为alloc, new, copy, mutableCopy 开头的方法，能够自己生成并持有，显然这里的error是非自己生成并持有的对象

## 2、为什么用二级指针
我们经常使用的一个api:
```
+ (nullable id)JSONObjectWithData:(NSData *)data options:(NSJSONReadingOptions)opt error:(NSError **)error;
// 这个方法的 error 参数用来在解析失败的时候提供具体错误信息，需要这么来使用它：

NSError *error = nil;
[NSJSONSerialization JSONObjectWithData:data options:kNilOptions error:&error];

// 错误写法： 给JSONObjectWithData 传了一个nil, 在内部创建对象时，不知道应该把它创建在哪个地址上。
NSError *error = nil;
[NSJSONSerialization JSONObjectWithData:data options:kNilOptions error:error];
这么

```
也就是说这里的error 是充当了一个输入输出参数的，如果使用一级指针，你会发现NSError 这个类的公共属性，会发现都是** readonly **的，只能在JSONObjectWithData中创建，不能由外部调用方创建。所以这里正确的做法是：
```
1、在栈上创建了一个指针叫 error，指向的类型是 NSError，并把指针指向的位置初始化为 nil。
2、用 &error 获取这个指针本身在栈上的地址，它是有值的，传给 error 参数的值不是 nil。
3、JSONObjectWithData:options:error: 方法的内部在堆上创建一个 NSError 对象，并把传入的栈上的地址指向这个 NSError 对象。
4、调用方就可以通过 error 变量得到这个 NSError 对象了。
```



