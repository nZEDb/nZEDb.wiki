.. _Composer: https://github.com/nZEDb/nZEDb/wiki/Installing-Composer

.. sectnum::

**Install Composer**

Now it is time to install Composer_.  We **strongly** recommend the global method, as we do not provide the composer.phar file in our repo.

.. note:: Commands below assume you followed the getComposer site's instructions and renamed composer.phar to composer.

Do **one** of the following:

  If you will **not** be working on the code (most people), run this command:

 .. code:: bash

  composer create-project --no-dev --keep-vcs --prefer-source nzedb/nzedb nZEDb

 This will install the latest **stable** branch of the project.

**or**

 If you **will** be working on the code, run this:

 .. code:: bash

  composer create-project --stability dev --keep-vcs --prefer-source nzedb/nzedb nZEDb

 This installs the **development** branch at the latest commit.
