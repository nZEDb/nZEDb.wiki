Although windows is not offically supported, you can run it under the XAMMP stack. However you will not be able to utilize the tmux scripts.  

* Download XAMPP from https://www.apachefriends.org/download.html and install to "C:\xampp\"  

* Edit "C:\xampp\apache\conf\httpd.conf" and change DocumentRoot "/xampp/htdocs/" to DocumentRoot "/xampp/htdocs/nZEDb/www/" and change `<Directory "C:/xampp/htdocs">` to `<Directory "C:/xampp/htdocs/nZEDb/www">`   

* Edit "C:\xampp\php\php.ini" , change `max_execution_time = 30` to `max_execution_time = 120` , `memory_limit = 128M` to `memory_limit = 1024M` , `date.timezone` to your local one listed here: http://php.net/manual/en/timezones.php example : `date.timezone=America/New_York` , remove the ; in front of `extension=php_fileinfo.dll`, remove the ; in from of `extension=php_sockets.dll`

* Open "C:\xampp\passwords.txt" and review default XAMPP passwords.  

* Edit "C:\xampp\mysql\bin\my.ini" , add `local_infile = 1` to the `[mysqld]` section, change `max_allowed_packet` to 16M , change `key_buffer` to 256M , add `group_concat_max_len = 8192` to the `[mysqld]` section.  

* Run XAMPP Control Panel and start Apache and MySQL.  

* Download Git for Windows from http://git-scm.com/download/win and install it.  
IMPORTANT: PICK THIS OPTION WHILE INSTALLING GIT OR THE INSTALL OF nZEDb WILL FAIL (you have been warned) : 
Checkout as-is, commit Unix-style line endings  

* After installation of git, go to a command line or run window by pressing Windows key + r, type `control sysdm.cpl` and run it, go to the Advanced tab, click Environment Variables, in System variables, scroll down to the Path variable, click edit, in Variable Value, scroll to the far right, add the path to the git cmd folder like this for example: `;C:\Program Files (x86)\Git\cmd`  

* Download gnuwin32 from http://sourceforge.net/projects/getgnuwin32/files/ , the current version is GetGnuWin32-0.6.3.exe.  Install it to “c:\”, and it will automatically create “c:\GetGnuWin32”.  Once the install completes, open a command prompt as administrator and browse to “c:\GetGnuWin32”.  From there run “download.bat”, and this will take some time as it grabs a few hundred files.  When that completes, run “install c:\gnuwin32”, this will put everything in it’s place.  In your environment variables Path, add “;C:\gnuwin32\bin” (like you did for git)

* Download the latest version of ansicon : http://adoxa.altervista.org/ansicon/ , extract it. Create a folder "C:\ansicon" , copy the contents of x64 or x86 depending on your Windows version (64 bits or 32 bits), to  "C:\ansicon" , open a command prompt with admin rights, type `cd c:\ansicon` , press enter. Type ` ansicon -i` , press enter. Add `;C:\ansicon` to your Environment Variables Path variable (as we did above for git). This will properly display text on the command line when running php scripts.

* Download the latest version of composer : https://getcomposer.org/doc/00-intro.md#using-the-installer, and install it, you will need to do more with this in a later step.

* You should now reboot your server to allow windows to recognize your Environment Variable changes.  

* You will need to install the "Imagick" extension, to do so, 
   1) Download and install Imagick, using the defaults
> http://www.imagemagick.org/script/binary-releases.php#windows
   2) Find the  (c:\xampp\php\ext)
> https://pecl.php.net/package/imagick/3.4.3RC1/windows
   3) Edit php.ini file and add new extension (c:\xampp\php\php.ini)
> extension=php_imagick.dll
   4) Save ini file and restart Apache (if necessary, restart Windows)
   5) Start Apache and
   6) Run the following
> php -m | grep imagick
   7) Assuming it comes back without errors, you should be set

* Type `which git` , if you get the file location of git.exe, then you can continue, if not, you messed up either installing git or gnuwin32 or setting the PATH variable and you have to redo the above steps.

* Now you will install nZEDb with Composer using 1 of the 2 options.  First, make sure you are in “C:\xampp\htdocs” and that no 

Either:  
  1) If you will not be working on the code (most people), run this command:  
```
	composer create-project --no-dev --keep-vcs --prefer-source nzedb/nzedb nZEDb  
```
This will install the latest _stable_ branch of the project.  
or:  
  2) Run:
```
	composer create-project --stability dev --keep-vcs --prefer-source nzedb/nzedb nZEDb
```
This installs the **_development_** branch at the latest commit.

* Create a file here: "C:\xampp\htdocs\nZEDb\nzedb-update.bat" , Add the text below, change the path to git based on where you installed it. Run this file in the future to update to the latest git version of nZEDb.  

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

* Open your browser and visit http://localhost/, follow on screen setup prompts.  

* Download and install extras like http://www.rarlab.com/download.htm for password detection, http://ffmpeg.zeranoe.com/builds/ & http://mediainfo.sourceforge.net/en/Download/Windows for post processing.  

* After the install, you need to go in the admin, site edit section and add the magic file path (magic.dll which comes with gnuwin32, it's somewhere in c:\GetGnuWin32\gnuwin32) you need to put the whole location to the file, ie c:\example\magic.dll YOU MUST DO THIS OR THE SCRIPTS WILL CRASH.

* To get covers working, you need to add an alias in apache to where you set the covers during the installation, by default it would be c:\xampp\htdocs\nZEDb\resources\covers\ you can read a guide here http://willi.am/blog/2011/02/24/creating-xampp-alias-directories/ to find out how to add an alias for xampp.

From there the work is just getting started but this will give you a working nZEDb site running under XAMPP on Windows. How you fine tune your site is up to you.