第一步，准备环境，系统CentOS7 64bit
#
1.安装，我是在mac os10.13.4上安装VMWare Fusion，然后安装linux系统CentOS-7-x86_64-Minimal-1804
#
2.CentOS系统装好后，先确保能上网。网络模式选择NAT，详细见附件1和附件2.如果此时不能上网，可以ping www.baidu.com来测试，启动下对应的配置文件，/etc/sysconfig/network-scripts下ifcfg-XXX，执行命令ifup ifcfg-ens33.

启动配置文件后再ping下，此时网络应该好了。

附件1，选择网络模式![](https://github.com/zhanghemama/hadoop/blob/master/附件1.png)


附件2，网络选择share with my Mac![](https://github.com/zhanghemama/hadoop/blob/master/附件2.png)

附件3，我的机器上的网络配置文件ifcfg-ens33![](https://github.com/zhanghemama/hadoop/blob/master/附件3.png)
#
3.给CentOS，安装可视化桌面，yum -y groups install "GNOME Desktop",安装完后再配置下systemctl set-default graphical.target,最后reboot进去可视化桌面系统。
#
4.root账户登陆系统，然后创建一个hadoop用户，用给它sudo的权限，具体命令如下：

[root@localhost ~]$useradd hadoop

[root@localhost ~]$passwd hadoop

[root@localhost ~]$chmod u+w /etc/sudoers

[root@localhost ~]$vim /etc/sudoers

在

root ALL=(ALL) ALL

下添加

hadoop ALL=(ALL) ALL

[root@localhost ~]$chmod u-w /etc/sudoers
#
5.设置静态IP，VMware默认使用动态的IP，但是由于Hadoop集群是使用机器名进行定位的，在/etc/hosts中配置了机器名和IP的映射，如果IP不断变化，则需要不断修改配置文件，所以这里需要把IP设置为静态，方便后面的操作。
#
1）查看DNS信息，可以在/etc/resolv.conf中查看DNS信息，nameserver那项就是

[root@localhost ~]$vim /etc/resolv.conf

nameserver 192.168.222.2

search bogon
#
2）修改/etc/sysconfig/network-scripts/ifcfg-ens33(视自己机器上的文件而定，可以在目录/etc/sysconfig/network-scripts下用ls查看)

[root@localhost ~]$vim /etc/sysconfig/network-scripts/ifcfg-ens33

修改内容如下：

DEVICE=eth0

BOOTPROTO=static

IPADDR=192.168.222.131（视自己机器网络的网关而定，前三位要与网关一样）

NETMASK=255.255.255.0

GATEWAY=192.168.222.2（自己机器网络的网关）

HWADDR=00:0C:29:C3:34:BF（这个需要根据自己的机器进行设置，ifconfig进行查看）

ONBOOT=yes

TYPE=Ethernet

IPV6INIT=no

DNS1=192.168.222.2（与自己机器网络的网关一样）
#
3）修改/etc/sysconfig/network。

[root@localhost ~]$vim /etc/sysconfig/network

NETWORKING=yes

NETWORKING_IPV6=no

HOSTNAME=localhost.localdomain

GATEWAY=192.168.222.2（自己机器网络的网关）

重启网络服务

[root@localhost ~]$service network restart
#
4）关闭防火墙并修改其启动策略为不开机启动。如果执行下面命令提示iptables.service找不到，则需要安装，yum install iptables-services.x86_64(可以yum list，列出所有可以安装的，然后通过iptables查找)

[root@localhost ~]$service iptables stop

防火墙不开机启动

[root@localhost ~]$chkconfig iptables off
#
6.安装jdk，
#
1)CentOS系统自带安装了，如果没有可以查找并安装。

[root@localhost ~]$yum search jdk

[root@localhost ~]$yum install java-1.8.0-openjdk-1.8.0.191.b12-1.el7_6.x86_64 -y
#
2)设置环境变量，

[root@localhost ~]$ll /etc/alternatives/java 

可以查看jdk路径，然后修改配置文件

[root@localhost ~]$vim /etc/profile

在末尾追加

export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.191.b12-1.el7_6.x86_64

export MAVEN_HOME=/home/hadoop/local/opt/apache-maven-3.3.1

export JRE_HOME=$JAVA_HOME/jre

export PATH=$JAVA_HOME/bin:$MAVEN_HOME/bin:$PATH

export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar

保存配置后使用

source /etc/profile

使得配置立即生效
#
3）使用java-version命令查看环境变量配置是否成功。

[root@localhost ~]$java -versionopenjdk version "1.8.0_191"

OpenJDK Runtime Environment (build 1.8.0_191-b12)

OpenJDK 64-Bit Server VM (build 25.191-b12, mixed mode)
#
7.克隆虚拟机，先把CentOS关机，然后take snapshots，然后在某个snapshot上面右键选中Create Full Clone，参考附件4，5


附件4![](https://github.com/zhanghemama/hadoop/blob/master/附件4.png)


附件5![](https://github.com/zhanghemama/hadoop/blob/master/附件5.png)

克隆完成，启动机器后，会出现没有网络设备信息，无法连接网络的情况，解决方案如下：

删除/etc/udev/rules.d/70-persistent-net.rules，修改/etc/sysconfig/network-scripts/ifcfg-eth0，注释硬件地址那一行，重启系统，重新启动网络配置文件ifcfg-ens33。
#
8.配置ssh免密码登陆
#
1）启动三台机器，分别修改机器名为master、slave1、slave2，重启系统。

[root@localhost ~]$vim /etc/sysconfig/network

修改内容如下

NETWORKING=yes

NETWORKING_IPV6=no

HOSTNAME=master

下面操作都是在hadoop用户下操作的
#
2）修改master上的/etc/hosts。

[hadoop@master ~]$sudo vim /etc/hosts

内容如下

192.168.222.131 master

192.168.222.132 slave1

192.168.222.133 slave2
#
3）将hosts文件复制到slave1和slave2。

[hadoop@master ~]$sudo scp /etc/hosts root@slave1:/etc

[hadoop@master ~]$sudo scp /etc/hosts root@slave2:/etc
#
4）在master机器上使用hadoop用户登录（确保接下来的操作都是通过hadoop用户执行）。执行＄ssh-keygen-t rsa命令产生公钥。

[hadoop@master ~]$ssh-keygen -t rsa

Generating public/private rsa key pair.

Enter file in which to save the key (/home/hadoop/.ssh/id_rsa):

Enter passphrase (empty for no passphrase):

Enter same passphrase again:

Your identification has been saved in /home/hadoop/.ssh/id_rsa.

Your public key has been saved in /home/hadoop/.ssh/id_rsa.pub.

The key fingerprint is:

7b:75:98:eb:fd:13:ce:0f:c4:cf:2c:65:cc:73:70:53 hadoop@master

The key's randomart image is:

+--[ RSA 2048]----+

| E

| .

| ...

| +=.

| S ++.*

| . . + Bo

| . . . ==

| . . . *

| . ..=

+-----------------+
#
5）将公钥复制到slave1和slave2。

[hadoop@master ~]$ssh-copy-id -i ~/.ssh/id_rsa.pub slave1

#

输入

hadoop@slave1

的密码

[hadoop@master ~]$ssh-copy-id -i ~/.ssh/id_rsa.pub slave2

#

输入

hadoop@slave2

的密码
#
6）再次登录，已经可以不需要密码可以登录slave1，slave2。

[hadoop@master ~]$ssh slave1

Last login: Wed Mar 25 14:40:41 2015 from master
#
7）现在在master机器上ssh ‘master’ 依然需要输入密码，上面的操作后生成了id_rsa（私钥）、id_rsa.pub(公钥)

[hadoop@master ~]$cd ~/.ssh 

[hadoop@master ~]$cp id_rsa.pub authorized_keys

[hadoop@master ~]$sudo vim /etc/ssh/sshd_config

修改以下内容，没有就添加，前面有#的删掉#

PermitRootLogin yes

PasswordAuthentication yes

HostKey /etc/ssh/ssh_host_rsa_key

RSAAuthentication yes

PubkeyAuthentication yes

AuthorizedKeysFile   .ssh/authorized_keys

接下来重启sshd服务

sudo systemctl restart sshd.service

接下来修改文件权限，

chmod 700 ~

chmod 700 ~/.ssh

chmod 644 ~/.ssh/authorized_keys 

chmod 600 ~/.ssh/id_rsa 

至此环境就配置好了，下一步安装hadoop
#
第二步，安装hadoop
#
1）在Hadoop官网网站，下载稳定版的并且已经编译好的二进制包，并解压缩。

[hadoop@master ~]$wget

http://mirrors.hust.edu.cn/apache/hadoop/common/hadoop-3.1.1/

hadoop-3.1.1.tar.gz

[hadoop@master ~]$tar -zxf hadoop-3.1.1.tar.gz -C ~/local/opt

[hadoop@master ~]$cd ~/local/opt/hadoop-3.1.1
#
2）设置环境变量：

[hadoop@master ~]$vim ~/.bashrc

export HADOOP_PREFIX=$HOME/local/opt/hadoop-3.1.1

export HADOOP_COMMON_HOME=$HADOOP_PREFIX

export HADOOP_HDFS_HOME=$HADOOP_PREFIX

export HADOOP_MAPRED_HOME=$HADOOP_PREFIX

export HADOOP_YARN_HOME=$HADOOP_PREFIX

export HADOOP_CONF_DIR=$HADOOP_PREFIX/etc/hadoop

export PATH=$PATH:$HADOOP_PREFIX/bin:$HADOOP_PREFIX/sbin
#
3）修改配置文件（etc/hadoop/hadoop-env.sh），添加下面的命令（这里需要注意JAVA_HOME的设置需要根据自己机器的实际情况进行设置）：

export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.191.b12-1.el7_6.x86_64/jre
#
4）修改配置文件（etc/hadoop/core-site.xml），内容如下：

<configuration>

<property>

<name>fs.defaultFS</name>

<value>hdfs://master</value>

</property>

<property>

<name>hadoop.tmp.dir</name>

<value>/home/hadoop/local/var/hadoop/tmp/hadoop-${user.name}</value>

</property>

</configuration>

如没有配置hadoop.tmp.dir参数，此时系统默认的临时目录为：/tmp/hadoo-hadoop。而这个目录在每次重启后都会被删掉，必须重新执行format才行，否则会出错
#
5）修改配置文件（etc/hadoop/hdfs-site.xml），内容如下：

<configuration>

<property>

<name>dfs.datanode.data.dir</name>

<value>file:///home/hadoop/local/var/hadoop/hdfs/datanode</value>

</property>

<property>

<name>dfs.namenode.name.dir</name>

<value>file:///home/hadoop/local/var/hadoop/hdfs/namenode</value>

</property>

<property>

<name>dfs.namenode.checkpoint.dir</name>

<value>file:///home/hadoop/local/var/hadoop/hdfs/namesecondary</value>

</property>

<property>

<name>dfs.replication</name>

<value>2</value>

</property>

</configuration>

 (备注：replication 是数据副本数量，默认为3，salve少于3台就会报错)
#
6）修改配置文件（etc/hadoop/yarn-site.xml），内容如下：

<configuration>

<property>

<name>yarn.nodemanager.aux-services</name>

<value>mapreduce_shuffle</value>

</property>

<property>

<name>yarn.resourcemanager.hostname</name>

<value>master</value>

</property>

</configuration>
#
7）修改配置文件（etc/hadoop/mapred-site.xml），内容如下：

<configuration>

<property>

<name>mapreduce.framework.name</name>

<value>yarn</value>

</property>

<property>

<name>mapreduce.jobtracker.staging.root.dir</name>

<value>/user</value>

</property>
<configuration>
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
    <property>
        <name>yarn.app.mapreduce.am.env</name>
        <value>HADOOP_MAPRED_HOME=${HADOOP_HOME}</value>
    </property>
    <property>
        <name>mapreduce.map.env</name>
        <value>HADOOP_MAPRED_HOME=${HADOOP_HOME}</value>
    </property>
    <property>
        <name>mapreduce.reduce.env</name>
        <value>HADOOP_MAPRED_HOME=${HADOOP_HOME}</value>
    </property>
备注，这三行在hadoop3.1.1上需要设置，否则找不到mr的时候找不到类
</configuration>
#
8）格式化HDFS：

[hadoop@master ~]$hdfs namenode -format
#
9）启动hadoop集群，启动结束后使用jps命令列出守护进程验证安装是否成功。如果提示没有jps命令，则需要安装ant,yum install ant

启动HDFS,

[hadoop@master ~]$start-dfs.sh

启动

Yarn

[hadoop@master ~]$start-yarn.sh# master

主节点：

[hadoop@master ~]$jps

3717 SecondaryNameNode

3855 ResourceManager

3539 NameNode

3903 JobHistoryServer

4169 Jps