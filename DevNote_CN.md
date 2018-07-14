# 开发环境配置
clone下来以后，可以按maven项目导入idea或eclipse。


# 单元测试配置
跑通单元测试，需要在本地运行redis，先安装docker。
如果开发环境是Mac或Windows，用下面的命令运行redis + sentinel：
```
docker run --rm -it -p 6379-6381:6379-6381 -p 26379-26381:26379-26381 areyouok/redis-sentinel
```
如果用Linux作为开发机，用下面的命令运行运行redis + sentinel + cluster(即linux下自动会多做cluster相关的测试)：
```
docker run --rm -it --network host areyouok/redis-sentinel
docker run --rm -it --network host areyouok/redis-cluster
```

接下来mvn clean test可以跑通所有测试，如果在IDE里面，可能还需要给javac设置-parameters参数。
需要注意的是机器繁忙时单元测试有可能会失败，因为很多单元测试使用了sleep，为了不让单元测试运行的时间过长，sleep的时间都设置的比较短，这样机器卡顿时可能导致检查失败，不过对于正常机器这并不经常发生。

运行所有的单元测试可能需要几分钟。

# 源代码阅读
jetcache分为两部分，一部分是Cache API以及实现，另一部分是注解支持。

Cache接口是核心接口，它提供统一的缓存操作API，可以查看类继承结构了解哪些类实现了该接口，重要的有：
* RedisCache: redis实现，使用jedis客户端
* RedisLettuceCache： redis实现，使用lettuce客户端
* CaffeineCache: 基于内存的缓存，使用Caffeine
* LinkedHashMapCache: 自制的简易内存缓存，没有任何依赖
* LoadingCache：基于Decorator模式，提供自动加载功能
* RefreshCache：基于Decorator模式，提供自动刷新功能
* MultiLevelCache：多级缓存，注解方式配置只支持了两级，实际上这个类支持N级

[[/images/cache_classes.png|JetCache Cache classes]]

jetcache-anno提供了注解支持，顺着这两个注解类看就可以了：
* EnableCreateCacheAnnotation
* EnableMethodCache

Spring Boot方式的配置支持都在jetcache-starter里面。


# 使用snapshot版本（一般来说很少发布snapshot版本）
使用snapshot版本，在自己的pom里面加上：
```xml
    <repositories>
        <repository>
            <id>sonatype-nexus-snapshots</id>
            <name>Sonatype Nexus Snapshots</name>
            <url>https://oss.sonatype.org/content/repositories/snapshots</url>
            <releases>
                <enabled>false</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
```