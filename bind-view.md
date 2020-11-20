conf
```
//named.conf

acl mynet {
	ecs 172.16.1.0/24;
};

acl exnet {
	any;
};


options {
//    listen-on port 53 { 127.0.0.1; 172.17.119.82; };
    directory   "/var/named";
    allow-query     { any; };
    recursion yes;
};

include "/etc/named/named.rfc1912.zones";
```

view
```
view internal {
    match-clients { mynet; };
    allow-recursion { mynet; };

zone "." IN {
        type hint;
        file "named.ca";
     };

//zone "localhost" IN {
//        type master;
//        file "locaihost.zone";
//        allow-update { none; };
//};
//zone "0.0.127.in-addr.arpa" IN {
//        type master;
//        file "named.local";
//        allow-update { none; };
//};

zone "isurecloud.com" IN {
        type master;
        file "isurecloud.com.inter.zone";
        allow-update { none; };
      };

};

view external {
    match-clients { exnet; };
    allow-recursion { none; };

zone "." IN {
        type hint;
        file "named.ca";
     };


zone "isurecloud.com" IN {
        type master;
        file "isurecloud.com.exter.zone";
        allow-update { none; };
     };

};
```

## 创建区域解析库文件
```
[root@server named]# vim localhost.zone
$TTL 86400
@       IN      SOA     localhost.      admin.localhost. (
                        2016091301
                        1H
                        5M
                        7D
                        1D )
        IN      NS      localhost.
localhost.      IN      A       127.0.0.1

[root@server named]# vim named.local
$TTL 86400
@       IN      SOA     localhost.      admin.localhost. (
                        2016091301
                        1H
                        5M
                        7D
                        1D )
        IN      NS      localhost.
1       IN      PTR     localhost.

#在联网的情况下直接将查询根的结果导入根区域配置文件
[root@server named]# dig -t NS . > /var/named/named.ca
```