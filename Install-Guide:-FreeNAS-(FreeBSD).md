NOTE: This guide implies you have a working FreeNAS 9.3 instance running with at least two standard jails – one for the web application and one for the SQL database. Anything appearing `like this` can be considered commands that can be entered directly into the command line prompt.

_Regardless of whether you're a Novice or FreeNAS Guru, do not be intimidated by these instructions! I worked tirelessly (and with loads of coffee) to make these instructions as easy as possible to the point where you should be able to copy and paste most (figure 95%) of what is written here :)_

## PART ONE – THE WEB APPLICATION

**_Installing Base Prerequisites:_**

`pkg upgrade -y`

`pkg install -y nano git nginx php72-composer php72-pear`

**_Installing PHP Prerequisites:_**

`pkg install -y php72-curl libmcrypt php72-ctype php72-dba php72-exif php72-filter php72-gd php72-hash php72-iconv php72-json php72-mbstring php72-openssl php72-posix php72-session php72-simplexml php72-sockets php72-zlib php72-xml php72-pdo_mysql php72-xmlwriter`

**_Enable Service Startup_**
`sysrc nginx_enable=YES`
`sysrc php_fpm_enable=YES`

**_Installing Optional Prerequisites:_**

`pkg install -y unrar p7zip ffmpeg mediainfo screen yydecode php72-pecl-imagick`

**_Configure PHP options:_**

`cp /usr/local/etc/php.ini-production /usr/local/etc/php.ini`

`nano /usr/local/etc/php.ini`

Update the following settings:

* Set `date.timezone` to your timezone (refer to http://php.net/manual/en/timezones.php) – e.g. `America/New_York`

* Set `memory_limit` to 1024M or more (depending on system resources available)

* Set `max_execution_time` to 120 or more

* Confirm `sessions` is enabled (should be enabled by default)

* Add `listen = /var/run/php-fpm.sock` to allow PHP socket connections

* Remove the ';' character (uncomment) the following listen mode permission settings:
* `listen.owner = www`
* `listen.group = www`
* `listen.mode = 0660`

**_Configure Web Server:_**

`nano /usr/local/etc/nginx/nginx.conf` # remove server segment and replace with `include nzedb.conf;`

`nano /usr/local/etc/nginx/nzedb.conf`

    server {
        # Change these settings to match your machine.
        listen 80 default_server;
        server_name localhost;

        # These are the log locations, you should not have to change these.
        access_log /var/log/nginx-access.log;
        error_log /var/log/nginx-error.log;

        # This is the root web folder for nZEDb, you shouldn't have to change this.
        root /usr/local/www/nZEDb/www/;
        index index.php;

        # Everything below this should not be changed unless noted.
        location ~* \.(?:css|eot|gif|gz|ico|inc|jpe?g|js|ogg|oga|ogv|mp4|m4a|mp3|png|svg|ttf|txt|woff|xml)$ {
            expires max;
            add_header Pragma public;
            add_header Cache-Control "public, must-revalidate, proxy-revalidate";
        }

        location / {
            try_files $uri $uri/ @rewrites;
        }

        location ^~ /covers/ {
        # This is where the nZEDb covers folder should be in.
            root /usr/local/www/nZEDb/resources;
        }

        location @rewrites {
            rewrite ^/([^/\.]+)/([^/]+)/([^/]+)/? /index.php?page=$1&id=$2&subpage=$3 last;
            rewrite ^/([^/\.]+)/([^/]+)/?$ /index.php?page=$1&id=$2 last;
            rewrite ^/([^/\.]+)/?$ /index.php?page=$1 last;
        }

        location ~ \.php$ {
            include /usr/local/etc/nginx/fastcgi_params;

            # Uncomment the following line and comment the .sock line if you want to use TCP.
            # fastcgi_pass 127.0.0.1:9000;
            fastcgi_pass unix:/var/run/php-fpm.sock;

            # The next two lines should go in your fastcgi_params
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }

`service nginx start`

`service php-fpm start`

_**Deploying the nZEDb code from GitHub:**_

`git clone https://github.com/nZEDb/nZEDb.git /usr/local/www/nZEDb`

`chown -R www:www /usr/local/www/nZEDb`

`cd /usr/local/www/nZEDb ; composer install --prefer-source --no-dev`

`ln -s /usr/local/bin/git /usr/bin/git`

## PART TWO – THE SQL DATABASE

**_Installing Prerequisites:_**

`pkg install -y mariadb100-server`

`sysrc mysql_enable=YES`

**_Configuring MariaDB:_**

`cp /usr/local/share/mysql/my-small.cnf /var/db/mysql/my.cnf`

`nano /var/db/mysql/my.cnf`

Make the following changes:

* Set `max_allowed_packet` to 16M

* Add `group_concat_max_len = 8192`

* Set `key_buffer_size` to 256M

Start the MySQL server then execute the following program to install the necessary tables

`service mysql-server start`

`/usr/local/bin/mysql_secure_installation`

* `Set root password? [Y/n] = Y (and set accordingly)`

* `Remove anonymous users? [Y/n] = Y`

* `Disallow root login remotely? [Y/n] = Y`

* `Remove test database and access to it? [Y/n] = Y`

* `Reload privilege tables now? [Y/n] = Y`


**_Adding SQL user and table:_**

`mysql -u root -p`

`CREATE USER 'nzedb' IDENTIFIED BY 'PASSWORD';` (Replace PASSWORD with whatever you want)

`CREATE DATABASE nzedb;`

`GRANT ALL on nzedb.* TO 'nzedb';`

`GRANT FILE ON *.* TO 'nzedb';`

`quit`

Populate the mysql database so that the nzedb installer will not fail.

`mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p mysql`


## PART THREE – SETUP NZEDB

* Open your web browser and point to [http://[nzedb-app]/install](http://[nzedb-app]/install) where [nzedb-app] is the name of the jail/server setup in Part One

If you get a 502 error, you may need to comment/uncomment two lines in the nginx.conf file

`nano /usr/local/etc/nginx/nzedb.conf`

Find the lines at the end of the file that say

      # Uncomment the following line and comment the .sock line if you want to use TCP.
        # fastcgi_pass 127.0.0.1:9000;
        fastcgi_pass unix:/var/run/php-fpm.sock;

and swap the # comments on each line which would look like

      fastcgi_pass 127.0.0.1:9000;
       # fastcgi_pass unix:/var/run/php-fpm.sock;

* Click the Pre-flight checklist button to proceed

* Step 1 should show everything as OK except for mod rewrite for httpd, which is a warning that can be ignored it steps above were followed

* Step 2 is the SQL setup, fill in the required information and, if done correctly, should connect to the database on the second FreeNAS jail

* Step 3 refers to SSL (only do if you plan on connecting remotely)

* Step 4 is Usenet setup (enter server information accordingly

* Step 5 saves the settings entered thus far

* Step 6 is to create an ADMIN user

* Step 7 is to confirm directories for nZEDb (OK to accept defaults)

* Login to the admin console and add some groups (e.g. teevee)

Back at the command prompt for the jail for the nZEDb web application…

`cd /usr/local/www/nZEDb/misc/update/nix/screen/sequential`

`screen sh simple.sh`

From here, you should be able to add groups, change site settings, connect Sabnzbd, etc.