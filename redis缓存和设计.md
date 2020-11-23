# 缓存穿透
   缓存穿透就是查询了一个根本不存在的数据，不论是缓存中还是数据库中都不会命中，这样就会不断请求后台数据库，那么redis就失去了保护后端数据库的作用了。
## 缓存穿透造成的原因
  1.可能是人为恶意攻击、爬虫等造成大量空命中；
  2.或许是本省业务代码的问题或数据的问题。
## 缓存穿透怎么解决
### 1.缓存空对象
  若查询数据缓存中为空，此时到数据库中查询，数据库中也为空的话在redis中存储该key值为空，并设置过期时间。
### 2.布隆过滤器
  布隆过滤器
  使用Redisson实现布隆过滤器，首先引入依赖
   `<dependency>
     <groupId>org.redisson</groupId>
     <artifactId>redisson</artifactId>
     <version>3.6.5</version>
   </dependency>`
   实例伪代码：
   使用过滤器前需要提前把所有数据存储到布隆过滤器中
# 缓存击穿
  缓存中的大批数据在同一时间同时过期失效，大量的请求会穿过redis直接请求数据库可能会导致数据库挂掉，可以设置过期时间为不同的值，比如new Random().nextInt(300)  + 300(300至600之间的随机数)
# 缓存雪崩
## 什么是缓存雪崩？
   缓存雪崩就是redis宕机或承受不住时，大量的请求直接打向后端存储层。
## 如何预防缓存雪崩？
1. 实现redis的高可用，使用哨兵redis sentinel或集群模式redis cluster；
2. **依赖后端隔离组件实现后端限流熔断降级**
3. 提前演练，预设定各种情况的处理方案
# 热点缓存key重建优化
  热点key失效的同时，又有非常多的请求并发，会有许多的线程同时重建缓存key，若此时这个key数据的计算又异常复杂比如复杂sql、多次IO、多个依赖等，会使后端的压力瞬间增加。
## 如何优化？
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
  

