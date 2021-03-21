# 使用ApacheDictoryStudio作为LDAP服务端

ApacheDictoryStudio（下文简称ADS）是一款基于Eclipse开发的LDAP浏览器和客户端，但其实也可以作为LDAP服务端使用。ADS是全平台工具，Windows、mac、linux均可使用，下载地址
[https://directory.apache.org/studio/](https://directory.apache.org/studio/)。

下载安装完成之后，找到LDAP Servers选项卡，一般在窗口的左下角，如下图所示。如果找不到的同学，依次点击：菜单栏→Window→Show view→Connections即可。
![LDAP Server Connections](https://image.textworld.cn/pic-20210321221406.png)
![https://image.textworld.cn/pic-20210321222032.png](https://image.textworld.cn/pic-20210321222032.png)

在LDAP Server Connection面板中，双击选中刚才创建的Server，就出现该Server的配置界面。目前比较重要的是，Server监听的端口。如下图所示，一共存在两个端口号，上面的端口是http，下面一个则是https的，暂时只需要记住上面一个端口号即可。
![https://image.textworld.cn/pic-20210321222112.png](https://image.textworld.cn/pic-20210321222112.png)

# 在Ubuntu上面安装LDAPserver

我编写了一个[https://github.com/textworld/ansible_roles](Ansible Role)，可用于在Ubuntu 20.04上面安装LDAP server，不保证其他Ubuntu版本以及其他Linux发行版可正常使用。同时我测试的镜像为[https://app.vagrantup.com/ubuntu/boxes/focal64](focal64),使用vagrant快速构建。由于使用vagrant下载过慢，我是先将镜像通过浏览器下载到本地，再添加为镜像使用，使用的命令如下（其中ubuntu-focal是我取的名字， 后面的则是下载镜像的名称）

```bash
vagrant box add ubuntu-focal .\focal-server-cloudimg-amd64-vagrant.box
# 建立放置vagrant file的文件夹
mkdir ubuntu-focal-01 && cd ubuntu-focal-01
# 使用init命令初始化
vagrant init ubuntu-focal
```

稍微修改下vagrant文件

```
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu-focal"

  config.vm.network "private_network", ip: "192.168.33.220"

  config.vm.provision "file", source: "./sources.list", destination: "/home/vagrant/sources.list"
  config.vm.provision "file", source: "./id_rsa.pub", destination: "~/.ssh/me.pub"
  config.vm.provision "shell", inline: <<-EOC
sleep 10s
rm /etc/apt/sources.list
cp /home/vagrant/sources.list /etc/apt/sources.list
apt-get update
cat /home/vagrant/.ssh/me.pub >> /home/vagrant/.ssh/authorized_keys
  EOC
end
```
讲解下两个文件变量
* sources.list 内容是ubuntu的国内源，参考文档[https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/](https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/)
* id_rsa.pub 内容是ansible playbook执行机器的公钥，建立公钥登录

常用命令