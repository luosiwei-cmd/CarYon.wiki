# 图和树 Graph and tree

CarYon 支持建立图的功能。**关于图生成测试样例的例子请查看 example 文件夹中的 Luogu P3366 文件夹，是[P3366](https://www.luogu.com.cn/problem/P3366)（最小生成树）的数据生成例子。**

## 建立一个图

可以通过下面的命令建立一个图：

```cpp
template<typename T>    //这一行不用写
graph<T> example;
```

这就生成了一个边权类型为 T 的图了。

## 加入边

加入边到已经生成的图中，需要：

```cpp
example.addedge(/*start*/,/*end*/,cyrand(/*min*/,/*max*/))
```

## 制作随机图

```cpp
rand_graph(n,m,min,max,cyrand);
```

可以返回一张 `n `点 `m` 边边权在 `min` 到 `max` 之间的一张随机图。

如果要把这生成的图赋值，直接：

```cpp
example=rand_graph(n,m,min,max,cyrand);
```

## 将图写入输入文件

仅需使用函数 `ingraph`，例如：

```cpp
graph<int> a;
a=rand_graph(n,m,min,max,cyrand);
ingraph(a);
```


## graph 类成员函数

下面介绍一些有用的函数：

```cpp
example.is_connect();
```

这个函数返回一个布尔类型的值，代表图是否联通。

```cpp
example = rand_dag(n,m,min,max,cyrand);
```

返回一个有向无环图。

```cpp
example = rand_tree(n,k,min,max,cyrand);
```

返回一个 n 个点的 k 叉树。

```cpp
example = connect_graph(n,m,min,max,cyrand);
```

制作一个随机连通图。