## Redhat/Centos/Fedora

#### 客户端(后端服务器) 无需安装agent

环境只要满足以下条件

        1. 后端服务器需要有python、sudo环境，

        2. 后端服务器如果开启了selinux，请安装 libselinux-python

**注:** 如果环境不满足以上条件，会导致推送系统用户，批量执行命令等功能失败