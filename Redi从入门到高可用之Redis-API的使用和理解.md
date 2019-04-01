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
   
   ```py
   del key 
   #删除指定key-value
   ```

   + expire key seconds

   ```py
   expire key seconds
   #key在seconds秒后过期

   ttl key
   #查看key剩余的过期时间
   ```   

   + type key 
   ```py
   type key
   #返回key的类型
   #string,hash,list,set,zset
   ```

   |命令|时间复杂度|
   |------|------|
   |keys|O(n)|
   |dbsize|O(1)|
   |del|O(1)|
   |exists|O(1)|
   |expire|O(1)|
   |type|O(1)|

*  数据结构和内部编码

*  单线程架构