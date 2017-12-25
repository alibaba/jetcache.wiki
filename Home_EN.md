## Introduce
Features of JetCache:
1. Operate cache through unique Cache API. There are four implements: ```RedisCache```, ```TairCache```(not open source on github), ```CaffeineCache``` (in memory), a simple ```LinkedHashMapCache``` (in memory).
1. Create ```Cache``` instance using annotation
1. Cache method result using annotation
1. Support two level or multi level cache
1. Auto collect access statistics for Cache instance and method cache
1. Auto Refresh (2.2+)
1. Asynchronous access using Cache API (2.2+, with redis lettuce client)

## Requirements
1. JDK1.8
1. Spring Framework4.0.8+ (optional, with annotation support)
1. Spring Boot1.1.9+ (optional)


## Documents
* [Getting Started](GettingStarted_EN)
* [Basic Cache API](CacheAPI)
* [Initiate ```Cache``` instance using @CreateCache annotation](CreateCache)
* [Create method cache using @Cached annotation](Cached)
* [Configuration details](Config)
* [Advanced Cache API](AdvancedCacheAPI)
* Redis support (using either of bellows)
  * [Using jedis client](RedisWithJedis)
  * [Using lettuce client](RedisWithLettuce)
* [In-memory ```Cache``` implements: LinkedHashMapCache and CaffeineCache](Embedded)
* [Statistics](Stat)
* [Builder API](Builder): If you do not use Spring Framework or want to construct ```Cache``` instance by hand coding

## which artifact should I use?
* jetcache-anno-api: define annotation and constants, no transitive dependencies. If you want to add JetCache annotation to your API artifact without introduce a lot of dependencies, you use jetcache-anno-api. 
* jetcache-core: core api, configuration ```Cache``` instance by hand coding. It also provide two in-memory implementations ```LinkedHashMapCache``` and ```CaffeineCache```. It does not depends on Spring.
* jetcache-anno: @CreateCache and @Cached annotation implements.
* jetcache-redis: redis support using jedis client.
* jetcache-redis-lettuce (JetCache2.3+): redis support using lettuce client, implements JetCache asynchronous API.
* jetcache-starter-redis: Spring Boot style starter for redis using jedis.
* jetcache-starter-redis-lettuce (JetCache2.3+): Spring Boot style starter for redis using lettuce.