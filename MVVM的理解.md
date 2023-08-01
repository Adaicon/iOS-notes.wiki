1. Model 层：体现为 IDL 相关数据结构、网络接口封装的 Client、数据库操作相关 Helper、Manager 等，负责数据的存储、操作；
2. View 层：体现为 ViewController 和 View，负责组织页面结构，完成和 ViewModel 的绑定，响应 ViewModel 层的输出。在 Cocoa 框架下，还需实现相关视图组件的回调、代理等，并将其转发到 ViewModel 层；
3. ViewModel 层：负责定义 View 层与 Model 层如何进行交互的业务逻辑。它的主要工作有：将从Model 层获取到的数据，经过有意义地变换后，能够直接呈现到 View 层中具体的视图上；将 View 层中发生的事件，转换成某种确定的行为后，能够改变页面当前状态、触发其他行为或者作用于 Model 层；

大到最外层的容器，小到一个 Cell，都遵循 MVVM 架构实现

![](https://github.com/Adaicon/iOS-notes/blob/develop/f8d557c6-4a4b-47d5-b286-cb7befd01c4b.svg)

相比于 View 层直接创建下层依赖的方案，借助 Builder 完成相关组件的创建，并完成其绑定，可以最大程度对外隐藏实现细节，降低使用者门槛，也提高了模块内部的复用率，最大程度将 V 和 VM 解耦。

![](https://github.com/Adaicon/iOS-notes/blob/develop/3d424afe-ec5a-45bb-9e84-3f9869cbef70.svg)