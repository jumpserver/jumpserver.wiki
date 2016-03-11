## Redhat/Centos/Fedora

##### 1. 安装依赖

   > yum -y install git python-devel

##### 2. 下载jumpserver

   > cd /opt 

   > git clone https://github.com/jumpserver/jumpserver.git

##### 3. 执行安装脚本 

   > cd jumpserver/install

   > pip install -r requirements.txt

   > python install.py

**注:**


        1. 安装过程中要求输入数据库密码时，直接回车就行

        2. 完成安装后，请访问web，继续查看后续文档
 
        3. 如果启动失败，请返回上层目录，手动运行 ./service.sh restart启动

        4. 默认账号密码 admin 5Lov@wife