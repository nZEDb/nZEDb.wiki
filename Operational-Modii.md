There are six different ways to run the nZEDb engine.

1. Screen Sequential
2. Screen Threaded
3. tmux Sequential Disabled
4. tmux Basic Sequential
5. tmux Complete Sequential
6. tmux Simple Expanded (aka Wally mode)


***

### Screen Sequential

This mode is well suited to smaller systems (e.g. ARM based) or installations that will index up to five groups.

```
cd misc/update/nix/screen/sequential/ && screen sh simple.sh
```

There is also a more advanced screen sequential script provided by wally73, simple-expanded.sh

```
cd misc/update/nix/screen/sequential/ && screen sh simple-expanded.sh
```

### Screen Threaded

```
cd misc/update/nix/screen/threaded/ && screen sh start.sh
```
Then from another terminal - attach to the update releases script

```
screen -r
```

This mode is similar to above, however it sequentially invokes the various scripts with multi-processing enabled. The number of threads used for each function is set in Site-Edit (at the bottom). 


***

### tmux General

nZEDb supplies a tmux.conf definition that is compatible with screen, namely use of CNTL-a instead on CNTL-b. Should you want another setup, this file will need to be changed.

**NOTE**: nZEDb currently does not function with tmux version v2.1 and v2.2. Use v2.0 and lower or 2.3 and higher. 

### tmux Modii

The desired tmux mode is set via the web interface Site-Edit -> Tmux-Settings. Beginners should stay with the installation defaults. Start the selected nZEDb tmux mode with:

```
cd misc/update/nix/tmux/ && php start.php
```

**tmux Sequential Disabled**

This is the fully parallel way to run nZEDb. Well suited for larger installations running on multi-core, large RAM servers.

**tmux Basic Sequential**

Basic Sequential runs update_binaries, backfill and update releases_sequentially.

**tmux Complete Sequential**

To use this mode, you first need to copy this file to user_threaded.sh

```
cp misc/update/nix/screen/sequential/threaded.sh misc/update/nix/screen/sequential/user_threaded.sh
```

The script threaded.sh works "as-is", changing it may lead to breaking it. This mode allows complete customisation of how/when individual nZEDb functions are called and is suitable for advanced users. user_threaded.sh will not be overwritten during nZEDb software updates.

**tmux Simple Expanded aka Wally Mode**

This mode is a variant of Complete Sequential ideally suited for those advanced screen users wishing to try out tmux. Firstly set tmux to Complete Sequential and copy the simple-expanded.sh to user_threaded.sh.

```
cp misc/update/nix/screen/sequential/simple-expanded.sh misc/update/nix/screen/sequential/user_threaded.sh
```
Ex-screen uses should note that in this tmux mode, it will run the IRCScraper in a seperate window.

Note: This tmux mode has had very little testing!