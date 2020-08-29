## Notes as Zeek Information is Identified
### Zeek Folder
`cd /usr/local/zeek/bin`

Some of the folders are [symbolic links](http://manpages.ubuntu.com/manpages/focal/man1/ln.1.html).
```
pi@firewalla:/usr/local/zeek/bin$ ls -l
total 251756
-rwxr-xr-x 1 root root    454008 Mar 12 05:10 bifcl
-rwxr-xr-x 1 root root   5557496 Mar 12 05:10 binpac
lrwxrwxrwx 1 root root        32 Mar 12 06:10 bro -> /usr/local/zeek/bin/zeek-wrapper
lrwxrwxrwx 1 root root        32 Mar 12 06:10 bro-config -> /usr/local/zeek/bin/zeek-wrapper
lrwxrwxrwx 1 root root        32 Mar 12 06:10 broctl -> /usr/local/zeek/bin/zeek-wrapper
lrwxrwxrwx 1 root root        32 Mar 12 06:10 bro-cut -> /usr/local/zeek/bin/zeek-wrapper
-rwxr-xr-x 1 root root     64632 Mar 12 06:01 capstats
-rwxr-xr-x 1 root root   1109168 Mar 12 05:11 paraglob-test
-rwxr-xr-x 1 root root     39050 Mar 12 05:10 trace-summary
-rwxr-xr-x 1 root root 250486648 Mar 12 06:01 zeek
-rwxr-xr-x 1 root root      2005 Mar 12 05:10 zeek-config
-rwxr-xr-x 1 root root     28532 Mar 12 05:10 zeekctl
-rwxr-xr-x 1 root root     38712 Mar 12 06:01 zeek-cut
-rwxr-xr-x 1 root root       826 Mar 12 05:10 zeek-wrapper
```

## Commands
### zeekctl
`sudo ./zeekctl                              `# Start Zeek and bring up a command prompt

```
pi@firewalla:/usr/local/zeek/bin$ sudo ./zeekctl

Welcome to ZeekControl 2.0.0

Type "help" for help.

[ZeekControl] >
```

### status

What zeek components are running.

```
[ZeekControl] > status
Getting process status ...
Getting peer status ...
Name         Type    Host             Status    Pid    Peers  Started
logger       logger  localhost        running   12695  5      29 Aug 14:35:44
manager      manager localhost        running   12910  5      29 Aug 14:35:47
proxy-1      proxy   localhost        running   13158  5      29 Aug 14:35:50
worker-1     worker  localhost        running   13498  4      29 Aug 14:35:54
worker-2     worker  localhost        running   13500  4      29 Aug 14:35:54
[ZeekControl] >
```