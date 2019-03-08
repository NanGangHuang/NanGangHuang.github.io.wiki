## TCP/IP 的分层管理
*  TCP/IP协议族按层次分为以下四层：应用层、传输层、网络层和数据链路层。

   * 应用层  
     应用层决定了向用户提供应用服务时通信的活动。  
     > 应用服务：  

     协议族内预存了各类通用的应用服务。比如，FTP（File Transfer Protocol，文件传输协议）和 DNS（Domain Name System，域名系统）服务就是其中两类。 HTTP 协议也处于该层。

   * 传输层  
     传输层对上层应用层，提供处于网络连接中的两台计算机之间的数据传输。
     > 协议

     在传输层有两个性质不同的协议：TCP（Transmission Control Protocol，传输控制协议）和 UDP（User Data Protocol，用户数据报协议）。

   * 网络层
     网络层用来处理在网络上流动的数据包。数据包是网络传输的最小数据单位。该层规定了通过怎样的路径（所谓的传输路线）到达对方计算机，并把数据包传送给对方。

   * 链路层（又名数据链路层，网络接口层）
     用来处理连接网络的硬件部分。


## URI与URL
   
   > URL(Uniform Resource Identifier,统一资源标识符)

   > URI（统一资源标识符）相比，我们更熟悉 URL（Uniform Resource Locator，统一资源定位符）
