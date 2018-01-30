[English](MethodCache_EN)

JetCache方法缓存和SpringCache比较类似，但是它没有提供更新和移除缓存的手段，它是基于TTL的，每个方法都可以指定超时时间，并且支持二级缓存。在注解中对缓存进行更新过于复杂，假如我们更新了一个用户的信息，会影响到哪些查询视图的缓存呢？在比较复杂的业务场景中这真的很难确定。并且，缓存和数据库很难保持严格的一致（这其实是个分布式事务）。而基于TTL的话，我们至少可以保证超时之后的最终一致。这就是JetCache没有提供一个注解来更新缓存的原因。如果确实需要对缓存进行复杂操作，可以使用[@CreateCache注解](CreateCache)。

在spring环境下，使用@Cached注解可以为一个方法添加缓存，注解可以加在接口上也可以加在类上，加注解的类必须是一个spring bean，例如：

```java
public interface UserService {
    @Cached(expire = 3600)
    User getUserById(long userId);
}
```

方法缓存支持复杂的参数类型，也支持多参数，它使用keyConvertor将参数数组转换成底层缓存可以支持的key类型，当前唯一可用的keyConvertor是fastjson。fastjson使用getter/setter来分析类，因此复杂的参数类型也需要是一个javabean。

注意参数中不要有时间戳之类的东西，否则是会影响命中率的。

@Cached注解和@CreateCache的属性非常类似，但是多几个

|属性|默认值|说明|
| --- | --- | --- |
|area|“default”|如果在配置中配置了多个缓存area，在这里指定使用哪个area|
|name|未定义|指定缓存的名称，不是必须的，如果没有指定，会使用类名+方法名。name会被用于远程缓存的key前缀。另外在统计中，一个简短有意义的名字会提高可读性。两个@Cached注解的area和name不能都相同。|
|expire|未定义| 超时时间。如果注解上没有定义，会使用全局配置，如果此时全局配置也没有定义，则为无穷大|
|timeUnit|TimeUnit.SECONDS|指定expire的单位|
|cacheType|CacheType.REMOTE|缓存的类型，包括CacheType.REMOTE、CacheType.LOCAL、CacheType.BOTH。如果定义为BOTH，会使用LOCAL和REMOTE组合成两级缓存|
|localLimit|未定义|如果cacheType为LOCAL或BOTH，这个参数指定本地缓存的最大元素数量，以控制内存占用。如果注解上没有定义，会使用全局配置，如果此时全局配置也没有定义，则为100|
|serialPolicy|未定义|指定远程缓存的序列化方式。可选值为SerialPolicy.JAVA和SerialPolicy.KRYO。如果注解上没有定义，会使用全局配置，如果此时全局配置也没有定义，则为SerialPolicy.JAVA|
|keyConvertor|未定义|指定KEY的转换方式，用于将复杂的KEY类型转换为缓存实现可以接受的类型，当前支持KeyConvertor.FASTJSON和KeyConvertor.NONE。NONE表示不转换，FASTJSON可以将复杂对象KEY转换成String。如果注解上没有定义，会使用全局配置。|
|enabled|true|是否激活缓存。例如某个dao方法上加缓存注解，由于某些调用场景下不能有缓存，所以可以设置enabled为false，正常调用不会使用缓存，在需要的地方可使用CacheContext.enableCache在回调中激活缓存，缓存激活的标记在ThreadLocal上，该标记被设置后，所有enable=false的缓存都被激活|
|cacheNullValue|false|当方法返回值为null的时候是否要缓存|

对于以上未定义默认值的参数，如果没有指定，将使用yml中指定的全局配置，全局配置请参考[配置说明](Config)。