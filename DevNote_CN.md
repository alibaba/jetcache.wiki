clone下来以后，可以按maven项目导入idea或eclipse。

跑通单元测试，需要在本地运行redis，先安装docker，然后用下面的命令运行redis-sentinel
```
docker run --rm -it -p 6379-6381:6379-6381 -p 26379-26381:26379-26381 areyouok/redis-sentinel
```
然后mvn clean test可以跑通所有测试，如果在IDE里面，可能还需要给javac设置-parameters参数。需要注意的是机器繁忙时单元测试有可能会失败，因为很多单元测试使用了sleep，为了不让单元测试运行的时间过长sleep的时间都比较短，这样机器卡顿时可能导致失败，不过对于正常机器这并不经常发生。