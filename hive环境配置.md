#
1.[官网](https://mirrors.cnnic.cn/apache/hive/hive-3.1.1/)下载apache-hive-3.1.1-bin.tar.gz,解压放在~/local/opt下
#
2.＄HIVE_HOME/conf目录下，hive-default.xml.template文件到hive-site.xml文件，修改内容如下，<configuration>
<property>
<name>javax.jdo.option.ConnectionURL</name>
<value>jdbc:mysql://slave2:3306/hive?characterEncoding=UTF-8</value>
</property>
<property>
<name>javax.jdo.option.ConnectionDriverName</name><value>com.mysql.jdbc.Driver</value>
</property>
<property>
<name>javax.jdo.option.ConnectionUserName</name>
<value>root</value>
</property>
<property>
<name>javax.jdo.option.ConnectionPassword</name>
<value>admin</value>
</property>
<property>
<name>hive.exec.local.scratchdir</name>
<value>/data/hive/scratchdir</value></property>
<property>
<name>hive.downloaded.resources.dir</name>
<value>/data/hive/resourcesdir</value>
</property>
<property>
<name>hive.querylog.location</name>
<value>/data/hive/querylog</value>
</property>
<property>
<name>hive.server2.logging.operation.log.location</name>
<value>/data/hive/operation</value>
</property></configuration>
#
3.修改/etc/profile文件，添加必要变量。内容如下：
export HADOOP_HOME=/opt/hadoop-3.1.1
export HIVE_HOME=/opt/apache-hive-3.1.1-bin
export PATH=$PATH:$HIVE_HOME/bin
#
4.复制相关jar包
1)把MySQL驱动包拷贝到Hive的lib目录。
cp ~/local/opt/mysql-connector-java-5.1.47-bin.jar(本机的目录) $HIVE_HOME/lib/
2)将Hive jline包拷贝到Hadoop的Yarn lib目录，并删除Hadoop Yarn lib目录对应的jline包。
cp $HIVE_HOME/lib/jline-2.12.jar $HADOOP_HOME/share/hadoop/yarn/lib/
rm -rf $HADOOP_HOME/share/hadoop/yarn/lib/jline-0.9.94.jar
#
5.在＄HIVE_HOME/bin启动hive，
[root@slave2 bin]# ./hive
#
6.可能会遇见错误,
#
1)Exception in thread "main" java.lang.RuntimeException: org.apache.hadoop.security.AccessControlException: Permission denied: user=root, access=EXECUTE, inode="/tmp":hadoop:supergroup:drwx------
#
解决：这个是因为root账户没有权限，hadoop用户有，切换到hadoop用户，赋给root用户权限
[hadoop@slave2 ~]$ hadoop fs -chown -R root:root  /tmp
再切换到root用户执行hive命令就可以了
#
2)No Route to host
解决：
查看防火墙状态：firewall-cmd --state
关闭防火墙：systemctl stop firewalld.service
#
Logging initialized using configuration in jar:file:/root/local/opt/apache-hive-3.1.1-bin/lib/hive-common-3.1.1.jar!/hive-log4j2.properties Async: true
Hive-on-MR is deprecated in Hive 2 and may not be available in the future versions. Consider using a different execution engine (i.e. spark, tez) or using Hive 1.X releases.
hive> 