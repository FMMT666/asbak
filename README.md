asbak
=====

Mini TAR-PigZ backup program for your Linux home dir, running in the TTY.

Two panels, a task queue and a live view of what *tar* is doing.  
Works via SSH too. *tmux* is your friend.

    ┌─ ~ ──────────────────── MB ─┐┌─ Tasks (3) ──────────────────────────────────┐
    │ ..                          ││Target: /media/BACKUP/BAK_2026_12_07 free 298G│
    │ .cache/               44983 ││Prefix: LolSys_            → LolSys_<name>.tgz│
    │ .config/                 <1 ││──────────────────────────────────────────────│
    │*Documents/              616 ││ 1 ✔ LolSys_INSTALL.tgz  ← ~/INSTALL 1.3G→780M│
    │ INSTALL/               1304 ││ 2 ▶ LolSys_dotcache.tgz  ← ~/.cache     43.9G│
    │ .local/               97499 ││ 3 · LolSys_dotlocal.tgz  ← ~/.local     95.2G│
    └──────────────── Σ 144402 MB ┘└──────────────────────────────────────────────┘
    ┌─ Live ──────────────────────────────────────────────────────────────────────┐
    │.cache/some/file                                                             │
    │.cache/some/other/file                                                       │
    └─────────────────────────────────────────────────────────────────────────────┘

ASCII all the things; also available in Color DeLuxe [tm].


Reviews:

> The only drawback is that tar is actually still a thing. -- source known


Now with sync delay for very large files \o/  
Timer might be a bit inaccurate though ...

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │[sync]  ██████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  14.8%   │
    │Writing to disk, do NOT unplug! 22.8G left (all disks)  5:58                 │
    └─────────────────────────────────────────────────────────────────────────────┘




---
## Why

Because typing

    tar -I pigz -cvf BakDingens_home_dotcache.tgz .cache

over and over again is no fun.


---
## Requirements

  - Linux
  - Python 3.9+
  - pigz

No additional Python libraries required.  

> Do _not_ use this on macOS.

  a) We already have TimeMachine.  
  b) The command used in here, "tar -I pigz ..." will trigger sth completely different!

  
---
## Usage

Make it executable, copy it to wherever your PATH points to and start it:

    chmod +x asbak
    cp asbak ~/bin
    asbak

Mark some directories with SPACE, press "a" to add them as tasks and "F5" or "s" to start.  
The tasks are then processed from top to bottom. New ones can be added at any time.  
In case you get lost, there's now a help window available via "h" or "?".

### Package List Creator

New in 1.4., an option to create lists (plain text files) of installed packages via a script.  
With 'p', a script ```asbak_paklists.sh``` will be created in the target dir path.  
By default, everything is commented out. Review, change and execute if necessary.  

This option is only meant as a helping function, to restore your system faster.  
It is not meant to be an auto-restore function.

So far, it has

  - apt
  - dpkg
  - pacman
  - rpm
  - apk
  - xbps
  - snap
  - flatpak
  - pip
  - npm
  - cargo
  - gem
  - conda

and custom installation paths (names of files only)

  - /usr/local
  - /opt

Notice: On some systems, like Debian or Ubuntu, the recommended way to install PyPI packages
is apt and not pip.  
The script, by default, has several options to liste the pip files.

> Python packages might appear more than one time, in the pip list as well as in the apt list.


## Hotkeys

### Everywhere

    Tab             : switch panel
    s, F5           : start
    x               : abort the running task and stop the queue
    ?, h            : help
    q, F10          : quit

### Left Panel, Files

    Enter, Right    : enter directory
    Left, Backspace : one directory up
    Space, Ins      : mark
    a               : add one task per marked entry
    A               : add all marked entries as a single task (one archive); shift+a
    z               : use the current directory as target
    R               : recalculate sizes; shift+r
    .               : show or hide hidden files
    ~               : go home

### Right Panel, Tasks

    Enter           : select target directory; edit prefix or task name
    e               : edit as text; target and prefix may contain %Y, %m, %d, %HOST, ...
    d, Del          : delete task
    J, K            : move task up or down; shift+j/k
    r               : redo task
    C               : clean up; remove all finished tasks; shift+c
    p               : write the package list script "asbak_paklists.sh" into the target

### Restore

Not built-in, you will need to do this manually:

    tar -I pigz -xvf MySupercomputer_Documents.tgz -C <TARGET_DIR>


---
## Notes

  - The settings are stored in "~/.config/asbak.json".  
    If there are none yet, the current directory is used as target for the backup.
    Also, the prefix, by default, the name of your machine, will be stored.

    Example for a disk that was mounted via udisksctl, when you start asbak inside ```/run/media/YourName/BACKUP```:

         {
           "target": "/run/media/YourName/BACKUP/BAK_%Y_%m_%d_%HOST",
           "prefix": "%HOST_",
           "ext": ".tgz",
           "compressor": "pigz",
           "start_dir": "~",
           "show_hidden": true,
           "date_subdir": true
         }
    
  - The target stored in the config always wins, no matter where asbak was started.  
    If that one isn't available, e.g. because the disk is not mounted, the current directory
    is used instead, but only until you quit. The config remains unchanged.  
    Selecting another target, either with "z", "e" or via the selector, overwrites the stored one.

  - While running, archives are named ".part". They're only renamed if tar succeeded,
    so a failed backup won't kill an already existing one.

  - Symlinks are stored as links, sockets are skipped.
  
  - The progress bar advances per file. It's not stuck, your file is just huge. #sorrynotsorry

  - After testing this on my brand new Ryzen Max+ 495 with 192GB RAM, it turned out that Linux
    was using about 30GB of RAM as a buffer. Ugh. So while asbak already reported the backup
    as done, the kernel was still flushing the buffer in the background for 10+ minutes. Ugh 2.
    The pigz'd tar archives were not damaged by tar itself, but they were incomplete
    if the device was unplugged too early. Good ugh 3. That's why a "sync" delay (hopefully
    working on all machines) was built in. Do not unplug the backup device until asbak has
    finished waiting for the buffered data to be written to disk.


> Lost SSH connections will stop the queue. Better start it in tmux:

    tmux new -s bak asbak


---
## NEWS

### CHANGES 2026/12/25
    - version 1.4
    - added an option to create a script to list installed packages
    - removed $HOME/.local/bin and brew from the list

### CHANGES 2026/12/23
    - version 1.3
    - target und prefix now also support a %HOST variable (short hostname, w/o subnets, etc.)
	- dirs are now BAK_YYYY_MM_DD_%HOST by default (fully editable)
	- prefix supports the same variables as the target; default is now %HOST_ (fully editable too)

### CHANGES 2026/12/21
    - forgot to increase version to 1.2
	- added a sync delay and warning to not unplug the device written to

### CHANGES 2026/12/10
    - version 1.1
	- added a help window bc who reads docs anyway
	- minor status line changes

### CHANGES 2026/12/XX
    - initial version 1.0
    - added directory sizes
    - added target directory selector
    - translated everything to English


---
## TODO
    - exclude files or directories (maybe)
    - verify archives
    - ASCII fallback for terminals without UTF-8; might be a real issue (not having this)
    - jump to directories by their first letter


---
## NOPE
    - password protection
      not realisticly possible with tar or pigz; use VeraCrypt containers


---
Have fun  
FMMT666(ASkr)

