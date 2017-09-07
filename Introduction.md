# 1 背景
企业中大量业务数据保存在各个业务系统数据库中，过去通常的同步数据的方法有很多种，比如：
* 各个数据使用方在业务低峰期各种抽取所需数据(缺点是存在重复抽取而且数据不一致)；
* 由统一的数仓平台通过sqoop到各个系统中抽取数据(缺点是sqoop抽取方法时效性差，一般都是T+1的时效性)；
* 基于trigger或时间戳的方式获得增量的变更（缺点是对业务方侵入性大，带来性能损失等）。

这些方案都不能算完美，我们在了解和考虑了不同实现方式后，认为要想同时解决数据一致性和实时性，比较合理的方法应该是基于日志的解决方案，同时能够提供消息订阅的方式给下游系统使用。

DBus（数据总线）项目就是应这个需求而生的， DBus专注于数据的收集及实时数据流计算，通过简单灵活的配置，无侵入的方式对源端数据进行采集，采用高可用的流式计算框架，对公司各个IT系统在业务流程中产生的数据进行汇聚，经过处理后转换成统一JSON的数据格式UMS，提供给不同下游客户订阅和消费，充当报表数据源、大数据分析数据源等。
目前DBus在公司内部广泛使用，支持oracle，mysql，log, RocketMQ等数据源，这次开源版本支持mysql数据源。

DBus的主要潜在客户包括：
* 数仓平台和数据分析平台
* 实时营销决策
* 实时报表展示
* 异构数据实时同步
* 其他实时性要求高的系统

# 2 基本架构
Dbus总体架构如下：
![system arch](https://github.com/BriData/DBus/blob/master/img/2intr_arch.png)

# 3 Mysql数据源工作原理
这次开源支持mysql，以下为mysql数据源的具体实现方案。
![mysql arch](https://github.com/BriData/DBus/blob/master/img/5system-total.png)

DBus主要思想是：通过抽取增量的日志来获得数据的变更，对增量日志信息进行实时转换和计算，通过分片方式对全量数据拉取来实现获得初始化数据，使用心跳&监控程序对数据的实时流转情况进行监控和预警，最终输出统一的UMS消息格式数据，通过Kafka提供给下游系统提供订阅和消费。

# 4 主要模块简要说明：
* 日志抓取模块：由canal server和log extractor两部分组成，从mysql的备库中读取binlog日志，并实时同步到kafka中；
* 增量转换模块：由分发器dispatcher和转换器appender组成，将数据实时转换为UMS结构数据
* 全量抽取程序：由分片器splitter和拉取器puller组成，将全量数据从mysql备库拉取并转换
* 心跳监控模块：定时向源端发送心跳数据，并在末端进行监控，发送预警通知。

具体细节原理参考： [System-Architecture](https://github.com/BriData/DBus/wiki/System-Architecture)

# 5 主要功能：
* **无侵入方式接入多种数据源**：
业务系统无需任何修改，以无侵入性读取数据库系统的日志获得增量数据实时变化。这次开源版本支持mysql数据源

* **海量数据实时传输**：
使用基于Storm的流式计算框架，秒级延时，整体无单点保证高可用性。

* **感知源端schema变更**：
当源端发生schema变更时，能自动感知schema变化，调整UMS版本号，并通过Kafka消息和邮件通知下游
![diff](https://github.com/BriData/DBus/blob/master/img/2intr_diff.png)

* **数据实时脱敏**：
可根据需求对指定列数据进行实时脱敏。脱敏策略包括：直接替换、MD5、murmur等脱敏算法，脱敏加盐，正则表达式替换等。
![encode](https://github.com/BriData/DBus/blob/master/img/2intr_encode.png)

* **初始加载和独立加载**：
支持高效的初始化加载和重新加载。支持指定输出topic及是否升版本号等，独立拉取全量数据，灵活应对客户需求。
![fuller](https://github.com/BriData/DBus/blob/master/img/2intr_full.png)

* **统一标准化消息传输协议**：
使用统一的UMS(JSON格式)消息schema格式输出便于消费，提供数据线级ums_id保证数据顺序性,输出insert,Update(before/after),Delete event数据。
![ums](https://github.com/BriData/DBus/blob/master/img/5system-ums.png)

* **可靠多路消息订阅分发**：
使用Kafka存储和传递消息保证可靠性和便捷的多用户订阅

* **实时监控&预警**：
可视化监控系统能随时查看各数据线实时流量和延时状况；当数据线发生异常时，根据配置策略自动发邮件或短信通知相关负责人
![grafana](https://github.com/BriData/DBus/blob/master/img/2intr_grafana.png)

* **可视化后台管理系统**：
提供一键部署上线，提供丰富的后台管理功能，用户可便捷地对数据线进行配置和管理。
![grafana](https://github.com/BriData/DBus/blob/master/img/2intr_tables.png)

* **支持分表数据汇集**：
可根据用户需求将不同的分表的数据汇集到一个“逻辑表”
![grafana](https://github.com/BriData/DBus/blob/master/img/2intr_mergetable.png)












