官方github：https://github.com/Meituan-Dianping/SQLAdvisor
```
#拉取最新代码
git clone https://github.com/Meituan-Dianping/SQLAdvisor.git

#安装依赖环境
yum install -y cmake libaio-devel libffi-devel glib2 glib2-devel bison
yum install http://www.percona.com/downloads/percona-release/redhat/0.1-3/percona-release-0.1-3.noarch.rpm #percona源，建议安装之前卸载所有mariadb*的软件包，避免冲突
yum install -y Percona-Server-shared-56 Percona-Server-server-56 Percona-Server-client-56

#设置软链接
cd /usr/lib64/
ls -l libperconaserverclient_r.so.18
ln -s libperconaserverclient_r.so.18 libperconaserverclient_r.so

#编译依赖项 sqlparser
1. cd SQLAdvisor/
2. cmake -DBUILD_CONFIG=mysql_release -DCMAKE_BUILD_TYPE=debug -DCMAKE_INSTALL_PREFIX=/usr/local/sqlparser ./
3. make && make install

#安装 SQLAdvisor 源码
1. cd sqladvisor/
2. cmake -DCMAKE_BUILD_TYPE=debug ./
3. make
4. cp sqladvisor /usr/local/bin

#接下来就可以使用sqladvisor了
#查看帮助信息
sqladvisor --help
Usage:
  sqladvisor [OPTION...] sqladvisor

SQL Advisor Summary

Help Options:
  -?, --help              Show help options

Application Options:
  -f, --defaults-file    sqls file
  -u, --username          username
  -p, --password          password
  -P, --port              port
  -h, --host              host
  -d, --dbname            database name
  -q, --sqls              sqls
  -v, --verbose          1:output logs 0:output nothing
#建议编辑配置文件调用，格式如下：
cat sql.cnf
[sqladvisor]
username=xx
password=xx
host=xx
port=xx
dbname=xx
sqls=sql1;sql2;sql3....
#使用方法
sqladvisor -f sql.cnf -v 1 
```