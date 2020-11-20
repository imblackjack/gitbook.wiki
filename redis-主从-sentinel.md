# 架构图
![](https://github.com/imblackjack/gitbook/blob/master/assets/redis-sentinel.png?raw=true)

# 准备配置文件
```
#master
vim /etc/redis.conf.1
bind 0.0.0.0
port 6379
pidfile /var/run/redis_6379.pid
dir /home/work/redis/data1
#slave1
vim /etc/redis.conf.2
bind 0.0.0.0
port 6380
pidfile /var/run/redis_6380.pid
dir /home/work/redis/data2
slaveof 47.104.27.218 6379
#slave2
vim /etc/redis.conf.3
bind 0.0.0.0
port 6381
pidfile /var/run/redis_6381.pid
dir /home/work/redis/data3
slaveof 47.104.27.218 6379
#sentinel
vim /etc/redis/sentinel.conf
port 26379
daemonize yes
dir /home/work/redis/data4
sentinel monitor mymaster 47.104.27.218 6379 1
sentinel down-after-milliseconds mymaster 5000 #主观下线时间
sentinel parallel-syncs mymaster 1
sentinel failover-timeout mymaster 60000 #下线超时重试时间（对于多个sentinel）

https://segmentfault.com/a/1190000002680804
```

# 启动redis
```
redis-server /etc/redis/redis.conf.1
redis-server /etc/redis/redis.conf.2
redis-server /etc/redis/redis.conf.3
redis-server /etc/redis/sentinel.conf  --sentinel
```

# 检查主从配置
```
47.104.27.218:6379> info Replication
# Replication
role:master
connected_slaves:2
slave0:ip=47.104.27.218,port=6381,state=online,offset=22147,lag=1
slave1:ip=47.104.27.218,port=6380,state=online,offset=22147,lag=1
master_replid:1b6e49ee2fc65cbf219c8d80dbe96c894b979360
master_replid2:0000000000000000000000000000000000000000
master_repl_offset:22147
second_repl_offset:-1
repl_backlog_active:1
repl_backlog_size:1048576
repl_backlog_first_byte_offset:1
repl_backlog_histlen:22147

47.104.27.218:6380> info Replication
# Replication
role:slave
master_host:47.104.27.218
master_port:6379
master_link_status:up
master_last_io_seconds_ago:0
master_sync_in_progress:0
slave_repl_offset:29103
slave_priority:100
slave_read_only:1
connected_slaves:0
master_replid:1b6e49ee2fc65cbf219c8d80dbe96c894b979360
master_replid2:0000000000000000000000000000000000000000
master_repl_offset:29103
second_repl_offset:-1
repl_backlog_active:1
repl_backlog_size:1048576
repl_backlog_first_byte_offset:1
repl_backlog_histlen:29103

47.104.27.218:6381> info Replication
# Replication
role:slave
master_host:47.104.27.218
master_port:6379
master_link_status:up
master_last_io_seconds_ago:1
master_sync_in_progress:0
slave_repl_offset:35037
slave_priority:100
slave_read_only:1
connected_slaves:0
master_replid:1b6e49ee2fc65cbf219c8d80dbe96c894b979360
master_replid2:0000000000000000000000000000000000000000
master_repl_offset:35037
second_repl_offset:-1
repl_backlog_active:1
repl_backlog_size:1048576
repl_backlog_first_byte_offset:1
repl_backlog_histlen:35037

47.104.27.218:26379> info sentinel
# Sentinel
sentinel_masters:1
sentinel_tilt:0
sentinel_running_scripts:0
sentinel_scripts_queue_length:0
sentinel_simulate_failure_flags:0
master0:name=mymaster,status=ok,address=47.104.27.218:6379,slaves=2,sentinels=1
```

# 测试主从同步
```
47.104.27.218:6379> set database redis
OK
47.104.27.218:6379> KEYS *
1) "database"

47.104.27.218:6380> KEYS *
1) "database"

47.104.27.218:6381> KEYS *
1) "database"
```

# 测试sentinel
```
#kill掉 master后，sentinel选择新的master
47.104.27.218:6380> info Replication
# Replication
role:slave
master_host:47.104.27.218
master_port:6381

47.104.27.218:6381> info Replication
# Replication
role:master
connected_slaves:1
slave0:ip=47.104.27.218,port=6380,state=online,offset=110752,lag=0

47.104.27.218:26379> info sentinel
# Sentinel
sentinel_masters:1
sentinel_tilt:0
sentinel_running_scripts:0
sentinel_scripts_queue_length:0
sentinel_simulate_failure_flags:0
master0:name=mymaster,status=ok,address=47.104.27.218:6381,slaves=2,sentinels=1

#sentinel日志
15408:X 09 Dec 00:10:32.467 # +failover-end master mymaster 47.104.27.218 6379
15408:X 09 Dec 00:10:32.468 # +switch-master mymaster 47.104.27.218 6379 47.104.27.218 6381
15408:X 09 Dec 00:10:32.468 * +slave slave 47.104.27.218:6380 47.104.27.218 6380 @ mymaster 47.104.27.218 6381
15408:X 09 Dec 00:10:32.468 * +slave slave 47.104.27.218:6379 47.104.27.218 6379 @ mymaster 47.104.27.218 6381
```