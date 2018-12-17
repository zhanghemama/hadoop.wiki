第一步，CentOS7系统自带mariadb，所以先将它卸载。
#
[root@localhost ~]# rpm -qa|grep mariadb  // 查询出来已安装的mariadb
[root@localhost ~]# rpm -e --nodeps 文件名  // 卸载mariadb，文件名为上述命令查询出来的文件
#
第二步，安装mysql
#
1）yum -y list mysql*，yum库下查出来有
#
2）yum install mysql-server，yum install mysql-devel，安装依赖的时候会提示mariadb跟mysql冲突，可忽略--skip-broken3）在配置文件/etc/my.cnf的[mysqld]中加入character-set-server=utf8
#
4）启动mysql服务，service mysqld start
#
5）登陆mysql，mysql -u root -p
#
6）切换到mysql数据库，use mysql
#
7）修改密码UPDATE user SET password=password("你的密码") WHERE user='root';
#
8）刷新权限FLUSH PRIVILEGES;
#
9）用mysql -h -u root -p登陆
#