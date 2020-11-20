# 架构图
![](https://github.com/imblackjack/gitbook/blob/master/assets/mysql主主.png?raw=true)

# 配置
```
#192.168.1.20 server1
[root@192.168.1.20:~]# vim /etc/my.cnf
skip_name_resolve=ON
innodb_file_per_table=ON

log-bin=mysql-bin
relay-log=relay-log
server_id=1
auto_increment_offset=1
auto_increment_increment=2
```

```
#192.168.1.20 server2
[root@192/168.1.21:~]# vim /etc/my.cnf
skip_name_resolve=ON
innodb_file_per_table=ON
log-bin=mysql-bin

relay-log=relay-log
server_id=2
auto_increment_offset=2
auto_increment_increment=2
```

```
#启动mysql
#20
mysql> GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'repluser'@'192.168.1.21' IDENTIFIED BY 'REPLuser@123';
mysql> FLUSH PRIVILEGES;
mysql> SHOW MASTER STATUS;
+------------------+----------+--------------+------------------+-------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
+------------------+----------+--------------+------------------+-------------------+
| mysql-bin.000001 |     1751 |              |                  |                   |
+------------------+----------+--------------+------------------+-------------------+

#21
mysql> GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'repluser'@'192.168.1.20' IDENTIFIED BY 'REPLuser@123';
mysql> FLUSH PRIVILEGES;
mysql> CHANGE MASTER TO MASTER_HOST='192.168.1.20', MASTER_USER='repluser', MASTER_PASSWORD='REPLuser@123', MASTER_LOG_FILE='mysql-bin.000001', MASTER_LOG_POS=1751;
mysql> start slave;
mysql> show slave status\G
*************************** 1. row ***************************
               Slave_IO_State: 
                  Master_Host: 192.168.1.20
                  Master_User: repluser
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: mysql-bin.000001
          Read_Master_Log_Pos: 1751
               Relay_Log_File: relay-log.000001
                Relay_Log_Pos: 4
        Relay_Master_Log_File: mysql-bin.000001
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
        ...
mysql> show master status;
+------------------+----------+--------------+------------------+-------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
+------------------+----------+--------------+------------------+-------------------+
| mysql-bin.000004 |     1241 |              |                  |                   |
+------------------+----------+--------------+------------------+-------------------+


#20
mysql> CHANGE MASTER TO MASTER_HOST='192.168.1.21', MASTER_USER='repluser', MASTER_PASSWORD='REPLuser@123', MASTER_LOG_FILE='mysql-bin.000004', MASTER_LOG_POS=1241;
mysql> START SLAVE;
mysql> show slave status\G
*************************** 1. row ***************************
               Slave_IO_State: 
                  Master_Host: 192.168.1.21
                  Master_User: repluser
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: mysql-bin.000004
          Read_Master_Log_Pos: 1241
               Relay_Log_File: relay-log.000001
                Relay_Log_Pos: 4
        Relay_Master_Log_File: mysql-bin.000004
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
        ...
```
# 测试
```
#20
mysql> create database mydb;
#21
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mydb               |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.00 sec)
#21
mysql> create databse 007db;
#20
mysql> show databases;
+--------------------+
| Database          |
+--------------------+
| information_schema |
| 007db              |
| mydb              |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
6 rows in set (0.00 sec)

#插入数据
#20
mysql> CREATE TABLE myname (Stu_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,Name CHAR(30));
mysql> INSERT INTO myname SET Name='xiaoming';
Query OK, 1 row affected (0.16 sec)

mysql> INSERT INTO myname SET Name='xiaowang';
Query OK, 1 row affected (0.05 sec)

mysql> INSERT INTO myname SET Name='xiaohong';
Query OK, 1 row affected (0.06 sec)

#21
mysql> INSERT INTO myname SET Name='songjiang';
Query OK, 1 row affected (0.06 sec)

mysql> INSERT INTO myname SET Name='guanyu';
Query OK, 1 row affected (0.05 sec)

mysql> INSERT INTO myname SET Name='zhangfei';
Query OK, 1 row affected (0.06 sec)

mysql> select * from myname;
+--------+-----------+
| Stu_id | Name      |
+--------+-----------+
|      1 | xiaoming  |
|      3 | xiaowang  |
|      5 | xiaohong  |
|      6 | songjiang |
|      8 | guanyu    |
|    10 | zhangfei  |
+--------+-----------+
6 rows in set (0.00 sec)

#由上可见20这台mysql插入数据为基数ID,21这台mysql插入数据为偶数ID

ps:细心的同学会发现，这样插入ID不是连续的，怎么能够让ID连续呢，且听下回分解！

```