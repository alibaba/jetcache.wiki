# Introduce

You can use ```@CreateCache``` annotation to create and configure a ```Cache``` instance in a Spring Bean.
For Example:
```java
@CreateCache(expire = 100)
private Cache<Long, UserDO> userCache;
```

# The attributes of @CreateCache

|attribute|default value|description|
| --- | --- | --- |
|area|“default”|If you want to use multi backend cache system, you can setup multi "cache area" in configuration, this attribute specifies the name of the "cache area" you want to use.|
|name|undefined|The name of this ```Cache``` instance, optional. If you do not specify, JetCache will auto generate one. The name is used to display statistics information and as part of key prefix when using a remote cache. If two ```@CreateCache``` have same ```name``` and ```area```, they will point to same ```Cache``` instance.|
|expire|undefined|The default expire time of this ```Cache``` instance, use global default if the value is absent, and if the global default is not defined, use Integer.MAX_VALUE.|
|timeUnit|TimeUnit.SECONDS|Specify the time unit of ```expire```|
|cacheType|CacheType.REMOTE|Type of the ```Cache``` instance. May be CacheType.REMOTE, CacheType.LOCAL, CacheType.BOTH. Use two level cache (local+remote) when value is CacheType.BOTH.|
|localLimit|undefined|Specify max elements in local memory when ```cacheType``` is CacheType.LOCAL or CacheType.BOTH.|
|serialPolicy|undefined|Specify the serialization policy of remote cache when ```cacheType``` is CacheType.REMOTE or CacheType.BOTH. The JetCache build-in ```serialPolicy``` are SerialPolicy.JAVA or SerialPolicy.KRYO.|
|keyConvertor|undefined|Specify the key convertor. Used to convert the complex key object. The JetCache build-in ```keyConvertor``` are KeyConvertor.FASTJSON or KeyConvertor.NONE. NONE indicate do not convert, FASTJSON will use fastjson to convert key object to a string.|

# Default values
There are some attributes in the above table has no default value. JetCache will use global default value when you not specify the value in annotation.
see [Configuration details](Config).