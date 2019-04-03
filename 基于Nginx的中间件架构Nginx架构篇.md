## Nginx常见问题

*  相同server_name多个虚拟主机优先级访问
   
   按照文件的顺序

*  location匹配优先级
   
   > =     进行普通字符精确匹配，也就是完全匹配   
   > \~\\\~*  表示执行一个正则匹配（），\~*区分大小写   
   > ^\~    表示普通字符匹配，使用前缀匹配  
   
   

*  try_files使用

   按顺序检查文件是否存在

   ```py
   location / {
      try_files $uri $uri/ /index.php;
   }
   ```

*  Nginx的alias和root区别

   ```py
   #root
   location /request_path/image/ {
       root /local_path/image/;
   }

   #浏览器访问地址：http://www.imooc.com/request_path/image/cat.png
   #本地文件存储位置：/local_path/image/request_path/image/cat.png
   ```

   ```py
   #alials
   location /request_path/image/ {
       root /local_path/image/;
   }

   #浏览器访问地址：http://www.imooc.com/request_path/image/cat.png
   #本地文件存储位置：/local_path/image/cat.png
   ```

*  用什么方法传递用户的真实IP

   ![](https://nanganghuang.github.io/image/Snipaste_2019-04-03_10-35-38.png)

*  Nginx常见错误码
   
   `Nginx: 413 Request Entity Too Large`

   1、用户上传文件限制 `client_max_body_size`

   `502 bad gatway`

   2、后端服务无响应

   `504 Gateway Time-out`

   3、后端服务执行超时

   `403` ： 访问被拒绝

   `404` ： 文件没找到

   `400` ： 请求参数错误

## Nginx性能优化

*  性能优化考虑点
   
*  压测工具ab

   + 安装

     `yum install httpd-tools`

   + 使用

     ab -n 2000 -c 2 http://127.0.0.1/
     -n 总的请求数
     -c 并发数
     -k 是否开启长连接

*  系统与Nginx性能优化

   

   