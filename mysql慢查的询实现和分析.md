```
#sql脚本
[root@172.31.191.123:~/mysql]# cat slow_query_test.sql 
CREATE TABLE dept(
deptno MEDIUMINT  UNSIGNED  NOT NULL  DEFAULT 0 comment '编号',  
dname VARCHAR(20)  NOT NULL  DEFAULT "" comment '名称', 
loc VARCHAR(13) NOT NULL DEFAULT "" comment '地点'
) ENGINE=MyISAM DEFAULT CHARSET=utf8 comment '部门表' ;

CREATE TABLE emp
(empno  MEDIUMINT UNSIGNED  NOT NULL  DEFAULT 0, 
ename VARCHAR(20) NOT NULL DEFAULT "" comment '名字', 
job VARCHAR(9) NOT NULL DEFAULT "" comment '工作',
mgr MEDIUMINT UNSIGNED NOT NULL DEFAULT 0 comment '上级编号',
hiredate DATE NOT NULL comment '入职时间',
sal DECIMAL(7,2)  NOT NULL comment '薪水',
comm DECIMAL(7,2) NOT NULL comment '红利',
deptno MEDIUMINT UNSIGNED NOT NULL DEFAULT 0 comment '部门编号' 
)ENGINE=MyISAM DEFAULT CHARSET=utf8 comment '雇员表';

CREATE TABLE salgrade(
grade MEDIUMINT UNSIGNED NOT NULL DEFAULT 0 comment '等级',
losal DECIMAL(17,2)  NOT NULL comment '最低工资',
hisal DECIMAL(17,2)  NOT NULL comment '最高工资'
)ENGINE=MyISAM DEFAULT CHARSET=utf8 comment '工资级别表';

INSERT INTO salgrade VALUES (1,700,1200);
INSERT INTO salgrade VALUES (2,1201,1400);
INSERT INTO salgrade VALUES (3,1401,2000);
INSERT INTO salgrade VALUES (4,2001,3000);
INSERT INTO salgrade VALUES (5,3001,9999);

delimiter $
create function rand_num() 
returns tinyint(6) READS SQL DATA 
begin 
  declare return_num tinyint(6) default 0;
  set return_num = floor(1+rand()*30);
  return return_num;
end $

delimiter $
create function rand_string(n INT) 
returns varchar(255) READS SQL DATA 
begin 
  declare chars_str varchar(100) default
  'abcdefghijklmnopqrstuvwxyzABCDEFJHIJKLMNOPQRSTUVWXYZ';
  declare return_str varchar(255) default '';
  declare i int default 0;
  while i < n do 
    set return_str =concat(return_str,substring(chars_str,floor(1+rand()*52),1));
    set i = i + 1;
  end while;
  return return_str;
end $

delimiter $
create procedure insert_emp(in start int(10),in max_num int(10))
begin
  declare i int default 0; 
  #set autocommit =0 把autocommit设置成0,关闭自动提交;
  set autocommit = 0;
  repeat
    set i = i + 1;
    insert into emp values ((start+i) ,rand_string(6),'SALESMAN',0001,curdate(),2000,400,rand_num());
    until i = max_num
  end repeat;
  commit;
end $ 

call insert_emp(1,4000000);

#设置慢查询时间为1s
set global long_query_time=1;

#写一个比较复杂的SELECT语句
mysql> SELECT ename,AVG(deptno) FROM emp where ename like '%yv%' OR ename like '%ve%' GROUP BY ename HAVING AVG(deptno) in (10,20) LIMIT 10;
+--------+-------------+
| ename  | AVG(deptno) |
+--------+-------------+
| ADqVEm |    20.0000 |
| AdRVeJ |    10.0000 |
| aFWRvE |    20.0000 |
| aJiVeJ |    10.0000 |
| amgYvj |    20.0000 |
| AQzZyv |    20.0000 |
| aVEjgd |    20.0000 |
| AVeJgE |    10.0000 |
| AVeJgF |    20.0000 |
| AVeJiL |    10.0000 |
+--------+-------------+
10 rows in set (1.30 sec)

#查看慢查询日志
# Time: 2017-12-02T08:34:33.148490Z
# User@Host: hunter[hunter] @  [47.94.82.150]  Id:    22
# Query_time: 1.286883  Lock_time: 0.000162 Rows_sent: 10  Rows_examined: 4011661
SET timestamp=1512203673;
SELECT ename,AVG(deptno) FROM emp where ename like '%yv%' OR ename like '%ve%' GROUP BY ename HAVING AVG(deptno) in (10,20) LIMIT 10;

#分析慢查询日志，还可以借助mysql自带分析工具,mysqldumpslow
Usage: mysqldumpslow [ OPTS... ] [ LOGS... ]  -- 后跟参数以及log文件的绝对地址;

  -s            what to sort by (al, at, ar, c, l, r, t), 'at' is default  
                al: average lock time  
                ar: average rows sent
                at: average query time
                c: count 
                l: lock time
                r: rows sent
                t: query time

  -r          reverse the sort order (largest last instead of first)
  -t NUM      just show the top n queries
  -a          don't abstract all numbers to N and strings to 'S'
  -n NUM      abstract numbers with at least n digits within names
  -g PATTERN  grep: only consider stmts that include this string
  -h HOSTNAME  hostname of db server for *-slow.log filename (can be wildcard),
              default is '*', i.e. match all
  -i NAME      name of server instance (if using mysql.server startup script)
  -l          don't subtract lock time from total time

 #常见用法
mysqldumpslow -s c -t 10 /var/run/mysqld/mysqld-slow.log # 取出使用最多的10条慢查询 

mysqldumpslow -s t -t 3 /var/run/mysqld/mysqld-slow.log # 取出查询时间最慢的3条慢查询

mysqldumpslow -s t -t 10 -g “left join” /database/mysql/slow-log # 得到按照时间排序的前10条里面含有左连接的查询语句

mysqldumpslow -s r -t 10 -g 'left join' /var/run/mysqld/mysqld-slow.log # 按照扫描行数最多的
 #注意: 使用mysqldumpslow的分析结果不会显示具体完整的sql语句,只会显示sql的组成结构;

#使用EXPLAN分析
mysql> EXPLAIN SELECT ename,AVG(deptno) FROM emp where ename like '%yv%' OR ename like '%ve%' GROUP BY ename HAVING AVG(deptno) in (10,20) LIMIT 10\G
*************************** 1. row ***************************
           id: 1
  select_type: SIMPLE
        table: emp
   partitions: NULL
         type: ALL #表示没有使用索引，全表扫描，所以查询会很慢哦
possible_keys: NULL
          key: NULL
      key_len: NULL
          ref: NULL
         rows: 4000000 #因为是全表扫描，一共扫描了400w行，我的天哪
     filtered: 20.99
        Extra: Using where; Using temporary; Using filesort
1 row in set, 1 warning (0.00 sec)

#另外还有一款开源工具可以帮助我们分析查询慢的语句

首先编辑好配置文件
[root@172.31.191.123:~]# cat sql.cnf 
[sqladvisor]
username=root
password=MYSQL
host=127.0.0.1
port=3306
dbname=testdb
sqls=SELECT ename,AVG(deptno) FROM emp where ename like '%yv%' OR ename like '%ve%' GROUP BY ename HAVING AVG(deptno) in (10,20) LIMIT 10;

运行sqladvisor
[root@172.31.191.123:~]# sqladvisor -f sql.cnf -v 1
2017-12-11 17:52:25 30503 [Note] 第1步: 对SQL解析优化之后得到的SQL:select `ename` AS `ename`,avg(`deptno`) AS `AVG(deptno)` from `testdb`.`emp` where ((`ename` like '%yv%') or (`ename` like '%ve%')) group by `ename` having (avg(`deptno`) in (10,20)) limit 10 

2017-12-11 17:52:25 30503 [Note] 第2步：开始解析group by 条件 

2017-12-11 17:52:25 30503 [Note] 第3步：开始添加group by 字段 

2017-12-11 17:52:25 30503 [Note] 第4步：开始验证 字段ename是不是主键。表名:emp 

2017-12-11 17:52:25 30503 [Note] show index from emp where Key_name = 'PRIMARY' and Column_name ='ename' and Seq_in_index = 1 

2017-12-11 17:52:25 30503 [Note] 第5步：字段ename不是主键。表名:emp 

2017-12-11 17:52:25 30503 [Note] 第6步：开始验证 字段ename是不是主键。表名:emp 

2017-12-11 17:52:25 30503 [Note] show index from emp where Key_name = 'PRIMARY' and Column_name ='ename' and Seq_in_index = 1 

2017-12-11 17:52:25 30503 [Note] 第7步：字段ename不是主键。表名:emp 

2017-12-11 17:52:25 30503 [Note] 第8步：开始验证 字段ename是不是主键。表名:emp 

2017-12-11 17:52:25 30503 [Note] show index from emp where Key_name = 'PRIMARY' and Column_name ='ename' and Seq_in_index = 1 

2017-12-11 17:52:25 30503 [Note] 第9步：字段ename不是主键。表名:emp 

2017-12-11 17:52:25 30503 [Note] 第10步：开始验证表中是否已存在相关索引。表名:emp, 字段名:ename, 在索引中的位置:1 

2017-12-11 17:52:25 30503 [Note] show index from emp where Column_name ='ename' and Seq_in_index =1 

2017-12-11 17:52:25 30503 [Note] 第11步：开始输出表emp索引优化建议: 

2017-12-11 17:52:25 30503 [Note] Create_Index_SQL：alter table emp add index idx_ename(ename) 

2017-12-11 17:52:25 30503 [Note] 第12步: SQLAdvisor结束! 

ps：这里写的语句太奇葩，只是举个例子而已，勿喷！
```
>sqladvisor安装请参考
