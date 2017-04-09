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




表示是

### UpperBound LowderBound

### Compound Type

### private[this]