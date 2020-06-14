#### [JUnit测试 & Assert 断言类型](https://www.yiibai.com/junit/junit-assertions.html#article-start)

| **断言**                                                     | **描述**                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| void assertEquals([String message], expected value, actual value) | 断言两个值相等。值可能是类型有 int, short, long, byte, char or java.lang.Object. 第一个参数是一个可选的字符串消息 |
| void assertTrue([String message], boolean condition)         | 断言一个条件为真                                             |
| void assertFalse([String message],boolean condition)         | 断言一个条件为假                                             |
| void assertNotNull([String message], java.lang.Object object) | 断言一个对象不为空(null)                                     |
| void assertNull([String message], java.lang.Object object)   | 断言一个对象为空(null)                                       |
| void assertSame([String message], java.lang.Object expected, java.lang.Object actual) | 断言，两个对象引用相同的对象                                 |
| void assertNotSame([String message], java.lang.Object unexpected, java.lang.Object actual) | 断言，两个对象不是引用同一个对象                             |
| void assertArrayEquals([String message], expectedArray, resultArray) | 断言预期数组和结果数组相等。数组的类型可能是 int, long, short, char, byte or java.lang.Object. |



#### [Gradle](https://www.cnblogs.com/hellxz/p/helloworld-gradle.html) [Gradlew](https://docs.gradle.org/current/userguide/gradle_wrapper.html)

``` shell
$ gradle init
$ gradle build/booWar
$ gradle compile/api/implementation
```



#### [错误与异常类型](https://blog.csdn.net/liujun13579/article/details/7742359)

错误类型：语法错误、运行时错误、逻辑错误
Throwable分为Error和Exception
Exception分为RuntimeError和非运行时异常

| 常见Error名         | 用途         |
| ------------------- | ------------ |
| LinkageError        | 动态链接失败 |
| VirtualMachineError | 虚拟机错误   |
| AWTError            | AWT错误      |

| 常见运行时异常名                | 用途                                                         |
| ------------------------------- | ------------------------------------------------------------ |
| ArithmeticException             | 数学运算异常，比如除数为零的异常                             |
| IndexOutOfBoundsException       | 下标越界异常，比如集合、数组等                               |
| ArrayIndexOutOfBoundsException  | 访问数组元素的下标越界异常                                   |
| StringIndexOutOfBoundsException | 字符串下标越界异常                                           |
| ClassCaseException              | 类强制转换异常                                               |
| NullPointerException            | 当程序试图访问一个空数组中的元素，或访问一个空对象中的方法或变量时产生的异常。 |

| 常见非运行时异常名     | 用途                                    |
| ---------------------- | --------------------------------------- |
| ClassNotFoundException | 指定类或接口不存在的异常                |
| IllegalAccessException | 非法访问异常                            |
| IoException            | 输入输出异常                            |
| FileNotFoundException  | 找不到指定文件的异常                    |
| ProtocolException      | 网络协议异常                            |
| SocketException        | Socket操作异常                          |
| MalformedURLException  | 统一资源定位符（URL）的格式不正确的异常 |

#### Serilizable与[Transient](https://www.cnblogs.com/lanxuezaipiao/p/3369962.html)

Transient关键字使Serilizable接口中的属性不会被序列化。

