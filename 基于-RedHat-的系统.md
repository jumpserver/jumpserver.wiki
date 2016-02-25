CentOS、RHEL 或 Fedora
------

#### 建议
	使用 centos 6 mini环境快速安装，安装过一些软件后，其中可能会安装一些不兼容的python库，

    如pycrypto, django, 会影响快速安装

####环境
	CentOS 6.x x86_64 mini
	iptables stop
	selinux disable
	
####开始
**1. 安装依赖rpm**

> yum -y install epel-release
 
> yum -y install git python-pip mysql-devel gcc automake autoconf python-devel vim sshpass lrzsz readline-devel

**2. 下载jumpserver**

> cd /opt
	
> git clone https://github.com/jumpserver/jumpserver.git

**3. 执行快速安装脚本**

<!--> wget https://bootstrap.pypa.io/ez_setup.py -O - | python
>
> pip install --upgrade pip -->

> cd jumpserver/install && pip install -r requirements.txt
> 
> python install.py

> cd ..
>
> python manage.py crontab add   # 运行crontab，定期处理失效连接，定期更新资产信息

#### 注意
	1.  根据提示输入相关信息，完成安装，完成安装后，请访问web，继续查看后续文档
 
	2. 如果启动失败，请返回上层目录，手动运行 ./service.sh restart启动

	3. 默认账号密码 admin 5Lov@wife
 
#### 注意：Client端（后端服务器）无需安装，环境要求满足以下条件
	1. 后端服务器需要有python、sudo环境才能使用推送用户，批量命令等功能

	2. 后端服务器如果开启了selinux，请安装 libselinux-python