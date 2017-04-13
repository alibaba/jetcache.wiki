本地缓存当前有两个实现。如果自己用Cache API或者使用@CreateCache，可以不指定keyConvertor，此时本地缓存使用equals方法来比较key。如果使用方法缓存（@Cached），必须指定keyConvertor。

# LinkedHashMapCache
LinkedHashMapCache是JetCache中实现的一个最简单的Cache，使用LinkedHashMap做LRU方式淘汰。
```java
Cache<Long, OrderDO> cache = LinkedHashMapCacheBuilder.createLinkedHashMapCacheBuilder()
                .limit(100)
                .expireAfterWrite(200, TimeUnit.SECONDS)
                .buildCache();
```

# CaffeineCache
caffeine cache的介绍看[这里](https://github.com/ben-manes/caffeine)，它是guava cache的后续作品。
```java
Cache<Long, OrderDO> cache = CaffeineCacheBuilder.createCaffeineCacheBuilder()
                .limit(100)
                .expireAfterWrite(200, TimeUnit.SECONDS)
                .buildCache();
```

目前JetCache中的CaffeineCache使用了Caffeine本身的超时清除机制，因此如果需要在put类方法的时候指定超时时间，这个时间不能比构建Cache时指定的超时时间长。举例来说expireAfterWrite(200, TimeUnit.SECONDS)设置Cache的超时时间为200秒，那么调用put(key,value,300,TimeUnit.SECONDS)后，该key的生存时间还是不会超过200秒。如果使用LinkedHashMapCache则没有这个问题。

