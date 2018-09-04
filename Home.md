Welcome to the hello-world wiki!
Name:
findmnt - find a filesystem 
Synopsis:
findmnt [options] 
findmnt [options] device|mountpoint 
findmnt [options] [--source] device [--target] mountpoint 
Description:

findmnt will list all mounted filesytems or search for a filesystem. The findmnt command is able to search in /etc/fstab, /etc/fstab.d, /etc/mtab or /proc/self/mountinfo. If device or mountpoint is not given, all filesystems are shown. 
The command prints all mounted filesystems in the tree-like format by default.

options:
-O, --options list 
Used to limit the set of printed filesystems. More than one option may be specified in a comma-separated list. The -t and -O options are cumulative in effect. It is different from -t in that each option is matched exactly; a leading no at the beginning of one option does not negate the rest. For more details see mount(8). 

-o, --output list 
Define output columns. Currently supported are SOURCE, TARGET, FSTYPE, OPTIONS, VFS-OPTIONS, FS-OPTIONS, LABEL and UUID. The TARGET column contains tree formatting if the --list or --raw options are not specified. 

-R, --submounts 
Print recursively all submounts for the selected filesystems. The restrictions defined by options -t, -O, -S, -T and --direction are not applied to submounts. All submounts are always printed in tree-like order. The option enables the tree-like output format by default. This option has no effect for --mtab or --fstab. 

 -P, --pairs
              Use key="value" output format.  All potentially unsafe
              characters are hex-escaped (\x<code>).

 -p, --poll[=list]
              Monitor changes in the /proc/self/mountinfo file.  Supported
              actions are: mount, umount, remount and move.  More than one
              action may be specified in a comma-separated list.  All
              actions are monitored by default.

              The time for which --poll will block can be restricted with
              the --timeout or --first-only options.

              The standard columns always use the new version of the
              information from the mountinfo file, except the umount action
              which is based on the original information cached by
              findmnt(8).  The poll mode allows to use extra columns:

              ACTION mount, umount, move or remount action name; this column
                     is enabled by default

              OLD-TARGET
                     available for umount and move actions

              OLD-OPTIONS
                     available for umount and remount actions

![1](https://github.com/kirankumarhiremath/hello-world/blob/master/Capture.PNG)

![2](https://github.com/kirankumarhiremath/hello-world/blob/master/Capture1.PNG)

![3](https://github.com/kirankumarhiremath/hello-world/blob/master/Capture2.PNG)

![4](https://github.com/kirankumarhiremath/hello-world/blob/master/capture3.png)