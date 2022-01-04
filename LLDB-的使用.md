### 1、是什么

LLDB is the default debugger in Xcode on macOS and supports debugging C, Objective-C and C++ on the desktop and iOS devices and simulator.
                                                                                                                     —— https://lldb.llvm.org/
### 2、怎么用

添加一个断点，当程序运行到这个断点的时候会停止运行，并且控制台打开，我们就可以和调试器交互，你可以输入一些这样的命令：
help
如果你是第一次使用LLDB 命令，可以试试输入“help”, 它会列举出所有的命令，如果你想进一步了解某个命令怎么使用，可以输入 help <command> 来查看。
查看命令的语法（Syntax）一般有这样的形式：
```
<command> [<subcommand> [<subcommand>...]] <action> [-options [option-value]] [argument [argument...]]
```
<command> 和 <subcommand> ：表示命令和子命令

[ ] : 表示可选 

<action>: 表示执行命令的操作

options : 表示命令的选项

argument : 表示命令的参数 

举个例子：
```
breakpoint set -n viewDidLoad
<command> <action> [-options] [argument]

# 1. command：breakpoint表示断点命令
# 2. action：set表示设置断点
# 3. option： -n表示根据方法name设置断点
# 4. argument：viewDidLoad表示方法名为viewDidLoad
```
另外，LLDB 支持不带选项，但这样会把命令后的所有都当作参数传递，如果要使用选项的话，需要在命令后面加-- 区分命令选项和参数。

```
(lldb) expression -o -- self 
```
LLDB是头部匹配方式，所以只要不混淆（不提示歧义），可以随意简称某个命令。

```
expression -o -- self 与 expr -o -- self 
breakpoint set -n main 与 br s -n main 

command alias b breakpoint
```



LLDB
## 1、是什么
LLDB is the default debugger in Xcode on macOS and supports debugging C, Objective-C and C++ on the desktop and iOS devices and simulator.
                                                                                                                     —— https://lldb.llvm.org/

LLDB 是在GDB 上进行了扩展，继承了GDB的很多好用的命令。
## 2、怎么用
添加一个断点，当程序运行到这个断点的时候会停止运行，并且控制台打开，我们就可以和调试器交互，你可以输入一些这样的命令：
help
如果你是第一次使用LLDB 命令，可以试试输入“help”, 它会列举出所有的命令，如果你想进一步了解某个命令怎么使用，可以输入 help <command> 来查看。
查看命令的语法（Syntax）一般有这样的形式：
<command> [<subcommand> [<subcommand>...]] [-options [option-value]] [argument [argument...]]

<command> 和 <subcommand> ：表示命令和子命令
[ ] : 表示可选 
options : 表示命令的选项
argument : 表示命令的参数 
举个例子：
breakpoint set -n viewDidLoad
<command> < subcommand > [-options] [argument]

# 1. command：breakpoint表示断点命令
# 2. subcommand:set 表示设置断点
# 3. option： -n表示根据方法name设置断点
# 4. argument：viewDidLoad表示方法名为viewDidLoad

另外，LLDB 支持不带选项，但这样会把命令后的所有都当作参数传递，如果要使用选项的话，需要在命令后面加-- 区分命令选项和参数。
(lldb) expression -o -- self 

LLDB是头部匹配方式，所以只要不混淆（不提示歧义），可以随意简称某个命令。
expression -o -- self 与 expr -o -- self 
breakpoint set -n main 与 br s -n main 

command alias b breakpoint

自定义命令
LLDB有一个启动时加载的文件 ./lldbinit(在用户目录中的隐藏文件) ，每次启动都会加载，可以在这个文件里写入一些初始化工作。比如我们的BDChisel 就是在这个文件中引入的。facebook 的chisel简单介绍
Xcode中演示：
1、help 命令，阅读帮助手册
2、展示./lldbinit 文件
- 打印
expression
简写为：expr、e
Evaluate an expression on the current thread. Displays any returned value with LLDB's default formatting.
执行一个表达式：(用来改变一个值)

expression ((UIButton *)button).layer.backgroundColor=UIColor.redColor.CGColor
expression -- (void)[CATransaction flush]

e ((UIButton *)button).frame=CGRectMake(0, 0, 200, 100)

e (void)[$myView setBackgroundColor:[UIColor blueColor]]

返回默认格式的结果：
(lldb)e self
(ViewController *) $0 = 0x00007ff8fa009310

结果中有个 $0。实际上你可以使用它来指向这个结果。试试 print $0。任何以美元符开头的东西都是存在于 LLDB 的命名空间的，它们是为了帮助你进行调试而存在的
声明变量：
就如C语言中可以用int a = 0来声明一个变量一样，我们也可以在LLDB 中做同样的事。不过为了能使用声明的变量，变量必须以$开头 

e int $temp = count
(lldb) e int $a = 2
(lldb) p $a * 19
38
(lldb) e NSArray *$array = @[ @"Saturday", @"Sunday", @"Monday" ]
(lldb) p [$array count]
2

p、po、call
expression -i +17
上面这个命令是有歧义的，你不知道是要把 -i 当成命令选项还是-i 变量。解决的方法是用-- 来间隔
e -i -- +17 
e -- -i +17

p:而print 命令就是e -- 的缩写，print 命令又可以简写为p
另外，对于简单类型，p 命令还可以指定不同的打印格式，更多格式见这里
p/x $0 // 十六进制
p/o $0 // 八进制

po 命令则是expression -O -- 的缩写，
-O ( --object-description )
Display using a language-specific description API, if possible.

它是根据当前语言环境，调用 description API 返回的结果进行打印操作。（在 OC 中我们可以通过重写 +/-description 函数便可得到自定义的打印结果。
三种方式打印字符串的结果：

需要注意的是expression 命令只能打印当前线程的变量
call   同expression --
display
查看表达式的值，使用display 命令设置一个表达式后，它将在每次单步后，紧接着输出被设置的表达式的的值。
- display 表达式  (会给这个表达式分配一个序号用于undisplay)
- undisplay 序号
- 内存操作
memory read （在Xcode 中演示）
格式：memory read [起始地址 结束地址]/寄存器 -outfile 输出路径
(lldb）memory read $rax // 读rax寄存器内容
(lldb) memory read 0x35f1c 0x35f46 -outfile /Users/bytedance/test.txt // 将内存区域保存到文件
注意：默认情况下，memory read 只能读取 1024字节数据，解决办法就是加个 -force
(lldb) memory read 0x1000 0x3000 -outfile /Users/bytedance/test.txt -force
// 二进制输出到文件
(lldb) memory read 0x1000 0x3000 -outfile /Users/bytedance/test.txt --binary -force

     memory write
     格式：memory write 寄存器/地址 数据

x/nfu <addr>
继承自GDB 的 x 命令，要比前面两个命令好用 GDB Command Reference - x command
格式：x/nfu <addr>
  - n表示要展示几个内存单元
  - f表示以什么格式展示内存单元
具体见：

  - u表示一个地址单元的长度
具体见：
          

  - <addr> 可以是内存地址也可以是变量名
比如我们看一个数组的内存：
x/7xg  array  表示查看array 数组以8字节为一个单位的7个单元的内容，并以十六进制形式展示

 我们在讨论内存对齐问题的时候，可以用这个命令来观察对齐的方式，比如：

@interface EDGPerson : NSObject

@property (nonatomic, copy) NSString *name; // 8
@property (nonatomic, copy) NSString *nickName;
@property (nonatomic, assign) int age; // 4
@property (nonatomic, assign) long height;//8

@property (nonatomic) BOOL role;//1
@property (nonatomic) BOOL firstCharacter;//1

@end


  self.person = [EDGPerson new];
  self.person.age = 18;
  self.person.name = @"LiJie";
  self.person.nickName = @"jiejie";
  self.person.firstCharacter = NO;
  self.person.height = 60;
  self.person.role = YES;
  
  NSLog(@"p对象类型占用的内存大小：%lu",sizeof(self.person)); // 
  NSLog(@"p对象实际占用的内存大小：%lu",class_getInstanceSize([self.person class])); // 
  NSLog(@"p对象实际分配的内存大小：%lu",malloc_size((__bridge const void*)(self.person))); //

收起

- 寄存器操作
Commands to access registers for the current thread and stack frame.
Syntax: register [read|write] ...
   read -- Dump the contents of one or more register values from the
        current frame. If no register is specified, dumps them all.
   write -- Modify a single register value.
register read
(lldb) register read/格式
这个命令可以查看当前的各个寄存器的值
register write
register write 寄存器名称 数值
- 通用寄存器
r0 - r30是31个通用寄存器。每个寄存器可以存取一个64位大小的数。 当使用x0 - x30访问时，它就是一个64位的数。当使用w0 - w30访问时，访问的是这些寄存器的低32位。 r29又称FP寄存器(frame point)，主要用来保存栈帧（栈底）指针。 r30又称LR寄存器(link register)，主要用来保存函数返回地址。
- SP：stack pointer，栈顶指针；
- PC：用来记录当前执行的指令地址；
- CPSR：状态寄存器。
- 线程操作
thread backtrace: 将线程的堆栈打印出来，也可以直接用bt 代替（在Xcode中展示对应的可视化）
     thread list ：打印线程列表
     thread return x： Debug 阶段，有时候我们因为某些原因，不想让代码执行某个方法，或者想直接返    回一个想要的值，这个时候 可以使用 thread return ：（在Xcode 中演示）

    thread info:  输出当前线程信息   
    thread select : 选择某个线程   thread select 1
    帧 frame: frame和左边红框里的堆栈是一致的。平时我们看到的左边的堆栈就是frame。

   frame variable : 可以打印出当前frame的所有变量 （在Xcode中展示对应的可视化）
    frame variable <变量> ：打印指定变量，但不可以是表达式。不过它可以支持一些简单的操作符，比如 &、*、->、[]
   frame select  : 选择某个frame
- 断点
     1、breakpoint
     除了手动添加一个断点，而可以通过breakpoint 命令来添加

- 创建断点  breakpoint set 
(lldb) breakpoint set -F "-[NSArray objectAtIndex:]"     //类似于符号断点
(lldb) breakpoint set --file foo.c --line 12
(lldb) breakpoint set -f foo.c -l 12

符号断点的使用：可以针对某一个方法(函数)设置断点并暂停执行
在断点中选择Add Symbolic Breakpoint，在Symbol 中输入要设置断点的方法
比如：-[UIView setBackgroundColor:] 
-[ViewController symbolicBreakpoint]（ViewController 是类名）
NameClass.NameMethod
- 设置断点条件(condition)：
填入条件，例如：(BOOL)[item isEqualToString:@“test”]前面的（BOOL）是必须的。否则console会提示类型不符号，导致条件不能生效。意思是item（NSString）是test时停下。
同样可以写一下判断的方法比如用来确定类类型的isKindOfClass:，确定对象在继承体系中的位置的isMemberOfClass:，判断一个对象是否能接收某个特定消息的respondsToSelector:，判断一个对象是否遵循某个协议的conformsToProtocol:，以及提供方法实现地址的methodForSelector:。
其他判断是否相等的：
  - (int) strcmp("SomeClass", (const char *)class_getName((id)[(id) $arg1 class])) == 0
  - someClass != NULL

- 断点行为（Action）
Debugger Command    可以是lldb 的命令
Log Message  可以打印一些信息
Shell Command   可以输入些shell 命令
Sound 可以输出语音
Combine Actions  不仅一个action
- 运行环境操作
run : 开始运行，在断点处停止
next/n ：下一步
step/s : 步入
finish：步出
continue/c ：继续执行到下一个断点停, 后面没有断点的话就跑完了
process : 与当前平台上的进程进行交互的命令。
Process launch : run

2、Watchpoint: 相比于breakpoint对方法生效的断点，这个是一个对地址生效的断点
通常用于当我们想知道某个属性什么时候被篡改了，就可以用watchpoint 观察这个属性的地址，如果地址里的内容改变了，就让程序中断。
（在Xcode中演示）
 watchpoint set variable self->_string // 创建一个watchpoint

watchpoint set variable传入的是变量名。需要注意的是，这里不接受方法，所以不能使用watchpoint set variable self.string，因为self.string调用的是string的getter方法
直接观察某个地址：
(lldb) p &_model 
(lldb) watchpoint set expression 0x00007fe0dbf23280 

在Xcode中演示应用case:
1、当一个UI 的修改散落在不同的文件中，肉眼比较难搜索到在什么地方什么时候修改，尤其是被hook 的时候更是难发现。比如在我们的项目中把setImage:  hook 后给image 加上了border，怎么用断点命令定位到这处修改呢？是用breakpoint还是watchpoint ? https://stackoverflow.com/questions/13976219/how-do-i-set-an-lldb-watchpoint-on-a-property-of-self-view
收起

或者用命令输入也可：
breakpoint set -F "-[CALayer setBorderWidth:]" -c "$arg1 == 0x600000035420"
这里的arg1 是什么见：
x86-64 函数调用过程中寄存器的使用 
在ObjC方法中，第一个参数始终是self
另外，arg1是一个临时的寄存器“引用”，也就是说在不同的平台上可能是其他的名字，参考：https://stackoverflow.com/questions/30470217/symbolic-breakpoint-for-when-dispatch-async-is-called-with-a-specific-queue/30497387#30497387

-  image命令
Commands for accessing information for one or more target modules.
'image' is an abbreviation for 'target modules'

      image list: 可以看到app的可执行文件以及依赖共享库，也可以看到相关库的内存地址
      image loopup -a: 可以用来查找可执行文件或共享库的原始地址，当程序崩溃的时候，可以使用这条   命令来查找崩溃所在的具体位置
     image lookup -a 0x00007fff20421af6     
     image lookup --type NSString：根据名称查找对应（NSString）类型的信息。

附录几个快捷键

总结一些日常开发比较好用的功能：
1、解决iOS 调一次UI跑一次代码的部分痛点 (这两个在Xcode中演示)
动态调试UI:https://medium.com/ios-os-x-development/dynamically-modify-ui-via-lldb-expression-1b354254e1dd
这个开发场景中应该会经常用，比如通过改变颜色可以确定你的透明控件是不是加上去了
(lldb) e id $btn = (id)0x7fc75f7137e0
(lldb) e (void)[$btn setBackgroundColor:[UIColor redColor]]
(lldb) caflush
e (void)[$btn setFrame:CGRectMake(0,0,100,100)]

获取控件的action target:

po [button allTargets]
po id $target=(UIControl *)0x7f7f24e0a7e0
po NSUInteger $event = (NSUInteger)[button allControlEvents]
po [button actionsForTarget:$target forControlEvent:$event]

2、监听功能
正如上面介绍的breakpoint 和 watchpoint 两个命令，可以分别监控方法的调用和某个地址内容的变化，学习符号断点的使用
3、定位crash
全局异常捕获
三方脚本的使用： chiles
3、拓展（可选部分）
调试器正可白盒调试（可以拿到源码，在IDE中舒舒服服地调），反可黑盒调试（拿不到源码，只能通过唯一能看到的反汇编代码来进行逆向分析）
一个好的调试器需要：
- 读写寄存器：一个调试器必须能够很方便的获取和修改这些寄存器的内容。每一个操作系统都提供 了一个接口让调试器和 CPU 交互，以便能够获取和修改这些值。
- 中断程序：对于调试器来说，最重要的功能就是可以在指定地址处设置中断，以使得我们可以更好的控制进程的行为，根据需求快速定位进程代码中的主要功能点。
- 强大的扩展性：常常通过脚本或者别的方式对调试器进行进一步的开发利 用，比如安装钩子函数，以及其他的专门为 Hacker 和逆向工程师专门定制的各种功能。

话题深入：二进制调试方案
随着业务的庞大，越来越多的业务开始接入 Bus 平台 的二进制服务，二进制服务除了能进行编译加速外，同时也带来了很多“麻烦”，比如无法查看源码、调试困难等问题。
cocoapods-imy-bin （美团方案）
cocoapods-BDTransform 
ls -> ls2


参考文档：
官方文档：https://lldb.llvm.org/use/tutorial.html
两篇翻译文档：
WWDC 2018：效率提升爆表的 Xcode 和 LLDB 调试技巧
ObjC 中国 - 与调试器共舞 - LLDB 的华尔兹
其他参考：
https://juejin.cn/post/7007415640059445285
https://www.dllhook.com/post/51.html#toc_39
https://casatwy.com/shi-yong-lldbdiao-shi-cheng-xu.html

