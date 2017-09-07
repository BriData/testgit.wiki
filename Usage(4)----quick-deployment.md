<h3>DBA配置说明</h3>
以对schemaName1.tableName1的抽取为例，canal配置和dbus配置如下
<h4>Canal配置</h4>
<ul>
创建Canal用户，授权并启动
<p>具体操作见此脚本<a href="https://github.com/BriData/DBus/blob/master/initScript/canal.sql/">canal.sql</a></p>
详细信息参考canal wiki说明：<a href="https://github.com/alibaba/canal/wiki/QuickStart">canal官方文档</a></p>
</ul>
<h4>dbus配置</h4>
<ul>
<li>创建dbus库，用户，授权并启动；</li>
<li>创建dbus schema的心跳表和拉全量表；</li>
<li>赋予dbus用户对源端数据库待抽取表的select权限；</li>
<p>具体操作见此脚本<a href="https://github.com/BriData/DBus/blob/master/initScript/dbus.sql/">dbus.sql</a></p>
</ul>
<h2>一键上线步骤（确认DBA配置完成，才可上新线，具体参考FAQ<a href=“#”>一键上线为什么不成功</a>）</h2>
<p>1、进入dbus web页面，点击New DataLine</p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_01.png" alt="" height="300"></p>
<p>2、填写数据源基本信息</p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_02.PNG" alt="" height="300"></p>
<p>3、下拉选择要添加的schema，勾选要添加的表，点击next；</p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_03.PNG" alt="" height="300"></p>
<p>4、修改ZK配置</p>
<P>首先展开ZK节点，显示提示信息节点Not Existed，点击Clone ZkConf From Templates，修改ZK配置</P>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_04.PNG" alt="" height="300"></p>
<P>刷新后如下图，不再显示Not Existed，ZK配置完成</P>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_05.png" alt="" height="300"></p>
<p>5、启动Topology</p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_06.png" alt="" height="300"></p>
<P> 　　分别点击dispatcher-appender、splitter-puller、extractor的启动按钮，系统则根据path路径自动执行相应 topology的shell脚本，启动成功后Status状态变为running</P>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_07.png" alt="" height="300"></p>
<p>新线部署完成</p>
<p>6、确认新线部署成功</p>
<p>　　新线部署完成后可以打开grafana确认新添加表的数据是否被dbus stream系统抽取并处理，如下图，两组则线图分别表示：计数和延时，正常情况下计数图中"分发技计数器"和"增量计数器"两条线是重合的，如果出现问题请参考FAQ：<a href=“https://github.com/BriData/DBus/wiki/FAQ#faq_grafana_err”>grafana中无法显示统计数据的常见解决方案</a></p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/add_schema_table_5.png" height="300"/> 
</p>