欢迎来到DBus的wiki页面!!

您可以从以下信息中找到相关说明。或者从 [FAQ](https://github.com/BriData/DBus/wiki/FAQ) 中找到解决常见问题的方案。

## 项目介绍
* 项目名称：DBus 数据总线
* 语言：java/js
* 关键词： mysql binlog，read-time，topic，UMS

专注于数据的收集及实时数据流计算，通过简单灵活的配置，以无侵入的方式对源端数据进行采集，采用高可用的流式计算框架，对公司各个IT系统在业务流程中产生的数据进行汇聚，经过转换处理后成为统一JSON的数据格式（UMS），提供给不同数据使用方订阅和消费，充当数仓平台、大数据分析平台、实时报表和实时营销等业务的数据源。

## 快速开始
全套DBus包含诸多组件（Canal，zk，kafka，storm，mysql，influxdb，grafana），为了简单化，我们准备了All in One 包，包含了预先安装数据和一键启动脚本， 但mysql需要预先安装。
请参考[QuickStart](https://github.com/BriData/DBus/wiki/QuickStart)

## 安装和用法
详细安装和用法请参考：

* Usage(1) 安装配置各依赖组件说明(canal，zk，kafka，storm，influx，grafana), link
* Usage(2) 各相关部件启动和检查基本状态， link
* Usage(3) web基础配置(全局配置，ssh），link
* Usage(4) 加新线流程， link
* Usage(5) 新增加schema和table表， link
* Usage(6) 拉全量和观察状态,  link
* Usage(7) 独立拉全量（部署和使用), link
* Usage(8) 邮件和短信的自定义, link

## 系统架构
关于系统介绍, 请参考 [System Architecture](https://github.com/BriData/DBus/wiki/System-Architecture)

## 版本相关:
建议版本：0.3.0

下载发布包：请参考：[downloads](https://github.com/BriData/DBus/wiki/ReleaseNotes)

## 版权声明
DBus 自身使用 Apache v2.0 协议

关于DBus 自身协议，修改第三方包代码，以及三方包协议参考： [License](https://github.com/BriData/DBus/wiki/License)

## 相关资料:
与宜信 Wormhole 项目搭配使用将是最佳选择。

可参考：[如何基于日志，同步实现数据的一致性和实时抽取?](http://dbaplus.cn/news-21-872-1.html)

## 交流和问题反馈:
邮件交流： bridata@163.com

提交issue ： [issue](https://github.com/BriData/DBus/issues)

微信群交流：
![weixin](https://github.com/BriData/DBus/blob/master/img/0weixi.png)
