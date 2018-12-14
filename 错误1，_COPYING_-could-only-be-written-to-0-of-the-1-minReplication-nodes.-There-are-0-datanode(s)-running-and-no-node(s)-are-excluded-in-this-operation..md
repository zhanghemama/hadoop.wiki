step1，
chmod 777 ~/local/var/hadoop/hdfs/namenode
chmod 777 ~/local/var/hadoop/hdfs/datanode

step2,
确保防火墙已经关闭

step3，

hdfs-site.xml里面的dfs.datanode.data.dir的value

与core-site.xml里面的hadoop.tmp.dir的value

两个配置应该是指向同一个目录地址，而且必须是一个已经存在的linux目录(不存在目录的话，在启动hadoop时，必须手动创建，否则put文件到hdfs系统时就会报错)，
