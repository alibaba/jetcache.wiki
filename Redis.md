使用spring boot，依赖com.alicp.jetcache:jetcache-starter-redis，否则依赖com.alicp.jetcache:jetcache-redis

# YML配置
```
jetcache: 
  remote:
    default:
      type: redis
      keyConvertor: fastjson
      poolConfig:
        minIdle: 5
        maxIdle: 20
        maxTotal: 50
      host: ${redis.host}
      port: ${redis.port}
      defaultExpireInMillis: 10000
```

# 获取JedisPool
如果需要直接操作JedisPool，可以通过以下方式获取
```java
        @Bean(name = "defaultPool")
        @DependsOn("redisAutoInit")
        public JedisPoolFactory defaultPool() {
            return new JedisPoolFactory("remote.default");
        }
```
然后可以直接使用
```java
@JedisPool
private JedisPool defaultPool;
```


# Builder API
如果不通过@CreateCache和@Cached注解，可以通过下面的方式创建RedisCache。通过注解创建的缓存会自动设置keyPrefix，这里是手工创建缓存，对于远程缓存需要设置keyPrefix属性，以免不同Cache实例的key发生冲突。
```java
        GenericObjectPoolConfig pc = new GenericObjectPoolConfig();
        pc.setMinIdle(2);
        pc.setMaxIdle(10);
        pc.setMaxTotal(10);
        JedisPool pool = new JedisPool(pc, "localhost", 6379);

        Cache<Long,OrderDO> orderCache = RedisCacheBuilder.createRedisCacheBuilder()
                .keyConvertor(FastjsonKeyConvertor.INSTANCE)
                .valueEncoder(JavaValueEncoder.INSTANCE)
                .valueDecoder(JavaValueDecoder.INSTANCE)
                .jedisPool(pool)
                .keyPrefix("orderCache")
                .expireAfterWrite(200, TimeUnit.SECONDS)
                .buildCache();
```
