* 2.5.11 (2019-01-20)
    * Fix dulipcated init with lettuce 4
    * Fix dead lock with @CachePenetrationProtect in some conditions
    * Fix duplicated aop proxy in some conditions (multi advisor)
* 2.5.10.1 (2018-12-13)
    * bug fix: CacheResultCode returned in RedisLettuceCache.PUT_ALL method is not correct (allways SUCCESS).
    * bug fix: cacheNullValue doesn't work for CacheType.BOTH in Cached annotation.
* 2.5.9 (2018-10-19)
    * async operation timeout support for lettuce
    * fast fail setting for RedisLettuceAutoConfiguration
    * compatibility for Java 11 during build process
* 2.5.8 (2018-10-16)
    * Compatibility for SpringFramework 5.1
* 2.5.7 (2018-09-10)
    * LoadingCache use batch update when penetration protect is disabled
    * Add multi support to @CacheInvalidate and @CacheUpdate
* 2.5.6 (2018-08-04)
    * Fix compatibility between JavaValueDecoder and spring boot dev tools
* 2.5.5 (2018-07-08)
    * Fix bug with expireAfterAccess config
* 2.5.4 (2018-06-30)
    * Fix problem: read from slave of a cluster
* 2.5.3 (2018-06-24)
    * Support read from slave for lettuce
    * Fix spring boot placeholder problem (#99) 
    * Fix compatibility with spring boot dev tools
    * Add jetcache.enableMethodCache property
* 2.5.2 (2018-05-30)
    * Eliminate the warning log : "jetcache REMOVE return unexpected code: NOT_EXISTS"
* 2.5.1 (2018-05-15)
    * Add postCondition to @Cached
    * @CacheUpdate and @CacheInvalidate now support reference method result in SpEL script
    * Fix bug in LoadingCache that method getAll does not respect to cacheNullValue config
    * Fix bug that null value put into cache when value script of @CacheUpdate evaluate fails
    * Optimize memory performance of JavaValueEncoder and KryoValueEncoder
    * Fix scope of JUnit4
* 2.5.0 (2018-05-06)
    * Compatibility Note: ClassCastException may occurs when upgrade directly from versions <=2.3.3 and MultiLevelCache(or cacheType=CacheType.BOTH) is used. To solve this problem, upgrade to 2.4.4 and deploy it to product env first, then upgrade to 2.5.0 or above. 
    * Add penetration protect feature. Only one thread execute loader when cache miss. Add @CachePenetrationProtect. Affected methods include *AbstractCache#computeIfAbsent*, *LoadingCache#get*, *LoadingCache#getAll*.
    * Allow set *expire* of local and remote sub cache respectively, in MultiLevelCache. Add *useExpireOfSubCache* to MultiLevelCache, add *localExpire* to @Cached and @CreateCache. This may break remote value compatibility of MultiLevelCache, version <=2.3.3
    * Annotations on sub classes will override annotations on interfaces and super class.
    * Add targetClass to *NameGenerator.generateCacheName*, see #46
    * Update minor version of dependencies
* 2.4.4 (2018-03-28)
    * Automatically detect encode type before decode, so no error occurs after changing encoder/decoder for a remote cache.
    * Add useIdentityNumber option to Encoder/Decoder
    * Support using a Spring bean as KeyConvertor/ValueEncoder/ValueDecoder
    * Add CacheNameGenerator, now you can customize your own CacheNameGenerator by overwriting SpringConfigProvider
    * Fix bug: configProvider in CacheContext is not init properly
    * Add areaInCacheName in GlobalCacheConfig
* 2.4.3 (2018-03-19)
    * Optimise cache refresh with MultiLevelCache.
    * Override close method for MultiLevelCache.
* 2.4.2 (2018-03-16)
    * fix #27, @CacheRefresh doesn't work if cacheType=CacheType.BOTH
    * fix duplicated statistic of load count in method cache
* 2.4.1 (2018-02-06)
    * add @CacheRefresh for automatically refresh method cache using annotation; remove unless attribute from @Cached
    * bugfix: fix type bug in asynchronous API in 2.4.0 and 2.3.4
    * bugfix: cacheNullValue config in RefreshCache does not work
* 2.3.5 (2018-02-06)
    * bugfix: fix type bug in asynchronous API in 2.4.0 and 2.3.4
    * bugfix: cacheNullValue config in RefreshCache does not work
* 2.4.0 (2018-01-30)
    * introduce @CacheInvalidate and @CacheUpdate for removing or updating method cache
    * @Cached support specify key using SpEL in "key" attribute
    * bugfix: ClassCastException occurs when different application server connect to same remote cache server using different cacheType(CacheType.REMOTE or CacheType.BOTH).
* 2.3.4 (2018-01-30)
    * bugfix: ClassCastException occurs when different application server connect to same remote cache server using different cacheType(CacheType.REMOTE or CacheType.BOTH).
* 2.3.3 (2018-01-11)
    * optimise auto refresh
    * Simplify tryLock implementation and enhance retry mechanism, add 3 parameters to CacheConfig: tryLockUnlockCount, tryLockInquiryCount, tryLockLockCount
* 2.3.2 (2018-01-05)
    * bypass local cache when refresh in a MultiLevelCache instance
    * fix issue #25 : putIfAbsent issue in CaffeineCache and LinkedHashMapCache
* 2.3.1 (2017-12-04)
    * set class scope ConfigTree to public
* 2.2.2 (2017-12-04)
    * set class scope ConfigTree to public
* 2.3.0 (2017-11-24)
    * support lettuce 5 in artifact jetcache-redis-lettuce and jetcache-starter-redis-lettuce
    * rename old artifact jetcache-redis-luttece,jetcache-starter-redis-luttece to jetcache-redis-lettuce4,jetcache-starter-redis-lettuce4 to provide lettuce 4 support
    * fix all misspell of "lettuce" in package name, class name and config
    * update dependencies: spring 4.3.7 -> 4.3.12, boot 1.5.2 -> 1.5.8, fastjson 1.2.32 -> 1.2.41, mvel 2.3.1 -> 2.4.0, kryo 4.0.0 -> 4.0.1, caffeine 2.5.2 -> 2.6.0
* 2.2.1 (2017-11-22)
    * If sub cache has a loader, MultiLevelCache will throw a CacheConfigException during construction
    * Fix problems when spring boot version <= 1.2.X
    * Compatible with Spring Boot 2.0.0.M6
    * Update lettuce to 4.4.2 and fix misspell "lettuce" in configuration
* 2.1.8 (2017-11-22)
    * Fix problems when spring boot version <= 1.2.X
    * unwrap method in class RedisCache now work with parameter Pool.class and RedisSentinelPool.class
* 2.2.0 (2017-09-01)
    * unwrap method in class RedisCache now work with parameter Pool.class and RedisSentinelPool.class
    * add direct jedis dependency for jetcache-starter-redis
    * coverage tools integration
* 2.1.7 (2017-06-12)
    * declare beanDependencyManager bean in static way to eliminate warning log during startup
* 2.2.0.Beta4 (2017-06-12)
    * declare beanDependencyManager bean in static way to eliminate warning log during startup
* 2.1.6 (2017-6-12)
    * fix compatible problem with Spring(<=4.2) in jetcache 2.1.5
* 2.2.0.Beta3 (2017-06-12)
    * fix compatible problem with Spring(<=4.2) in jetcache 2.1.5, 2.2.0.Beta1, 2.2.0.Beta2
* 2.2.0.Beta2 (2017-06-08)
    * MultiLevelCache now supports unwrap method
    * optimise RefreshCache
* 2.2.0.Beta1 (2017-06-05)
    * support redis luttece client
    * introduce asynchronous cache API (when using luttece)
    * introduce auto load (read through) and auto refresh features
    * add timeUnit attribute to @Cached and @CreateCache
    * some internal API refactor
* 2.1.5 (2017-05-08)
    * fix issue #5 : exception occurs when invoking @Cached method in @PostConstruct method with Spring Boot
* 2.1.4 (2017-04-27)
    * fix bug with redis auto configuration when using sentinel.
    * update spring boot dependency to 1.5.2