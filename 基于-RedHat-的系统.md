## Redhat/Centos/Fedora

#####安装方法适用于版本：v0.3.0

##### 1. 安装依赖

   > yum -y install epel-release
 
   > yum -y install git python-pip mysql-devel gcc automake autoconf python-devel vim sshpass lrzsz readline-devel 

##### 2. 下载jumpserver

   > cd /opt     ## 不要安装到/root等目录

   > git clone https://github.com/jumpserver/jumpserver.git

##### 3. 执行安装脚本 

   > cd jumpserver/install


   > python install.py

##### 4.运行crontab，定期处理失效连接，定期更新资产信息
 
   > cd .. && python manage.py crontab add 

**注:**


        1. 安装过程中要求输入数据库密码时，直接回车就行

        2. 完成安装后，请访问web，继续查看后续文档
 
        3. 如果启动失败，请返回上层目录，手动运行 ./service.sh restart启动

        4. 默认账号密码 admin 5Lov@wife