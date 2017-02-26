A rather long install guide for CentOS 7. This document used the Fedora 24/25 install guide with Apache & MariaDB as its source, but as I found several important differences, I though a new guide might be in order.  Be aware that this guide will remove php and mysql/MariaDB from your system and put newer versions into place.  Pay close attention to anything uninstalled along with the old versions, as you will likely want to re-install it afterward.

**NOTE: Sections noted as _"Optional"_ should be skipped for first time installations!**

NOTE2: As the nZEDb install procedure regularly changes this guide is not complete. The [official install documentation](http://nzedb.readthedocs.io/) should be consulted in parallel to this Fedora specific one.

The installation example is started using the root user, later changes to a specific nzedb user.

### Package Installation
Install development packages (useful for compiling stuff later on)
```
yum groupinstall "Development Tools" "Development Libraries"
```

Install general packages needed by nZEDb.
```
yum install yasm lame git p7zip php-mbstring php-mcrypt php-pecl-imagick tmux time
```

Remove old versions of php and mysql/MariaDB which you may have installed.  Again, pay attention to what else gets uninstalled here as you might want to put it back when this is all complete.
```
yum remove php-common mariadb mysql
```

Install the IUS repository which is Rackspace's updated versions repo.
```
rpm -ivh https://dl.iuscommunity.org/pub/ius/stable/CentOS/7/x86_64/ius-release-1.0-14.ius.centos7.noarch.rpm
```

Remove new versions of php (5.6) and MariaDB (10.0) along with all of the supporting modules needed.
```
yum install  php56u-cli php56u-mcrypt php56u-mysqlnd php56u-gd php56u-xml php56u-pear php56u-mbstring php56u-pecl-jsonc-devel php56u-process php56u-pecl-jsonc php56u-pecl-imagick php56u php56u-common php56u-pdo php56u-devel mariadb100u mariadb100u-common mariadb100u-libs mariadb100u-server mariadb100u-config mariadb100u-errmsg
```


_**Optionally:**_
```
yum install perl-Text-Template libevent-devel ncurses-devel
```

Note: perl-Text-Template is for mysqltuner, libevent and ncurses-devel for compiling tmux.

_**Deprecated:**_ The python version of the scripts are no longer supported (these below were needed).
* yum install MySQL-python MySQL-python python-sqlalchemy Cython python-setuptools
Cython MySQL
* python -m easy_install --upgrade cymysql

### Configure PHP

* vi /etc/php.ini
```
memory_limit = 1024M   # (1G minimum, 2G if system has RAM)
post_max_size = 64M    # (used when doing large import/exports)
date.timezone = Europe/YourCountry
max_execution_time = 300    # (>=120 is recommended)
```

**Note**: the timezone settings of system, php, and mysql must match.

_**Optional**_ If you installed php-opcache, you have the option to enable opcache for php cli scripts. Read these tuning considerations:

http://stackoverflow.com/questions/25044817/zend-opcache-opcache-enable-cli-1-or-0-what-does-it-do

https://github.com/zendtech/ZendOptimizerPlus

* echo opcache.enable_cli=1 > /etc/php.d/10-opcache.ini

### MariaDB
Initial configuration below to get you started. Use MySQLtuner.pl to tune the database once running.
* vi /etc/my.cnf.d/mariadb-server.cnf

Under [server]
```
group_concat_max_len=8192 # you may need to set this higher if ITEMS_PER_PAGE is set above default value in settings.php
innodb_file_per_table
max_allowed_packet=128M   # (For dumping large tables)
```

```
systemctl restart mariadb
systemctl enable mariadb
```

**_Optional_ :** 
If you're planning to use the "Table Per Group" feature with more than 100 groups active then the number of open file limit should be increased. 
* vi /etc/my.cnf.d/mariadb-server.cnf

Under [server]
```
open_files_limit=24576
```

Increase the total system limit and call "sysctl -p" after this edit:
```
vi /etc/sysctl.conf
fs.file-max = 256000
```

Also increase the open files limit for mysql user:
```
vi /etc/security/limits.conf
mysql soft nofile 24576
mysql hard nofile 32384
```

or for all users:
```
* soft nofile 24576
* hard nofile 32384
```

The systemd start scripts should also be adjusted
```
mkdir /etc/systemd/system/mariadb.service.d/
vi /etc/systemd/system/mariadb.service.d/limits.conf
[Service]
LimitNOFILE=24576

systemctl daemon-reload
```

```
systemctl restart mariadb
```

Check the mariadb logs following the final restart. It will throw a warning message if it cannot use the configured number of open files.

### Apache

Ensure apache is listening on the IP and port you expect
* vi /etc/httpd/conf/httpd.conf  
* Listen 10.x.x.x:80

Create nZEDb VirtualHost config

* vi /etc/httpd/conf.d/nzedb.conf

```  
  <VirtualHost *:80>
      Alias /nZEDb /var/www/nZEDb/www
      ServerAdmin nzedb@example.com
      DocumentRoot /var/www/nZEDb/www
      ServerName nzedb.example.com
      ErrorLog logs/nzedb.log
      CustomLog logs/nzedb.log common
      <Directory "/var/www/nZEDb/www">
                  AllowOverride All
                  Options FollowSymLinks
                  Order Deny,Allow
                  Allow from all
                  Require all granted
      </Directory>
      Alias /covers /var/www/nZEDb/resources/covers
      <Directory "/var/www/nZEDb/resources/covers">
                  AllowOverride All
                  Options FollowSymLinks
                  Order Deny,Allow
                  Require all granted
      </Directory>
      <Files ".ht*">
        Require all denied
      </Files>
  </VirtualHost>
```

```
systemctl restart httpd
systemctl enable httpd
```

Open up the firewall for http & https ports. Be sure to edit the Permanent Configuration.
* firewall-config

### Configure memcached _(optional)_
```
yum install memcached    (done above)
vi /etc/sysconfig/memcached   (configure as desired)
systemctl start memcached
systemctl enable memcached
echo stats | nc localhost 11211   (test)
```

Enable memcache in /var/www/nZEDb/config.php

### Custom PHP extension for FAST yEnc decodes _(Optional)_

**Note: Not compatible with php 7.x** See below for Fedora 25+

See kevinlekiller's git page: [simple_php_yenc_decode](https://github.com/kevinlekiller/simple_php_yenc_decode)

This extension speeds up yEnc decoding approx 400x. Should you not successfully be able to use this perferred option, yydecode is a good alternative. 

As root:
```
yum install boost-regex boost-devel swig gcc-c++
```

git clone & compile 
```
git clone https://github.com/kevinlekiller/simple_php_yenc_decode.git
cd simple_php_yenc_decode/source
swig -php -c++ yenc_decode.i
g++ `php-config --includes` -fpic -c yenc_decode_wrap.cpp
g++ -fpic -c yenc_decode.cpp -lboost_regex
g++ -shared *.o -o simple_php_yenc_decode.so -lboost_regex
```
As root:
```
mkdir /usr/lib64/php/extensions
cp -p /var/www/nZEDb/simple_php_yenc_decode/source/simple_php_yenc_decode.so  /usr/lib64/php/extensions
echo extension=/usr/lib64/php/extensions/simple_php_yenc_decode.so > /etc/php.d/40-yenc.ini
```

### Niels php-yenc extension for FAST yEnc decodes _(Optional)_

**Note: This module is compatible with php 7.x and Fedora 25+** 

Install prerequisite software.

```
yum install gcc re2c php-devel pcre-devel
```
Install Zephir
```
git clone https://github.com/phalcon/zephir
cd zephir
./install -c         # calls sudo
zephir help          # tests zephir install
```
Now retrieve, compile and install Niel's php-yenc
```
wget https://github.com/niel/php-yenc/archive/v1.2.2.tar.gz
tar -xzvf v*
cd php*
zephir build         # calls sudo and installs into the modules dir
vi /etc/php.ini      # search for extension= 
    extension=/usr/lib64/php/modules/yenc.so     
    
php -m | grep yenc   # you should see yenc
```
nZEDb will automatically detect and use the php-yenc extension.

### Install php-opcache stats page _(optional)_
Best to install this after initial nZEDb installation.
```
cd /var/www/nZEDb/www/admin
wget https://raw.github.com/rlerdorf/opcache-status/master/opcache.php
```

* then browse to http://your-site/admin/opcache.php


## Post-Processing extras (optional, but strongly recommended)

### unrar
Download latest tarball from rarlab http://www.rarlab.com/download.htm
```
wget http://www.rarlab.com/rar/rarlinux-x64-5.4.0.tar.gz
tar -xzf rarlinux-x64-5.4.0.tar.gz 
cd rar
sudo cp -p unrar /usr/local/bin/
```

Once nZEDB is up & running you point to this unrar version in Site -> Edit

### ffmpeg

It's better to use the latest version possible. Here two options below:

Easiest option with automatic updates
```
yum config-manager --add-repo=http://negativo17.org/repos/fedora-multimedia.repo
yum install ffmpeg
```

Second option is to download the latest tarball from http://ffmpeg.org or the static build here: http://johnvansickle.com/ffmpeg/
```
wget http://ffmpeg.org/releases/ffmpeg-2.0.1.tar.bz2
bunzip2 ffmpeg-2.0.1.tar.bz2
tar -xf ffmpeg-2.0.1.tar
cd ffmpeg-2.0.1
./configure
make -j4  #   (j optional)
make install
```

### mediainfo

The version maintained in the standard fedora repo is normally fine.
```
yum install mediainfo mediainfo-gui
```

Alternatively, for the very latest version see https://mediaarea.net  e.g.
```
wget https://mediaarea.net/download/binary/mediainfo/0.7.89/mediainfo-0.7.89.x86_64.Fedora_24.rpm
wget https://mediaarea.net/download/binary/libmediainfo0/0.7.89/libmediainfo-0.7.89.x86_64.Fedora_24.rpm
wget https://mediaarea.net/download/binary/libzen0/0.4.33/libzen-0.4.33.x86_64.Fedora_24.rpm
rpm -ivh mediainfo-0.7.89.x86_64.Fedora_24.rpm libmediainfo-0.7.89.x86_64.Fedora_24.rpm libzen-0.4.33.x86_64.Fedora_24.rpm
```
## Sphinx Search (optional, recommended this be installed later)

Check the installed MariaDB plugins
* MariaDB [(none)]> SHOW ENGINES;

If the Sphinx engine is not present use this once to load the dynamic module 
* MariaDB [(none)]> INSTALL SONAME 'ha_sphinx';

Refer to the separate sphinx directory (misc/sphinxsearch) for further installation steps.


## Create nzedb user-id & install composer
It is strongly recommended that you run nZEDb as a non-root user.
```
useradd -c nzedb nzedb
yum install composer
```

Certain directories need to be read/writable to both the nzedb user and apache. One way is to make these directories world writeable. For this see the other install guides. Alternatively you can open the home directory of the nzedb user to group members and add the apache user to the nzedb group.

As root user:
```
usermod -a -G nzedb apache
cd /var
chgrp nzedb www  # Temp group write access for composer install
chmod g+w www
```

## git clone nZEDb, then use Composer to install dependencies

```
su - nzedb
cd /var/www  # Note: The nzedb userid will need write access to /var/www
touch file && rm file                          # test write access
git clone https://github.com/nZEDb/nZEDb.git   # Needs some time
cd nZEDb
composer install                               # Takes even longer!

# sudo chown -R www-data:www-data /var/lib/php/sessions/   # ??
chmod 755 ./
# chmod -R g+s ./            # is SUID really needed?
chmod -R 755 app/libraries
chmod -R 775 app/resources
chmod -R 775 libraries
chmod -R 775 resources
chmod -R 775 www
chmod +x ./zed
alias zed='./zed'
```
**Note**, the above section is based on [this page](https://raw.githubusercontent.com/nZEDb/nZEDb/0.x/_install/install.sh)

```
# Fedora specific 
sudo chgrp apache /var/www/nZEDb/resources/nzb
sudo chgrp apache /var/www/nZEDb/resources/smarty/templates_c
sudo chgrp -R apache /var/www/nZEDb/resources/covers
sudo chgrp -R apache /var/www/nZEDb/nzedb/config
sudo chgrp -R apache /var/www/nZEDb/_install

# Setup the settings.php for nZEDb
cd nzedb/config/
cp -p settings.example.php settings.php

```

## Create nZEDb Database and grant user access
This step is optional as the installer can create the database for you. This method below is useful if you have other applications using the same database.

```
mysql -u root -p    (Default is no password)
create database nzedb;
use nzedb;
grant all privileges on nzedb.* to nzedb@'localhost' identified by 'YourPasswordHere';
grant all privileges on nzedb.* to nzedb@'127.0.0.1' identified by 'YourPasswordHere';  # just in case
GRANT FILE on *.* to nzedb@'localhost';     #  (used when loading tables from system files)
GRANT FILE on *.* to nzedb@'127.0.0.1';     #  (used when loading tables from system files)
GRANT RELOAD on *.* to nzedb@'localhost';   #  (used when optimising DB)
GRANT RELOAD on *.* to nzedb@'127.0.0.1';   #  (used when optimising DB)
flush privileges;
exit
```

## Last Steps

Finally, read up on [this](https://github.com/nZEDb/nZEDb_Misc/blob/master/Guides/Installation/Ubuntu/Guide.md#step-12-setting-up-nzedb) page to finish up.

Note: Don't forget to get your own API keys! (TMDB, Trakt & fanart.tv keys are important)