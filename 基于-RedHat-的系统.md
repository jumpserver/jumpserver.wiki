## Redhat/Centos/Fedora

##### 1. 安装git

   > yum -y install git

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