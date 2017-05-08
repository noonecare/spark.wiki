scala 和 java 一样是在 JVM 上执行的。
scala load class 的方式和 java 完全一样。


### java 用 classLoader 来 load class。 默认的 class loader 有三个

- Bootstrap Class Loader
> - 最顶层的 class loader 没有 parent
> - 负责加载JDK中的核心类库，如：rt.jar、resources.jar、charsets.jar等
> - ${JAVA_HOME}/jre/lib 和 ${JAVA_HOME}/jre/classes

- Extension Class Loader
> - ${JAVA_HOME}/jre/lib/ext/

- App Class Loader
> -cp 目录下的所有 jar 和 class
> - 得到当前的 ClassLoader, 特别是得到[当前的 cp 目录下的文件]()

### Class Loader 是如何引入类的

引入一个class 时，首先交给当前 Class Loader 的 parent(也是个 Class Loader) ， 如果 parent class parent 发现已经找到过这个类，那么停止。如果没有交给 parent 的 parent, 知道找到 Bootstrap Class Loader, 如果发现没有找到过这个类，那么 Boostrap Class 加载这个类，能加载的话，加载这个类；如果加载不了，交给 Extension Class Loader 加载，同理能加载加载，加载不了交给之前把加载任务交给 Extension ClassLoader 去加载，依次类推。如果最后还是加载不了，报 Class Not Found 错。

这个方式成为**双亲委托**

 