New nZEDb users should install the stable 0.x branch. The development branch is for experienced users who intend to contribute source updates. 

**Official Install Documentation: http://nzedb.readthedocs.io/**

Our 'official' installation guide is currently written for Ubuntu 16.04 server (linked above) and is very strongly recommended for new users without decent experience on other platforms. If you choose to follow one of the other guides below for a specific OS, please realise we are unable to provide support, as they are provided by other users like yourself.

## Install Guides

* [General install guide](https://github.com/nZEDb/nZEDb/wiki/install-guide:--General) 
* [Arch](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-Arch-Linux) 
* [CentOS](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-CentOS)
* [Fedora](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-Fedora)
* [OS X](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-OS-X)
* [Ubuntu 12.04+](https://github.com/nZEDb/nZEDb_Misc/blob/master/Guides/Installation/Ubuntu/Guide.md)
* [Ubuntu 14.04](https://raw.githubusercontent.com/nZEDb/nZEDb/0.x/docs/Ubuntu-14.04.2-Install.md)  
* [Windows](https://github.com/nZEDb/nZEDb/wiki/install-Guide:-Windows)
* [Windows with IIS and FastCGI](https://github.com/nZEDb/nZEDb/wiki/Windows-IIS-with-FastCGI)
* [FreeNAS/FreeBSD](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-FreeNAS-(FreeBSD))

***

**June 2016**: nZEDb has migrated to [composer](https://github.com/nZEDb/nZEDb/wiki/Installing-Composer) for php software installation. Some of the guides above are now outdated. In general instead of "git clone", use "composer install" to download nZEDb and dependencies.

***

The default API keys are over-used. Request new keys for your installation. Important for basic functionality are the TMDB, trakt and fanart.tv keys.

***

Note: Do not download and use the zip files automatically produced by github, that's not supported. By using git/composer to install, you'll be able to manage updates (rollbacks etc) far easier.