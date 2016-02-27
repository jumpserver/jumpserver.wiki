## Debian/Ubuntu 系统

##### 1. 更新源

   >  apt-get update

注：Debian 8.2 需要更换更新源,注释掉官方源，可以添加国内源，在update

##### 2. 安装依赖

   > apt-get install git

##### 3. 下载jumpserver 

   > cd /opt 

   > git clone https://github.com/jumpserver/jumpserver.git

##### 4. 执行安装脚本 

   > cd jumpserver/install

   > python install.py

注：

    1.最小化安装环境可能没有装python，请执行 apt-get install python

    2.安弹出输入数据库密码对话框时，别输入，直接回车就行



##### 注意:

	1.  根据提示输入相关信息，完成安装，完成安装后，请访问web，继续查看后续文档
 
	2. 如果启动失败，请返回上层目录，手动运行 ./service.sh restart启动

	3. 默认账号密码 admin 5Lov@wife
 
##### 注意：Client端（后端服务器）无需安装，环境要求满足以下条件

	1. 后端服务器需要有python、sudo环境才能使用推送用户，批量命令等功能

	2. 后端服务器如果开启了selinux，请安装 libselinux-python