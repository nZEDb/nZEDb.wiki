  .. sectnum::

  **Apparmor [Mandatory]**

        Apparmor restricts certain programs. For nZEDb, it stops us from using the MySQL LOAD DATA commands.  You can read more on Apparmor_.

        .. _Apparmor: http://en.wikipedia.org/wiki/AppArmor

        You have two options:

          1. Disabling Apparmor

              .. code:: bash

                sudo apt-get purge apparmor

                sudo update-rc.d apparmor disable


          2. Making Apparmor ignore MySQL

              .. code:: bash

                sudo apt-get install apparmor-utils

                sudo aa-complain /usr/sbin/mysqld

            If this does not work, try this AppArmor tutorial_.

            .. _tutorial: http://www.cyberciti.biz/faq/ubuntu-linux-howto-disable-apparmor-commands/


      .. sectnum::

        **You MUST reboot your server after doing this!**

        .. code:: bash

          sudo reboot
