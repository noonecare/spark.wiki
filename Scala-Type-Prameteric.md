### Covariance

定义类，函数，方法的时候可以定义个 type 参数，相当于 C++ 中的模板类。比如

```scala
class Sort[T] {}
```

这里自然引入问题： Sort[A] 是否是 Sort[B] 的 subtype, 如果 A 是 B 的 subtype。

如果定义模板时, 加上 + 号

```scala
class Sort[+T] {}
```
那么 Sort[A] 是 Sort[B] 的 subtype, 如果 A 是 B 的 subtype。

如果 加上 - 号

```scala
class Sort[-T] {}
```
那么 Sort[A] 不是 Sort[B] 的 Subtype, 就算 A 是 B 的 subtype。


如果不加 + 号 和 - 号，就有可能是 subtype, 也有可能不是。

如果使用了 + 号，那么就不允许 set 一个类型为参数类型的变量
如果使用了 - 号，那么就不运行 get 一个类型为参数类型的变量




### UpperBound LowderBound

### Compound Type

### private[this]