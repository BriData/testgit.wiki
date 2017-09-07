# ZooKeeper

下载地址：http://zookeeper.apache.org/releases.html

配置

    vim zoo.cfg
    maxClientCnxns=0                    # 单个客户端最大连接数，0为不限制
    autopurge.snapRetainCount=3         # 日志和快照文件保留3个
    autopurge.purgeInterval=1           # 日志和快照文件清理周期为1小时


推荐zk集群节点个数为奇数

# Kafka

下载地址：http://kafka.apache.org/downloads

配置：

    vim config/server.properties:
    message.max.bytes=10485760          # 消息最大为10M
    delete.topic.enable=true            # 允许真正删除topic

推荐Kafka集群节点个数为奇数

# Storm

下载地址：http://storm.apache.org/downloads.html

配置：

    vim conf/storm.yaml
    nimbus.seeds: ["ip1","ip2",...]     # 高可用
    worker.childopts="-Xmx3072m"        # 推荐配置worker内存大小为3G

# Canal

下载地址：https://github.com/alibaba/canal/releases

配置：

    vim conf/canal.properties
    canal.zkServers=localhost:2181/DBus/canal   # 配置zk中canal节点
    canal.instance.filter.query.dcl = true      # 抽取dcl语句
    canal.instance.filter.query.dml = true      # 抽取dml语句

    vim conf/dbName/instance.properties
    canal.instance.filter.regex = .*\\..*       # 所有表

详细配置请参考：https://github.com/alibaba/canal/wiki

# Grafana

下载地址：https://grafana.com/grafana/download

# influxdb
????

# dbusmgr
????