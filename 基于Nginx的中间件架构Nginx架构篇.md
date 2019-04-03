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