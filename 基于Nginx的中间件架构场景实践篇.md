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

*  扩展Nginx压缩模块
   
   `http_gzip_static_module` - 预读gzip功能
   `http_gunzip_module` - 应用支持gunzip的压缩方式

*  实战配置

   ```py

   #请求路径以这些后缀结束
   location ~ .*\.(jpg|gif|png)$ {
        #gizp on;
        #gizp_http_version 1.1;
        #gizp_comp_level 2;
        #gizp_types text/plain application/javascript application/x-javascript text/css application/xml text/javascript 
    application/x-httpd-php image/jpeg image/gif image/png;
        root /opt/app/code/images;
    }
    
    location ~ .*\.(txt|xml)$ {
        #gizp on;
        #gizp_http_version 1.1;
        #gizp_comp_level 1;
        #gizp_types text/plain application/javascript application/x-javascript text/css application/xml text/javascript 
     application/x-httpd-php image/jpeg image/gif image/png;

     }
     
     #目录以download开头
     location ~ ^/download {
        gzip_static on;
        tcp_nopush on;
        root /opt/app/code;
     }

   ```

## 浏览器缓存

   HTTP协议定义的缓存机制（如：Expires;Cache-control等）  
   
*  校验过期机制

   |校验是否过期|Expires,Cache-Control(max-age)|
   |------|------|
   |协议中Etag头信息校验|Etag|
   |Last-Modified头信息校验|Last-Modified|

   如图：

   ![](https://nanganghuang.github.io/image/2019-03-25.png)

*  配置语法 - expires
   
   添加Cache-Control,Expires头

   ```py
   Syntax: expires [modified] time;
           expires epoch | max | off;
   Default: expires off;
   Context: http,server,location,if in location
   ```
   
   ```py
   # 示例
   location ~ .*\.(htm|html)$ {
        expires 24h; # 缓存24小时之后过期
        root /opt/app/code;
     }
   ```
   

## Nginx跨域访问
 
*  Nginx如何允许跨域访问

   ```py
   Syntax: add_header name value [always];
   Default: ---
   Context:http,server,location,if in location
   ```
   
   ```py
   # 示例
   location ~ .*\.(htm|html)$ {
        # add_header Access-Control-Allow-Origin http://www.jesonc.com
        # add_header Access-Control-Allow-Methods GET,POST,PUT,DELETE,OPTIONS;
        root /opt/app/code;
     }
   ```


