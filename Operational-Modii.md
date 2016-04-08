There are five different ways to run the nZEDb engine.

1. Screen Sequential
2. Screen Threaded
3. tmux Sequential Disabled
4. tmux Basic Sequential
5. tmux Complete Sequential

**Screen Sequential**

This mode is well suited to smaller systems (e.g. ARM based) or installation that will index up to five groups.

* misc/update/nix/screen/sequential/simple.sh

**Screen Threaded**

* misc/update/nix/screen/sequential/threaded.sh

This mode is similar to above, however 

The tmux modii are set via the web interface Site-Edit -> Tmux-Settings. They can be called using

* cd misc/update/nix/tmux/ && php start.php

**tmux Sequential Disabled**

This is the fully parallel way to run nZEDb. well suited for larger installation tunning on multi-core, large RAM servers.

**tmux Basic Sequential**

Basic Sequential runs update_binaries, backfill and update releases_sequentially.

**tmux Complete Sequential**

The use this mode, you first need to copy this file to user_threaded.sh

* misc/update/nix/screen/sequential/threaded.sh

It is the same script that is used for screen threaded. This mode allow complete customisation of the individual processes called, suitable for advanced users.