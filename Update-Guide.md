nZEDb is changing rapidly. Before updating, make a backup!

1. Stop the running scripts.
2. From the nZEDb root directory
* git pull
* php cli/update_db.php true
* rm -f libs/smarty/templates_c/*

**April 2016**: nZEDb is migrating to [composer](https://getcomposer.org/doc/00-intro.md) for php software installation. After the initial update for the dev branch (to bring in v0.6.0-dev), you should NOT use git pull nZEDb for updates. Instead:

1. Stop the running scripts.
2. From the nZEDb root directory
* composer update
* php cli/update_db.php true
* rm -f app/libraries/smarty/templates_c/*