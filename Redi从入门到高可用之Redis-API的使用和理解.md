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

*  string

   ```py
   get key
   #获取key对应的value
   
   set key value
   #设置key-value
   
   del key
   #删除key-value
   ```

   ```py
   incr key
   #key自增1，如果key不存在，自增后get(key)=1

   decr key
   #key自减1，如果key不存在，自减后get(key)=-1
   
   incrby key k 
   #key自增k,如果key不存在，自增后get(key)=k

   decr key k
   #key自减k,如果key不存在，自减后get(key)=-k
   ```

   
   ```py
   set key value
   #不管key是否存在，都设置
   
   setnx key value
   #key不存在，才设置
   
   set key value xx
   #key存在，才设置
   ```

   ```py
   mget key1 key2 key3 ...
   #批量获取key,原子操作

   mset key1 value1 key2 value2 key3 value3
   #批量设置key-value   
   ```

   ```py
   getset key newvalue
   #set key newvalue并返回旧的value
   
   append key value
   #将value追加到旧的value

   strlrn key
   #返回字符串的长度（注意中文）
   ```

