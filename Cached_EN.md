The method caching in JetCache is similar like Spring Cache. You add ```@Cached``` to a method to enable method result caching. 

There is no annotation which can evict an item from the cache system. We think use a method annotation to evict cache item is not a good idea. The reason is that the result of a query method is a view of the backend database and you can hardly maintain the consistency use an evict annotation. Instead JetCache provide build-in TTL to support implementing eventual consistency. If you need complex control please use [@CreateCache](CreateCache).


Add ```@Cached``` on a method of a Spring bean to enable method caching. You can even add the annotation on the interface that the bean implements.
```java
public interface UserService {
    @Cached(expire = 3600)
    User getUserById(long userId);
}
```

JetCache use ```keyConvertor``` to  convert the parameters (the number of parameters can be 0~n) to an binary string. Presently the only build-in keyConvertor is ```KeyConvertor.FASTJSON```, which require all parameters be a simple type(eg. int, java.lang.String, java.lang.Number, java.util.Date ) or a javabean has getter methods. 

Note: Do not cache a method with a parameter which is a timestamp or a javabean contains a timestamp. The timestamp changes in every invoke, so the hit rate of cache access will be 0. 

The attributes of ```@Cached``` are similar with ```@CreateCache``` except ```@Cached``` has more attributes:

|attribute|default value|description|
| --- | --- | --- |
|area|“default”|If you want to use multi backend cache system, you can setup multi "cache area" in configuration, this attribute specifies the name of the "cache area" you want to use.|
|name|undefined|The name of this ```Cache``` instance, optional. If you do not specify, JetCache will auto generate one. The name is used to display statistics information and as part of key prefix when using a remote cache. Do not assign same name to different ```@Cached``` annotation which with same area.|
|expire|undefined|The expire time. Use global config if the attribute value is absent, and if the global config is not defined either, use infinity instead.|
|timeUnit|TimeUnit.SECONDS|Specify the time unit of ```expire```|
|cacheType|CacheType.REMOTE|Type of the ```Cache``` instance. May be CacheType.REMOTE, CacheType.LOCAL, CacheType.BOTH. Create a two level cache (local+remote) when value is CacheType.BOTH.|
|localLimit|undefined|Specify max elements in local memory when ```cacheType``` is CacheType.LOCAL or CacheType.BOTH. Use global config if the attribute value is absent, and if the global config is not defined either, use 100 instead.|
|serialPolicy|undefined|Specify the serialization policy of remote cache when ```cacheType``` is CacheType.REMOTE or CacheType.BOTH. The JetCache build-in ```serialPolicy``` are SerialPolicy.JAVA or SerialPolicy.KRYO. Use global config if the attribute value is absent, and if the global config is not defined either, use SerialPolicy.JAVA instead.|
|keyConvertor|undefined|Specify the key convertor. Used to convert the complex key object. The JetCache build-in ```keyConvertor``` are KeyConvertor.FASTJSON or KeyConvertor.NONE. NONE indicate do not convert, FASTJSON will use fastjson to convert key object to a string. Use global config if the attribute value is absent.|
|enabled|true|Specify whether the method caching is enabled. If set to false, you can enable it in thread context using ```CacheContext.enableCache(Supplier<T> callback)```|
|cacheNullValue|false|Specify whether a null value should be cached.|

There are some attributes in the above table has no default value. JetCache will use global config when you not specify the value in annotation.
See [Configuration details](Config) for more information about global config.