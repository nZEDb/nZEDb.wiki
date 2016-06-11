nZEDb is changing rapidly. Before updating, make a backup!

Before every update read the ReleaseNotes file in nZED's root directory.

**May 2016** nZEDb has migrated to [composer](https://getcomposer.org/doc/00-intro.md) for php software installation. After updating to the v0.6.0 (or higher) release, you should NOT use git pull nZEDb for updates. Instead:

1. Stop the running scripts.
2. From the nZEDb root directory
```
 ./zed update nzedb
```

If you've not made any local changes and see the error message 

```
error: Your local changes to the following files would be overwritten by merge: Aborting
```

You may need to reset to the desired branch. E.g. for 0.x

```
git reset --hard origin/0.x
```

<br><br>
Update procedure for older installations before v.0.6.0:

1. Stop the running scripts.
2. From the nZEDb root directory
* git pull
* php cli/update_db.php true
* rm -f resources/smarty/templates_c/*
