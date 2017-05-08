数据的层次

内建数据

- Seq:
> - Array
> - Tuple
>> - 使用下标去访问 tuple 中的元素，比如 tuple._{index}
>> - 同时给多个变量赋值
```scala
// 与 python 不同 , () 是必不可少的
var (a, b, c) = (1, 2, 3)
val (a, b, c) = (1, 2, 3)
```

> - List
>> - Nil 表示空 List
>> - ::: 把两个 list 连接在一起构成新的 List
>> - List 不方便 append, 要 append 请用 ListBuffer
>> - 在定义变量时，可以用如下方式，一下子给多个变量赋值
```scala
val a::b::c = List(1, 2, 3)
var a::b::c = List(1, 2, 3)

val List(a, b, c) = List(1, 2, 3)
var List(a, b, c) = List(1, 2, 3)

// b will be List(2, 3)
val a::b = List(1, 2, 3)
var a::b = List(1, 2, 3)

val List(a, _*) = List(1, 2, 3)
var List(a, _*) = List(1, 2, 3)
```




- Map


