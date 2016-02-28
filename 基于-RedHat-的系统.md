## CentOS/RHEL/Fedora

##### 1. 安装git

   > yum install git -y
 
   > yum -y install git python-pip mysql-devel gcc automake autoconf python-devel vim sshpass lrzsz readline-devel

##### 2. 下载jumpserver

   > cd /opt 

   > git clone https://github.com/jumpserver/jumpserver.git

##### 3. 执行安装脚本 

   > cd jumpserver/install

   > python install.py

**注:**

        1. 最小化安装环境可能没有装python，请执行 apt-get install python

        2. 安装过程中要求输入数据库密码时，直接回车就行

        3. 完成安装后，请访问web，继续查看后续文档
 
        4. 如果启动失败，请返回上层目录，手动运行 ./service.sh restart启动

        5. 默认账号密码 admin 5Lov@wife
 
 
#### 4. 客户端（后端服务器）无需安装agent，环境只要满足以下条件

        1. 后端服务器需要有python、sudo环境，

        2. 后端服务器如果开启了selinux，请安装 libselinux-python

**注:** 如果环境不满足以上条件，会导致推送系统用户，批量执行命令等功能失败