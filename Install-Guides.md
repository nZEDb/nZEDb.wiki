New nZEDb users should install the stable 0.x branch. The development branch is for experienced users who intend to contribute source updates. 

If you're relatively new to Linux, Ubuntu 14.04 server is recommended.

## Install Guides

* [General install guide](https://github.com/nZEDb/nZEDb/wiki/install-guide:--General) 
* [Arch](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-Arch-Linux) 
* [CentOS](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-CentOS)
* [Fedora](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-Fedora)
* [OS X](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-OS-X)
* [Ubuntu](https://github.com/nZEDb/nZEDb_Misc/blob/master/Guides/Installation/Ubuntu/Guide.md)
* [Windows](https://github.com/nZEDb/nZEDb/wiki/install-Guide:-Windows)
* [Windows with IIS and FastCGI](https://github.com/nZEDb/nZEDb/wiki/Windows-IIS-with-FastCGI)
* [FreeNAS/FreeBSD](https://github.com/nZEDb/nZEDb/wiki/Install-Guide:-FreeNAS-(FreeBSD))

***

**April 2016**: nZEDb is migrating to [composer](https://getcomposer.org/doc/00-intro.md) for php software installation. If you wish to install a STABLE release (0.x) follow the guides above. 

Those wishing to install the DEVELOPMENT branch, do not use git to clone/pull nZEDb. Rather [read here](https://github.com/nZEDb/nZEDb/blob/dev/docs/Installing.md)

***

**API Keys**

The default API keys are over-used. Request new keys for your installation. Important for basic functionality are the TMDB, trakt and fanart.tv keys.


***

In general do not download and use the zip files automatically produced by github, that's not supported. By using git/composer to install, you'll be able to manage updates (rollbacks etc) far easier.