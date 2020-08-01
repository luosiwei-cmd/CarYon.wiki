# 二次三项式 Quadratic trinomial

CarYon 中含有二次三项式 `quadtri` 类。

例如下面的程序：

```cpp
quadtri eg;
eg.s='x';
eg.a=3;
eg.b=4;
eg.c=5;
```

就生成了一个二次三项式：3x^2+4x+5。

下面介绍一些函数：

1. `make(char)`

随机制作一个字母为参数的二次三项式，返回值是 `quadtri` 类型的。

2. `makecanfac(char)`

生成一个可以在有理数集内进行因式分解，以参数为字母的二次三项式，返回值为 `quadtri`。

重载了运算符 `+,-`。