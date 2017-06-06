# CacheBuilder
CacheBuilder提供使用代码直接构造Cache实例的方式，使用说明看[WithoutSpring](这里)。如果没有使用Spring，可以使用CacheBuilder，否则没有必要直接使用CacheBuilder。
# 异步API
从JetCache2.2版本开始，所有的大写API返回的CacheResult都支持异步。当底层的缓存实现支持异步的时候，大写API返回的结果都是异步的。当前支持异步的实现只有jetcache的redis-luttece实现，其他的缓存实现（内存中的、Tair、Jedis等），所有的异步接口都会同步堵塞，这样API仍然是兼容的。

以下的例子假设使用redis-luttece访问cache，例如：
```java
CacheGetResult<UserDO> r = cache.GET(userId);
```
这一行代码执行完以后，缓存操作可能还没有完成，如果此时调用r.isSuccess()或者r.getValue()或者r.getMessage()将会堵塞直到缓存操作完成。如果不想被堵塞，并且需要在缓存操作完成以后执行后续操作，可以这样做：
```java
CompletionStage<ResultData> future = r.future();
future.thenRun(r -> {
    if(r.isSuccess()){
        System.out.println(r.getValue());
    }
});
```
以上代码将会在缓存操作异步完成后，在完成异步操作的线程中调用thenRun中指定的回调。CompletionStage是Java8新增的功能，如果对此不太熟悉可以先查阅相关的文档。需要注意的是，既然已经选择了异步的开发方式，在回调中不能调用堵塞方法，以免堵塞其他的线程（回调方法很可能是在event loop线程中进行的）。

部分小写的api不需要任何修改，就可以直接享受到异步开发的好处。比如put和remove方法，由于Cache接口的put和remove方法并没有返回值，所以此时put和remove就直接优化成异步调用，能够减少RT；而get方法由于需要取返回值，所以仍然会堵塞。
# 自动load（read through）
# 自动刷新缓存
# 统计
