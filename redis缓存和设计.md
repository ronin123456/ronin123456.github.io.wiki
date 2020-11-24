## 缓存穿透
   缓存穿透就是查询了一个根本不存在的数据，不论是缓存中还是数据库中都不会命中，这样就会不断请求后台数据库，那么redis就失去了保护后端数据库的作用了。
### 缓存穿透造成的原因
  1.可能是人为恶意攻击、爬虫等造成大量空命中；
  2.或许是本省业务代码的问题或数据的问题。
### 缓存穿透怎么解决
** 1.缓存空对象**
  若查询数据缓存中为空，此时到数据库中查询，数据库中也为空的话在redis中存储该key值为空，并设置过期时间。
**2.布隆过滤器**
  布隆过滤器
  使用Redisson实现布隆过滤器，首先引入依赖
   `<dependency>
     <groupId>org.redisson</groupId>
     <artifactId>redisson</artifactId>
     <version>3.6.5</version>
   </dependency>`
   实例伪代码：
   使用过滤器前需要提前把所有数据存储到布隆过滤器中
## 缓存击穿
  缓存中的大批数据在同一时间同时过期失效，大量的请求会穿过redis直接请求数据库可能会导致数据库挂掉，可以设置过期时间为不同的值，比如new Random().nextInt(300)  + 300(300至600之间的随机数)
## 缓存雪崩
### 什么是缓存雪崩？
   缓存雪崩就是redis宕机或承受不住时，大量的请求直接打向后端存储层。
### 如何预防缓存雪崩？
1. 实现redis的高可用，使用哨兵redis sentinel或集群模式redis cluster；
2. **依赖后端隔离组件实现后端限流熔断降级**
3. 提前演练，预设定各种情况的处理方案
## 热点缓存key重建优化
  热点key失效的同时，又有非常多的请求并发，会有许多的线程同时重建缓存key，若此时这个key数据的计算又异常复杂比如复杂sql、多次IO、多个依赖等，会使后端的压力瞬间增加。
### 如何优化？
  可以加互斥锁，只允许一个线程完成缓存key重建，其他的线程直接获取缓存中的值就好了。
  实例伪代码：
`String get(String key) {
    // 从Redis中获取数据
    String value = redis.get(key);
    // 如果value为空， 则开始重构缓存
    if (value == null) {
        // 只允许一个线程重建缓存， 使用nx， 并设置过期时间ex
        String mutexKey = "mutext:key:" + key;
        if (redis.set(mutexKey, "1", "ex 180", "nx")) {
             // 从数据源获取数据
            value = db.get(key);
            // 回写Redis， 并设置过期时间
            redis.setex(key, timeout, value);
            // 删除key_mutex
            redis.delete(mutexKey);
        }// 其他线程休息50毫秒后重试
        else {
            Thread.sleep(50);
            get(key);
        }
    }
    return value;
}`

## 开发规范和性能优化
### 键值设计
**key名称设计**
  * 可读性高好管理，例如 业务名称:表名:id，中间用冒号间隔；
  * 保证可读的条件下尽量简洁，key过长占用内存也是非常高的，如果key比较多的话；
  * 一定不要包含特殊字符，例如空格、单双引号、换行等以及其他转义字符一定不要包含。

**value的设计**
  * 杜绝bigkey
    在redis中一个字符串最大可以达到512M，如果是二级数据结构比如hash、list、set、zset可以存储2的32次方减1个数据（大约40亿）。
    redis中一般认为，如果一个字符串value的大小大于10K就被人为是bigkey；
    如果是list等数据结构，一般不允许超过5000个元素。
  * bigkey的危害
    会阻塞redis；获取数据会产生大量的网络流量，造成网络拥挤；过期删除不使用lazyfree-lazy-expire yes 异步删除的话也会造成redis阻塞。
  * 怎样避免bigkey，1.拆分，对于一个存有百万用户的key，可以分段存储；2.要优雅的取数据，只需要取一个或几个数据就不要使用hgetall，可以使用hmget
  * 使用合理的数据结构
    比如用户信息可以使用hash结构，hset user:1 name lucy age 8,而不是使用set user:1:name lucy;set user:1 age 8;
### 命令
 **O(N)命令关注N的数量**
    hgetall、lrange、smembers、zrange、sinte需要确定N，可以使用hscan、sscan、zsscan来代替；
**禁用命令**
    redis线上禁止使用keys、flushall、flushdb命令。
**推荐使用批量操作命令mget、mset和pipeline管道命令来提高效率**
### 客户端
**禁止多个应用使用同一个redis实例** 
**使用连接池，控制连接数量**
****


  

