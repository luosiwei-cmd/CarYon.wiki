# 分数 Fraction

在 CarYon 中，有一个 class 叫做 `frac`，这就是分数。下面讲讲分数类的使用：

分数类有两个变量，`son` 和 `mum`，分别代表分子和分母。

例如：

```cpp
frac fracexample;
fracexample.son=3;
fracexample.mum=4;
```

下面是分数类的一些函数：

1. `value()`

返回分数的值，例如：

```cpp
cout << fracexample.value();
```

输出的就是 `0.75`。

这个函数的返回值是 `long double` 型的。

2. `take(bool)`

让当前分数变成最简分数后返回这个分数，参数为 `true` 的时候带分数线，返回值是字符串。

3. `fracr(bool)`

`take(bool)` 函数取消化简分数功能的版本。

另外，分数类重载了 `+,-,*,/,<,<=,>,>=,==,!=` 的运算符。
