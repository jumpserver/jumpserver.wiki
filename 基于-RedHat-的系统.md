## Redhat/Centos/Fedora

#####适用于版本：v0.3.1-2

##### 1. 安装git

   > yum -y install git

##### 2. 下载jumpserver

   > cd /opt 

   > git clone https://github.com/jumpserver/jumpserver.git

   > 注：不要安装在/root、/home 等目录下，以免权限问题

##### 3. 执行安装脚本 

   > cd jumpserver/install

   > python install.py

**注:**


        1. 安装过程中要求输入数据库密码时，直接回车就行

        2. 完成安装后，请访问web，继续查看后续文档
 
        3. 如果启动失败，请返回上层目录，手动运行 python run_server.py 或 ./service.sh restart启动

        4. 默认账号密码 admin 5Lov@wife