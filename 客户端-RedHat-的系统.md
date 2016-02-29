## 客户端(后端服务器) 无需安装agent

环境要满足以下条件:which 查看

##### CentOS6.5

    [root@CentOS6.5 ~]# which sudo

    /usr/bin/sudo

    [root@CentOS6.5 ~]# which su

    /bin/su

    [root@CentOS6.5 ~]# which visudo

    /usr/sbin/visudo

    [root@CentOS6.5 ~]# which python

    /usr/bin/python

    [root@CentOS6.5 ~]# ls -l /etc/sudoers

    -r--r-----. 1 root root 4082 Feb 29 17:44 /etc/sudoers

##### CentOS7.0

    [root@CentOS7.0 ~]# which sudo

    /usr/bin/sudo

    [root@CentOS7.0 ~]# which su

    /usr/bin/su

    [root@CentOS7.0 ~]# which visudo

    /usr/sbin/visudo

    [root@CentOS7.0 ~]# which python

    /usr/bin/python

    [root@CentOS7.0 ~]# ls -l /etc/sudoers

    -r--r-----. 1 root root 4080 Feb 29 04:44 /etc/sudoers

##### RedHat6.5

    [root@RedHat6.5 ~]# which sudo

    /usr/bin/sudo

    [root@RedHat6.5 ~]# which su

    /bin/su

    [root@RedHat6.5 ~]# which visudo

    /usr/sbin/visudo

    [root@RedHat6.5 ~]# which python

    /usr/bin/python

    [root@RedHat6.5 ~]# ls -l /etc/sudoers

    -r--r-----. 1 root root 4082 Feb 29 17:44 /etc/sudoers

##### Fedora23

    [root@Fedora23 ~]# which sudo

    /usr/bin/sudo

    [root@Fedora23 ~]# which su

    /usr/bin/su

    [root@Fedora23 ~]# which visudo

    /usr/sbin/visudo

    [root@Fedora23 ~]# which python

    /usr/bin/python

    [root@Fedora23 ~]# ls -l /etc/sudoers

    -r--r-----. 1 root root 3333 Feb 29 09:45 /etc/sudoers

**注:**

    1.1 centos 系统版本 < 6.0，推送系统用户，会报错：visudo:command not found

    1.2 安装了其它软件（如devtoolset）会修改PATH 导致sudo命令的路径不是/usr/bin/sudo


        2. 后端服务器如果开启了selinux，请安装 libselinux-python

**注:** 

如果环境不满足以上条件，会导致推送系统用户，批量执行命令等功能失败