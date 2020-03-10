# Installation from YUM

> This page can be used as an installation tutorial for NamedManager software on __CentOS 7__

[Jethro Carr](https://github.com/jethrocarr) supplies the official YUM repository in this 
[Website](https://repos.jethrocarr.com).  
  
The sample environment information as follows: 

+ Server my.sample.com (172.16.0.10) is the domain server with __Bind 9__
+ Server db.sample.com (172.16.0.11) is the database server with __MySQL 5.7__

## Prepare the domain server

Please make sure you have installed Bind 9 software including bind & bind-utils in your domain server. The former is 
essential to the server to resolve domain names successfully, while the later can be used to check the domain records.  
  
Update the domain server's configure file _/etc/named.conf_ as below: 

```bash
options {
    listen-on port 53        { any; };
    listen-on-v6 port 53     { any; };
    directory                "/var/named";
    dump-file                "/var/named/data/cache_dump.db";
    statistics-file          "/var/named/data/named_stats.txt";
    memstatistics-file       "/var/named/data/named_mem_stats.txt";
    recursing-file           "/var/named/data/named.recursing";
    secroots-file            "/var/named/data/named.secroots";
    allow-query              { any; };
};
```

Add a new name zone into the domain server's configure file _/etc/named.rfc1912.zones_ like: 

```bash
zone "sample.com" IN {
    type master;
    file "sample.com.zone"
    allow-update { none; };
};
```

According to the defination of _/etc/named.rfc1912.zones_, make the domain name records file as _/var/named/sample.com.zone_: 

```bash
$TTL 1D
sample.com. IN SOA dns.sample.com. root.dns.sample.com. (
                             202003091           ; serial id
                             1D                  ; refresh
                             1H                  ; retry
                             1W                  ; expire
                             3H                  ; minimum
)
sample.com.                  NS                  dns.sample.com.
dns.sample.com.              A                   172.16.0.10

my.sample.com.               A                   172.16.0.10
db.sample.com.               A                   172.16.0.11
```

Comfirm all Bind 9 software configure files are established before you start the named.service unit and then move to 
the next stage -- executing nslookup command to check the effect of domain names resolution:

```
$ nslookup my.sample.com. 172.16.0.10
```

## Prepare the database server

Usually database is installed on the same domain server with NamedManager, while this is not functional for many 
situations in real life. So this page aims to provide a new solution which is to separete the two on the condition that 
you have enough hardware resources.  
  
Start with updating the database root user for allowing root user to establish a database connection at any 
address ('%') and the value of $db_host in _autoinstall.pl_ file after installing NamedManager by YUM on the domain 
server.

## Install the NamedManager software on the domain server

**1. Build NamedManager's YUM repository**  
Copy the following terminal command in the domain server and execute it:

```
$ cat << EOF >> /etc/yum.repos.d/namedmanager.repo
> [namedmanager]
> enable   = 1
> gpgcheck = 0
> gpgkey   =
> baseurl  = https://repos.jethrocarr.com/pub/amberdms/linux/centos/7/jethrocarr-custom/x86_64/
> named    = NamedManager Repo
> EOF
$ yum repolist
```

**2. Install NamedManager software through YUM repository**  
Install NamedManager software through YUM repository as follows after PHP 5.3+ (php, php-soap, php-mysql, php-intl, php-xml) 
being installed:

```
$ yum install -y namedmanager-bind.noarch namedmanager-www.noarch
```

**3. Init Database**  
Update the resource file _/usr/share/namedmanager/resources/autoinstall.pl_ by rewriting the value of _$db_host_ 
(eg. _`$db_host="db.example.com"`_). And then execute:

```
cd /usr/share/namedmanager/resources && ./autoinstall.pl
```

**4. Start the httpd.service**  
Update the http configure file _/etc/httpd/conf.d/namedmanager.conf_ by replacing the option `Order deny,allow` with 
`Require all granted` to make it accessable.  
  
If you can start the httpd.service from the domain server built by following the instructions above, and it is 
accessable to get website service from http://<domain-server>/namedmanager (username: setup; passwd: setup123).

