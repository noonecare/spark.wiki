Welcome to the spark wiki!

###  scala
- scala 和 java
- scala type parameterization
- scala 并发
- 写日志
- [scala Companion Object(Factory Method)](https://www.youtube.com/watch?v=wW5aBFocoXQ)
- scala object(singleton object)。object 指的是只有一个 instance 的类，定义 object 时，同时会初始化这个类（初始化为与类名同名的变量）。这使得 object 与 java, python 中的 object 不同，在 java/python 中 object 是根类型。
###  spark

- RDD
- DataFrame
- [key/value Pairs(Partition)](https://github.com/noonecare/spark/wiki/Partition)
- Cache Persist
- Runing/Developing/Monitoring
- Spark streaming
> - [从 kafka 读取消息，并把消息写入到 parquet 文件中。其中我秒钟都读取 kafka 中的消息，但是每隔5分钟写一次数据。之所以这样做是为了避免产生过多的小文件。影响集群的性能。](https://github.com/noonecare/spark/tree/master/Hello%20Kafka)。
- Spark MLlib