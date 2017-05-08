# 1 scala
## 1. 1 scala 和 Java
### 1.1.1 scala 引用 java 中包
### 1.1.2 jvm 虚拟机
### 1.1.3 maven/sbt 编译工具

## 1.2 Function


## 1.3 Control Abstraction

## 1.4 Class and Object
 


## 1.5 type parametric
## 1.6 Concurrency

- [scala Companion Object(Factory Method)](https://www.youtube.com/watch?v=wW5aBFocoXQ)
- scala object(singleton object)。object 指的是只有一个 instance 的类，定义 object 时，同时会初始化这个类（初始化为与类名同名的变量）。这使得 object 与 java, python 中的 object 不同，在 java/python 中 object 是根类型。


# 2 spark

### 2.1 RDD
### 2.2 DataFrame
### 2.3 Join Key/value Pairs
### 2.4 Broadcast and Increment
### 2.5 Spark Streaming
### 2.6 Develop and Deploy
### 2.7 MLlib


# Use Cases

- [key/value Pairs(Partition)](https://github.com/noonecare/spark/wiki/Partition)
- Cache Persist
- Runing/Developing/Monitoring
- Spark streaming
> - [从 kafka 读取消息，并把消息写入到 parquet 文件中。其中我秒钟都读取 kafka 中的消息，但是每隔5分钟写一次数据。之所以这样做是为了避免产生过多的小文件。影响集群的性能。](https://github.com/noonecare/spark/tree/master/Hello%20Kafka)。
