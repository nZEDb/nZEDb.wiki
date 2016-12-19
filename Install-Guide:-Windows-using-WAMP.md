**Note: This guide assumes you are running a 64-bit OS, as that is all that is supported by the developers**

* Download WAMP (look for the PHP 5.6 & 64-bit versions) http://www.wampserver.com/ and install to "C:\wamp64\" using the defaults.

* Edit C:\wamp64\bin\apache\apache2.4.23\conf\extra\httpd-vhosts.conf, remove everything and add (replacing to match your preferences)
```
### This makes sure that the WAMP site (localhost) works
<VirtualHost *:80>
    ServerAdmin YourE-MailGoes@Here.Com
    ServerName localhost
    DocumentRoot "C:/wamp64/www"
    LogLevel warn
    ServerSignature Off
    ErrorLog d:/www/nZEDb/resources/logs/error.log
    <Directory "C:/wamp64/www">
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>

### This is your nZEDb Site
<VirtualHost *:80>
    ServerAdmin YourE-MailGoes@Here.Com
    ServerName nz.com
	ServerAlias www.nz.com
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

* Go to "http://pear.php.net/manual/en/installation.getting.php" and download "go-pear.phar", and save it to "C:\wamp64\bin\php\php5.6.25".  Open a command line, go to "C:\wamp64\bin\php\php5.6.25" and run "php go-pear.phar".  Then run "PEAR_ENV.reg".

* Edit "C:\xampp\php\php.ini", change `max_execution_time = 30` to `max_execution_time = 120` , `memory_limit = 128M` to `memory_limit = 1024M` , `date.timezone` to your local one listed here: http://php.net/manual/en/timezones.php example : `date.timezone=America/Chicago`, remove the ; in front of `extension=php_fileinfo.dll`, remove the ; in from of `extension=php_sockets.dll` and add `extension=php_imagick.dll`.

* Now make the same changes to "C:\wamp64\bin\apache\apache2.4.23\bin\php.ini" (believe it, you need to do it twice).  Also at the very bottom, add the following (this was added automatically in a previous step)

```
;***** Added by go-pear
include_path=".;C:\wamp64\bin\php\php5.6.25\pear"
;*****
```

* Download and extract "php_imagick-3.4.1-5.6-ts-vc11-x64.zip" from http://windows.php.net/downloads/pecl/releases/imagick/3.4.1/.  Move "php_imagick.dll" to "C:\wamp64\bin\php\php5.6.25\ext", and all of the "CORE_RL*" files to "C:\wamp64\bin\apache\apache2.4.23\bin".

* Download and extract "ImageMagick-6.9.3-7-vc11-x64.zip" from http://windows.php.net/downloads/pecl/deps/ to the name c:\ImageMagick.  Move the contents of c:\ImageMagick\bin to c:\ImageMagick, DO NOT REMOVE bin, it may repopulate the directory, which is fine, but you need the files in the root of c:\ImageMagick as well.  update your system variable PATH to include c:\ImageMagick as the first value.

* Reboot to make sure that the new variable and path updates take effect.  If everything worked as planned, from a command line you should be able to run "convert" and if you get a list of all the ImageMagick flags, you are set, if not, re-check your set-up, as you will have issues later on.

* Edit "C:\xampp\mysql\bin\my.ini" , add `local_infile = 1` and `group_concat_max_len = 8192` to the `[mysqld]` section and under [wampmysqld] change `key_buffer` to 256M (only the one under [wampmysqld]).

* Go to http://localhost/?phpinfo=1 and find on that page "imagick", as you should see it as a section header with the path, and related info below it.  If not, recheck your set-up, as this is required when you use composer to grab the code for nZEDb.

* Download Git for Windows from http://git-scm.com/download/win and install it.  
IMPORTANT: PICK THIS OPTION WHILE INSTALLING GIT OR THE INSTALL OF nZEDb WILL FAIL (you have been warned) : 
Checkout as-is, commit Unix-style line endings  

* After installation of git, go to a command line or run window by pressing Windows key + r, type `control sysdm.cpl` and run it, go to the Advanced tab, click Environment Variables, in System variables, scroll down to the Path variable, click edit, in Variable Value, scroll to the far right, add the path to the git cmd folder like this for example: `;C:\Program Files (x86)\Git\cmd`  

* Download gnuwin32 from http://sourceforge.net/projects/getgnuwin32/files/ , the current version is GetGnuWin32-0.6.3.exe.  Install it to “c:\”, and it will automatically create “c:\GetGnuWin32”.  Once the install completes, open a command prompt as administrator and browse to “c:\GetGnuWin32”.  From there run “download.bat”, and this will take some time as it grabs a few hundred files.  When that completes, run “install c:\gnuwin32”, this will put everything in it’s place.  In your environment variables Path, add “;C:\gnuwin32\bin” (like you did for git)

* Download the latest version of ansicon : http://adoxa.altervista.org/ansicon/ , extract it. Create a folder "C:\ansicon", copy the contents of x64 to  "C:\ansicon" , open a command prompt with admin rights, type `cd c:\ansicon` , press enter. Type `ansicon -i` , press enter. Add `;C:\ansicon` to your Environment Variables Path variable (as we did above for git). This will properly display text on the command line when running php scripts.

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

```
@echo off  
"C:\Program Files\Git\bin\git.exe" pull  
pause  
```

* Open your browser and visit "http://www.nz.com/install" (or whatever you have in your vhosts file), follow on screen setup prompts.  

* Download and install extras like http://www.rarlab.com/download.htm for password detection, http://ffmpeg.zeranoe.com/builds/ & http://mediainfo.sourceforge.net/en/Download/Windows for post processing.  

* After the install, you need to go in the admin, site edit section and add the magic file path (magic.dll which comes with gnuwin32, it's somewhere in c:\GetGnuWin32\gnuwin32) you need to put the whole location to the file, ie "C:/gnuwin32/bin/magic1.dll" YOU MUST DO THIS OR THE SCRIPTS WILL CRASH.

From there the work is just getting started but this will give you a working nZEDb site running under WAMP on Windows. How you fine tune your site is up to you.