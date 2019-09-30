## 并发编程指南 -- 先行发生原则
### 并发编程的困扰
并发问题的根源因为内存模型中存在线程缓存，缓存和主存和其他缓存之间的不一致，导致了不同线程之间的数据发生混乱。因此需要协调好各个线程的缓存一致性，于是先行发生原则就是用来提供一个协议，通过这个协议我们可以保证多线程执行逻辑正确。
### 先行发生原则
* java

1. 单个线程按照逻辑先后决定happen before
2. 一个锁的解锁happen before后续的加锁
3. volatile变量的写happen before后续的读
4. 传递性
5. 线程的启动happen before线程中的任意操作
6. 线程a join 线程b，线程b的任意操作happen before join返回

* go

1. 单个goroutine内部代码逻辑的先后顺序决定happen before顺序
2. package a import package b , b'init happen before a'init
3. goroutine create happen before excute
4. send to channel happen before receive
5. channel closing happen before zero receive
6. receive from unbuffer channel happen before send completes
7. kth receive happen before k+Cth send completes
8. unlock happen before next lock
9. once.do hanppen before any once call return
