ASIO 笔记
=======
##命名空间
所有的类、函数都在`boost::asio`中。程序开始处可以：
```cpp
using boost::asio;
```
后面笔记中不再加这个命名空间的前缀。
##协议
基于IP协议，集成了三个已经实现的协议：
- TCP
- UDP
- ICMP

