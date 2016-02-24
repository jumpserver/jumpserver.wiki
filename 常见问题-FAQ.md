1. 查看日志

   >  tail -f  /opt/jumpserver/logs/jumpserver.log

   >  注：里面包含了详细的日志，包含了账号和密码，一切完成后，请将 jumpserver.conf中的log改为 warning等

2. 推送系统用户失败,Authentication failed，报错如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/0.png)

   > 在系统用户列表,点击系统用户名称，查看系统用户详情，**把鼠标放到失败按钮上**，会看到失败的原因，如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/1.png)


   >  原因：管理用户不对或密码不对

   >  解决：查检你的管理帐号设置的正确，管理帐号是后端服务器真实存在的，再重新推送。如下图

   ![webterminal](https://github.com/jumpserver/static/blob/master/wiki/faq/3.jpg)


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


6. Crypto，HAVE_DECL_MPZ_POWM_SEC等错误

	> 很常见的错误，通常是由 pycrypto的版本问题，请卸载重新安装

	> pip uninstall pycrypto 
	
	> rm -rf /usr/lib64/python2.6/site-packages/Crypto/

	> rm -rf  /usr/lib64/python2.6/site-packages/pycrypto-2.6.1-py2.6-linux-x86_64.egg（大部分不执行这条就能解决）
	
	> pip install pycrypto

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


8. 隔天后web连接terminal  Connection Reset By Peer

    > 数据库默认设置的闲时超时时间为 8小时，请增大该超时时间，保证连接不被数据库断开

    > 可以增加 执行 python manage.py crontab add 定期收集资产信息，保证每天连接都有使用

9. 中文报错 'ascii' codec can't encode characters in position 6-7: ordinal not in range(128)

    > cd /opt/jumpserver/install 

    > cp zzjumpserver.sh /etc/profile.d

    > vim /etc/passwd 修改用户的shell为bash

    > 注：更新没有测试导致的，已经回滚