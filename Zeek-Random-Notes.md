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
### help
Show all available commands.

```
[ZeekControl] > help

ZeekControl Version 2.0.0

  capstats [<nodes>] [<secs>]      - Report interface statistics with capstats
  check [<nodes>]                  - Check configuration before installing it
  cleanup [--all] [<nodes>]        - Delete working dirs (flush state) on nodes
  config                           - Print zeekctl configuration
  cron [--no-watch]                - Perform jobs intended to run from cron
  cron enable|disable|?            - Enable/disable "cron" jobs
  deploy                           - Check, install, and restart
  df [<nodes>]                     - Print nodes' current disk usage
  diag [<nodes>]                   - Output diagnostics for nodes
  exec <shell cmd>                 - Execute shell command on all hosts
  exit                             - Exit shell
  install                          - Update zeekctl installation/configuration
  netstats [<nodes>]               - Print nodes' current packet counters
  nodes                            - Print node configuration
  peerstatus [<nodes>]             - Print status of nodes' remote connections
  print <id> [<nodes>]             - Print values of script variable at nodes
  process <trace> [<op>] [-- <sc>] - Run Zeek with options and scripts on trace
  quit                             - Exit shell
  restart [--clean] [<nodes>]      - Stop and then restart processing
  scripts [-c] [<nodes>]           - List the Zeek scripts the nodes will load
  start [<nodes>]                  - Start processing
  status [<nodes>]                 - Summarize node status
  stop [<nodes>]                   - Stop processing
  top [<nodes>]                    - Show Zeek processes ala top

Commands provided by plugins:

  ps.bro [<nodes>]                 - Show Zeek processes on nodes' systems (deprecated)
  ps.zeek [<nodes>]                - Show Zeek processes on nodes' systems
```
### status

What zeek processes are running.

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

## [Logs](https://docs.zeek.org/en/current/script-reference/log-files.html)

Logs are maintained in the `/bspool/logger` directory.

`cd /bspool/logger`

```
pi@firewalla:/bspool/logger$ ls -la
total 332
drwxr-xr-x 2 root root    780 Aug 29 17:36 .
drwxrwxrwt 9 root root    220 Aug 29 17:35 ..
-rw-r--r-- 1 root root    112 Aug 29 14:35 .cmdline
-rw-r--r-- 1 root root 183537 Aug 29 17:36 conn.log
-rw-r--r-- 1 root root   8273 Aug 29 17:36 dns.log
-rw-r--r-- 1 root root    335 Aug 29 14:35 .env_vars
-rw-r--r-- 1 root root   4518 Aug 29 17:36 files.log
-rw-r--r-- 1 root root   3634 Aug 29 17:36 http.log
-rw-r--r-- 1 root root      6 Aug 29 14:35 .pid
-rw-r--r-- 1 root root     18 Aug 29 17:24 .rotated.broker
-rw-r--r-- 1 root root     18 Aug 29 14:36 .rotated.cluster
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.conn
-rw-r--r-- 1 root root     18 Aug 29 17:15 .rotated.dhcp
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.dns
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.files
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.http
-rw-r--r-- 1 root root     18 Aug 29 16:45 .rotated.known_certs
-rw-r--r-- 1 root root     18 Aug 29 16:45 .rotated.known_hosts
-rw-r--r-- 1 root root     18 Aug 29 16:48 .rotated.known_services
-rw-r--r-- 1 root root     18 Aug 29 14:36 .rotated.loaded_scripts
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.notice
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.ntp
-rw-r--r-- 1 root root     18 Aug 29 14:36 .rotated.packet_filter
-rw-r--r-- 1 root root     18 Aug 29 15:33 .rotated.pe
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.sip
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.snmp
-rw-r--r-- 1 root root     18 Aug 29 16:54 .rotated.software
-rw-r--r-- 1 root root     18 Aug 29 17:12 .rotated.ssh
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.ssl
-rw-r--r-- 1 root root     18 Aug 29 16:30 .rotated.traceroute
-rw-r--r-- 1 root root     18 Aug 29 14:39 .rotated.tunnel
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.weird
-rw-r--r-- 1 root root     18 Aug 29 17:36 .rotated.x509
-rw-r--r-- 1 root root    991 Aug 29 17:36 sip.log
-rw-r--r-- 1 root root    561 Aug 29 17:36 ssl.log
-rw-r--r-- 1 root root     58 Aug 29 14:35 .startup
-rwx------ 1 root root     18 Aug 29 14:35 .status
-rw-r--r-- 1 root root      0 Aug 29 14:35 stderr.log
-rw-r--r-- 1 root root    182 Aug 29 14:35 stdout.log
```

```
**Log File			Description					Field Descriptions**
conn.log			TCP/UDP/ICMP connections			[Conn::Info](https://docs.zeek.org/en/current/scripts/base/protocols/conn/main.zeek.html#type-Conn::Info)
dce_rpc.log			Distributed Computing Environment/RPC		DCE_RPC::Info
dhcp.log			DHCP leases					DHCP::Info
dnp3.log			DNP3 requests and replies			DNP3::Info
dns.log				DNS activity					DNS::Info
ftp.log				FTP activity					FTP::Info
http.log			HTTP requests and replies			HTTP::Info
irc.log				IRC commands and responses			IRC::Info
kerberos.log			Kerberos					KRB::Info
modbus.log			Modbus commands and responses			Modbus::Info
modbus_register_change.log	Tracks changes to Modbus holding registers	Modbus::MemmapInfo
mysql.log			MySQL						MySQL::Info
ntlm.log			NT LAN Manager (NTLM)				NTLM::Info
ntp.log				Network Time Protocol				NTP::Info
radius.log			RADIUS authentication attempts			RADIUS::Info
rdp.log				RDP						RDP::Info
rfb.log				Remote Framebuffer (RFB)			RFB::Info
sip.log				SIP						SIP::Info
smb_cmd.log			SMB commands					SMB::CmdInfo
smb_files.log			SMB files					SMB::FileInfo
smb_mapping.log			SMB trees					SMB::TreeInfo
smtp.log			SMTP transactions				SMTP::Info
snmp.log			SNMP messages					SNMP::Info
socks.log			SOCKS proxy requests				SOCKS::Info
ssh.log				SSH connections					SSH::Info
ssl.log				SSL/TLS handshake info				SSL::Info
syslog.log			Syslog messages					Syslog::Info
tunnel.log			Tunneling protocol events			Tunnel::Info
```

