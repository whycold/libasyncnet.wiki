一、编译

1、操作系统：ubuntu

2、依赖库安装

（1）sudo apt-get install libssl-dev libcrypto++-dev

（2）因为框架支持了thrift协议，故要安装thrift库，安装方法可看官网教程：http://thrift.apache.org/docs/install/

3、最后在工程目录下直接make即可。

二、样例

    test目录是使了该网络库的样例，代码很简单，直接make即可编择。

    生成的两个可执行程序：demo_client_d和demo_server_d。其中demo_server_d是基于该网络库搭建的服务，支持thrift和console协议，demo_client_d是客户端，发给请求给demo_server_d，用于测试demo_client_d。

三、扩展自定义协议

（1）继承ITcpProcessor类，并实现对应的方法，具体可参考thrift协议的实现：thriftprotocolprocessor类

（2）在server.h和server.cpp，添加对应的server，具体可参考thrift的server实现：ThriftServer类
   