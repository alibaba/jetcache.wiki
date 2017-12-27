[English](Home_EN)

## 简介
JetCache可以
1. 通过更简单易用的统一API对缓存进行操作，屏蔽缓存实现的底层差异。当前有四个实现，```RedisCache```、```TairCache```（此部分未在github开源）、```CaffeineCache```(in memory)和一个简易的```LinkedHashMapCache```(in memory)。
1. 通过注解方式创建并配置```Cache```实例
1. 通过注解方式为方法添加缓存，即缓存方法的结果
1. 支持两级甚至多级缓存
1. 自动对各个```Cache```实例和方法缓存的访问数据进行统计
1. 自动刷新（2.2）
1. 异步接口（2.2，使用redis的lettuce客户端）

## 要求
JetCache需要JDK1.8、Spring Framework4.0.8以上版本。Spring Boot为可选，需要1.1.9以上版本。如果不使用注解（仅使用jetcache-core），Spring Framework也是可选的，此时使用方式与Guava/Caffeine cache类似。

## 文档目录
* [快速入门](GettingStarted)
* [基本Cache API](CacheAPI)
* [通过@CreateCache注解创建```Cache```实例](CreateCache)
* [通过@Cached注解实现方法缓存](Cached)
* [配置详解](Config)
* [高级Cache API](AdvancedCacheAPI)
* Redis支持(两种redis客户端二选一即可)
  * [使用jedis客户端连接redis](RedisWithJedis)
  * [使用lettuce客户端连接redis](RedisWithLettuce)
* [内存缓存```LinkedHashMapCache```和```CaffeineCache```](Embedded)
* [统计](Stat)
* [Builder](Builder)：未使用Spring4（或未使用Spring）的时候，或通过Builder手工构造```Cache```

## 依赖哪个jar？
* jetcache-anno-api：定义jetcache的注解和常量，不传递依赖。如果你想把Cached注解加到接口上，又不希望你的接口jar传递太多依赖，可以让接口jar依赖jetcache-anno-api。
* jetcache-core：核心api，完全通过编程来配置操作```Cache```，不依赖Spring。两个内存中的缓存实现```LinkedHashMapCache```和```CaffeineCache```也由它提供。
* jetcache-anno：基于Spring提供@Cached和@CreateCache注解支持。
* jetcache-redis：使用jedis提供Redis支持。
* jetcache-redis-lettuce（需要JetCache2.3以上版本）：使用lettuce提供Redis支持，实现了JetCache异步访问缓存的的接口。
* jetcache-starter-redis：Spring Boot方式的Starter，基于Jedis。
* jetcache-starter-redis-lettuce（需要JetCache2.3以上版本）：Spring Boot方式的Starter，基于Lettuce。

