这次开源的Dbus支持Mysql数据源，因此主要介绍mysql源的实现方案。

![system arch](https://github.com/BriData/DBus/blob/master/img/5system-total.png)

主要模块具体介绍如下：
## 日志抽取模块（Extractor）
我们知道，虽然mysql innodb有自己的log，mysql主备同步是通过binlog来实现的。而binlog同步有三种模式：Row 模式，Statement 模式，Mixed模式。因为statement模式有各种限制，通常生产环境都使用row模式进行复制，使得读取全量日志成为可能。

通常我们的mysql布局是采用 2个master主库（vip）+ 1个slave从库 + 1个backup容灾库 的解决方案，由于容灾库通常是用于异地容灾，实时性不高也不便于部署。

为了最小化对源端产生影响，我们读取binlog日志从slave从库读取。

读取binlog的方案比较多，DBus也是站在巨人的肩膀上，对于Mysql数据源使用阿里巴巴开源的Canal来读取增量日志。这样做的好处是：
* 不用重复开发避免重复造轮子
* 享受canal升级带来的好处

关于Canal的介绍可参考：https://github.com/alibaba/canal/wiki/Introduction
由于canal用户抽取权限比较高，一般canal server节点也可以由DBA组来维护。

日志抽取模块的主要目标是将数据从canal server中读出，尽快落地到第一级kafka中，避免数据丢失（毕竟长时间不读日志数据，可能日志会滚到很久以前，可能会被DBA删除），因此需要避免做过多的事情，主要就做一下数据拆包工作防止数据包过大。

从高可用角度考虑，在使用Canal抽取过程中，采用的基于zookeeper的Canal server高可用模式，不存在单点问题，日志抽取模块extractor也使用storm程序，同样也是高可用架构。

### 关于其他数据源
不同数据源有不同的日志抽取方式，比如oracle，mongo，hbase都有相应的日志抽取程序。
DBus日志抽取模块独立出来是为了兼容这些不同数据源的不同实现方式。


## 增量转换模块（Appender）
增量数据处理模块，根据不同的数据源类型的格式进行转换和处理。

![system stream](https://github.com/BriData/DBus/blob/master/img/5system-stream.png)

* 分发模块dispatcher：来自数据源的日志按照不同的schema分发到不同topic上。这样做的目的
  * 是为了数据隔离（因为一般不同的shema对应不同的数据库）
  * 是为了分离转换模块的计算压力，因为转换模块计算量比较大，可以部署多个，每个schema一个提高效率。
* 转换模块appender：
  * 实时数据格式转换：Canal数据是protobuf格式，需要转换为我们约定的UMS格式，生成唯一标识符ums_id和ums_ts等；
  * 捕获元数据版本变更：比如表加减列，字段变更等，维护版本信息，发出通知触发告警
  * 实时数据脱敏：根据需要对指定列进行脱敏，例如替换为***，MD5加盐等。
  * 响应拉全量事件：当收到拉全量请求时为了保证数据的相应顺序行，会暂停拉增量数据，等全量数据完成后，再继续。
* 监控数据：分发模块和转换模块都会响应心跳event，统计每一张表在两次心跳中的数据和延时情况，发送到statistic作为监控数据使用。
* 分发模块和转换模块都会相应相关reload通知事件从Mgr库和zk上进行加载配置操作。

## 全量拉取模块（FullPuller）
![system fullpuller](https://github.com/BriData/DBus/blob/master/img/5system-full.png)

全量拉取可用于初始化加载(Initial load), 数据重新加载，实现上我们借鉴了sqoop的思想。将全量过程分为了2 个部分：
* 1 数据分片

分片读取max，min，count等信息，根据片大小计算分片数，生成分片信息保存在split topic中。下面是具体的分片策略：

![system fullpuller](https://github.com/BriData/DBus/blob/master/img/5system-full-split.png)

以实际的经验，对于mysql InnDB，只有使用主键索引进行分片，才能高效。因为mysql innDB的主键列与数据存储顺序一致。

* 2 实际拉取

每个分片代表一个小任务，由拉取转换模块通过多个并发度的方式连接slave从库进行拉取。
拉取完成情况写到zookeeper中，便于监控。

![system pull](https://github.com/BriData/DBus/blob/master/img/5system-full-pull.png)

全量拉取对源端数据库是有一定压力的，我们做法是：
  * 从slave从库拉取数据
  * 控制并发度6~8
  * 推荐在业务低峰期进行

全量拉取不是经常发生的，一般做初始化拉取一次，或者在某种情况下需要全量时可以触发一次。

## UMS统一消息格式
无论是增量还是全量，最终输出到结果kafka中的消息都是我们约定的统一消息格式,称为UMS(unified message schema)格式。如下图所示：

![system ums](https://github.com/BriData/DBus/blob/master/img/5system-ums.png)

* Protocol 
  * 数据的类型，被UMS的版本号
* schema
  * namespace 由：类型+ 数据源名 + schema名 + 表名 + 版本号 + 分库号 + 分表号 组成，能够描述所有表。
  * fields是字段名描述
    * ums_id_ 消息的唯一id，保证消息是唯一的
    * ums_ts_ canal捕获事件的时间戳；
    * ums_op_ 表明数据的类型是I (insert)，U (update)，B (before Update)，D(delete)
    * ums_uid_ 数据流水号，唯一值
* payload是指具体的数据
  * 一个json包里面可以包含1条至多条数据，提高数据的有效载荷。

## 全量和增量的一致性
在整个数据传输中，为了尽量的保证日志消息的顺序性，kafka我们使用的是1个partition的方式。在一般情况下，基本上是顺序的和唯一的。
但如果出现写kafka异步写入部分失败， storm也用重做机制，因此，我们并不严格保证exactly once和完全的顺序性，但保证的是at least once。

因此ums_id_变得尤为重要。
对于全量抽取，ums_id_是一个值，该值为全量拉取event的ums_id_号，表示该批次的所有数据是一批的，因为数据都是不同的可以共享一个ums_id_号。ums_uid_流水号从zk中生成，保证了数据的唯一性。
对于增量抽取，我们使用的是 mysql的日志文件号 + 日志偏移量作为唯一id。Id作为64位的long整数，高6位用于日志文件号，低13位作为日志偏移量。
例如：000103000012345678。 103 是日志文件号，12345678 是日志偏移量。
这样，从日志层面保证了物理唯一性（即便重做也这个id号也不变），同时也保证了顺序性（还能定位日志）。通过比较ums_id_就能知道哪条消息更新。

ums_ts_的价值在于从时间维度上可以准确知道event发生的时间。比如：如果想得到一个某时刻的快照数据。可以通过ums_ts 来知道截断时间点。

## 心跳监控和预警
整个系统涉及到 mysql数据库库的主备同步，canal server，日志抽取，增量转换等多个模块，比如：如果数据库的某张表在业务低峰期没有新增量数据，那么就会没有任何输出。

如何知道系统正在健康工作，数据是否能够实时流转？ 因此对流程的监控和预警就尤为重要。

心跳模块从dbusmgr库中获得需要监控的表列表，以固定频率（比如每分钟）向源端dbus库的心跳表插入心跳数据（该数据中带有发送时间），该心跳表也作为增量数据被实时同步出来，并且与被同步表走相同的逻辑和线程（为了保证顺序性，当遇到多并发度时是sharding by table的，心跳数据与table数据走同样的bolt），这样当收到心跳数据时，即便没有任何增删改的数据，也能证明整条链路是通的。

增量转换模块和心跳模块在收到心跳包数据后，就会发送该数据到influxdb中作为监控数据，通过grafana进行展示。
心跳模块还会监控延时情况，根据延时情况给以报警。

