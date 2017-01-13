**Before updating read the ReleaseNotes file in nZED's root directory.**

It's advisable to do a backup of the filesystem and database.

***

1. Stop the running scripts.
2. Open a command prompt and browse to the nZEDb root directory and run
3. ``` composer update nzedb --prefer-source ```

**You will be prompted to generate a personal access token (see below), follow the instructions, and go to the URL provided in from your command prompt.**

```
d:\www\nZEDb>composer update nzedb --prefer-source
Package "nzedb" listed for update is not installed. Ignoring.
Loading composer repositories with package information

Could not fetch https://api.github.com/repos/nZEDb/Git.php, please create a GitHub OAuth token to go over the API rate limit
Head to https://github.com/settings/tokens/new?scopes=repo&description=Composer+on+MyComputerName+2017-01-12+2030
to retrieve a token. It will be stored in "C:/Users/MyUser/AppData/Roaming/Composer/auth.json" for future use by Composer.
Token (hidden):
```

**The defaults are all you need (Repo with the sub repo options checked) and click generate token.  Copy the generated token and paste it into the command line, hit enter.  Also make a note of this token somewhere else, as once you close that page, it is gone.  Once you hit enter with the token in place you should see the upgrade take place.**

```
Token stored successfully.
Updating dependencies (including require-dev)
  - Updating phpmailer/phpmailer (v5.2.16 => v5.2.21)
    Checking out 1d51856b76c06fc687fcd9180efa7a0bed0d761e

Writing lock file
Generating autoload files
```

**Going forward you will only need to run ``` composer update nzedb --prefer-source ``` to upgrade, the token has been stored for future use.***

***
If you've not made local changes and see: <br>
_error: Your local changes to the following files would be overwritten by merge: Aborting_

You may need to set the desired branch.   e.g. for the stable branch 0.x

```
git reset --hard origin/0.x
```
<hr>