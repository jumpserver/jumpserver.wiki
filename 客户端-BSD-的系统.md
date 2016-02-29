## 客户端(后端服务器) 无需安装agent

环境要满足以下条件:which 查看

##### FreeBSD 15.10









**注:**

     1. 后端服务器需要有python,sudo 环境,

     2. 跟which 查看路径是否一样

     3. 后端服务器如果开启了selinux，请安装 libselinux-python

如果环境不满足以上条件，会导致jumpserver在推送系统用户、批量执行命令等功能失败