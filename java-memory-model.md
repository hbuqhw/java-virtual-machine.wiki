## method area
## program counter register
1. thread local memory
2. 当前线程所执行的字节码的行号指示器
## heap
1. 所有线程共享的一块数据区域
2. 虚拟机启动的时候创建
3. 此内存的唯一目的就是存放对象实例
4. 
## stack
vm stack ,native method stack 都是描述的方法执行的内存模型
* vm stack
1. thread local memory
2. 描述java方法执行的内存模型
* native method stack
1. 描述native方法执行的内存模型