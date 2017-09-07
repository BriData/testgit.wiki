<h2>现有data source中添加新schema和table</h2>
<h3>1.&nbsp;添加schema操作步骤</h3>
<p>
1.1&nbsp;登录dbus web管理系统，进入Datasource页面(如下图) </p>
<img src="https://github.com/BriData/DBus/blob/master/img/add_schema_table_0.png"></img>
<p>
1.2&nbsp;找到要添加新schema的data source点击“add schema”按钮，进入新增schema页面，如下图：
<img src="https://github.com/BriData/DBus/blob/master/img/add_schema_table_1.png" />

选择要抽取的schema（数据库名称）后列表会自动刷新显示当前选择的数据库中的表，选中要抽取数据的表后，点击”Next”按钮，系统提示“insert x tables success!”则添加schema成功，此时页面会跳转到table列表页面，如下图。
<img src="https://github.com/BriData/DBus/blob/master/img/add_schema_table_6.png" style="width:869px;border:solid 2px #ddd;"/>
</p>
<p>
1.3&nbsp;此时新添加的表的状态为“abort”，点击“IncrementPuller”按钮后刷新页面可以看到状态变成“ok”则操作完成，<b>过两分钟后</b>可以打开grafana确认系统各组件是否重新加载并开始处理新添加表的数据，如何确认请参考：<a href="#confirm">确认schema或者table添加成功</a>
</p>

<h3>2.&nbsp;添加table操作步骤</h3>
<p>
2.1&nbsp;登录dbus web管理系统，进入Data Schema页面(如下图)
<img src="https://github.com/BriData/DBus/blob/master/img/add_schema_table_2.png" /> 
</p>

<p>
2.2&nbsp;找到要添加新table的schema点击“add table”按钮，进入新增table页面（如下图）
<img src="https://github.com/BriData/DBus/blob/master/img/add_schema_table_3.png" style="width:869px"/>
在列表中选中要抽取的表后，点击”Next”按钮，系统提示“insert x tables success!”则添加table成功.此时页面会跳转到table列表页面，如下图。
<img src="https://github.com/BriData/DBus/blob/master/img/add_schema_table_6.png" style="width:869px;border:solid 2px #ddd;"/>
</p>
<p>
2.3&nbsp;此时新添加的表的状态为“abort”，点击“IncrementPuller”按钮后刷新页面可以看到状态变成“ok”则操作完成，<b>过两分钟后</b>可以打开grafana确认系统各组件是否重新加载并开始处理新添加表的数据，如何确认请参考：<a href="#confirm">确认schema或者table添加成功</a>
</p>

<h3><a name="confirm">3.&nbsp;确认schema或者table添加成功</a></h3>
<p>
添加schema或table完成后可以打开grafana确认新添加表的数据是否被dbus stream系统抽取并处理，如下图，两组则线图分别表示：计数和延时，正常情况下计数图中"分发技计数器"和"增量计数器"两条线是重合的，如果出现问题请参考FAQ：<a href=“#”>grafana中无法显示统计数据的常见解决方案</a>
<img src="https://github.com/BriData/DBus/blob/master/img/add_schema_table_5.png" /> 
</p>