JetCache2版本的@Cached和@CreateCache等注解都是基于Spring4.X版本实现的，Spring3的支持暂时还没有做（如果非要做应该也可以，可能会需要拉一个专门的独立分支）。

在没有Spring支持的情况下，注解将不能使用。但是可以直接使用JetCache的API来创建、管理、监控Cache，多级缓存也可以使用。

# 创建缓存
创建缓存的操作类似guava/caffeine cache，例如下面的代码创建基于内存的LinkedHashMapCache：
```java
Cache<String, Integer> cache = LinkedHashMapCacheBuilder.createLinkedHashMapCacheBuilder()
                .limit(100)
                .expireAfterWrite(200, TimeUnit.SECONDS)
                .buildCache();
```

创建RedisCache：
```java
GenericObjectPoolConfig pc = new GenericObjectPoolConfig();
        pc.setMinIdle(2);
        pc.setMaxIdle(10);
        pc.setMaxTotal(10);
        JedisPool pool = new JedisPool(pc, "localhost", 6379);
Cache<Long, OrderDO> orderCache = RedisCacheBuilder.createRedisCacheBuilder()
                .keyConvertor(FastjsonKeyConvertor.INSTANCE)
                .valueEncoder(JavaValueEncoder.INSTANCE)
                .valueDecoder(JavaValueDecoder.INSTANCE)
                .jedisPool(pool)
                .keyPrefix("orderCache")
                .expireAfterWrite(200, TimeUnit.SECONDS)
                .buildCache();
```

创建TairCache
```java
TairManager tairManager = ...
Cache<Long, OrderDO> orderCache = TairCacheBuilder.createTairCacheBuilder()
                .keyConvertor(FastjsonKeyConvertor.INSTANCE)
                .valueEncoder(JavaValueEncoder.INSTANCE)
                .valueDecoder(JavaValueDecoder.INSTANCE)
                .tairManager(tairManager)
                .namespace(123456)
                .keyPrefix("orderCache")
                .expireAfterWrite(500, TimeUnit.SECONDS)
                .buildCache();
```

# 多级缓存
通过下面的方式创建多级缓存
```java
Cache memoryCache = ...
Cache redisCache = ...
Cache multiLevelCache = new MultiLevelCache(memoryCache, redisCache);
```
实际上，使用MultiLevelCache可以创建多级缓存，它的构造函数接收的是一个Cache数组（可变参数）。

# 监控统计
如果要对Cache进行监控统计：
```java
Cache orderCache = ...
CacheMonitor orderCacheMonitor = new DefaultCacheMonitor("OrderCache");
Cache<Long, Order> monitedOrderCache = new MonitoredCache(orderCache, orderCacheMonitor);
int resetTime = 1;
boolean verboseLog = false;
DefaultCacheMonitorManager cacheMonitorManager = new DefaultCacheMonitorManager(resetTime, TimeUnit.SECONDS, verboseLog);
cacheMonitorManager.add(orderCacheMonitor);
cacheMonitorManager.start();
```
首先创建一个CacheMonitor，然后使用MonitoredCache把原来的Cache再包装一层，每个DefaultCacheMonitor只能用于一个MonitoredCache。当DefaultCacheMonitorManager启动以后，会使用slf4j按指定的时间定期输出统计信息到日志中（简版输出格式参见[统计](Stat)），DefaultCacheMonitor构造时指定的名字会作为输出时cache的名字。

在组装多级缓存的过程中，可以给每个缓存都用monitor包装一层，这样可以监控每一级的命中情况。

也可以自己对统计信息进行处理，调用下面的构造方法创建DefaultCacheMonitorManager：
```java
public DefaultCacheMonitorManager(int resetTime, TimeUnit resetTimeUnit, Consumer<StatInfo> statCallback)
```
