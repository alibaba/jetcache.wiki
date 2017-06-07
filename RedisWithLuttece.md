redis有多种java版本的客户端，JetCache2.2以前使用jedis客户端访问redis。从JetCache2.2版本开始，增加了对luttece客户端的支持，jetcache的luttece支持提供了异步操作和redis集群支持。

使用luttece访问redis，对应的maven artifact是jetcache-redis-luttece和jetcache-starter-redis-luttece。luttece使用Netty建立单个连接连redis，所以不需要配置连接池。

# spring boot环境下的luttece支持
application.yml文件如下（这里省去了local相关的配置）：
```
jetcache: 
  remote:
    default:
      type: redis.luttece
      keyConvertor: fastjson
      uri: redis://127.0.0.1:6379/
```
如果使用sentinel做自动主备切换，uri可以配置为redis-sentinel://127.0.0.1:26379,127.0.0.1:26380,127.0.0.1:26381/?sentinelMasterId=mymaster

如果是集群：
```
jetcache: 
  remote:
    default:
      type: redis.luttece
      keyConvertor: fastjson
      uri:
        - redis://127.0.0.1:7000
        - redis://127.0.0.1:7001
        - redis://127.0.0.1:7002
```

如果需要直接使用luttece的RedisClient：
```java
@Bean(name = "defaultClient")
@DependsOn(RedisLutteceAutoConfiguration.AUTO_INIT_BEAN_NAME)
public LutteceFactory defaultClient() {
    return new LutteceFactory("remote.default", RedisClient.class);
}
```
然后可以直接使用
```java
@Autowired
private RedisClient defaultClient;
```

# 不使用spring boot
```java
@Configuration
@EnableMethodCache(basePackages = "com.company.mypackage")
@EnableCreateCacheAnnotation
public class JetCacheConfig {

    @Bean
    public RedisClient redisClient(){
        RedisClient client = RedisClient.create("redis://127.0.0.1");
        return client;
    }

    @Bean
    public SpringConfigProvider springConfigProvider() {
        return new SpringConfigProvider();
    }

    @Bean
    public GlobalCacheConfig config(SpringConfigProvider configProvider,RedisClient redisClient){
        Map localBuilders = new HashMap();
        EmbeddedCacheBuilder localBuilder = LinkedHashMapCacheBuilder
                .createLinkedHashMapCacheBuilder()
                .keyConvertor(FastjsonKeyConvertor.INSTANCE);
        localBuilders.put(CacheConsts.DEFAULT_AREA, localBuilder);

        Map remoteBuilders = new HashMap();
        RedisLutteceCacheBuilder remoteCacheBuilder = RedisLutteceCacheBuilder.createRedisLutteceCacheBuilder()
                .keyConvertor(FastjsonKeyConvertor.INSTANCE)
                .valueEncoder(JavaValueEncoder.INSTANCE)
                .valueDecoder(JavaValueDecoder.INSTANCE)
                .redisClient(redisClient);
        remoteBuilders.put(CacheConsts.DEFAULT_AREA, remoteCacheBuilder);

        GlobalCacheConfig globalCacheConfig = new GlobalCacheConfig();
        globalCacheConfig.setConfigProvider(configProvider);
        globalCacheConfig.setLocalCacheBuilders(localBuilders);
        globalCacheConfig.setRemoteCacheBuilders(remoteBuilders);
        globalCacheConfig.setStatIntervalMinutes(15);

        return globalCacheConfig;
    }
}
```