* Download the 64bit version of VC11 from "https://www.microsoft.com/en-us/download/details.aspx?id=30679" and install.

* Download the 64bit version VC14 from "https://www.microsoft.com/en-us/download/details.aspx?id=48145" and install.

* Download Apache HTTPD (64bit) from "https://www.apachelounge.com/download/", extract the files and copy the "Apache24" directory to "c:\Apache24".

* Open a command prompt and browse to "C:\Apache24\bin" and run "httpd.exe -k install", to add Apache as a service, and copy "ApacheMonitor.exe" to your startup directory.

* Edit "C:\Apache24\conf\extra\httpd-vhosts.conf", remove everything and add (replacing to match your preferences)
```
<VirtualHost *:80>
    ServerAdmin YourEmail@Goes.Here
    ServerName localhost
    DocumentRoot "d:/www/nZEDb/www"
    LogLevel warn
    ServerSignature Off
    ErrorLog d:/www/nZEDb/resources/logs/error.log
    <Directory "d:/www/nZEDb/www">
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    Alias /covers D:/www/nZEDb/resources/covers
</VirtualHost>
```

* Download the latest MySQL from "http://dev.mysql.com/downloads/installer/", and install based on your desired settings.  This is a 32bit install, which is not a problem for the purpose of this.

* Download the latest 64bit ThreadSafe PHP Binaries (I will be using 7.1 for this document) from "http://windows.php.net/download/" and extract it to c:\php71.  Edit your system variables, and add c:\php71 to your PATH (or whatever directory contains your php.exe file).  Once done, you should be able to run "php -m" to list out the modules in PHP, assuming it is configured correctly.

* Download the go-pear.phar script from "http://pear.php.net/manual/en/installation.getting.php", and save it to c:\php71.  From a command line run "php go-pear.phar", and choose all the defaults.  Once compeleted, manually run the "PEAR_ENV.reg" file it created in your c:\php71 directory.

* Edit "C:\xampp\php\php.ini" , change `max_execution_time = 30` to `max_execution_time = 120` , `memory_limit = 128M` to `memory_limit = 1024M` , `date.timezone` to your local one listed here: http://php.net/manual/en/timezones.php example : `date.timezone=America/New_York` , remove the ; in front of `extension=php_fileinfo.dll`, remove the ; in from of `extension=php_sockets.dll` and add `extension=php_imagick.dll`.

* Download and extract "php_imagick-3.4.1-5.6-ts-vc11-x86.zip" from http://windows.php.net/downloads/pecl/releases/imagick/3.4.1/.  Move "php_imagick.dll" to C:\xampp\php\ext, and all of the "CORE_RL*" files to C:\xampp\apache\bin.

* Download and extract "ImageMagick-6.9.3-7-vc11-x86.zip" from http://windows.php.net/downloads/pecl/deps/ to the name c:\ImageMagick.  Move the contents of c:\ImageMagick\bin to c:\ImageMagick, DO NOT REMOVE bin, it may repopulate the directory, which is fine, but you need the files in the root of c:\ImageMagick as well.  update your system variable PATH to include c:\ImageMagick as the first value.

* Reboot to make sure that the new variable and path updates take effect.  If everything worked as planned, from a command line you should be able to run "convert" and if you get a list of all the ImageMagick flags, you are set, if not, re-check your set-up, as you will have issues later on.

* Edit "C:\xampp\mysql\bin\my.ini" , add `local_infile = 1` and `group_concat_max_len = 8192` to the `[mysqld]` section and under [mysqld] change `key_buffer` to 256M.

*[Create a PHPInfo.php file](https://mediatemple.net/community/products/dv/204643880/how-can-i-create-a-phpinfo.php-page), and place it in c:\xampp\htdocs\.

* From the XAMPP Control Panel, run MySQL and Apache (if you want them to run as system services, click the X next to each name before you hit start).  

* Go to http://localhost/phpinfo.php and find on that page "imagick", as you should see it as a section header with the path, and related info below it.  If not, recheck your set-up, as this is required when you use composer to grab the code for nZEDb.

* Download Git for Windows from http://git-scm.com/download/win and install it.  
IMPORTANT: PICK THIS OPTION WHILE INSTALLING GIT OR THE INSTALL OF nZEDb WILL FAIL (you have been warned) : 
Checkout as-is, commit Unix-style line endings  

* After installation of git, go to a command line or run window by pressing Windows key + r, type `control sysdm.cpl` and run it, go to the Advanced tab, click Environment Variables, in System variables, scroll down to the Path variable, click edit, in Variable Value, scroll to the far right, add the path to the git cmd folder like this for example: `;C:\Program Files (x86)\Git\cmd`  

* Download gnuwin32 from http://sourceforge.net/projects/getgnuwin32/files/ , the current version is GetGnuWin32-0.6.3.exe.  Install it to “c:\”, and it will automatically create “c:\GetGnuWin32”.  Once the install completes, open a command prompt as administrator and browse to “c:\GetGnuWin32”.  From there run “download.bat”, and this will take some time as it grabs a few hundred files.  When that completes, run “install c:\gnuwin32”, this will put everything in it’s place.  In your environment variables Path, add “;C:\gnuwin32\bin” (like you did for git)

* Download the latest version of ansicon : http://adoxa.altervista.org/ansicon/ , extract it. Create a folder "C:\ansicon" , copy the contents of x64 or x86 depending on your Windows version (64 bits or 32 bits), to  "C:\ansicon" , open a command prompt with admin rights, type `cd c:\ansicon` , press enter. Type ` ansicon -i` , press enter. Add `;C:\ansicon` to your Environment Variables Path variable (as we did above for git). This will properly display text on the command line when running php scripts.

* Download the latest version of composer : https://getcomposer.org/doc/00-intro.md#using-the-installer, and install it, you will need to do more with this in a later step.

* You should now reboot your server to allow windows to recognize your Environment Variable changes.  

* Type `which git` , if you get the file location of git.exe, then you can continue, if not, you messed up either installing git or gnuwin32 or setting the PATH variable and you have to redo the above steps.

* Before performing the install, you should create an entry in the Apache VirtualHost file. Go to http://localhost/ (the WAMP manager page) and click "Add a VirtualHost" under "Tools".  Under name, I use "www.nz.com" (and I add this to my windows host file) and under absolute path I add "d:/www/nZEDB/www/", so replace this with your location of choice.

* Now you will install nZEDb with Composer using 1 of the 2 options.  First, make sure you are in “d:\www\” (or wherever you set your vhost to) and that it is an empty directory.
 
  1) Run git clone to pull down the latest code
```
	git clone https://github.com/nZEDb/nZEDb.git 
```
 
and then
  
  2) install the composer pieces from within the nZEDb directory the previous command creater
```
	composer install --prefer-source
```

* Create a file here: "d:\www\nZEDb\nzedb-update.bat" , Add the text below, change the path to git based on where you installed it. Run this file in the future to update to the latest git version of nZEDb.  

For 64-bit Install of Git
```
@echo off  
"C:\Program Files\Git\bin\git.exe" pull  
pause  
```

or

For 32-bit Install of Git
```
@echo off  
"C:\Program Files (x86)\Git\bin\git.exe" pull  
pause  
```

* Open your browser and visit "http://www.nz.com/" (or whatever you have in your vhosts file), follow on screen setup prompts.  

* Download and install extras like http://www.rarlab.com/download.htm for password detection, http://ffmpeg.zeranoe.com/builds/ & http://mediainfo.sourceforge.net/en/Download/Windows for post processing.  

* After the install, you need to go in the admin, site edit section and add the magic file path (magic.dll which comes with gnuwin32, it's somewhere in c:\GetGnuWin32\gnuwin32) you need to put the whole location to the file, ie c:\example\magic.dll YOU MUST DO THIS OR THE SCRIPTS WILL CRASH.

* To get covers working, you need to add an alias in apache to where you set the covers during the installation, by default it would be d:\www\nZEDb\resources\covers\ you can read a guide here http://willi.am/blog/2011/02/24/creating-xampp-alias-directories/ to find out how to add an alias for wamp.

From there the work is just getting started but this will give you a working nZEDb site running under WAMP on Windows. How you fine tune your site is up to you.