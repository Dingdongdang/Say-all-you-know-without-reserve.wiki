## 与类型系统紧密相关的反射
### 一个对象的类型
在面向对象的编程中，多态是一个重要特性，这也就要求一个对象有静态类型，同时有实际类型，这样同一个方法调用，实际运行时不同的对象却是不同的实现，这是多态的关键。在java和go中都是如此，每一个对象都有静态类型和实际类型。之前类型系统中关注的都是静态类型，下边的反射关注的是实际类型，静态类型多跟编译器打交道，实际类型多跟虚拟机执行系统打交道。通俗点讲，静态类型决定你编程时能调用哪些方法，实际类型决定了你程序如何运行。
### 何为反射
反射是指程序观察和修改自身结构和行为的能力，对于面向对象语言java和go，反射通常来获取程序中类的相关信息，属性，方法以及接口实现等。
### 使用反射
虽说是高级特性，但是反射使用起来很简单，也很常用
* java
    java中的任何对象都继承Object，Object中实现了getClass方法，所有的反射信息都可以从Class对象中获取，Class类中包含各种各样的方法用来获取运行时的类和对象信息。例如：判断某个对象是不是这个类的实例（和关键字instanceof等价），获取类的方法和属性即使它是私有的，获取类的构造函数，还可以用这个类创造实例等，十分全面。
* go
    go的reflect包提供了和java思想类似的反射方法。常用的反射方法
    1. var.(type) + switch 组合 : 用来判断某个变量是否实现了某个类型或者接口
    2. var.valueOf + Value 组合 : Value和java中的Class类似，几乎涵盖了反射功能所需的数据，例如，类的方法和属性
    3. var.Kind + Kind: 这个获取的是go语言的底层类型，是一个枚举值，而不是用户定义的类型，包括：Slice，Map，Uint，Chan，Struct等

### 最依赖反射的功能 -- 序列化和反序列化

从go源码encoding包里的json序列化和反序列化，来看看反射在其中的使用
#### 把一个对象序列化成json串要做哪些事？

1. 首先有一个入口类，调用入口方法，并且能存储中间结果（一个byte数组）。-- encodeState
2. 通过反射得到对象的Type，根据reflect.Type获取对应的encode方法对象，不同的Type需要不同的encode方法（所有encode方法对象会在sync.Map中缓存）
3. 调用encode方法，得到json序列化后的byte数组，把byte数组写入encodeState。
4. 如果是struct这样的复杂类型，encode方法需要通过反射获取每个field的name，value，type和tag， tag可以用来实现自定义的json序列化（不同类型的field集合也会在sync.Map中缓存），遍历每个field，如果field是指针，先取值，然后再调用field的encode方法
4. 如果是strings, floats, integers, and booleans等简单类型，只需要转成字符串就可以了
5. field全部遍历完，返回encodeState中的byte数组，结束

#### 把一个json串反序列化成对象要做哪些事？
1. 首先有一个入口类，调用入口方法。 -- decodeState
2. 传入[]byte格式的json串，和反序列化的目标对象，初始化decodeState对象，做一些准备工作
3. 通过反射获取目标对象的Type，如果是struct类型，还需要fields信息（不同类型的fields也会在sync.Map中缓存）
4. scan byte数组，通过字符匹配拿到json中的k,v对
5. 对于struct类型，要在fieds数组中找到对应的key，获取field对应的类型reflect.Value，如果field的tag信息对特殊数据做处理（例如；json tag 可以设置在json序列化时将bool类型转换为string类型），再通过reflect.Value的Set方法赋值给目标对象相应的属性；否则递归调用第2步
6. 对于没有嵌套的类型，例如strings, floats, integers, and booleans等，直接通过reflect.Value的Set方法赋值给目标对象
7. 遍历每一对kv，结束
