一、环境 

debian，ubuntu 系统

二、安装依赖

apt-get install vim git python-pip libmysqlclient-dev gcc automake autoconf python-dev sshpass lrzsz python-mysqldb

注：如果报没有找安装包，请添加系统更新源

三、 下载jumpserver 

cd /opt 

git clone https://github.com/ibuler/jumpserver.git

四、 执行快速安装脚本 

cd jumpserver/install && pip install -r requirements.txt

五、修改安装脚本

vim install.py

......

......

    #@staticmethod

    #def _rpm_repo():

        color_print('开始安装epel源', 'green')

        bash('yum -y install epel-release')

    @staticmethod

    def _depend_rpm():

        color_print('开始安装依赖rpm包', 'green')

        bash('apt-get -y install git python-pip libmysqlclient-dev gcc automake autoconf python-dev vim sshpass')

.......

六、安装

python install.py
 
注：debian，ubuntu系统上安装完成最后会出现服务启动失败 

1）根据提示输入相关信息，完成安装，完成安装后，请访问web，继续查看后续文档 

2）如果启动失败，请返回上层目录，手动运行 ./service.sh start启动 

3）如果./service.sh start启动失败 

请进入jumpserver目录，手动运行
 
python manage.py runserver 0.0.0.0:80 

python run_websocket.py 

4）如果启动失败，可能是由于 80端口和3000端口已经被占用，或者数据库账号密码不对，请检查

七、运行crontab，定期处理失效连接，定期更新资产信息 

cd .. && python manage.py crontab add