<B>心跳模块邮件、短信自定义开发说明</B>
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;由于各个公司都有短信、邮件的统一实现方式，因此，dbus-0.3.0对heartbeat模块儿通过短信、邮件报警的功能没有做具体的实现，只是预留了相应的开发接口，使用者可以根据自己的具体情况自定义开发相应的功能。
</p>

<h2>短信自定义开发</h2>
<p>1.下载dbus-0.3.0的源码&nbsp;&nbsp;&nbsp;&nbsp;访问：<a href="https://github.com/BriData/DBus" target="_blank">https://github.com/BriData/DBus</a></p>
<p>2.导入IDE开发工具</p>
<p>3.在类文件：Sms4Customize的send方法中自定义开发</p>
<p><img width="790" src="https://github.com/BriData/DBus/blob/master/img/customize_sms_1.png" alt="" height="373"></p>
<p>4.选择dbus-main进行打包</p>
<p><img width="230" src="https://github.com/BriData/DBus/blob/master/img/customize_sms_2.png" alt="" height="273"></p>
<p>5.替换dbus-heartbeat-0.3.0的lib目录下dbus-sms-customize-0.3.0.jar</p>

<h2>邮件自定义开发</h2>
<p>1.下载dbus-0.3.0的源码&nbsp;&nbsp;&nbsp;&nbsp;访问：<a href="https://github.com/BriData/DBus" target="_blank">https://github.com/BriData/DBus</a></p>
<p>2.导入IDE开发工具</p>
<p>3.在类文件：Mail4Customize的send方法中自定义开发</p>
<p><img width="790" src="https://github.com/BriData/DBus/blob/master/img/customize_mail_1.png" alt="" height="373"></p>
<p>4.选择dbus-main进行打包</p>
<p><img width="230" src="https://github.com/BriData/DBus/blob/master/img/customize_sms_2.png" alt="" height="273"></p>
<p>5.替换dbus-heartbeat-0.3.0的lib目录下dbus-mail-customize-0.3.0.jar</p>