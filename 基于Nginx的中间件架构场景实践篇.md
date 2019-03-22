## 静态资源服务场景-CDN

*  配置语法-文件读取
   
   ```py
   Syntax:sendfile on | off
   Default:sendfile off;
   Context:http,server,location,if in location   
   ```

   引读: -with-file-aio 异步文件读取

*  配置语法-tcp_nopush

   ```py
   Syntax:tcp_nopush on | off;
   Default:tcp_nopush off;
   Context:http,server,location
   ```

   作用：sendfile开启的情况下，提高网络包的传输效率

*  配置语法-tcp-nodelay
   
   ```py
   Syntax: tcp_nodelay on | off;
   Default:tcp_nodelay on;
   Context:http,server,location
   ```

   作用:keepalive连接下，提高网络包的传输实时性

*  配置语法-压缩
   
   ```py
   Syntax:gzip on |off;
   Default:gzip off;
   Context:http,server,location,if in location
   ```

   ```py
   #压缩比
   Syntax:gzip_comp_level level;
   Default:gzip_comp_level 1;
   Context:http,server,location
   ```

   ```py
   # 控制gzip http协议的版本
   Syntax: gzip_http_version 1.0|1.1;
   Default:gzip_http_version 1.1;
   Context:http,server,location   
   ```

   作用：压缩数据

