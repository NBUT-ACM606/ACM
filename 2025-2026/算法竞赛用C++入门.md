# C++ 基础

## 概括

本次周讲主要介绍 **C++** 基础, 包括 最基本的**C++** 语法,**STL(标准模板库)** 以及 **C++** 提供的一系列围绕着 **STL** 内建功能和各种实用语法.

## 值类型

**C++** 的值有三种 **lvalue** **prvalue** **xvalue** 

这三种值可以分为两类

+ **glvalue** (“广义”左值)是一个表达式，其求值确定了一个对象或函数的身份

+ **prvalue**（“纯”右值）是一个表达式，其求值
  
  - 计算内置运算符操作数的值（这种 prvalue 没有*结果对象*），或者
  
  - 初始化一个对象（这种 prvalue 被认为有一个*结果对象*）。
  
  结果对象可以是一个变量，一个由 [new-expression](https://cppreference.cn/w/cpp/language/new "cpp/language/new") 创建的对象，一个由 [临时实质化](https://cppreference.cn/w/cpp/language/implicit_conversion#Temporary_materialization "cpp/language/implicit conversion") 创建的临时对象，或者它们的成员。请注意，非 void [被丢弃的](https://cppreference.cn/w/cpp/language/expressions#Discarded-value_expressions "cpp/language/expressions") 表达式具有结果对象（实质化的临时对象）。

其中**glvalue**分为

+ **xvalue** （“将过期”的值）它表示一个其资源可以被重用的对象,由于**xvalue**涉及[移动语义](https://cppreference.cn/w/cpp/utility/move),这里暂不介绍

+ **lvalue** 也就是左值

了解了值类型,我们接下来可以了解**C++** 加入的一个实用语法**引用**

在**C++** 中,**引用**几乎是与原值等价的,引用有两种用法,一种是声明一个数为另一个数的**引用**,另一种用法则是在函数中声明引用以将参数作为一个对原值的**引用**

在**C++** 中,在变量类型和变量名之间加入`&`即可将变量声明为引用

先讨论一下第一种用法

```cpp
int a;
int & b=a; //此时修改b的话a也会被修改 
```

引用也可以在函数中使用,将传入的参数的类型声明为引用,我们就可以修改传入的值,也可以用这种方式减小拷贝开销

```cpp
int a;
void f(int & x){
    x+=1;
}
f(a);// 执行后a的值会加一
```

此外,引用也可以作为返回值,不过应用场景较少,有兴趣的话可以自行研究.

## 结构体

**struct(结构体)** 是一种类型，由一系列成员组成，这些成员的存储按顺序分配

**struct** 可以包含多个成员,每个成员可以拥有相同或不同的类型

我们通常采用`struct 结构体名称 {类型 成员名称;类型 成员名称...}` 这样的形式来声明结构体

比如我要声明一个叫做**myStruct** 拥有一个叫**x**的整型成员的结构体

```cpp
struct myStruct {
    int x;
};
```

我们通常这么声明,之后我们就可以把`myStruct`当作一个新的类型来使用了,值得注意的是,在**C语言** 中,这么做是不行的,**C**中你声明的结构体的类型是类似`struct myStruct`这样的,而不是`myStruct`这样的.

但是这里我们主要讨论**C++** 因此可以直接使用

```cpp
myStruct s;
```

当然,声明结构体和实例化时可以同时进行的

```cpp
struct myStruct{
    int x;
}s;
```

这样也是可以的

之后我们可以用**成员访问运算符** `.` 来访问结构体的成员

如`s.x`就可以操作这个名为x的成员了

顺带一提,在**C++** 中,结构体更像一个默认使用`public`的类

## 运算符重载

**C++** 引入了运算符重载,这使得我们可以一定程度上重新定义运算符的含义,尤其是对于我们自行创建的**结构体**来说,我们可以通过这种方式来让我们的结构体也能支持各种运算,至于为什么要这么做,在下一章**STL基础**就会介绍

下面我们以`a + b`为例介绍以下运算符重载

```cpp
返回值的类型 operator + (a的类型 a, b的类型 b){  //+为要重载的符号,如有需要可以换成别的
    ...
    return 返回值;
}
```

## STL基础

#### 为什么叫STL?   以及这是什么用的?

**STL** 即 **Standard Template Library/标准模板库** 是**C++** 提供的标准库, 相较于 **C标准库** 而言, **STL** 提供了一系列不依赖于数据结构本身的算法, 或者说, **STL** 提供的类不再依赖与数据本身, 而是变为了纯粹的算法/容器, 其泛用性远超C语言标准库.

顾名思义, **STL** 既然叫 **标准模板库** ,其实现本身是基于 **模板** 的, **模板** 是 **C++** 的一个重要特性, 可以实现 **泛型编程** ,即与具体的数据类型无关的编程

以下是泛型编程的一个示例

```cpp
#include<iostream>
template<typename T>  //虚构一个类型T,用以指代传入的类型
bool compare(T a,T b){
    return a<b; //只需要满足a<b就可以返回,无关a和b的类型
}
int main(){
    int a=1;
    int b=2;
    std::cout<<compare(a,b); // 返回1
}
```

当然我们在这里并不深入讨论什么是模板, 如果各位有兴趣可以自行搜索学习模板相关知识

通常而言,使用一个模板时,如果所有参数的类型都能确定,那么就不需要输入额外的参数,否则则需要手动指定模板中的各项参数,值得一提的是,在模板中并不会发生**隐式转换** ,如   `std::max(1ll,0)`就会发生报错,因为编译器并不知道该将`long long`转化为`int` 还是反过来.

容器使用和定义时一样用`<>`来指定参数,如`greater<int>`,通常来说,在**函数**中,我们基本上不需要手动指定输入的类型,直接交由**编译器**自行判断即可

在无法确认参数的类型时,尤其是在使用 **容器** 时, 我们需要手动指定模板的类的类型,如使用`vector` 存储`int` 时应写作`vector<int>`

## 容器

**容器** 是 **STL** 中最基本的组件之一，提供了各种数据结构，包括**向量（vector）**、**链表（list）**、**队列（queue）**、**栈（stack）**、**集合（set）**、**映射（map）** 等。这些容器具有不同的特性和用途，可以根据实际需求选择合适的**容器**。

#### 如何使用容器

通常而言,**容器** 都通过 **运算符重载** 的方式提供了用运算符操作容器的方式,大多数 **容器** 都能和普通数组一样通过 **下标** 访问

```cpp
vector<int> a={'1','2'}
print("{}",a[0]); //输出 1
```

同时,几乎所有的容器都提供了 **迭代器** ,可以通过 **迭代器** 高效的遍历容器,通常而言,迭代器使用起来和指针很像

```cpp
vector<int> a={'1','2'}
cout<<(*(a.begin()+1)); //输出 2
```

通常而言 **迭代器** 都是左闭由开的,这意味着 **迭代器** 的范围是$[begin,end)$ 的

所以遍历一个`vector`通常是这样的

```cpp
vector<int> v;
for (vector<int>::iterator i=v.begin();i!=v.end();i++){
    ... //用户代码
}
```

当然,上面的`vector<int>::iterator` 可以用 `auto` 取代, `auto` 是**C++** 添加的一个语法,可以在允许的情况下自动推导类型,后面被**C语言**吸收

然而在**C++11**中,**C++** 加入了**Ranged-Based-For 遍历** ,对于支持迭代器的对象,可以用一种更简单的方式去遍历

```cpp
vector<int> v;
for(int i: v){
    ... //用户代码
}
```

在**C++17**中,加入了**结构化绑定**,对于支持元组操作的类型如**pair**,**tuple**等,总之,**STL**中可以确定元素的东西都可以用结构化绑定操作

结构化绑定的语法非常简单

```cpp
tuple<int,string,char> x;
auto [a,b,c]=x;//a为int b为string c为char
```

#### 常用容器介绍

+ **tuple** 是一个特殊的容器,中文译作**元组**,可以存储多个值,它的长度是不定的,使用`get<>()`函数来访问
  
  以下是摘自[cppreference](https://zh.cppreference.net/cpp/utility/tuple/get.html)的实例
  
  ```cpp
  #include <cassert>
  #include <iostream>
  #include <string>
  #include <tuple>
  int main()
  {
      auto x = std::make_tuple(1, "Foo", 3.14);
      // 基于索引的访问
      std::cout << "( " << std::get<0>(x)
                << ", " << std::get<1>(x)
                << ", " << std::get<2>(x)
                << " )\n";
      // 基于类型的访问（自 C++14 起）
      std::cout << "( " << std::get<int>(x)
                << ", " << std::get<const char*>(x)
                << ", " << std::get<double>(x)
                << " )\n";
      const std::tuple<int, const int, double, double> y(1, 2, 6.9, 9.6);
      const int& i1 = std::get<int>(y); // 正确：无歧义
      assert(i1 == 1);
      const int& i2 = std::get<const int>(y); // 正确：无歧义
      assert(i2 == 2);
      // const double& d = std::get<double>(y); // 错误：格式不正确（存在歧义）
      // 注意：可使用 std::tie 和结构化绑定
      // 将元组解包为独立对象
  }
  ```
  
  执行结果
  
  ```执行结果
  ( 1, Foo, 3.14 )
  ( 1, Foo, 3.14 )
  ```
  
  注意:使用`get<类型>`的方式提取时,如果有多个类型相同的元素,会直接**编译错误**
  
  默认情况下,**tuple**以字典序排序
  
  如果需要创建一个**tuple**可以使用`make_tuple`函数
  
  以下摘自[cppreference](https://zh.cppreference.net/cpp/utility/tuple/make_tuple.html)
  
  ```cpp
  #include <iostream>
  #include <tuple>
  #include <functional>
  std::tuple<int, int> f() // 此函数返回多个值
  {
      int x = 5;
      return std::make_tuple(x, 7); // C++17 中可写作 return {x,7};
  }
  int main()
  {
      // 异构元组构造
      int n = 1;
      auto t = std::make_tuple(10, "Test", 3.14, std::ref(n), n);
      n = 7;
      std::cout << "元组 t 的值为 ("
                << std::get<0>(t) << ", "
                << std::get<1>(t) << ", "
                << std::get<2>(t) << ", "
                << std::get<3>(t) << ", "
                << std::get<4>(t) << ")\n";
      // 返回多个值的函数
      int a, b;
      std::tie(a, b) = f();
      std::cout << a
  
   << ' ' << b << '\n';
  }
  ```

+ **pair** 是一种类似于 **tuple** 的**容器**,其功能以及操作方式均与**tuple**类似,不过**pair**只支持两个元素,同时可以通过`first`和`second`访问元素,此外,当你通过**迭代器**等方式遍历**map**时,你得到的也是**pair**
  以下是使用`make_pair`创建**pair**的示范,摘自[cppreference](https://cppreference.cn/w/cpp/utility/pair/make_pair)
  
  ```cpp
  #include <functional>
  #include <iostream>
  #include <utility>
  
  int main()
  {
      int n = 1;
      int a[5] = {1, 2, 3, 4, 5};
  
      // build a pair from two ints
      auto p1 = std::make_pair(n, a[1]);
      std::cout << "The value of p1 is "
                << '(' << p1.first << ", " << p1.second << ")\n";
  
      // build a pair from a reference to int and an array (decayed to pointer)
      auto p2 = std::make_pair(std::ref(n), a);
      n = 7;
      std::cout << "The value of p2 is "
                << '(' << p2.first << ", " << *(p2.second + 2) << ")\n";
  }
  ```

+ **vector** 是**C++** 中最经典的容器,中文译作向量,实际上和你学的那个向量没什么关系,就是个动态数组,可以通过`push_back`方法添加元素
  
  ```cpp
  vector<int> v
  v.push_back(1); //向尾部添加元素
  v.clear(); //清空数组
  ```
  
  vector在头文件中的定义如下
  
  ```cpp
  template<
      class T,
      class Allocator = std::allocator<T>
  > class vector;
  ```

+ **map** 是**C++** 提供的无序容器,中文译作映射,也确实是映射,map有两个参数,均为类型,分别是`key`和`value`,声明的方法为`map<key,value>`在map中,可以用下标的方式通过键访问值,如
  
  ```cpp
  map<string,int> m
  m["a"]=1;
  ```
  
  尽管**map**可以通过各种奇葩的下标去访问各种元素,但是值得注意的是**map**是一个有序的数据结构,**map**也可以使用**迭代器**进行遍历,同样也支持**Range Based-For遍历**.
  
  通常来说**map**单次修改的时间复杂度为$log(n)$
  
  默认情况下,**map**按**键值**升序排序,但提供了修改项
  
  以下是**map**在头文件中的定义
  
  ```cpp
  template<
      class Key,
      class T,
      class Compare = std::less<Key>,
      class Allocator = std::allocator<std::pair<const Key, T>>
  > class map;
  ```
  
  第一项**Key**为**键类型**
  
  第二项**T**为**值类型**
  
  第三项**Compare**为比较方式,并不是一个**函数**,而是一个**仿函数**,这里我们不深究什么是**仿函数**,但是我们会稍微提及一下如何创建
  
  第四项是关于内存分配的,无需关心
  
  具体的定义方式参考下面
  
  ```cpp
  struct yourCompare{ //结构体名称可以随便写
      bool operator()(typename a , typename b){ //把typename换成实际上要用的类
      // 写上具体的比较过程
  }
  }
  map<typename , typenameb,yourCompare()> yourmap;//这样就可以了
  ```
  
  **map**还有一个无序版本`unordered_map`,相较**map**更为节省内存,但是要求的不是提供比较方式而是哈希方式,不推荐自定义的数据结构用这个.
  
  **map**其他的实用方法,具体用法点击链接查询:
  
  + [lower_bound](https://cppreference.cn/w/cpp/container/map/lower_bound) 返回指向第一个不小于给定键的元素的迭代器
  
  + [upper_bound](https://cppreference.cn/w/cpp/container/map/upper_bound) 返回指向第一个大于给定键的元素的迭代器

+ **queue**是**C++** 提供的队列,通过`front()`方法访问队尾元素,通过`pop()`删除队尾元素,通过`push()`方法向队首压入元素,通过`empty()`检查是不是空的 

+ ```cpp
  queue<int> q
  q.push(1);
  cout<<q.front();
  q.pop();
  cout<<q.empty();
  ```

+ **stack**是**C++** 提供的栈,操作类似**queue** 不过用**top()** 取代了**front()**

+ **set** 是一个**自动排序**的,且**每种元素只能存在一种**的容器,性质上与**map**类似
  
  通常来说,访问**set**都是通过迭代器的,这里不做演示
  
  将元素插入**set**通常使用`insert()`方法
  
  ```cpp
  set<int> a;
  a.insert(1);
  ```
  
  **set**在头文件中的原型如下
  
  ```cpp
  template<
      class Key,
      class Compare = std::less<Key>,
      class Allocator = std::allocator<Key>
  > class set;
  ```
  
  其中各项定义以及用法与**map**相同,不再赘述.
  
  同样的,**set**也有一个无序版本`unordered_set`
  
  以下是**set**的一些其他实用函数,有需要可以点击链接查看:
  
  + [lower_bound](https://cppreference.cn/w/cpp/container/set/lower_bound) 返回指向第一个不小于给定键的元素的迭代器
  
  + [upper_bound](https://cppreference.cn/w/cpp/container/set/upper_bound) 返回指向第一个大于给定键的元素的迭代器

+ **priority_queue** 中文译作 **优先队列** ,虽然名字叫队列,但是用起来和栈类似,使用`top()`访问首个元素,默认情况下**priority_queue**保证`top`取得的元素**最大**而非最小.
  
  **priority_queue**和栈类似,使用`push()`加入元素
  
  以下是`priority_queue`在头文件中的定义
  
  ```cpp
  template<
     class T,
     class Container = std::vector<T>,
     class Compare = std::less<typename Container::value_type>
  > class priority_queue;
  ```
  
  各参数含义与**map**中类似,不再重复介绍,如有需求可以参考[cppreference](https://cppreference.cn/w/cpp/container/priority_queue)

## 标准库函数

#### 介绍

除了一系列的**容器**以外,**STL**还提供了一系列的标准库函数

#### 函数

+ `sort`  是**STL**提供的排序算法,接收三个参数,**容器**的第一个迭代器,**容器**的最后一个迭代器(如果不是对容器排序而是对普通数组排序,则提供的是两个**指针**,规则是左闭右开,即$[L,R)$ 最后一个指针指向的元素不会被实际访问),以及一个关于比较方式的函数或仿函数,通常来讲,复杂度是$n log(n)$,实际上采用了多种排序算法,通过一些方式保证了在多数时候效率最大化,还有个亲兄弟`stable_sort`,时间复杂度更稳定但评价时间复杂度略慢
  
  与**set**等类似,支持自定义比较方式,且可以用普通的函数
  
  ```cpp
  bool comp(T a, T b);
  ```
  
  这样的函数就行了,不需要写仿函数

+ `greater` 是**STL**中用于比较大小的函数,输入两个类型一致的参数,若左边的大于右边的就返回**true** 多用于修改**map**等容器以及`sort`等函数的排序方式

+ `less` 就是`greater`反过来,不过因为是内置函数,所以没有用起来的必要

+ `max` 输入两个参数,返回大的那个

+ `min`输入两个参数,返回小的那个

+ `swap`,输入两个参数,交换他们的值

+ `lower_bound` 在分区范围 $[first,last)$ 中搜索第一个不排在 $value$ 之前的元素,并返回其迭代器.
  
  支持自定义比较方式,
  
  具体使用方式`lower_bound(first,last,value,comp)`

+ `upper_bound`与`lower_bound`类似,但指向范围 $[first, last)$ 中第一个在 $value$ 之后排序的元素的迭代器.
