nZEDb is changing rapidly. Before updating, make a backup!

1. Stop the running scripts.
2. From the nZEDb root directory
* git pull
* php cli/update_db.php true
* rm -f smarty/templates_c/*

**April 2016**: nZEDb is migrating to [composer](https://getcomposer.org/doc/00-intro.md) for php software installation. At the moment fresh dev installs should NOT use git to clone/pull nZEDb. Rather => [here.](https://github.com/nZEDb/nZEDb/blob/dev/docs/Installing.md)