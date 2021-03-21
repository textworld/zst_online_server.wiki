# 使用ApacheDictoryStudio作为LDAP服务端

ApacheDictoryStudio（下文简称ADS）是一款基于Eclipse开发的LDAP浏览器和客户端，但其实也可以作为LDAP服务端使用。ADS是全平台工具，Windows、mac、linux均可使用，下载地址
[https://directory.apache.org/studio/](https://directory.apache.org/studio/)。

下载安装完成之后，找到LDAP Servers选项卡，一般在窗口的左下角，如下图所示。如果找不到的同学，依次点击：菜单栏→Window→Show view→Connections即可。
![LDAP Server Connections](https://image.textworld.cn/pic-20210321221406.png)
![https://image.textworld.cn/pic-20210321222032.png](https://image.textworld.cn/pic-20210321222032.png)

在LDAP Server Connection面板中，双击选中刚才创建的Server，就出现该Server的配置界面。目前比较重要的是，Server监听的端口。如下图所示，一共存在两个端口号，上面的端口是http，下面一个则是https的，暂时只需要记住上面一个端口号即可。
![https://image.textworld.cn/pic-20210321222112.png](https://image.textworld.cn/pic-20210321222112.png)