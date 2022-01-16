# GPU实现方案

## 类图
![](https://github.com/zkh2018/mcl/blob/master/images/mcl.png)
## 方案1
复用当前的`EcT`、`FpT`、`Op`和`Operator` 4个类，以及low_func.hpp里面的所有结构体，将这些类和结构体中的计算函数改成device函数。
1. 使用CGBN实现low_func.hpp中的`Add`、`Sub`、`Mul`、`Sqr`等需要用到的函数。
2. 实现`FpT`和`Op`的`init` kernel函数，进行device端的函数指针绑定（这步需要进一步实验）
3. 上层使用时，先把FpT的`v_`和Op的`p`从host端copy到device端
4. 在最外层kernel调用对应add方法时通过宏来控制调用device端的add方法。

## 方案2
1. 函数静态绑定，即指实现当前会用到的一种计算方法。
2. 类似alt的实现，自己维护一套device的数据结构EcT和FpT
  - 使用CGBN实现device端FpT基础的add、sub、mul、sqr方法
  - 实现device端EcT的add方法
  - 实现上层的reduce_sum等kernel函数

**对比**

方案1，与当前的host端的设计方案一致，更好扩展，代码调用路径基本一致，更好理解，但是把这4个类作为device端的数据结构会有冗余，因为有一些数据可能GPU用不。

方案2，gpu实现作为独立模块，更好维护，设计单独的数据结构，结构更简单，对后面需要动态实现其他方案可能不太好扩展。

*以上为初步思路，还需进行一些实验和测试*