# ZooKeeper

启动

    bin/zkServer.sh start

使用以下命令登陆ZooKeeper以查看是否可以正常使用

    bin/zkCli.sh -server [ip]:2181

如果可以看到Welcome to ZooKeeper!，即表明ZooKeeper可以正常使用

# Kafka

启动

    nohup bin/kafka-server-start.sh config/server.properties &

使用如下命令查看

    jps -l

如果存在kafka.Kafka进程，则表明kafka正在运行

查看kafka日志文件

    tail -f logs/server.log

如果出现INFO [Kafka Server 1], started (kafka.server.KafkaServer)，则表明kafka启动成功

# Storm

启动

    bin/storm nimbus &
    bin/storm supervisor &
    bin/storm ui &

查看storm进程

    jps -l

应当存在org.apache.storm.daemon.nimbus、org.apache.storm.ui.core、org.apache.storm.daemon.supervisor进程

# Canal

启动

    bin/startup.sh

查看canal进程

    jps -l

应当存在com.alibaba.otter.canal.deployer.CanalLauncher进程

# Grafana

rpm启动方式

    service grafana-server start

tar.gz启动方式

    bin/grafana-server

查看是否可以访问grafana的地址：

    http://[ip]:3000
