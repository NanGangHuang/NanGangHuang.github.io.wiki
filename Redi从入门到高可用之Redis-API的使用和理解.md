## 通用命令

*  通用命令

   + keys
   
   ```py
   keys * 
   #遍历所有key
   
   keys [pattern]
   #便历所有key
   ```
   **keys命令一般不再生产环境使用**

   + dbsize

   ```py
   dbsize
   #计算key的总数
   ```

   + exists key
   
   ```py
   exists key
   #检查key是否存在
   ```
   + del key [key ...]
   
   + expire key seconds

   + type key 

*  数据结构和内部编码

*  单线程架构