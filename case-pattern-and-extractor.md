是否 match 由 extractor 的 apply/unapply method 决定。

- apply/unapply (参数个数固定)

- apply/unapplySeq(参数个数不固定)


case class , List, Tuple 等等都是预先定义了 apply method， 所以可以直接用在 case pattern match 中。