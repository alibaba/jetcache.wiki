# 简介

在Spring环境下使用@CreateCache注解创建一个Cache实例。例如
```java
@CreateCache(expire = 100)
private Cache<Long, UserDO> userCache;
```

# 属性表

|属性|默认值|说明|
| --- | --- | --- |
|area|“default”|如果在配置中配置了多个缓存area，在这里指定使用哪个area|
|name|未定义|指定缓存的名称，不是必须的，如果没有指定，会使用类名+方法名。name会被用于远程缓存的key前缀。另外在统计中，一个简短有意义的名字会提高可读性|
|expire|未定义|该Cache实例的默认超时时间定义，单位是秒。）|
|cacheType|CacheType.REMOTE|缓存的类型，包括CacheType.REMOTE、CacheType.LOCAL、CacheType.BOTH。如果定义为BOTH，会使用LOCAL和REMOTE组合成两级缓存|
|localLimit|未定义|如果cacheType为LOCAL或BOTH，这个参数指定本地缓存的最大元素数量，以控制内存占用。|
|serialPolicy|未定义|指定远程缓存的序列化方式。可选值为SerialPolicy.JAVA和SerialPolicy.KRYO。|
|keyConvertor|未定义|指定KEY的转换方式，用于将复杂的KEY类型转换为缓存实现可以接受的类型，当前支持KeyConvertor.FASTJSON和KeyConvertor.NONE。NONE表示不转换，FASTJSON可以将复杂对象KEY转换成String|

# 默认值

对于以上未定义默认值的参数，如果没有指定，将使用全局定义。例如下面的yml
```
jetcache:
  local:
    default:
      type: linkedhashmap
      limit: 100
      keyConvertor: fastjson
      defaultExpireInMillis: 10000
    myrdb:
      type: linkedhashmap
      limit: 200
      keyConvertor: none
      defaultExpireInMillis: 20000
  remote:
    default:
      type: tair
      uri: diamond:///market1-daily?namespace=1010&timeout=100
      keyConvertor: fastjson
      valueEncoder: java
      valueDecoder: java
      defaultExpireInMillis: 10000
    myrdb:
      type: tair
      uri: diamond:///detail-daily?namespace=175&timeout=100&rdb=true
      keyConvertor: fastjson
      valueEncoder: kryo
      valueDecoder: kryo
      defaultExpireInMillis: 20000
```
如果我们这样定义Cache
```java
@CreateCache(area="myrdb",cacheType = CacheType.BOTH)
private Cache<Long, UserDO> userCache;
```
那么这个缓存的localLimit是200，缓存默认超时时间是20秒，本地缓存没有keyConvertor，将使用equals方法来作为key是否相等的判定，远程缓存的keyConvertor是fastjson。