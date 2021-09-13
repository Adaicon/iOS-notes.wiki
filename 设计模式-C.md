学生时代主动看完的唯一的书籍，并自己用C++ 实现了一遍，从云笔记里搬过来

# 第一种：简单工厂模式
问题：写一个计算器，实现加减乘除的功能。
```
#include<iostream>
#include<string>
using namespace std;
int main()
{
    int a,b;
    string ope;
    cin>>a;
    cin>>ope;
    cin>>b;
    int result;
    if(ope=="+")result=a+b;
    if(ope=="-")result=a-b;
    if(ope=="*")result=a*b;
    if(ope=="/")result=a/b;
    cout<<"="<<result;
    return 0;
}
```

这段代码需要改进的地方：
1、命名不规范
2、判断分支太多，等于计算机做了多次无用功（改为switch）
3、除数为0的异常未处理(捕获异常)
这样改完后计算是没问题了，可是程序的可扩展性、可维护、可复用、灵活性都没有。
用刻字来说，活字印刷与以往的在一块碑上直接刻字的差异类比：
* 我第一遍刻好后，发现想改几个字，印刷术只需改要改的部分就行，这是可维护性
* 这次刻了但这些字下次还可以用，这是可复用性
* 如果我想添加几句话，我不用改变之前的部分，直接添加就行，这是可扩展性
* 若排列顺序有问题，我重新排就行，刻过的字可以继续用，此为灵活性

面对一天一个需求的客户，我们必须使我们的代码通过封装、继承、多态等把程序的耦合度降低
首先是封装：计算和显示界面要分开
继承和多态：假如我现在要加一个运算，求平方根，如果去计算的类中直接修改是很不安全的，这会使得本来运行的良好的代码不再运行良好。
```
#include<iostream>
#include<string>
#include<stdexcept>
using namespace std;
class operation
{
public:
    int getnumA(){return A;}
    int getnumB(){return B;}
    void setnumA(int value){this->A=value;}
    void setnumB(int value){this->B=value;}
   virtual int getResult(){int result=0;return result;}
private:
    int A,B;

};
class operationadd:public operation
{
    public:
        int getResult()
    {
        return getnumA()+getnumB();
    }
};
class operationdiv:public operation
{
    public:
        virtual int getResult()
        {
            if(getnumB()==0)throw runtime_error("除数为0");
            else  return getnumA()/getnumB();
        }
};
 class operationFactory
{
public:
     static operation* chooseOperation(char operat)
    {
          operation *ope=NULL;
         switch(operat)
         {
         case '+':
             ope=new operationadd();break;
         case '/':
              ope=new operationdiv();break;
         }

         return ope;
    }

};
int main()
{
    int a,b;
    char ope;
    cin>>a;
    cin>>ope;
    cin>>b;
   operation *oper=NULL;
   oper=operationFactory::chooseOperation(ope);
   oper->setnumA(a);
   oper->setnumB(b);
   cout<<oper->getResult();
    return 0;
}
```

简单工厂模式：
多态中到底要实例化谁，将来会不会增加实例化的对象，应该考虑用这个单独的类来做这个实例化的过程，这就是工厂。
UML类图：

矩形框表示一个类，斜体表示是抽象类，+表示public,-表示private,#表示protected;
<<interface>>或棒棒糖表示是一个接口
继承：



关联关系：企鹅和气候两个类，企鹅是很特别的鸟，会游不会飞，更重要的是，它与气候的关联。企鹅需要“了解”气候的规律，这种一个类需要“知道”另一个类的时候，可以用关联。关联关系用实线箭头来表示。

聚合关系：表示一种弱的拥有关系，体现的是A可以包含B,但B不是A的一部分。

组合关系：是一种强的拥有关系，体现了严格的部分与整体的关系，部分和整体的生命周期一样


那简单工厂模式的类图可以表示为：


# 第二种 策略模式
问题：我要给商场写一个收银的系统，根据单价、数量计算出总价，我要搞促销活动，一种是打八折，一种是满500减100，一种是原价。
用工厂模式就是：
```
#include<iostream>
#include<string>
#include<stdexcept>
using namespace std;
class CashSuper
{
public:
    int getnumA(){return A;}
    int getnumB(){return B;}
    void setnumA(int value){this->A=value;}
    void setnumB(int value){this->B=value;}
   virtual int getResult(){int result=0;return result;}
private:
    int A,B;

};
class CashNormal:public CashSuper
{
    public:
        int getResult()
    {
        return getnumA()*getnumB();
    }
};
class CashDiscount:public CashSuper
{
    public:
        virtual int getResult()
        {
            return getnumA()*getnumB()*0.8;
        }
};
class CashReturn:public CashSuper
{
public:
    virtual int getResult()
    {
        if(getnumA()*getnumB()>=500)return getnumA()*getnumB()-100;
        else return getnumA()*getnumB();
    }
};
 class CashFactory
{
public:
     static CashSuper* discount(int  str)
    {
          CashSuper *cash=NULL;
         switch(str)
         {
         case 0:// "正常收费":
             cash=new CashNormal();break;
         case 1://"打八折":
              cash=new CashDiscount();break;
         case 2://"满返":
            cash=new CashReturn();
         }

         return cash;
    }

};
int main()
{
    int a,b;
    int str;
    cin>>a;
    cin>>b;
    cin>>str;
   CashSuper *cash=NULL;
   cash=CashFactory::discount(str);
   cash->setnumA(a);
   cash->setnumB(b);
   cout<<cash->getResult();
    return 0;
}
```

那如果我还有满1000减300，满100减10，打75折，打9折的呢？显然一个个写太费事了。因为总结起来，这些促销方式是可以分类的
面向对象的编程，并不是类越多越好，类的划分是为了封装，但分类的基础是抽象，具有相同属性和功能的对象的抽象集合才是类。
打一折和打九折的方式只是形式不同，抽象分析出来，所有的打折方式都是一样的。它们应该是一个类。
除了这个问题，工厂模式只解决了对象的创建问题，由于工厂本身包括了所有的收费方式，商场可能需要经常性地更改打折额度和返利额度，每次维护都需要改动这个工厂，以致代码需要重新编译部署，所以它不是最好用的方法。

策略模式和工厂模式的结合：
```
#include<iostream>
#include<string>
#include<stdexcept>
using namespace std;
class CashSuper
{
public:
    int getnumA(){return A;}
    int getnumB(){return B;}
    void setnumA(int value){this->A=value;}
    void setnumB(int value){this->B=value;}
   virtual int getResult(){int result=0;return result;}
private:
    int A,B;
};

class CashNormal:public CashSuper
{
    public:
        int getResult()
    {
        return getnumA()*getnumB();
    }
};
class CashDiscount:public CashSuper
{
    public:
        virtual int getResult()
        {
            return getnumA()*getnumB()*0.8;
        }
};
class CashReturn:public CashSuper
{
public:
    virtual int getResult()
    {
        if(getnumA()*getnumB()>=500)return getnumA()*getnumB()-100;
        else return getnumA()*getnumB();
    }
};
class context
{
    public:
    static CashSuper* discount(int str)
    {
        CashSuper* cash=NULL;
           switch(str)
         {
         case 0:// "正常收费":
             cash=new CashNormal();break;
         case 1://"打八折":
              cash=new CashDiscount();break;
         case 2://"满返":
            cash=new CashReturn();
         }
         return cash;
    }
};

int main()
{
    int a,b;
    int str;
    cin>>a;
    cin>>b;
    cin>>str;
   CashSuper *cash=NULL;
   cash=context::discount(str);
   cash->setnumA(a);
   cash->setnumB(b);
   cout<<cash->getResult();
    return 0;
}
```
# 第三章 单一职责原则SPR:
就一个类而言，应该仅有一个引起它变化的原因
如果一个类承担的职责过多，就等于把这些职责耦合到一起，一个职责的变化可能会削弱或者抑制这个类完成其他职责的能力。这种耦合会导致脆弱的设计，当变化发生时，设计会遭受到意想不到的破坏。
正如方块游戏的设计，很容易弄成建一个窗口，然后实现所有功能。但这样做是很不合理的，事实上，我们完全可以找出哪些是界面，哪些是游戏逻辑，然后进行分离。
# 第四章 开放-封闭原则
是说软件实体（类、模块、函数等）应该可以扩展，但是不能修改。即对于扩展是开放的，对于更改是封闭的。
无论模块多么封闭，都会存在一些无法对之封闭的变化，既然无法完全封闭，就必须对与设计的模块应该对哪些变化封闭做出选择，他必须猜出最有可能发生的变化种类，然后构造抽象来隔离那些变化。
面对需求，对程序的改动是通过增加代码实现的，而不是更改现有的代码
# 第五章 依赖倒转原则
抽象不应该依赖细节，细节应该依赖于抽象
说的是要针对接口编程，不要针对实现编程。
在面向过程的开发时，为了使常用代码可以复用，一般会把这些常用的代码写成函数的程序库，，这样做新项目的时候，就去调用这些底层的函数就可以了，这就叫高层模块依赖底层模块。
这样做的问题在于当客户需要更改底层模块时，我们希望高层模块可以复用，却发现高层与底层都绑在一起了。
不管高层还是底层，都依赖于接口（抽象），只要接口是稳定的，才是最好的方法。
为什么依赖于接口就可以解决这个问题呢？
# 里氏替换原则
一个软件实体如果使用的是一个父类的话，那莪一定适用于其子类，而且它察觉不出父类对象和子类对象的区别，也就是说，在软件里面，把父类都替换成它的子类，程序的行为没有变化。
在c++继承中（530页），因为派生类对象中含有与其基类对应的组成部分，所以我们能把派生类的对象当成基类对象来使用，而且我们也能将基类的指针或引用绑定到派生类对象中的基类部分上
基类的指针指向派生类
基类 对象=new 派生类（）；
正是因为这样，当子类可以替换掉父类，软件单位的功能不受影响时，父类才真正被复用。
子类不能替换父类：比如鸟类会飞，而企鹅不会飞，所以企鹅不能继承鸟类

接口是父类
依赖倒转原则就是高层和底层谁也不依赖谁，除了约定的接口，大家都可以灵活自如。
# 第十一章  迪米特法则（最少知识原则）
是说如果两个类不必彼此直接通信，那么这两个类就不应当发生直接的相互作用，如果其中一个类需要调用另一个类的某一个方法的话，可以通过第三者转发这个调用。
它强调的是每个类要包装好自己的private，信息的隐藏会降低类之间的耦合，有利于复用。
# 第二十二章 合成/聚合复用原则
尽量使用合成/聚合，尽量不要使用继承。
合成和聚合都是关联的特殊种类。聚合表示一种弱的“拥有”关系，体现的是A对象可以包含B对象，但B对象不是A对象的一部分；合成则是一种强的“拥有”关系，体现了严格的部分和整体的关系，部分和整体的生命周期一样

大雁有两个翅膀，翅膀和大雁是部分和整体的关系，并且它们的生命周期相同的。于是大雁和翅膀就是合成关系。而大雁是群居动物，所以每只大雁都是属于一个雁群，一个雁群可以有多只大雁，所以大雁和雁群是聚合关系。
合成/聚合复用原则的好处是，优先使用对象的合成/聚合将有助于你保持每个类被封装，并被集中在单个任务上，这样类和类继承层次会保持较小规模，并且不太可能增长为不可控制的庞然大物。

第三章 单一职责原则SPR:
就一个类而言，应该仅有一个引起它变化的原因
如果一个类承担的职责过多，就等于把这些职责耦合到一起，一个职责的变化可能会削弱或者抑制这个类完成其他职责的能力。这种耦合会导致脆弱的设计，当变化发生时，设计会遭受到意想不到的破坏。
正如方块游戏的设计，很容易弄成建一个窗口，然后实现所有功能。但这样做是很不合理的，事实上，我们完全可以找出哪些是界面，哪些是游戏逻辑，然后进行分离。
第四章 开放-封闭原则
是说软件实体（类、模块、函数等）应该可以扩展，但是不能修改。即对于扩展是开放的，对于更改是封闭的。
无论模块多么封闭，都会存在一些无法对之封闭的变化，既然无法完全封闭，就必须对与设计的模块应该对哪些变化封闭做出选择，他必须猜出最有可能发生的变化种类，然后构造抽象来隔离那些变化。
面对需求，对程序的改动是通过增加代码实现的，而不是更改现有的代码
第五章 依赖倒转原则
抽象不应该依赖细节，细节应该依赖于抽象
说的是要针对接口编程，不要针对实现编程。
在面向过程的开发时，为了使常用代码可以复用，一般会把这些常用的代码写成函数的程序库，，这样做新项目的时候，就去调用这些底层的函数就可以了，这就叫高层模块依赖底层模块。
这样做的问题在于当客户需要更改底层模块时，我们希望高层模块可以复用，却发现高层与底层都绑在一起了。
不管高层还是底层，都依赖于接口（抽象），只要接口是稳定的，才是最好的方法。
为什么依赖于接口就可以解决这个问题呢？
里氏替换原则
一个软件实体如果使用的是一个父类的话，那莪一定适用于其子类，而且它察觉不出父类对象和子类对象的区别，也就是说，在软件里面，把父类都替换成它的子类，程序的行为没有变化。
在c++继承中（530页），因为派生类对象中含有与其基类对应的组成部分，所以我们能把派生类的对象当成基类对象来使用，而且我们也能将基类的指针或引用绑定到派生类对象中的基类部分上
基类的指针指向派生类
基类 对象=new 派生类（）；
正是因为这样，当子类可以替换掉父类，软件单位的功能不受影响时，父类才真正被复用。
子类不能替换父类：比如鸟类会飞，而企鹅不会飞，所以企鹅不能继承鸟类

接口是父类
依赖倒转原则就是高层和底层谁也不依赖谁，除了约定的接口，大家都可以灵活自如。
第十一章  迪米特法则（最少知识原则）
是说如果两个类不必彼此直接通信，那么这两个类就不应当发生直接的相互作用，如果其中一个类需要调用另一个类的某一个方法的话，可以通过第三者转发这个调用。
它强调的是每个类要包装好自己的private，信息的隐藏会降低类之间的耦合，有利于复用。
第二十二章 合成/聚合复用原则
尽量使用合成/聚合，尽量不要使用继承。
合成和聚合都是关联的特殊种类。聚合表示一种弱的“拥有”关系，体现的是A对象可以包含B对象，但B对象不是A对象的一部分；合成则是一种强的“拥有”关系，体现了严格的部分和整体的关系，部分和整体的生命周期一样

大雁有两个翅膀，翅膀和大雁是部分和整体的关系，并且它们的生命周期相同的。于是大雁和翅膀就是合成关系。而大雁是群居动物，所以每只大雁都是属于一个雁群，一个雁群可以有多只大雁，所以大雁和雁群是聚合关系。
合成/聚合复用原则的好处是，优先使用对象的合成/聚合将有助于你保持每个类被封装，并被集中在单个任务上，这样类和类继承层次会保持较小规模，并且不太可能增长为不可控制的庞然大物。

# 第六章 装饰模式
写一个可以给人搭配不同的服饰的系统

那我要增加超人的装扮要怎么办？直接该“人”这个类是违反开放封闭原则的，所以，有比要把服饰都写成子类

这样就失去了灵活性，而且应该在内部组装完毕再显示出来
装饰模式：
动态地给一个对象添加一些额外的职责，就增加功能来说，装饰模式比生成子类更为灵活。

在concreteComponent和Decorator之间定义了一个接口Component，ConcreteComponent是被装饰的对象，Decorator 是装饰窗，装饰模式的价值在于：
装饰并不影响被装饰者本身的核心功能。在一个继承的体系中，子类通常是互斥的，比如一辆车，品牌只能是奥迪、宝马、奔驰中的一种，但当你像要给汽车喷漆时，并不关注它是一辆什么牌子的车，也就是说有多个ConcreteComponent 存在时，想要为每个类都加一个同样的功能，就需要写多个子类了。而装饰者通过Component这个接口，在不影响各个ConcreteComponent的情况下，添加了它特有的装饰效果，具有非常好的通用性。
```
#include<iostream>
#include<string>
using namespace std;
class Component//接口
{
    public:
    virtual void Operation(){cout<<"it can run"<<endl;}
};
class ConcreteComponent1:public Component
{
private:string name="BWM";
public:
    void putName(){cout<<name<<endl;}
    void Operation(){}

};
class ConcreteComponent2:public Component
{
private:string name="BC";
public:
    void putName(){cout<<name<<endl;}
    void Operation(){}

};
class Decorator:public Component
{
    protected:
    Component component;
    public:
    void setComponent(Component com){component=com;}
    virtual void Operation(){Component::Operation();cout<<"加功能："<<endl;}
};
class ConcreteDecoratorA:public Decorator
{
private:
    void addedState(){cout<<"end:it is colorful"<<endl;};
public:
    void Operation()
    {
       Decorator::Operation();
       addedState();
    }
};
int main()
{
    ConcreteComponent2 c2=ConcreteComponent2();//本省对象
    ConcreteDecoratorA d=ConcreteDecoratorA();//A装饰者
    d.setComponent(c2);//A装饰者装饰了2
    c2.putName();本身能干的事
    d.Operation();//装饰的结果
}
```

这里对于客户端（main）是看不到Component和Decorator 的，在D中定义了protected访问方式的C类对象，用C的子类c2去作为一个C类初始化它，然后可以用Component类中的OperatIon,setComponet这个函数不可少，又用一个D的子类作为D的对象。

# 第七章 代理模式
这里的这个例子我真的是无力吐槽！翻白眼.jpg
代理模式一般用在什么场合呢？
1、远程代理 为一个对象在不同的地址空间提供局部代表，这样可以隐藏一个对象存在于不同的地址空间的事实。比如
2、虚拟代理 根据需要创建开销很大的对象，通过它来存放实例化需要很长时间的真实对象
比如打开有文字、图片、视频的网页，慢慢才打开的图片框就是通过虚拟代理来代替了真实的图片，此时代理存储了真实图片的路径和尺寸
3、安全代理 用来控制真实对象访问时的权限。
4、智能指引 指当调用真实的对象时，代理处理另一些事
代理模式其实就是在访问对象时引入一定程度的间接性，代理就是真实对象的代表

```
#include<iostream>
#include<string>
using namespace std;
class Subject
{
public:
    virtual void Request(){};
};
class RealSubject:public Subject
{
    public:
    void Request()
    {
        cout<<"送她花";
    }
};
class Proxy:public Subject
{
protected:
    RealSubject* realsubject=NULL;
    public:
    void Request()
    {
        if(realsubject==NULL)
            realsubject=new RealSubject();
    realsubject->Request();
    }
};
int main()
{
    Proxy proxy=Proxy();
    proxy.Request();
}
```

其实是这样，真实实体自己不能露面，要代理去帮他完成他的工作，怎么弄呢？直接把代理做成他的子类？他们之间不想有这么明显的关系，所以只能弄一个接口，那代理怎么干活呢？它在自己身体里绑定一个引用，指向真实对象，用真实对象的函数去执行，像一个障眼法/

# 第八章 工厂模式



工厂方法模式：定义一个用于创建对象的接口，让子类决定实例化哪一个类。工厂方法使一个类的实例化延迟到其子类

上面的类图画的不好理解，其实ConcreteProduct 可以有多个，而ConcreteCreator也可以有多个，不过都是C生产P就行。
```
#include<iostream>
using namespace std;
class Product
{
   public:
    virtual void produce(){}
};
class ConcreteProdict1:public Product
{
public:
    void produce(){cout<<"生产一台机器A";}

};
class ConcreteProdict2:public Product
{
public:
    void produce(){cout<<"生产一台机器B";}

};
class Creator
{
    public:
    virtual Product* FactoryMethod(){}
};
class ConcreteCreator1:public Creator
{
protected:
    Product *product=new ConcreteProdict1();
   public:
       Product* FactoryMethod(){return product;}
};
class ConcreteCreator2:public Creator
{
    protected:
   Product *product=new ConcreteProdict2();
   public:
      Product* FactoryMethod(){return product;}
};
int main()
{
    Creator *c=new ConcreteCreator2();
    Product *p=c->FactoryMethod();
    p->produce();
}
```
# 第九章 原型模式


原型模式：用原型实例指定创建对象的种类，并且通过拷贝这些原型创建新的对象
实现的问题：复制简历
如果说同一个人的同一份简历需要三份，那用简历类初始化的话需要实例化三个对象。
而原型模式其实就是从一个对象再创建另一个可定制的对象，而且不需知道任何创建的细节。
```
#include<iostream>
#include<string>
#include<stdexcept>
using namespace std;
class Prototype
{
public:
    virtual Prototype* Clone(){}
};
class ConcretePrototype1:public Prototype
{
    public:
    ConcretePrototype1(string Name,int age){name=Name;this->age=age;}
    ConcretePrototype1* Clone(){return this;}
    void getage(){cout<<age;}
    void getname(){cout<<name;}
    void setname(string Name){this->name=Name;}
    void setage(int age){this->age=age;}
private:
    string name;
    int age;
};

int main()
{
  ConcretePrototype1 *p1=new ConcretePrototype1("Liu Qiangdong",24);
  ConcretePrototype1 *c1=p1->Clone();
  c1->setage(25);
  c1->getname();
  c1->getage();
    return 0;
}
```
深复制和浅复制
现在，可以发现克隆中复制的都是值类型的，则对该字段进行逐位复制，如果字段是引用类型，则会复制引用不复制引用的对象。也就是说若你的简历对象中有对象引用，则引用的对象是不会被克隆过来的。
举个栗子：
现在，简历类中有一个“设置工作经历”的方法，在现实设计中，一般会再有一个“工作经历”的类，它包括“时间区间”和“公司名称”等属性，“简历”类直接调用这个对象即可。
```
#include<iostream>
#include<string>
#include<stdexcept>
using namespace std;
class WorkExperience
{
private:
    string workDate;
    string company;
public:
    void setDate(string value){this->workDate=value;}
    void setCompany(string value){this->company=value;}
    void getDate(){cout<<workDate<<endl;}
    void getCompany(){cout<<company<<endl;}
};
class Prototype
{
public:
    virtual Prototype* Clone(){}
};
class ConcretePrototype1:public Prototype
{
    public:
    ConcretePrototype1(string Name,int age){name=Name;this->age=age;}
    ConcretePrototype1* Clone(){return this;}
    void getage(){cout<<age<<endl;}
    void getname(){cout<<name<<endl;}
    void getwork(){work->getDate();work->getCompany();}
    void setwork(string value1,string value2){work->setDate(value1);work->setCompany(value2);}
    void setname(string Name){this->name=Name;}
    void setage(int age){this->age=age;}
private:
    string name;
    int age;
    WorkExperience *work=new WorkExperience();
};

int main()
{
  ConcretePrototype1 *p1=new ConcretePrototype1("Liu Qiangdong",24);
  ConcretePrototype1 *c1=p1->Clone();
  ConcretePrototype1 *b1=p1->Clone();
  p1->setwork("2009-2019","wangyi");
 // c1->setage(25);
 // c1->getname();
  //c1->getage();
  b1->setwork("1998-1999","ali");
  c1->setwork("2000-2004","baidu");
  p1->getwork();
  c1->getwork();
  b1->getwork();
    return 0;
}
```
结果如图



就是这样，这叫作浅复制，对其他对象的引用的复制，则是复制了引用，引用被复制则还是指向原来的对象，相当于这三个引用指向了同一个对象。当然是最后修改的结果了。
但是现实中，我们是需要深复制的，那如果对象引用嵌套了多层，就会比较复杂了。
那怎么办？
一句话：让工作经历继承接口Prototype
```
#include<iostream>
#include<string>
#include<stdexcept>
using namespace std;

class Prototype
{
public:
    virtual Prototype* Clone(){}
};
class WorkExperience:public Prototype
{
private:
    string workDate;
    string company;
public:
    void setDate(string value){this->workDate=value;}
    void setCompany(string value){this->company=value;}
    void getDate(){cout<<workDate<<endl;}
    void getCompany(){cout<<company<<endl;}
    WorkExperience *Clone(){return this;}
};
class ConcretePrototype1:public Prototype
{
    public:
    ConcretePrototype1(WorkExperience w){work=w;}///////////////////////////////////////////////////////这个复制构造函数是深复制的精髓
    ConcretePrototype1(string Name,int age){name=Name;this->age=age;}
    ConcretePrototype1* Clone()////////////////////////////////////////////////////////////这里重新申请了内存，且写了新的复制构造函数。
    {
        ConcretePrototype1 *c=new ConcretePrototype1(this->work);//////////////////////////////////////////
        c->age=this->age;
        c->name=this->name;
        return c;
    }
    void getage(){cout<<age<<endl;}
    void getname(){cout<<name<<endl;}
    void getwork(){work.getDate();work.getCompany();}
    void setwork(string value1,string value2){work.setDate(value1);work.setCompany(value2);}
    void setname(string Name){this->name=Name;}
    void setage(int age){this->age=age;}
private:
    string name;
    int age;
    WorkExperience work;
};

int main()
{
  ConcretePrototype1 *p1=new ConcretePrototype1("Liu Qiangdong",24);
  p1->setwork("2009-2019","wangyi");
  ConcretePrototype1 *c1=p1->Clone();
  ConcretePrototype1 *b1=p1->Clone();
  b1->setwork("1998-1999","ali");
  c1->setwork("2000-2004","baidu");
  p1->getwork();
  c1->getwork();
  b1->getwork();
    return 0;
}
```

结果：

# 第十章 模版模式


模板方法模式：
定义一个操作中的算法的骨架，而将一些步骤延迟到子类中。模板方法使得子类可以不改变一个算法的结构即可重定义该算法的某些特定步骤。
AbstractClass 是抽象模板，定义了算法的骨架，算法的逻辑组成步骤在相应的抽象操作中，推迟到子类实现。
这个模式的例子是客观题，因为给每个人的都一样，而且答案也唯一，所以最大限度地限制了答题者的自我发挥。抄题这个事可能会抄错，这样题都不一样，
其实啰嗦半天，就是继承这个特性的好处。当我们要完成在某些步骤一致的一系列过程时，我们把共同步骤上升到父类，把不同的放到子类里
ConcreteClass 可以有多个
```
#include<iostream>
#include<string>
#include<stdexcept>
using namespace std;
class AbstractClass
{
public:
    virtual void PrimitiveOperation1(){};
    virtual void PrimitiveOperation2(){};
    void TemplateMethod()
    {
        cout<<"步骤："<<endl;
        PrimitiveOperation1();
        PrimitiveOperation2();
    }
};
class ConcreteClassA:public AbstractClass
{
public:
    void PrimitiveOperation1()
    {
        cout<<"方法A实现第一步"<<endl;
    }
    void PrimitiveOperation2()
    {
        cout<<"方法A实现第二步"<<endl;
    }
};

class ConcreteClassB:public AbstractClass
{
public:
    void PrimitiveOperation1()
    {
        cout<<"方法B实现第一步"<<endl;
    }
    void PrimitiveOperation2()
    {
        cout<<"方法B实现第二步"<<endl;
    }
};
int main()
{
  AbstractClass *a;
  a=new ConcreteClassA();
  a->TemplateMethod();
  a=new ConcreteClassB();
  a->TemplateMethod();
    return 0;
}
```


结果：











































































































