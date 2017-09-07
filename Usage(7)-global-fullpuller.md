<B>环境说明</B>
<ul>
    <li>Java 8及以上版本；</li>
</ul>

<h1>部署</h1>
<h2>1  global全局配置</h2>
<p>1.进入dbus web的ZK Manager模块</p>
<p>2.在/DBus/Topology/中找到dbus-fulldata-splitter和dbus-fulldata-puller节点</p>
<p>3.分别在上述两个节点中创建global-fulldata-splitter/common-config.properties和global-fulldata-puller/common-config.properties两个节点</p>
<p>4.新建节点内容为：
<pre class="java" name="code">fullpull.src.topic=global_ctrl_topic
fullpull.mediant.topic=default_data_shards</pre>
</p>
<p>5.如下图所示：</p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/global_full_puller_1.png" alt="" height="273"></p>


<h2>2 启动strom独立拉全量程序</h2>
<p>1.进入storm nimbus所在目录，执行以下命令即可启动独立拉全量程序。
<pre class="java" name="code">bin/storm jar {jar path} com.creditease.dbus.FullPullerTopology -zk {zk servers} -tid  global</pre>
</p>
<p>其中：
<pre class="java" name="code">
jar path：独立拉全量程序jar包的存放路径
zk servers：zookeeper 服务器地址列表
com.creditease.dbus.FullPullerTopology：独立拉全量程序的主类
tid：表示topology id，独立拉全量程序默认为global
</pre>
</p>
<h1>使用</h1>
<h2>1 发起独立拉全量请求</h2>
<p>1.进入dbus web中的full-pull模块</p>
<p>2.选择你要拉取的表</p>
<p>3.点击Send Full Pull Request请求按钮即可</p>
<p>4.如下图所示：</p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/global_full_puller_2.png" alt="" height="273"></p>

<h2>2 查看拉取状态</h2>
<p>1.进入dbus web中的ZK Manager模块</p>
<p>2.在/Dbus/FullPullerGlobal节点中查看自己要拉取的表的拉取结果</p>
<p>3.如下图所示：</p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/global_full_puller_3.png" alt="" height="273"></p>

<p>其中：
<pre class="java" name="code">
Partitions: 分片数
TotalCount : 总分片数
FinishedCount : 当前完成分片数
TotalRows : 数据总行数
FinishedRows : 当前已拉取行数
StartSecs : 拉取开始时间
ConsumeSecs: 拉取数据已耗时多少
CreateTime : 拉取请求开始时间
UpdateTime : 更新时间
StartTime : 拉取开始时间
EndTime: 拉取结束时间
ErrorMsg : 拉取过程中产生的错误信息
Status :splitting表示正在分片，pulling表示正在拉取，ending表示拉取成功
Version : 版本号
BatchNo : 批次号，每拉取一次，批次号加1
</pre>
</p>

