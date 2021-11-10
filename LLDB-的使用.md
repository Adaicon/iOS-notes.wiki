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
