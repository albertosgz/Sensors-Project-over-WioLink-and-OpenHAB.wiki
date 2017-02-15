

https://github.com/Seeed-Studio/Wio_Link/wiki/Server-Deployment-Guide
https://docs.docker.com/engine/installation/linux/ubuntu/

```
lumi-senesors@lumisenesors:~$ sudo su
[sudo] password for lumi-senesors: 
Sorry, try again.
[sudo] password for lumi-senesors: 
Sorry, try again.
[sudo] password for lumi-senesors: 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# apt-get update
Hit:1 http://ca.archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://security.ubuntu.com/ubuntu xenial-security InRelease [102 kB]
Get:3 http://ca.archive.ubuntu.com/ubuntu xenial-updates InRelease [102 kB]    
Get:4 http://ca.archive.ubuntu.com/ubuntu xenial-backports InRelease [102 kB]  
Get:5 http://security.ubuntu.com/ubuntu xenial-security/main amd64 DEP-11 Metadata [68.0 kB]
Get:6 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main amd64 Packages [474 kB]
Get:7 http://security.ubuntu.com/ubuntu xenial-security/main DEP-11 64x64 Icons [43.0 kB]
Get:8 http://security.ubuntu.com/ubuntu xenial-security/universe amd64 DEP-11 Metadata [32.1 kB]
Get:9 http://security.ubuntu.com/ubuntu xenial-security/universe DEP-11 64x64 Icons [37.0 kB]
Get:10 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main i386 Packages [465 kB]
Get:11 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main amd64 DEP-11 Metadata [306 kB]
Get:12 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main DEP-11 64x64 Icons [177 kB]
Get:13 http://ca.archive.ubuntu.com/ubuntu xenial-updates/universe amd64 DEP-11 Metadata [133 kB]
Get:14 http://ca.archive.ubuntu.com/ubuntu xenial-updates/universe DEP-11 64x64 Icons [162 kB]
Get:15 http://ca.archive.ubuntu.com/ubuntu xenial-updates/multiverse amd64 DEP-11 Metadata [2,520 B]
Get:16 http://ca.archive.ubuntu.com/ubuntu xenial-backports/main amd64 DEP-11 Metadata [3,324 B]
Fetched 2,210 kB in 1s (1,727 kB/s)                                   
AppStream cache update completed, but some metadata was ignored due to errors.
Reading package lists... Done
root@lumisenesors:/home/lumi-senesors# apt-get install apache2
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  apache2-bin apache2-data apache2-utils libapr1 libaprutil1
  libaprutil1-dbd-sqlite3 libaprutil1-ldap liblua5.1-0
Suggested packages:
  apache2-doc apache2-suexec-pristine | apache2-suexec-custom
The following NEW packages will be installed:
  apache2 apache2-bin apache2-data apache2-utils libapr1 libaprutil1
  libaprutil1-dbd-sqlite3 libaprutil1-ldap liblua5.1-0
0 upgraded, 9 newly installed, 0 to remove and 229 not upgraded.
Need to get 1,537 kB of archives.
After this operation, 6,350 kB of additional disk space will be used.
Do you want to continue? [Y/n] 
Get:1 http://ca.archive.ubuntu.com/ubuntu xenial/main amd64 libapr1 amd64 1.5.2-3 [86.0 kB]
Get:2 http://ca.archive.ubuntu.com/ubuntu xenial/main amd64 libaprutil1 amd64 1.5.4-1build1 [77.1 kB]
Get:3 http://ca.archive.ubuntu.com/ubuntu xenial/main amd64 libaprutil1-dbd-sqlite3 amd64 1.5.4-1build1 [10.6 kB]
Get:4 http://ca.archive.ubuntu.com/ubuntu xenial/main amd64 libaprutil1-ldap amd64 1.5.4-1build1 [8,720 B]
Get:5 http://ca.archive.ubuntu.com/ubuntu xenial/main amd64 liblua5.1-0 amd64 5.1.5-8ubuntu1 [102 kB]
Get:6 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main amd64 apache2-bin amd64 2.4.18-2ubuntu3.1 [923 kB]
Get:7 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main amd64 apache2-utils amd64 2.4.18-2ubuntu3.1 [81.3 kB]
Get:8 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main amd64 apache2-data all 2.4.18-2ubuntu3.1 [162 kB]
Get:9 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main amd64 apache2 amd64 2.4.18-2ubuntu3.1 [86.7 kB]
Fetched 1,537 kB in 0s (1,762 kB/s)
Selecting previously unselected package libapr1:amd64.
(Reading database ... 206300 files and directories currently installed.)
Preparing to unpack .../libapr1_1.5.2-3_amd64.deb ...
Unpacking libapr1:amd64 (1.5.2-3) ...
Selecting previously unselected package libaprutil1:amd64.
Preparing to unpack .../libaprutil1_1.5.4-1build1_amd64.deb ...
Unpacking libaprutil1:amd64 (1.5.4-1build1) ...
Selecting previously unselected package libaprutil1-dbd-sqlite3:amd64.
Preparing to unpack .../libaprutil1-dbd-sqlite3_1.5.4-1build1_amd64.deb ...
Unpacking libaprutil1-dbd-sqlite3:amd64 (1.5.4-1build1) ...
Selecting previously unselected package libaprutil1-ldap:amd64.
Preparing to unpack .../libaprutil1-ldap_1.5.4-1build1_amd64.deb ...
Unpacking libaprutil1-ldap:amd64 (1.5.4-1build1) ...
Selecting previously unselected package liblua5.1-0:amd64.
Preparing to unpack .../liblua5.1-0_5.1.5-8ubuntu1_amd64.deb ...
Unpacking liblua5.1-0:amd64 (5.1.5-8ubuntu1) ...
Selecting previously unselected package apache2-bin.
Preparing to unpack .../apache2-bin_2.4.18-2ubuntu3.1_amd64.deb ...
Unpacking apache2-bin (2.4.18-2ubuntu3.1) ...
Selecting previously unselected package apache2-utils.
Preparing to unpack .../apache2-utils_2.4.18-2ubuntu3.1_amd64.deb ...
Unpacking apache2-utils (2.4.18-2ubuntu3.1) ...
Selecting previously unselected package apache2-data.
Preparing to unpack .../apache2-data_2.4.18-2ubuntu3.1_all.deb ...
Unpacking apache2-data (2.4.18-2ubuntu3.1) ...
Selecting previously unselected package apache2.
Preparing to unpack .../apache2_2.4.18-2ubuntu3.1_amd64.deb ...
Unpacking apache2 (2.4.18-2ubuntu3.1) ...
Processing triggers for libc-bin (2.23-0ubuntu3) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for systemd (229-4ubuntu10) ...
Processing triggers for ureadahead (0.100.0-19) ...
Processing triggers for ufw (0.35-0ubuntu2) ...
Setting up libapr1:amd64 (1.5.2-3) ...
Setting up libaprutil1:amd64 (1.5.4-1build1) ...
Setting up libaprutil1-dbd-sqlite3:amd64 (1.5.4-1build1) ...
Setting up libaprutil1-ldap:amd64 (1.5.4-1build1) ...
Setting up liblua5.1-0:amd64 (5.1.5-8ubuntu1) ...
Setting up apache2-bin (2.4.18-2ubuntu3.1) ...
Setting up apache2-utils (2.4.18-2ubuntu3.1) ...
Setting up apache2-data (2.4.18-2ubuntu3.1) ...
Setting up apache2 (2.4.18-2ubuntu3.1) ...
Enabling module mpm_event.
Enabling module authz_core.
Enabling module authz_host.
Enabling module authn_core.
Enabling module auth_basic.
Enabling module access_compat.
Enabling module authn_file.
Enabling module authz_user.
Enabling module alias.
Enabling module dir.
Enabling module autoindex.
Enabling module env.
Enabling module mime.
Enabling module negotiation.
Enabling module setenvif.
Enabling module filter.
Enabling module deflate.
Enabling module status.
Enabling conf charset.
Enabling conf localized-error-pages.
Enabling conf other-vhosts-access-log.
Enabling conf security.
Enabling conf serve-cgi-bin.
Enabling site 000-default.
Processing triggers for libc-bin (2.23-0ubuntu3) ...
Processing triggers for systemd (229-4ubuntu10) ...
Processing triggers for ureadahead (0.100.0-19) ...
Processing triggers for ufw (0.35-0ubuntu2) ...
root@lumisenesors:/home/lumi-senesors# a2enmod ssl
Considering dependency setenvif for ssl:
Module setenvif already enabled
Considering dependency mime for ssl:
Module mime already enabled
Considering dependency socache_shmcb for ssl:
Enabling module socache_shmcb.
Enabling module ssl.
See /usr/share/doc/apache2/README.Debian.gz on how to configure SSL and create self-signed certificates.
To activate the new configuration, you need to run:
  service apache2 restart
root@lumisenesors:/home/lumi-senesors# service apache2 restart
root@lumisenesors:/home/lumi-senesors# mkdir /etc/apache/ssl
mkdir: cannot create directory ‘/etc/apache/ssl’: No such file or directory
root@lumisenesors:/home/lumi-senesors# mkdir /etc/apache2/ssl
root@lumisenesors:/home/lumi-senesors# openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/apache.key -out /etc/apache2/ssl/apache.crt
Generating a 2048 bit RSA private key
...........+++
...............+++
writing new private key to '/etc/apache2/ssl/apache.key'
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:US
State or Province Name (full name) [Some-State]:NY
Locality Name (eg, city) []:Hyde Park
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Luminosa Maintenance Team
Organizational Unit Name (eg, section) []:Luminosa Maintenance Team
Common Name (e.g. server FQDN or YOUR name) []:^C
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# ifconfig
ens160    Link encap:Ethernet  HWaddr 00:0c:29:13:ba:d1  
          inet addr:192.168.20.118  Bcast:192.168.23.255  Mask:255.255.252.0
          inet6 addr: fe80::1735:628e:61a5:f4e7/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:323842 errors:0 dropped:0 overruns:0 frame:0
          TX packets:35601 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:134626171 (134.6 MB)  TX bytes:2397125 (2.3 MB)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:349 errors:0 dropped:0 overruns:0 frame:0
          TX packets:349 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:30365 (30.3 KB)  TX bytes:30365 (30.3 KB)

root@lumisenesors:/home/lumi-senesors# openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/apache.key -out /etc/apache2/ssl/apache.crt
Generating a 2048 bit RSA private key
....................................................+++
................................................................................................................................................................+++
writing new private key to '/etc/apache2/ssl/apache.key'
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:US
State or Province Name (full name) [Some-State]:^C
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/apache.key -out /etc/apache2/ssl/apache.crt
Generating a 2048 bit RSA private key
.......................+++
..............................................................+++
writing new private key to '/etc/apache2/ssl/apache.key'
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:US
State or Province Name (full name) [Some-State]:NY
Locality Name (eg, city) []:Hyde Park
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Mariapolis Luminosa
Organizational Unit Name (eg, section) []:Maintenance Team
Common Name (e.g. server FQDN or YOUR name) []:192.168.20.118
Email Address []:luminosa.servers@gmail.com
root@lumisenesors:/home/lumi-senesors# apt-get install vim
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  vim-runtime
Suggested packages:
  ctags vim-doc vim-scripts vim-gnome-py2 | vim-gtk-py2 | vim-gtk3-py2
  | vim-athena-py2 | vim-nox-py2
The following NEW packages will be installed:
  vim vim-runtime
0 upgraded, 2 newly installed, 0 to remove and 229 not upgraded.
Need to get 6,199 kB of archives.
After this operation, 30.0 MB of additional disk space will be used.
Do you want to continue? [Y/n] 
Get:1 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main amd64 vim-runtime all 2:7.4.1689-3ubuntu1.2 [5,164 kB]
Get:2 http://ca.archive.ubuntu.com/ubuntu xenial-updates/main amd64 vim amd64 2:7.4.1689-3ubuntu1.2 [1,036 kB]
Fetched 6,199 kB in 1s (3,727 kB/s)
Selecting previously unselected package vim-runtime.
(Reading database ... 206982 files and directories currently installed.)
Preparing to unpack .../vim-runtime_2%3a7.4.1689-3ubuntu1.2_all.deb ...
Adding 'diversion of /usr/share/vim/vim74/doc/help.txt to /usr/share/vim/vim74/doc/help.txt.vim-tiny by vim-runtime'
Adding 'diversion of /usr/share/vim/vim74/doc/tags to /usr/share/vim/vim74/doc/tags.vim-tiny by vim-runtime'
Unpacking vim-runtime (2:7.4.1689-3ubuntu1.2) ...
Selecting previously unselected package vim.
Preparing to unpack .../vim_2%3a7.4.1689-3ubuntu1.2_amd64.deb ...
Unpacking vim (2:7.4.1689-3ubuntu1.2) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up vim-runtime (2:7.4.1689-3ubuntu1.2) ...
Setting up vim (2:7.4.1689-3ubuntu1.2) ...
update-alternatives: using /usr/bin/vim.basic to provide /usr/bin/vim (vim) in auto mode
update-alternatives: using /usr/bin/vim.basic to provide /usr/bin/vimdiff (vimdiff) in auto mode
update-alternatives: using /usr/bin/vim.basic to provide /usr/bin/rvim (rvim) in auto mode
update-alternatives: using /usr/bin/vim.basic to provide /usr/bin/rview (rview) in auto mode
update-alternatives: using /usr/bin/vim.basic to provide /usr/bin/vi (vi) in auto mode
update-alternatives: using /usr/bin/vim.basic to provide /usr/bin/view (view) in auto mode
update-alternatives: using /usr/bin/vim.basic to provide /usr/bin/ex (ex) in auto mode
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-ssl.conf 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-ssl.conf 
root@lumisenesors:/home/lumi-senesors# a2ensite default-ssl.conf
Enabling site default-ssl.
To activate the new configuration, you need to run:
  service apache2 reload
root@lumisenesors:/home/lumi-senesors# service apache2 restart
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-ssl.conf 
root@lumisenesors:/home/lumi-senesors# ls /var/www/html/
index.html
root@lumisenesors:/home/lumi-senesors# less /var/www/html/index.html 
root@lumisenesors:/home/lumi-senesors# ls /etc/apache2/ssl/
apache.crt  apache.key
root@lumisenesors:/home/lumi-senesors# ufw status
Status: inactive
root@lumisenesors:/home/lumi-senesors# ufw app list
Available applications:
  Apache
  Apache Full
  Apache Secure
  CUPS
root@lumisenesors:/home/lumi-senesors# ufw allow 'Apache Full'
Rules updated
Rules updated (v6)
root@lumisenesors:/home/lumi-senesors# ufw status
Status: inactive
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/
000-default.conf  default-ssl.conf  
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/000-default.conf 
root@lumisenesors:/home/lumi-senesors# ifconfig
ens160    Link encap:Ethernet  HWaddr 00:0c:29:13:ba:d1  
          inet addr:192.168.20.118  Bcast:192.168.23.255  Mask:255.255.252.0
          inet6 addr: fe80::1735:628e:61a5:f4e7/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:334729 errors:0 dropped:0 overruns:0 frame:0
          TX packets:41376 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:146592870 (146.5 MB)  TX bytes:2925822 (2.9 MB)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:671 errors:0 dropped:0 overruns:0 frame:0
          TX packets:671 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:67764 (67.7 KB)  TX bytes:67764 (67.7 KB)

root@lumisenesors:/home/lumi-senesors# service apache2 restartroot@lumisenesors:/home/lumi-senesors# openssl s_client -connect 192.168.20.118:443
CONNECTED(00000003)
140323854616216:error:140770FC:SSL routines:SSL23_GET_SERVER_HELLO:unknown protocol:s23_clnt.c:794:
---
no peer certificate available
---
No client certificate CA names sent
---
SSL handshake has read 7 bytes and written 305 bytes
---
New, (NONE), Cipher is (NONE)
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
SSL-Session:
    Protocol  : TLSv1.2
    Cipher    : 0000
    Session-ID: 
    Session-ID-ctx: 
    Master-Key: 
    Key-Arg   : None
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    Start Time: 1487177111
    Timeout   : 300 (sec)
    Verify return code: 0 (ok)
---
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-
ssl.conf 
root@lumisenesors:/home/lumi-senesors# ls /etc/apache2/ssl/apache.crt
/etc/apache2/ssl/apache.crt
root@lumisenesors:/home/lumi-senesors# ll /etc/apache2/ssl/
total 16
drwxr-xr-x 2 root root 4096 Feb 15 11:30 ./
drwxr-xr-x 9 root root 4096 Feb 15 11:27 ../
-rw-r--r-- 1 root root 1505 Feb 15 11:30 apache.crt
-rw-r--r-- 1 root root 1704 Feb 15 11:30 apache.key
root@lumisenesors:/home/lumi-senesors# ll /etc/apache2/
total 100
drwxr-xr-x   9 root root  4096 Feb 15 11:27 ./
drwxr-xr-x 135 root root 12288 Feb 15 11:26 ../
-rw-r--r--   1 root root  7115 Mar 19  2016 apache2.conf
drwxr-xr-x   2 root root  4096 Feb 15 11:26 conf-available/
drwxr-xr-x   2 root root  4096 Feb 15 11:26 conf-enabled/
-rw-r--r--   1 root root  1782 Mar 19  2016 envvars
-rw-r--r--   1 root root 31063 Mar 19  2016 magic
drwxr-xr-x   2 root root 12288 Feb 15 11:26 mods-available/
drwxr-xr-x   2 root root  4096 Feb 15 11:26 mods-enabled/
-rw-r--r--   1 root root   320 Mar 19  2016 ports.conf
drwxr-xr-x   2 root root  4096 Feb 15 11:46 sites-available/
drwxr-xr-x   2 root root  4096 Feb 15 11:34 sites-enabled/
drwxr-xr-x   2 root root  4096 Feb 15 11:30 ssl/
root@lumisenesors:/home/lumi-senesors# ll /etc/apach^C
root@lumisenesors:/home/lumi-senesors# ps aux | grep apache
root     20173  0.0  0.6  83444  6344 ?        Ss   11:43   0:00 /usr/sbin/apache2 -k start
www-data 20176  0.0  0.6 438248  6816 ?        Sl   11:43   0:00 /usr/sbin/apache2 -k start
www-data 20177  0.0  0.6 438192  6816 ?        Sl   11:43   0:00 /usr/sbin/apache2 -k start
root     20319  0.0  0.0  21292   964 pts/4    S+   11:47   0:00 grep --color=auto apache
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-ssl.conf 
root@lumisenesors:/home/lumi-senesors# service apache2 restartroot@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-ssl.conf 
root@lumisenesors:/home/lumi-senesors# service apache2 restartroot@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-ssl.conf 
root@lumisenesors:/home/lumi-senesors# service apache2 restartroot@lumisenesors:/home/lumi-senesors# tail -f /var/log/apache2/
access.log               error.log                other_vhosts_access.log
root@lumisenesors:/home/lumi-senesors# tail -f /var/log/apache2/error.log 
[Wed Feb 15 11:43:18.852114 2017] [core:notice] [pid 20173:tid 140524706826112] AH00094: Command line: '/usr/sbin/apache2'
[Wed Feb 15 11:48:39.580191 2017] [mpm_event:notice] [pid 20173:tid 140524706826112] AH00491: caught SIGTERM, shutting down
[Wed Feb 15 11:48:40.703578 2017] [mpm_event:notice] [pid 20410:tid 140026692028288] AH00489: Apache/2.4.18 (Ubuntu) OpenSSL/1.0.2g configured -- resuming normal operations
[Wed Feb 15 11:48:40.703647 2017] [core:notice] [pid 20410:tid 140026692028288] AH00094: Command line: '/usr/sbin/apache2'
[Wed Feb 15 11:49:54.812348 2017] [mpm_event:notice] [pid 20410:tid 140026692028288] AH00491: caught SIGTERM, shutting down
[Wed Feb 15 11:49:55.887390 2017] [mpm_event:notice] [pid 20528:tid 140031984084864] AH00489: Apache/2.4.18 (Ubuntu) OpenSSL/1.0.2g configured -- resuming normal operations
[Wed Feb 15 11:49:55.887473 2017] [core:notice] [pid 20528:tid 140031984084864] AH00094: Command line: '/usr/sbin/apache2'
[Wed Feb 15 11:50:13.668435 2017] [mpm_event:notice] [pid 20528:tid 140031984084864] AH00491: caught SIGTERM, shutting down
[Wed Feb 15 11:50:14.742827 2017] [mpm_event:notice] [pid 20642:tid 139870399903616] AH00489: Apache/2.4.18 (Ubuntu) OpenSSL/1.0.2g configured -- resuming normal operations
[Wed Feb 15 11:50:14.742912 2017] [core:notice] [pid 20642:tid 139870399903616] AH00094: Command line: '/usr/sbin/apache2'


















c^C
root@lumisenesors:/home/lumi-senesors# tail -f /var/log/apache2/access.log 
127.0.0.1 - - [15/Feb/2017:11:43:29 -0500] "GET / HTTP/1.1" 301 566 "-" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:51.0) Gecko/20100101 Firefox/51.0"





^C
root@lumisenesors:/home/lumi-senesors# tail -f /var/log/apache2/
access.log               error.log                other_vhosts_access.log
root@lumisenesors:/home/lumi-senesors# tail -f /var/log/apache2/other_vhosts_access.log 
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:48:48 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:49:59 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:50:02 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:50:40 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:50:43 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:50:44 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:51:01 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:51:03 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:51:09 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:51:09 -0500] "\x16\x03\x01" 400 0 "-" "-"


127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:51:25 -0500] "\x16\x03\x01" 400 0 "-" "-"
127.0.1.1:80 192.168.20.118 - - [15/Feb/2017:11:51:52 -0500] "\x16\x03\x01" 400 0 "-" "-"


^C
root@lumisenesors:/home/lumi-senesors# netstat -pnrt
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         192.168.20.1    0.0.0.0         UG        0 0          0 ens160
169.254.0.0     0.0.0.0         255.255.0.0     U         0 0          0 ens160
192.168.20.0    0.0.0.0         255.255.252.0   U         0 0          0 ens160
root@lumisenesors:/home/lumi-senesors# netstat -pant
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 127.0.1.1:53            0.0.0.0:*               LISTEN      3038/dnsmasq    
tcp        0      0 192.168.20.118:44716    199.166.0.200:443       ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:58814    104.16.109.18:443       ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:57690    23.52.155.27:80         TIME_WAIT   -               
tcp        0      0 192.168.20.118:36350    23.21.110.0:80          ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:49370    69.172.216.111:443      TIME_WAIT   -               
tcp        0      0 192.168.20.118:47024    172.217.5.3:443         ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:33484    23.21.110.0:443         ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:43384    23.211.100.195:443      ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:41426    167.206.116.107:80      TIME_WAIT   -               
tcp        0      0 192.168.20.118:51334    104.17.31.15:80         ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:53304    151.101.1.69:80         ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:42000    72.21.91.29:80          TIME_WAIT   -               
tcp        0      0 192.168.20.118:34978    52.216.1.104:443        TIME_WAIT   -               
tcp        0      0 192.168.20.118:49368    69.172.216.111:443      ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:58086    69.172.216.56:443       ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:57718    23.52.155.27:80         TIME_WAIT   -               
tcp        0      0 192.168.20.118:57716    23.52.155.27:80         ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:54494    74.217.63.47:80         TIME_WAIT   -               
tcp        0      0 192.168.20.118:58816    104.16.109.18:443       ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:41428    167.206.116.107:80      ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:41996    72.21.91.29:80          TIME_WAIT   -               
tcp        0      0 192.168.20.118:59354    172.217.0.46:443        ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:57108    52.85.89.148:443        TIME_WAIT   -               
tcp        0      0 192.168.20.118:56898    172.217.7.138:443       ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:57692    23.52.155.27:80         ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:58812    104.16.109.18:443       ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:40984    31.13.71.2:443          ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:57708    23.52.155.27:80         TIME_WAIT   -               
tcp        0      0 192.168.20.118:59320    172.217.0.46:443        ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:57114    173.194.205.106:443     ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:46438    172.217.0.35:443        ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:43704    151.101.193.69:443      ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:57704    23.52.155.27:80         ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:51336    104.17.31.15:80         ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:36346    23.21.110.0:80          ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:38136    192.0.73.2:443          TIME_WAIT   -               
tcp        0      0 192.168.20.118:38134    192.0.73.2:443          TIME_WAIT   -               
tcp        0      0 192.168.20.118:38132    192.0.73.2:443          ESTABLISHED 19891/firefox   
tcp        0      0 192.168.20.118:57106    52.85.89.148:443        ESTABLISHED 19891/firefox   
tcp6       0      0 :::80                   :::*                    LISTEN      20642/apache2   
tcp6       0      0 :::443                  :::*                    LISTEN      20642/apache2   
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/
apache2.conf     envvars          mods-enabled/    sites-enabled/
conf-available/  magic            ports.conf       ssl/
conf-enabled/    mods-available/  sites-available/ 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/ports.conf 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/
apache2.conf     envvars          mods-enabled/    sites-enabled/
conf-available/  magic            ports.conf       ssl/
conf-enabled/    mods-available/  sites-available/ 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/apache2.conf 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/
apache2.conf     envvars          mods-enabled/    sites-enabled/
conf-available/  magic            ports.conf       ssl/
conf-enabled/    mods-available/  sites-available/ 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/mods-enabled/
access_compat.load  autoindex.load      mpm_event.load
alias.conf          deflate.conf        negotiation.conf
alias.load          deflate.load        negotiation.load
auth_basic.load     dir.conf            setenvif.conf
authn_core.load     dir.load            setenvif.load
authn_file.load     env.load            socache_shmcb.load
authz_core.load     filter.load         ssl.conf
authz_host.load     mime.conf           ssl.load
authz_user.load     mime.load           status.conf
autoindex.conf      mpm_event.conf      status.load
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/mods-enabled/ssl.load 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/mods-enabled/ssl.conf 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/
apache2.conf     envvars          mods-enabled/    sites-enabled/
conf-available/  magic            ports.conf       ssl/
conf-enabled/    mods-available/  sites-available/ 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/ports.conf 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/conf-enabled/
charset.conf                  security.conf
localized-error-pages.conf    serve-cgi-bin.conf
other-vhosts-access-log.conf  
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/conf-enabled/security.conf 
root@lumisenesors:/home/lumi-senesors# ls /etc/apache2/
apache2.conf     envvars          mods-enabled/    sites-enabled/
conf-available/  magic            ports.conf       ssl/
conf-enabled/    mods-available/  sites-available/ 
root@lumisenesors:/home/lumi-senesors# ls /etc/apache2/ssl/
apache.crt  apache.key
root@lumisenesors:/home/lumi-senesors# ls /etc/ssl/
certs  openssl.cnf  private
root@lumisenesors:/home/lumi-senesors# ls /etc/ssl/certs/
00673b5b.0
02265526.0
024dc131.0
02b73561.0
03179a64.0
034868d6.0
03f2b8cf.0
04f60c28.0
052e396b.0
062cdee6.0
064e0aa9.0
080911ac.0
0810ba98.0
08aef7bb.0
09789157.0
0b1b94ef.0
0c31d5ce
0c31d5ce.0
0c4c9b6c.0
0d1b923b.0
0d5a4e1c.0
0d69c7e1.0
10531352.0
106f3e4d.0
111e6273.0
116bf586.0
119afc2e.0
11f154d6.0
124bbd54.0
128805a3.0
12d55845.0
157753a5.0
1636090b.0
1676090a.0
17b51fe6.0
1874d4aa.0
18856ac4.0
19c1fa33.0
1c7314a2
1d3472b9.0
1dac3003.0
1dcd6f4c.0
1df5a75f.0
1e08bfd1.0
1e09d511.0
1e1eab7c.0
1e8e7201.0
1eb37bdf.0
1ec4d31a.0
1f58a078.0
21855f49.0
219d9499.0
23f4c490.0
244b5494.0
24ad0b63.0
262ba90f.0
26eaad2f.0
27af790d.0
2ab3b959.0
2add47b6.0
2ae6433e.0
2b349938.0
2c543cd1.0
2d9dafe4.0
2e4eed3c.0
2e5ac55d.0
2edf7016.0
2fa87019.0
33815e15.0
33815e15.1
343eb6cb.0
349f2832.0
35105088.0
3513523f.0
381ce4dd.0
399e7759.0
3a3b02ce.0
3ad48a91.0
3b2716e5.0
3bde41ac.0
3c58f906.0
3c6676aa.0
3c860d51.0
3c9a4d3b.0
3d441de8.0
3e45d192.0
3e7271e8.0
3ee7e181.0
3efd4dc0.0
40547a79.0
40dc992e.0
415660c1.0
415660c1.1
418595b9.0
4304c5e5.0
442adcac.0
450c6e38.0
455f1b52.0
46b2fd3b.0
480720ec.0
48a195d8.0
48bec511.0
4a6481c9.0
4be590e0.0
4bfab552.0
4e18c148.0
4f316efb.0
5046c355.0
524d9b43.0
5273a94c.0
52b525c7.0
5443e9e3.0
54657681.0
5620c4aa.0
56657bde.0
57692373.0
578d5c04.0
57bbd831.0
57bcb2da.0
58a44af1.0
592c0a9a.0
594f1775.0
5a250ea7.0
5a3f0ff8.0
5a4d6896.0
5a5372fc.0
5ad8a5d6.0
5c44d531.0
5cd81ad7.0
5cf9d536.0
5d63b0ae.0
5e4e69e7.0
5f15c80c.0
5f47b495.0
607986c7.0
60afe812.0
631c779f.0
635ccfd5.0
63a2c897.0
6410666e.0
653b494a.0
65b876bd.0
6645de82.0
667c66d4.0
67495436.0
67d559d1.0
69105f4f.0
6b99d060.0
6e8bf996.0
6f2c1157.0
6fcc125d.0
706f604c.0
72f369af.0
72fa7371.0
749e9e03.0
74c26bd0.0
755f7420.0
75680d2e.0
75d1b2ed.0
7651b327.0
7651b327.1
76579174.0
7672ac4b.0
76cb8f92.0
76faf6c0.0
790a7190.0
7992b8bb.0
7999be0d.0
79ad8b43.0
7a481e66.0
7a819ef2.0
7d0b38bd.0
7d453d8f.0
7d5a75e4.0
7f3d5d1d.0
8096d0a9.0
812e17de.0
8160b96c.0
81b9768f.0
82223c44.0
8317b10c.0
8470719d.0
85cde254.0
861a399d.0
861e0100.0
86212b19.0
876f1e28.0
87753b0d.0
882de061.0
8867006a.0
895cad1a.0
89c02a45.0
8b59b1ad.0
8c24b137.0
8d6437c3.0
8d86cdd1.0
9007ae68.0
91739615.0
9282e51c.0
930ac5d2.0
9339512a.0
93bc0acc.0
9576d26b.0
95aff9e3.0
961f5451.0
9685a493.0
9772ca32.0
988a38cb.0
9ab62355.0
9c2e7d30.0
9c8dfbd4.0
9d04f354.0
9d520b32.0
9d6523ce.0
9dbefe7b.0
9ec3a561.0
9f0f5fd6.0
9f533518.0
a0bc6fbb.0
a2c66da8.0
a2df7ad7.0
a3896b44.0
a7605362.0
a760e1bd.0
a7d2cf64.0
a8dee976.0
a94d09e5.0
ab5346f4.0
ACCVRAIZ1.pem
ACEDICOM_Root.pem
AC_Raíz_Certicámara_S.A..pem
Actalis_Authentication_Root_CA.pem
ad088e1d.0
add67345.0
AddTrust_External_Root.pem
AddTrust_Low-Value_Services_Root.pem
AddTrust_Public_Services_Root.pem
AddTrust_Qualified_Certificates_Root.pem
ae8153b9.0
ae8153b9.1
aeb67534.0
aee5f10d.0
AffirmTrust_Commercial.pem
AffirmTrust_Networking.pem
AffirmTrust_Premium_ECC.pem
AffirmTrust_Premium.pem
ApplicationCA_-_Japanese_Government.pem
Atos_TrustedRoot_2011.pem
Autoridad_de_Certificacion_Firmaprofesional_CIF_A62634068.pem
b0e59380.0
b0ed035a.0
b0f3e76e.0
b1159c4c.0
b13cc6df.0
b1b8a7f3.0
b204d74a.0
b3fb433b.0
b42ff584.0
b66938e9.0
b6c5745d.0
b727005e.0
b7a5b843.0
b7db1890.0
b7e7231a.0
b872f2b4.0
b8e83700.0
ba89ed3b.0
Baltimore_CyberTrust_Root.pem
bb2d49a0.0
bc3f2570.0
bd1910d4.0
bd66ecb2.0
bdacca6f.0
bf64f35b.0
Buypass_Class_2_CA_1.pem
Buypass_Class_2_Root_CA.pem
Buypass_Class_3_Root_CA.pem
c01cdfa2.0
c089bbbd.0
c0ff1f52.0
c19d42c7.0
c28a8a30.0
c47d9980.0
c491639e.0
c51c224c.0
c5d3212a.0
c5e082db.0
c679bc3f.0
c7e2a638.0
c8763593.0
c90bc37d.0
c99398f3.0
c9f83a1c.0
ca6e4ad9.0
ca-certificates.crt
CA_Disig.pem
CA_Disig_Root_R1.pem
CA_Disig_Root_R2.pem
Camerfirma_Chambers_of_Commerce_Root.pem
Camerfirma_Global_Chambersign_Root.pem
CA_WoSign_ECC_Root.pem
cb156124.0
cb357862.0
cb59f961.0
cbeee9e2.0
cbf06781.0
cc450945.0
ccc52f49.0
cd58d51e.0
cdaebb72.0
Certification_Authority_of_WoSign_G2.pem
Certigna.pem
Certinomis_-_Autorité_Racine.pem
Certinomis_-_Root_CA.pem
Certplus_Class_2_Primary_CA.pem
certSIGN_ROOT_CA.pem
Certum_Root_CA.pem
Certum_Trusted_Network_CA.pem
cf701eeb.0
cfa1c2ee.0
CFCA_EV_ROOT.pem
Chambers_of_Commerce_Root_-_2008.pem
China_Internet_Network_Information_Center_EV_Certificates_Root.pem
CNNIC_ROOT.pem
Comodo_AAA_Services_root.pem
COMODO_Certification_Authority.pem
COMODO_ECC_Certification_Authority.pem
COMODO_RSA_Certification_Authority.pem
Comodo_Secure_Services_root.pem
Comodo_Trusted_Services_root.pem
ComSign_CA.pem
Cybertrust_Global_Root.pem
d06393bb.0
d16a5865.0
d18e9066.0
d4c339cb.0
d4dae3dd.0
d5727d6a.0
d59297b8.0
d6325660.0
d64f06f3.0
d66b55d9.0
d6e6eab9.0
d7746a63.0
d78a75c7.0
d7e8dc79.0
d853d49e.0
d957f522.0
d9d12c58.0
dbc54cab.0
dc45b0bd.0
dd8e9d41.0
Deutsche_Telekom_Root_CA_2.pem
dfc0fe80.0
DigiCert_Assured_ID_Root_CA.pem
DigiCert_Assured_ID_Root_G2.pem
DigiCert_Assured_ID_Root_G3.pem
DigiCert_Global_Root_CA.pem
DigiCert_Global_Root_G2.pem
DigiCert_Global_Root_G3.pem
DigiCert_High_Assurance_EV_Root_CA.pem
DigiCert_Trusted_Root_G4.pem
DST_ACES_CA_X6.pem
DST_Root_CA_X3.pem
D-TRUST_Root_Class_3_CA_2_2009.pem
D-TRUST_Root_Class_3_CA_2_EV_2009.pem
e113c810.0
e18bfb83.0
e268a4c5.0
e2799e36.0
e36a6752.0
e442e424.0
e48193cf.0
e536d871.0
e60bf0c0.0
e73d606e.0
e775ed2d.0
e7b8d656.0
e8651083.0
e8de2f56.0
ea169617.0
EBG_Elektronik_Sertifika_Hizmet_Sağlayıcısı.pem
EC-ACC.pem
ed39abd0.0
ed62f4e3.0
ee1365c0.0
ee64a828.0
ee7cd6fb.0
ee90b008.0
EE_Certification_Centre_Root_CA.pem
eed8c118.0
ef2f636c.0
ef954a4e.0
Entrust.net_Premium_2048_Secure_Server_CA.pem
Entrust_Root_Certification_Authority_-_EC1.pem
Entrust_Root_Certification_Authority_-_G2.pem
Entrust_Root_Certification_Authority.pem
ePKI_Root_Certification_Authority.pem
Equifax_Secure_CA.pem
Equifax_Secure_eBusiness_CA_1.pem
Equifax_Secure_Global_eBusiness_CA.pem
E-Tugra_Certification_Authority.pem
f060240e.0
f081611a.0
f30dd6ad.0
f3377b1b.0
f387163d.0
f38a011e.0
f39fc864.0
f559733c.0
f61bff45.0
f80cc7f6.0
f90208f7.0
fac084d7.0
facacbc6.0
fb126c6d.0
fc5a8f99.0
fcac10e3.0
fde84897.0
ff588423.0
ff783690.0
GeoTrust_Global_CA_2.pem
GeoTrust_Global_CA.pem
GeoTrust_Primary_Certification_Authority_-_G2.pem
GeoTrust_Primary_Certification_Authority_-_G3.pem
GeoTrust_Primary_Certification_Authority.pem
GeoTrust_Universal_CA_2.pem
GeoTrust_Universal_CA.pem
Global_Chambersign_Root_-_2008.pem
GlobalSign_ECC_Root_CA_-_R4.pem
GlobalSign_ECC_Root_CA_-_R5.pem
GlobalSign_Root_CA.pem
GlobalSign_Root_CA_-_R2.pem
GlobalSign_Root_CA_-_R3.pem
Go_Daddy_Class_2_CA.pem
Go_Daddy_Root_Certificate_Authority_-_G2.pem
Hellenic_Academic_and_Research_Institutions_RootCA_2011.pem
Hongkong_Post_Root_CA_1.pem
IdenTrust_Commercial_Root_CA_1.pem
IdenTrust_Public_Sector_Root_CA_1.pem
IGC_A.pem
Izenpe.com.pem
Juur-SK.pem
Microsec_e-Szigno_Root_CA_2009.pem
Microsec_e-Szigno_Root_CA.pem
NetLock_Arany_=Class_Gold=_Főtanúsítvány.pem
NetLock_Business_=Class_B=_Root.pem
NetLock_Express_=Class_C=_Root.pem
NetLock_Notary_=Class_A=_Root.pem
NetLock_Qualified_=Class_QA=_Root.pem
Network_Solutions_Certificate_Authority.pem
OISTE_WISeKey_Global_Root_GA_CA.pem
OISTE_WISeKey_Global_Root_GB_CA.pem
PSCProcert.pem
QuoVadis_Root_CA_1_G3.pem
QuoVadis_Root_CA_2_G3.pem
QuoVadis_Root_CA_2.pem
QuoVadis_Root_CA_3_G3.pem
QuoVadis_Root_CA_3.pem
QuoVadis_Root_CA.pem
Root_CA_Generalitat_Valenciana.pem
RSA_Security_2048_v3.pem
Secure_Global_CA.pem
SecureSign_RootCA11.pem
SecureTrust_CA.pem
Security_Communication_EV_RootCA1.pem
Security_Communication_RootCA2.pem
Security_Communication_Root_CA.pem
Sonera_Class_1_Root_CA.pem
Sonera_Class_2_Root_CA.pem
ssl-cert-snakeoil.pem
Staat_der_Nederlanden_EV_Root_CA.pem
Staat_der_Nederlanden_Root_CA_-_G2.pem
Staat_der_Nederlanden_Root_CA_-_G3.pem
Staat_der_Nederlanden_Root_CA.pem
Starfield_Class_2_CA.pem
Starfield_Root_Certificate_Authority_-_G2.pem
Starfield_Services_Root_Certificate_Authority_-_G2.pem
StartCom_Certification_Authority_2.pem
StartCom_Certification_Authority_G2.pem
StartCom_Certification_Authority.pem
S-TRUST_Authentication_and_Encryption_Root_CA_2005_PN.pem
S-TRUST_Universal_Root_CA.pem
Swisscom_Root_CA_1.pem
Swisscom_Root_CA_2.pem
Swisscom_Root_EV_CA_2.pem
SwissSign_Gold_CA_-_G2.pem
SwissSign_Platinum_CA_-_G2.pem
SwissSign_Silver_CA_-_G2.pem
Taiwan_GRCA.pem
TC_TrustCenter_Class_3_CA_II.pem
TeliaSonera_Root_CA_v1.pem
thawte_Primary_Root_CA_-_G2.pem
thawte_Primary_Root_CA_-_G3.pem
thawte_Primary_Root_CA.pem
Trustis_FPS_Root_CA.pem
T-TeleSec_GlobalRoot_Class_2.pem
T-TeleSec_GlobalRoot_Class_3.pem
TÜBİTAK_UEKAE_Kök_Sertifika_Hizmet_Sağlayıcısı_-_Sürüm_3.pem
TURKTRUST_Certificate_Services_Provider_Root_2007.pem
TÜRKTRUST_Elektronik_Sertifika_Hizmet_Sağlayıcısı_H5.pem
TÜRKTRUST_Elektronik_Sertifika_Hizmet_Sağlayıcısı_H6.pem
TWCA_Global_Root_CA.pem
TWCA_Root_Certification_Authority.pem
USERTrust_ECC_Certification_Authority.pem
USERTrust_RSA_Certification_Authority.pem
UTN_USERFirst_Email_Root_CA.pem
UTN_USERFirst_Hardware_Root_CA.pem
Verisign_Class_1_Public_Primary_Certification_Authority_-_G2.pem
Verisign_Class_1_Public_Primary_Certification_Authority_-_G3.pem
Verisign_Class_1_Public_Primary_Certification_Authority.pem
Verisign_Class_2_Public_Primary_Certification_Authority_-_G2.pem
Verisign_Class_2_Public_Primary_Certification_Authority_-_G3.pem
Verisign_Class_3_Public_Primary_Certification_Authority_2.pem
Verisign_Class_3_Public_Primary_Certification_Authority_-_G2.pem
Verisign_Class_3_Public_Primary_Certification_Authority_-_G3.pem
VeriSign_Class_3_Public_Primary_Certification_Authority_-_G4.pem
VeriSign_Class_3_Public_Primary_Certification_Authority_-_G5.pem
Verisign_Class_3_Public_Primary_Certification_Authority.pem
VeriSign_Universal_Root_Certification_Authority.pem
Visa_eCommerce_Root.pem
WellsSecure_Public_Root_Certificate_Authority.pem
WoSign_China.pem
WoSign.pem
XRamp_Global_CA_Root.pem
root@lumisenesors:/home/lumi-senesors# ls /etc/ssl/
certs/       openssl.cnf  private/     
root@lumisenesors:/home/lumi-senesors# ls /etc/ssl/private/
ssl-cert-snakeoil.key
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-
ssl.conf 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-enabled/
000-default.conf  default-ssl.conf  
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-enabled/default-ssl.conf 
root@lumisenesors:/home/lumi-senesors# service apache2 restart
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# a2enmod proxy
Enabling module proxy.
To activate the new configuration, you need to run:
  service apache2 restart
root@lumisenesors:/home/lumi-senesors# a2enmod proxy_http
Considering dependency proxy for proxy_http:
Module proxy already enabled
Enabling module proxy_http.
To activate the new configuration, you need to run:
  service apache2 restart
root@lumisenesors:/home/lumi-senesors# a2enmod proxy_wstunnel
Considering dependency proxy for proxy_wstunnel:
Module proxy already enabled
Enabling module proxy_wstunnel.
To activate the new configuration, you need to run:
  service apache2 restart
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-enabled/default-ssl.conf 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-enabled/000-default.conf 
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-enabled/000-default.conf 
root@lumisenesors:/home/lumi-senesors# service apache2 restart
root@lumisenesors:/home/lumi-senesors# sudo apt-get install -y --no-install-recommends \
>     apt-transport-https \
>     ca-certificates \
>     curl \
>     software-properties-common
Reading package lists... Done
Building dependency tree       
Reading state information... Done
ca-certificates is already the newest version (20160104ubuntu1).
ca-certificates set to manually installed.
curl is already the newest version (7.47.0-1ubuntu2.2).
curl set to manually installed.
The following packages will be upgraded:
  apt-transport-https python3-software-properties software-properties-common
  software-properties-gtk
4 upgraded, 0 newly installed, 0 to remove and 225 not upgraded.
Need to get 0 B/103 kB of archives.
After this operation, 7,168 B of additional disk space will be used.
(Reading database ... 208691 files and directories currently installed.)
Preparing to unpack .../apt-transport-https_1.2.19_amd64.deb ...
Unpacking apt-transport-https (1.2.19) over (1.2.15ubuntu0.2) ...
Preparing to unpack .../software-properties-common_0.96.20.5_all.deb ...
Unpacking software-properties-common (0.96.20.5) over (0.96.20.2) ...
Preparing to unpack .../software-properties-gtk_0.96.20.5_all.deb ...
Unpacking software-properties-gtk (0.96.20.5) over (0.96.20.2) ...
Preparing to unpack .../python3-software-properties_0.96.20.5_all.deb ...
Unpacking python3-software-properties (0.96.20.5) over (0.96.20.2) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for dbus (1.10.6-1ubuntu3.1) ...
Processing triggers for hicolor-icon-theme (0.15-0ubuntu1) ...
Processing triggers for shared-mime-info (1.5-2ubuntu0.1) ...
Processing triggers for gnome-menus (3.13.3-6ubuntu3.1) ...
Processing triggers for desktop-file-utils (0.22-1ubuntu5) ...
Processing triggers for bamfdaemon (0.5.3~bzr0+16.04.20160701-0ubuntu1) ...
Rebuilding /usr/share/applications/bamf-2.index...
Processing triggers for mime-support (3.59ubuntu1) ...
Setting up apt-transport-https (1.2.19) ...
Setting up python3-software-properties (0.96.20.5) ...
Setting up software-properties-common (0.96.20.5) ...
Setting up software-properties-gtk (0.96.20.5) ...
root@lumisenesors:/home/lumi-senesors# curl -fsSL https://apt.dockerproject.org/gpg | sudo apt-key add -
OK
root@lumisenesors:/home/lumi-senesors# apt-key fingerprint 58118E89F3A912897C070ADBF76221572C52609D
pub   4096R/2C52609D 2015-07-14
      Key fingerprint = 5811 8E89 F3A9 1289 7C07  0ADB F762 2157 2C52 609D
uid                  Docker Release Tool (releasedocker) <docker@docker.com>

root@lumisenesors:/home/lumi-senesors# sudo add-apt-repository \
>        "deb https://apt.dockerproject.org/repo/ \
>        ubuntu-$(lsb_release -cs) \
>        main"
root@lumisenesors:/home/lumi-senesors# apt-get update
Get:1 http://security.ubuntu.com/ubuntu xenial-security InRelease [102 kB]
Hit:2 http://ca.archive.ubuntu.com/ubuntu xenial InRelease                     
Get:3 https://apt.dockerproject.org/repo ubuntu-xenial InRelease [30.2 kB]
Get:4 http://ca.archive.ubuntu.com/ubuntu xenial-updates InRelease [102 kB]
Get:5 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages [3,580 B]
Get:6 http://ca.archive.ubuntu.com/ubuntu xenial-backports InRelease [102 kB]  
Fetched 340 kB in 0s (391 kB/s)                   
Reading package lists... Done
root@lumisenesors:/home/lumi-senesors# sudo add-apt-repository \
>        "deb https://apt.dockerproject.org/repo/ \
>        ubuntu-$(lsb_release -cs) \
>        main"^C
root@lumisenesors:/home/lumi-senesors# apt-get -y install docker-engine
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  aufs-tools cgroupfs-mount git git-man liberror-perl
Suggested packages:
  git-daemon-run | git-daemon-sysvinit git-doc git-el git-email git-gui gitk
  gitweb git-arch git-cvs git-mediawiki git-svn
The following NEW packages will be installed:
  aufs-tools cgroupfs-mount docker-engine git git-man liberror-perl
0 upgraded, 6 newly installed, 0 to remove and 225 not upgraded.
Need to get 23.1 MB of archives.
After this operation, 115 MB of additional disk space will be used.
Get:1 http://ca.archive.ubuntu.com/ubuntu xenial/universe amd64 aufs-tools amd64 1:3.2+20130722-1.1ubuntu1 [92.9 kB]
Get:2 http://ca.archive.ubuntu.com/ubuntu xenial/universe amd64 cgroupfs-mount all 1.2 [4,970 B]
Get:3 http://ca.archive.ubuntu.com/ubuntu xenial/main amd64 liberror-perl all 0.17-1.2 [19.6 kB]
Get:4 http://ca.archive.ubuntu.com/ubuntu xenial/main amd64 git-man all 1:2.7.4-0ubuntu1 [735 kB]
Get:5 http://ca.archive.ubuntu.com/ubuntu xenial/main amd64 git amd64 1:2.7.4-0ubuntu1 [3,006 kB]
Get:6 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 docker-engine amd64 1.13.1-0~ubuntu-xenial [19.3 MB]
Fetched 23.1 MB in 4s (5,605 kB/s)                                    
Selecting previously unselected package aufs-tools.
(Reading database ... 208691 files and directories currently installed.)
Preparing to unpack .../aufs-tools_1%3a3.2+20130722-1.1ubuntu1_amd64.deb ...
Unpacking aufs-tools (1:3.2+20130722-1.1ubuntu1) ...
Selecting previously unselected package cgroupfs-mount.
Preparing to unpack .../cgroupfs-mount_1.2_all.deb ...
Unpacking cgroupfs-mount (1.2) ...
Selecting previously unselected package docker-engine.
Preparing to unpack .../docker-engine_1.13.1-0~ubuntu-xenial_amd64.deb ...
Unpacking docker-engine (1.13.1-0~ubuntu-xenial) ...
Selecting previously unselected package liberror-perl.
Preparing to unpack .../liberror-perl_0.17-1.2_all.deb ...
Unpacking liberror-perl (0.17-1.2) ...
Selecting previously unselected package git-man.
Preparing to unpack .../git-man_1%3a2.7.4-0ubuntu1_all.deb ...
Unpacking git-man (1:2.7.4-0ubuntu1) ...
Selecting previously unselected package git.
Preparing to unpack .../git_1%3a2.7.4-0ubuntu1_amd64.deb ...
Unpacking git (1:2.7.4-0ubuntu1) ...
Processing triggers for libc-bin (2.23-0ubuntu3) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for ureadahead (0.100.0-19) ...
Processing triggers for systemd (229-4ubuntu10) ...
Setting up aufs-tools (1:3.2+20130722-1.1ubuntu1) ...
Setting up cgroupfs-mount (1.2) ...
Setting up docker-engine (1.13.1-0~ubuntu-xenial) ...
Setting up liberror-perl (0.17-1.2) ...
Setting up git-man (1:2.7.4-0ubuntu1) ...
Setting up git (1:2.7.4-0ubuntu1) ...
Processing triggers for libc-bin (2.23-0ubuntu3) ...
Processing triggers for systemd (229-4ubuntu10) ...
Processing triggers for ureadahead (0.100.0-19) ...
root@lumisenesors:/home/lumi-senesors# docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
78445dd45222: Pull complete 
Digest: sha256:c5515758d4c5e1e838e9cd307f6c6a0d620b5e07e6f927b07d05f6d12a1ac8d7
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://cloud.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/engine/userguide/

root@lumisenesors:/home/lumi-senesors# docker pull killingjacky/wio_link
Using default tag: latest
latest: Pulling from killingjacky/wio_link
75a822cd7888: Pull complete 
57de64c72267: Pull complete 
4306be1e8943: Pull complete 
871436ab7225: Pull complete 
37c937b0ca47: Pull complete 
608a51124afe: Pull complete 
086c59e7b25f: Pull complete 
21705250c086: Pull complete 
455736e9593d: Pull complete 
cf35bb1277e6: Pull complete 
115f73e4137a: Pull complete 
9554fad1a099: Pull complete 
bcd6b85e6d87: Pull complete 
cd8528c8f179: Pull complete 
d80d6331308a: Pull complete 
dc3eeb7c2d04: Pull complete 
9e1b3a9ffdf9: Pull complete 
58afcb3af68a: Pull complete 
a4bd0d1a70fb: Pull complete 
d961449e88e2: Pull complete 
c397cdbe7906: Pull complete 
f564dcfa3931: Pull complete 
Digest: sha256:ee267a9c76873d9f427f0c8373b4eafbbff96e702da1e2472e0e1044cd5b7f03
Status: Downloaded newer image for killingjacky/wio_link:latest
root@lumisenesors:/home/lumi-senesors# docker images
REPOSITORY              TAG                 IMAGE ID            CREATED             SIZE
killingjacky/wio_link   latest              be9a21164087        4 weeks ago         886 MB
hello-world             latest              48b5124b2768        4 weeks ago         1.84 kB
root@lumisenesors:/home/lumi-senesors# docker run -itd --name p1 --restart=always -p 127.0.0.1:8080:8080 -p 8081:8081 -p 8000:8000 -p^C
root@lumisenesors:/home/lumi-senesors# docker run -itd  --name p1 --restart=always -p 127.0.0.1:8080:8080 -p 8081:8081 -p 8000:8000 -p 8001:8001 -v /root/esp8266_iot_node killingjacky/wio_link
6eb39587ebce715c840b7fd009d8395f7de22ac6f2730160fa5b79ee246033c6
root@lumisenesors:/home/lumi-senesors# docker ps -l
CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS              PORTS                                                                                NAMES
6eb39587ebce        killingjacky/wio_link   "/bin/sh -c '/etc/..."   10 seconds ago      Up 8 seconds        0.0.0.0:8000-8001->8000-8001/tcp, 0.0.0.0:8081->8081/tcp, 127.0.0.1:8080->8080/tcp   p1
root@lumisenesors:/home/lumi-senesors# docker attach p1
root@6eb39587ebce:~/esp8266_iot_node# 
root@6eb39587ebce:~/esp8266_iot_node# vim /root/esp8266_iot_node/config.py
root@6eb39587ebce:~/esp8266_iot_node# supervisorctl stop esp8266
esp8266: stopped
root@6eb39587ebce:~/esp8266_iot_node# supervisorctl start esp8266
esp8266: started
root@6eb39587ebce:~/esp8266_iot_node# root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
root@lumisenesors:/home/lumi-senesors# 
```
