端点类
-----
端点类标识着通信两端的信息。建立了端点类才能进行通信。

>端点的信息
>>>>**hostname:port**

不同的协议有不同的端点类
##TCP
```cpp
ip::tcp::endpoint ep1;
ip::tcp::endpoint ep2(ip::tcp::v4(), 80);                         // 服务端端点的构造方式
ip::tcp::endpoint ep3( ip::address::from_string("127.0.0.1), 80);
```