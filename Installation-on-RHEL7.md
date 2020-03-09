# Installation on RHEL7

> In this page, we just show you how to install NamedManager with single named service node on __RHEL7__ system  

The sample environment is illustrated below  
* Hostname my.boat.com (172.28.1.11)
* Database db.boat.com (172.28.1.10)

## Install Bind Software
You can install the Bind software by yum repository directly.

```
[root ~]# yum install -y bind.x86_64 bind-utils.x86_64
```

Update the `/etc/named.conf` configure file, like:

```bash
options {
    listen-on port 53    { any; };                                   // Allow any IPv4 address query domain name
    listen-on-v6 port 53 { any; };                                   // Allow any IPv6 address query domain name
    directory            "/var/named";
    dump-file            "/var/named/data/cache_dump.db";
    statistics-file      "/var/named/data/named_stats.txt";
    memstatistics-file   "/var/named/data/named_mem_stats.txt";
    recursing-file       "/var/named/data/named.recursing";
    secroots-file        "/var/named/data/named.secroots";
    allow-query          { any; };                                   // Allow any address query domain name
};
```

Add a new domain zone into the `/etc/named.rfc1912.zones` configure file, like:

```bash
zone "boat.com" IN {
    type master;
    file "boat.com.zone";
    allow-update { none; };
};
```

Accordding to the defination of `/etc/named.rfc1912.zones`, make the domain name record file.
```
[root ~]# touch /var/named/boat.com.zone
[root ~]# chown root:named /var/named/boat.com.zone
[root ~]# chmod 640 /var/named/boat.com.zone
[root ~]# cat << EOF >> /var/named/boat.com.zone
> \$TTL 1D
> boat.com.  IN  SOA  master.dns.boat.com.  root.master.dns.boat.com. (
>                        202003091
>                        1D
>                        1H
>                        1W
>                        3H
> )
> boat.com.              NS            master.dns.boat.com.
> master.dns.boat.com.   A             172.28.1.11
> ; TCP domain name
> my.boat.com.           A             172.28.1.11
> db.boat.com.           A             172.28.1.10
> EOF
[root ~]# named-checkconf
[root ~]# systemctl restart named.service
[root ~]# nslookup my.boat.com 172.28.1.11
Server:		172.28.1.11
Address:	172.28.1.11#53

Name:	my.boat.com
Address: 172.28.1.11
```



## Prepare Environment
In the official notes of [Jethro Carr](https://github.com/jethrocarr), the Named