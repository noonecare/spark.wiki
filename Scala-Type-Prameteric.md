### variance

定义类，函数，方法的时候可以定义个 type 参数，相当于 C++ 中的模板类。比如

```scala
class Sort[T] {}
```

这里自然引入问题： 如果 A 是 B 的 subtype, 那么 Sort[A] 是否是 Sort[B] 的 subtype。


***covariant***

类型参数前面加上 + 号，比如
```scala
class Sort[+T] {}
```

那么  

A 是 B 的 subtype 推出 Sort[A] 是 Sort[B] 的 subtype。

***nonvariant***

scala 的默认行为，比如

```scala
class Sort[T] {}
```
那么

A 是 B 的 subtype 推不出 Sort[A] 是 Sort[B] 的 subtype。

***contravariant***

类型参数前面加上 - 号，比如

```scala
class Sort[-T] {}
```

那么

如果 A 是 B 的 subtype 推出 Sort[A] 是 Sort[B] 的 supertype。


***variance check***

scala compiler 会自动检查 variance ， 防止写代码的人不小心犯错。

covariance 以及 contravariant 可能会导致逻辑错误，可以用四行代码（摘录于 《Programming in Scala》）展示：

```scala
class Cell[+T](init: T) {
    private[this] var current = init
    def get = current
    def set(x: T) = { current = x}
}


val c1 = new Cell[String]("abc")
val c2: Cell[Any] = c1
c2.set(1)
val s: String = c1.get
```

上面这段代码， scala 编译器在编译时就会报错。因为 variance 有问题。主要问题，就在于，Cell 的 T 是 covariant 的，同时 Cell 类中有使用 T 类型作为参数的 method set。 有 get, set method 的类，一般不能把类型参数设成 covariant 的。再举一个更明显会错误的例子：

```scala
class StrangeHappen(init: Int) extends Cell[Int](init) {
    def set(x: Int) {
        println(math.sqrt(x))
        super.set(x)
}

val x: Cell[Any] = new StrangeHappen
x.set("HelloWorld")
```
明显这里 StrangeHappen 是 Cell[Int] 的 subtype, Cell[Int] 是 Cell[Any] 的 subtype, 所以 StrangeHappen 是 Cell[Any] 的 subtype, "HelloWorld" 是 Any type, 但是执行
```
math.sqrt("Hello World")
```
一定会报错。有些 method 会限制 covariance 的使用，强制使用会出错。这就是 scala compiler 做 variance check 的原因。
 
scala compiler 是如何做 variance check 的，我的了解是，对于所有用到 类型参数的位置，scala compiler 都会把这个位置，分类成 positive, negative, netural 之中的一类。positive position 参数只能是 covariant, negative position 只能是 concovariant, netural 都可以。但是具体 scala compiler 是如何分类的。我不知道，似乎也不重要。


***UpperBound LowderBound***

A 是 B 的 subtype, 那么 Sort[A] 是 Sort[B] 的 subtype。

这个逻辑很自然有时我们希望在编码时实现这个逻辑而不报 variance 的错误。这时候，你需要 UpperBound 和 LowerBound。

举个例子：


UpperBound 和 LowerBound 就是定义一个类型，这个类型有上下界。

比如 LowerBound 的意思是说，任何是下界的 super 的类。
比如 UpperBound 的意思是说，任何是上界的 subtype 的类。



### Compound Type

A with B 表是继承自 A 和 B 的子类

### private[this]（和 private 一样）