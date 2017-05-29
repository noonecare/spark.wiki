akka 是 scala 标准的并发库。scala 隐藏了 thread, 抽象出 actor(类似于一个邮箱)， 通过 actor 之间收发 message 来完成 thread 之间的 communication(synchronize)。

akka 中重要的概念以及问题：

- actor
> - 如何向 actor 发送 message。 阻塞地发送，非阻塞地发送
> - 邮箱能有多大
> - 如何创建 actor
> - properties of an Actor


- Find Your Actor
> - Actor Reference, Path and Address: 

- message
> - [message 是传递给 ActorRef 的，不是传给 Actor 的](https://stackoverflow.com/questions/20497670/value-is-not-a-member-of-actor)
> - 任何类型的数据都可以成为 message
> - 常常用 case class 类型的数据作为 message


- scheduler
> - 如何实现 actor　之间的调度，比如优先级的问题


- ActorLogging

- Futures
- Actor references


- Supervisor
- Router
- Dispatcher and MailBox
- NetWork IO 
- Multi-Node and Remote Actors
- Agents
- DataFlow
- 

**Program reactively**

- Test && Debug

