## Debian/Ubuntu

##### 1. 更新

   >  apt-get update

**注：**

       1. Debian 8.2 需要更换更新源,注释掉官方源，可以添加国内源，在update

##### 2. 安装依赖

   > apt-get install git

##### 3. 下载jumpserver 

   > cd /opt 

   > git clone https://github.com/jumpserver/jumpserver.git

##### 4. 执行安装脚本 

   > cd jumpserver/install

   > python install.py

**注:**

        1. 最小化安装环境可能没有装python，请执行 apt-get install python

        2. 安弹出输入数据库密码对话框时，别输入，直接回车就行

        3. 完成安装后，请访问web，继续查看后续文档
 
        4. 如果启动失败，请返回上层目录，手动运行 ./service.sh restart启动

        5. 默认账号密码 admin 5Lov@wife
 
#### 5. 客户端（后端服务器）无需安装agent，环境只要满足以下条件

        1. 后端服务器需要有python、sudo环境，

        2. 后端服务器如果开启了selinux，请安装 libselinux-python

**注:** 如果环境不满足以上条件，会导致推送系统用户，批量执行命令等功能失败