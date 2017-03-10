# WioLink Server over linux

WioLink Firmware Server is necessary to setup the firmware that the boards need in order to get working the sensors and actuators.

This server will act too as a proxy between the sensors/actuators and 3rd parties, like OpenHAB2.

## System requirements

1. Lubuntu 16.04 LTS Desktop Version 64bits.

   In order to use as less resources as possible, we decided to set a Lubuntu instead of Ubuntu, since ships with a lighter desktop. Follow any Ubuntu guide to install it, since their installation procedure are quite similar.

   In any case, I leave you [here](https://help.ubuntu.com/community/Lubuntu/InstallingLubuntu) a generic installation procedure written by the Ubuntu community. But you can google for any other one.


2. Internet Connection

   Just to install all packages. After that, is not necessary anymore.

## Guides to follow

I follow the official guide, in the [Seeed Studio github account](https://github.com/Seeed-Studio/Wio_Link/wiki/Server-Deployment-Guide). Is enough from 1.1 to 1.3.

Although I am installing the WioLink Server in a Lubuntu 16.04 and the official guide refers to a link to install Apache in a Ubuntu 14.04, I have to say that I didn't have any issue about it. So you can follow the instructions to install Apache, even if they are oriented to 14.04 Ubuntu.

To install docker I follow [the official guide](https://docs.docker.com/engine/installation/linux/ubuntu/) too.

# Personal steps
Below all the steps I made, just in case the guides are not clear enough.
We assume the server is running over the IP `192.168.20.39`, and there is no other process running in ports 80 and 443.

## Starting getting last packages
```
lumi-senesors@lumisenesors:~$ sudo su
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
```

## Install Apache2
```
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

root@lumisenesors:/home/lumi-senesors# mkdir /etc/apache2/ssl
```

## Enable HTTPS
Create certificates and enable SSL serving by Apache
```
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
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Foo Bar
Organizational Unit Name (eg, section) []:Maintenance Team
Common Name (e.g. server FQDN or YOUR name) []:192.168.20.118
Email Address []:foobar@gmail.com

root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-ssl.conf

root@lumisenesors:/home/lumi-senesors# a2ensite default-ssl.conf
Enabling site default-ssl.
To activate the new configuration, you need to run:
  service apache2 reload

root@lumisenesors:/home/lumi-senesors# service apache2 restart

root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-available/default-ssl.conf
```

## Enable Firewall
I enable it, as the guide said, but in my case is still inactive, and works like a charm.
It would be better to active it in case is accessible from outside, but for our purpose, this server will be serving only internally in the private network.

```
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
```
## Enable the reverse proxy
```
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
```
## Setting up Apache with the code from guide

Here there are the links to the files of this example:
* [000-default.conf](https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/000-default.conf)
* [default-ssl.conf](https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/default-ssl.conf)

```
root@lumisenesors:/home/lumi-senesors# vim /etc/apache2/sites-enabled/default-ssl.conf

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
```

## Installing Docker for Ubuntu 16.04
```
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
```

## Installing docker imaging of Wio Link Server
```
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

root@lumisenesors:/home/lumi-senesors# docker run -itd  --name p1 --restart=always -p 127.0.0.1:8080:8080 -p 8081:8081 -p 8000:8000 -p 8001:8001 -v /root/esp8266_iot_node killingjacky/wio_link
6eb39587ebce715c840b7fd009d8395f7de22ac6f2730160fa5b79ee246033c6

root@lumisenesors:/home/lumi-senesors# docker ps -l
CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS              PORTS                                                                                NAMES
6eb39587ebce        killingjacky/wio_link   "/bin/sh -c '/etc/..."   10 seconds ago      Up 8 seconds        0.0.0.0:8000-8001->8000-8001/tcp, 0.0.0.0:8081->8081/tcp, 127.0.0.1:8080->8080/tcp   p1
root@lumisenesors:/home/lumi-senesors# docker attach p1
```

## Configuring docker image
I'm inside the container to setup the IP of the server. In this case `192.168.20.118`.
```
root@6eb39587ebce:~/esp8266_iot_node#
root@6eb39587ebce:~/esp8266_iot_node# vim /root/esp8266_iot_node/config.py
```
Set the IP to next parameter:
```
vhost_url_base = 'https://192.168.20.39'
```
And then continue with the settings.
```
root@6eb39587ebce:~/esp8266_iot_node# supervisorctl stop esp8266
esp8266: stopped

root@6eb39587ebce:~/esp8266_iot_node# supervisorctl start esp8266
esp8266: started
```

And then, get out of the image pressing ctrl+p ctrl+q to quit the console. **Please note that do not use exit to logout the shell, that will cause the container stopped.**
```
root@6eb39587ebce:~/esp8266_iot_node# root@lumisenesors:/home/lumi-senesors#
```

## Adding the sensors to the server through the mobile app
Now we can add all sensors we need.

### Connect to the new server
Follow this [link](https://github.com/Seeed-Studio/Wio_Link/wiki/Server-Deployment-Guide#4-how-to-use-the-local-servers) to setup the custom server in the app.
Below I copy the text:
1. Logout your App if you already logged into one of the Seeed servers.
2. At the login interface, click "Server Location"
3. Select "Customize Server", and then input the URL of your private server. e.g. http://your-ip-address:8080 or https://your-ip-address . Then "Save".
4. Sign up new account and login.
This is the video tutorial - https://youtu.be/qIdtKa0-xvs

### Add sensors
Here there is [link](http://wiki.seeed.cc/Wio_Link/#get-started) to add the sensors to the server by mobile app, until step 5.
This guide is intended to add the LED sensor, but you can infer how to do with all possible sensors.
Below the steps:

A smartphone is needed as well (Android OS version 4.1 or advanced, iOS version 7 or advanced)

1. Install Android/iOS App
You need to install the Wio Link App to manage and configure your Wio Link devices.

Download the Android or iOS App and install. Or you can go to App Store of Apple or Google Market and search “Wio Link”, you will find it.

_Note: Make sure your Android OS version is 4.1 or advanced, iOS version is 7 or advanced._

2. Create your Account
If it is your first time to use Wio APP, it may require GPS authorization, please approve it, then sign up.
If you already have an account, check the server location before logging in.
Note

_Please pay attention to the server location, because wrong server location will lead to failure when connecting to Wio Link._
![sign in](https://github.com/SeeedDocument/Wio_Node/raw/master/pictures/Wio%20App/sign%20in%2Blog%20in%2Bchoose%20server.png)


3. Connect Wio Link Wi-Fi AP
Push and hold the CONFIG button until the blue LED turns into breathing mode (i.e. blinking with fade in & fade out effect). It means that Wio Link has turned to configuration mode successfully and can be detected by the Wio App.
![config button](https://github.com/SeeedDocument/Wio_Link/raw/master/image/WioLink_Configure-middle.png)

Push “Add your first Device”.
Choose Wio Link
“Go to Wi-Fi list” will lead you to the Wi-Fi setting interface of your smartphone. *Not choose the wifi from the list of the APP, but from the phone!*
![adding board](https://github.com/SeeedDocument/Wio_Link/raw/master/image/Step3-1new.png)

If you have successfully made the blue LED turn into breathing mode, you will find the Wio Link in the Wi-Fi list, connect to it!(Usually it is not called Wio Link in the Wi-Fi list, in the example, mine is Wio_8B2F12, you may find one named wio_xxxxxx in your list.)
Once connected, you will receive a notice, then you can go back to the app
Next step is connecting to the Wi-Fi of your home or company
![setting wifi](https://github.com/SeeedDocument/Wio_Link/raw/master/image/Step3-2.png)

If there is password pf the Wi-Fi you want to connect, it may require you to enter the password
Consider that you may need to connect more than 1 Wio device in the future, a special name will make you distinguish them from each other easily.
![add new board](https://github.com/SeeedDocument/Wio_Link/raw/master/image/Step3-3.png)

4. Virtually interconnect modules with Wio Link and update firmware
Click the Wio Link and you will be in the main interface.
There are 6 grove connectors, select the first one on the left.
Because LED is output devices. Choose output category
Find the icon that looks like a bulb, choose it.
Then you will find the bottom rectangle button becomes red and “View API” becomes “Update Firmware”. Choose “Update Firmware”
![setting up firmware](https://github.com/SeeedDocument/Wio_Link/raw/master/image/Step4.png)

Since you selected the Digital 0 port to connect with LED in the APP, you need to connect the real Grove-LED to Digital 0 port of Wio Link too.
![board connected](https://github.com/SeeedDocument/Wio_Link/raw/master/image/Wio_Link_Grove_LED%20middle.JPG)

5. Test application using APIs
Now that you have successfully connect the LED to Wio Link, click “View API” to check the API of Wio Link
Input “1” or “0” in the “Test Request” area, and click “Post” button and see what will happen.
![API](https://github.com/SeeedDocument/Wio_Link/raw/master/image/Step5.png)

6. Get API URLs
In order to setup the API URLs in the 3rd platforms, such as OpenHAB2, is easier if we send them by mail, and then copy and paste in a browser with several tabs in your usual workstation, instead of mobile.
Inside the APP, press in the proper board, press the 3 dots in the up right corner, and then press in View API. From there you must be able to share the API via several ways, one of them via Mail. Is up to you to choose the easier way. To me it was to mail it to me.

### Change the Wifi settings
In case you need to change the Wifi settings, because for example you change the board location, follow next steps: Inside the APP, press in the proper board, press the 3 dots in the up right corner, and then press in Change Wi-Fi Network. A new procedure windows will came up.
