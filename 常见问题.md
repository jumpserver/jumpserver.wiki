## 常见问题 FAQ

#####适用于版本：v0.3.0-1

1. 查看日志

   >  tail -f  /opt/jumpserver/logs/jumpserver.log

   >  注：里面包含了详细的日志，包含了账号和密码，一切完成后，请将 jumpserver.conf中的log改为 warning等

2. 推送系统用户失败,Authentication failed，报错如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/0.png)

   > 在系统用户列表,点击系统用户名称，查看系统用户详情，**把鼠标放到失败按钮上或点击**，会看到失败的原因，如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/1.png)


   >  原因：管理用户不对或密码不对

   >  解决：查检你的管理帐号设置的正确，管理帐号是后端服务器真实存在的，再重新推送。如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/3.png)


3. 安装时或加用户发送邮件发送失败

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/4.png)

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/7.png)

	> 原因：出现mail,smtp等错误通常都是由于发送邮件导致的

	> 解决：请尝试不同提供商的邮件设置

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/5.png)

	> 原因：该邮箱并不存在

	> 解决：使用真实邮箱

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/6.png)


	> 原因：ssl没有启用

	> 解决：vim /opt/jumpserver/jumpserver.conf 中 email_use_tls = False 将False改为True 


4. service启动失败

	> 请进入jumpserver目录，手动运行 

	> python manage.py runserver 0.0.0.0:80

	> python run_websocket.py 

	> 注：如果启动失败，可能是由于 80端口和3000端口已经被占用，或者数据库账号密码不对，请检查

5. 监控，websocket, web命令执行失败

	> 他们会像运行的websocket服务发起请求，可能是websocket没有启动，可能是Jumpserver.conf中 websocket的地址不正确，

	> 务必保证设置的地址用户可以访问到(映射或防火墙等), service.sh先关掉服务器，手动运行（见4), 查看websocket的console输出


6. Crypto，getStrongprime,HAVE_DECL_MPZ_POWM_SEC等错误

  ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/22.png)

  ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/31.png)

	> 很常见的错误，通常是由 pycrypto的版本问题，请卸载重新安装

	> pip uninstall pycrypto 
	
	> rm -rf /usr/lib64/python2.6/site-packages/Crypto/

	> rm -rf  /usr/lib64/python2.6/site-packages/pycrypto-2.6.1-py2.6-linux-x86_64.egg（大部分不执行这条就能解决）
	
	> pip install pycrypto==2.4.1

7. 用户，系统用户，管理用户对比

	> 为了简单的描述这个问题，我们举例来说明， 用户 小明(公司员工)， 系统用户 dev(后端服务器上存在的账号),

	>  授权时将 系统用户dev在某台服务器授权给小明时，这是小明登陆后面的服务器，其实是登陆了服务器上的dev用户,

	>  类似  [xiaoming@localhost ~]$ ssh dev@somehost 。管理账号是为了帮助大家推送系统用户用的，

	>  在jumpserver上新建系统用户并推送，其实相当于 ssh 管理账户@somehost -e 'useradd 系统账号', 

	> 当然，我们是用ansible完成这样的操作,流程图如下图


   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/8.jpg)


8. web登录，当前帐号是admin 账号，想WebTerminal,报没有授权系统用户如下图 

  ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/9.png)

    > 原因：admin超级管理员也是需要在授权规则里添加 

    > 解决：授权规则里添加 admin，如下图

  ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/10.png)

9. 运行run_websocket.py 结果,报错 django.db.utils.OperationalError: (1045, &quot;Access denied for user &#039;jumpserver&#039;@&#039;127.0.0.1&#039; (using password: YES)&quot;) 

    > 原因： 通常是配置信息不对

    > 解决：先查检 mysql -u jumpserver -p -h 127.0.0.1 正常登录 ，再查检一下jumpserver.conf 配置文件中[db]部分信息是否正确 

10. 安装完成后，使用admin登陆,输入正确密码点击登陆还是停留在登陆页面，也不提示用户名密码失败。若估计输入错误的用户名密码就会提示密码错误 

    > 原因：IE浏览器不兼容，兼容问题

    > 解决：换成Chrome、火狐、360要用极速模式 

11. cd jumpserver/install &amp;&amp; pip install -r requirements.txt  安装报错 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/11.png)

    > 原因：可能被墙了

    > 解决：pip install -r requirements.txt 多尝试几次

12. web terminal 链接空白 如图 

  ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/12.png)

    > 原因：cat /opt/jumpserver/jumpserver.conf 查看 [websocket]部分，端口是不是写在了下一行，如下图
 
   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/13.png)

    > 解决：修改成 web_socket_host = 172.19.92.129:3000 

13. 用户连接时候 包 python: can&#039;t open file &#039;/opt/jumpserver/connect.py&#039;: [Errno 2] No such file or directory 

    > 原因：安装文件,不是放在/opt/jumpserver下面，不想放这目录下

    > 解决：修改 /etc/profile.d/zzjumpserver.sh 中的connect.py路径

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/14.png)

14. web terminal 无法连接上

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/15.png)


    > 1.原因：数据库超时 如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/16.png)

    > 解决：这是Django的一个BUG，官方修改意见，修改django相关代码来解决. 

    > cd /usr/lib/python2.6/site-packages/django/db/backends 

    > vim __init__.py  在122行处修改
 
    > if self.connection is None **or not self.is_usable():**

    > 注：字体加粗为修改部分 

    > 如果修改django相关代码没解决，在参考以下这个方法 

    > 解决：需要把数据库的timeout设置长些

    > wait_timeout            = 864000 

    > mysql&gt;set global wait_timeout=864000; 

    > 然后修改：vim /etc/my.cnf   重启一下服务 service mysqld restart 

    > [mysqld] 

    > wait_timeout            = 864000 

    > interactive_timeout  = 864000 

    > 2.原因：Websocket: session_key: 这个后面是空的 如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/17.png)

    > 注：可以查看日志 tail -n 30 /opt/jumpserver/logs/jumpserver.log  确认一下是不是这个原因 

    > 正常是这样run_websocket.py - DEBUG - Websocket: session_key: 5x9dt47i4oluoeyusw3feav7b81lai86

    > 解决：可能是访问地址和jumpserver.conf的[websocket]部分写的不一致 

    > vim /opt/jumpserver/jumpserver.conf 

    > [websocket] 

    > web_socket_host = 192.168.20.137:3000

    > 3.报错如图 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/18.png)

    > 原因：使用域名或者更换ip时，没有对jumpserver.conf 配置文件进行相应修改 

    > 解决：修改相应jumpserver.conf 配置文件 

    > 4.原因：docker 网络配置用NAT（公网访问，默认端口：3000也要映射）
 
    > 解决：web_socket_host = 宿主机的ip+端口 

    > 5.原因：jumpserver部署在内网,通过防火墙提供公网端口的时候 ,连不上 

    > 解决：jumpserver.conf文件
 
    > [websocket] 

    > web_socket_host =ip:3000 中ip地址必须是websocket映射的公网地址,否则webssh方式,连不上. 

    > 6.ServerError: 端口可能不对 Connect SSH Socket Port Error, Please Correct it.
 
    > 原因：后端服务器是否没有启动，关机状态。 


15. web terminal 登录后会自动换行，以及执行命令有一个“-”就会换行，如下图 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/19.png)

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/20.png)

    > 原因： webtermina默认字体使用Monaco

    > 解决：安装Monaco字体 或者更新至v0.3.1 

16. 报错如图 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/21.png)

    > 解决：pip install paramiko --upgrade 

17. 推送系统用户时，报错：visudo:command not found 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/24.png)

    > 原因：centos 系统版本 < 6.0会有这个问题 

    > 解决：ln -s /usr/sbin/visudo /usr/bin/visudo 加了个软连接 可以了 

18. 报错UnicodeEncodeError如图 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/23.png)

    > 原因：主机名不支持用中文 

    > 解决：主机名不要用中文 


19. 在web-terminal 界面，使用ll 命令，如果出来的内容有中文，会导致界面无响应 

    > 原因：原先是LANG=zh_CN.GB18030 

    > 解决：使用root帐号再/etc/sysconfig/i18n 修改内容LANG=&quot;zh_CN.UTF-8&quot; 

20. 使用vi /etc/resolv.conf  ，web界面无响应了 

    > 原因：使用的普通用户没有操作这些文件夹的权限 

    > 解决：用root帐号赋予权限就可以了 

21. 没有该用户，或许你是以root运行的 No that user

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/29.png)
 
    > 解决：cd /etc/profile.d 

    > vim zzjumpserver.sh 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/28.png)

    > export LANG='zh_CN.UTF-8'

    > if [ "$USER" != "admin" ] && [ "$USER" != "root" ];then

    > ...

    > ...

22. 用户无法登录、登录时闪退 

    > 解决：解决就是进入单用户模式，cd /etc/profile.d 删除目录下的zzjumpserver.sh，然后reboot 重启就可以登录了

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/27.png)

    > 注：文件是被保护的不能删除 运行下面命令 把系统文件权限改成可读写（rw），命令mount -o remount,rw / 

    > 登录后:cd /opt/jumpserver/install/ 

    > vim zzjumpserver.sh 

    > 同问题21.没有该用户，或许你是以root运行的 No that user 解决方法修改文件
 
    > 然后cp /opt/jumpserver/install/zzjumpserver.sh /etc/profile.d/ 

23. ssh密钥登录不上，如图 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/26.png)

    > 原因：172.19.16.230是Client端（后端服务器），而直接登录后端服务器肯定不对 

    > 解决：35054用户应该先登录jumpserver 在跳转登录172.19.16.230 

24. jumpserver如何更新代码
 
    > cd /opt/jumpserver
 
    > git pull 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/25.png)

25. 推送系统用户失败：错误提示是/var/tmp/scl5N8iRw: line 8: -k: command not found 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/30.png)

    > 原因：后端服务器安装了软件（如devtoolset）会修改PATH 导致sudo命令的路径不是/usr/bin/sudo 
which sudo查看sudo命令的路径是否为/usr/bin/sudo 

    > 解决：可以弄个软链接 或者 把路径改回去 或者 卸载软件 

26. 报错如图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/32.png)

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/33.png)

    > 原因：更新没有测试导致的，cat /etc/passwd 用户shell为connect.py ,已经回滚 

    > 解决：请更新 

    > git pull 

    > rm -rf /etc/profile.d/zzjumpserver.sh 

    > cd /opt/jumpserver/install 

    > cp zzjumpserver.sh /etc/profile.d 

    > vim /etc/passwd 修改用户的shell为bash 

    > `dev:x:1002:1001::/home/dev:/bin/bash` 

27. 输入g没有显示组  

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/34.png)

    > 原因：授权规则 方式中 没有选择资产组   授权   

    > 解决：授权规则 方式中  选择资产组   授权  输入g 才会显示 

28. 请输入正确ID

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/35.png)

    > 原因：知道登录资产ID，直接输入ID 

    > 解决：应该先输入p再输入ID 

29. Error: ansible requires a json module, none found!

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/36.png) 

    > 原因：client 端python版本过低，python < 2.6 

    > 解决：要不升级python要不就安装python-simplejson 

31. 推送系统用户报错cp:/etc/sudoers: NO such file or directory ..

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/37.png)

    > 原因：FreeBSD 默认在/usr/local/etc/sudoers 

    > 解决：ln -s /usr/local/etc/sudoers /etc/sudoers 

30. 推送系统用户报错如图 LANG=C:command not found 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/38.png)


    > 原因：FreeBSD 系统默认shell 为csh 

    > 解决：安装bash 

    > cd /usr/ports/shells/bash

    > make install clean

    > chsh -s /usr/local/bin/bash

    > 退出：

    > exit

    > 在登录执行：

    > echo $SHELL          // 显示/usr/local/bin/bash说明更改成功

    > 创建软链接：

    > ln -s /usr/local/bin/bash /bin/bash

32. SSH Error: Permission denied (publickey) 

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/39.png)

    > 原因：/etc/ssh/sshd_config  关闭ssh密码登录 

    > 解决：PasswordAuthentication yes   #不能关闭ssh密码登录 

33. 推送系统用户报错：Aborting, target useres selinux but python bindings( libselinux-python)are n't installed!

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/40.png)

    > 原因：后端服务器开启了selinux

    > 解决：yum install libselinux-python -y

34. 认证失败 Authentication Error 如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/42.png)

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/43.png)

    > 原因：后端服务器的sshd_config 中 UsePAM no

    > 解决：改为 UsePAM yes

35. 推送系统用户报错：FAILED: key cannot be used for signing

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/44.png)

    > 原因：批量导入资产：其中管理账号（使用默认），而默认设置并没有设置

    > 解决：设置-->默认设置

36. 报错如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/45.png)

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/46.png)

    > 原因：后端服务器没有启动

    > 解决：启动后端服务器


36. git clone 失败

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/47.png)

    > 原因：系统时间没对上

    > 解决：设置一下系统时间

37. 安装报错： gcc:error: /usr/lib/rpm/redhat/redhat-hardened-cc1: NO such file or directory

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/48.png)

    > 原因：依赖包没有装全

    > 解决：yum -y install rpm-build

38. 报错如图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/49.png)

    > 原因：文件找不到

    > 解决：先查看 ll /usr/lib64/libssl*  然后需要创建相应的软链接

39. 使用拥有sudo权限的用户做为管理用户而不使用root 

    > 解决：客户端：vim /etc/sudoers 添加 user    ALL=(ALL)   NOPASSWD:ALL

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/50.png)