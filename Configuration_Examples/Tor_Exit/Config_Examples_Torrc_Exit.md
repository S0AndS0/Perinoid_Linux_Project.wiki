These configurations should be sutable for most Tor client nodes.

```
## If externall IPv4 is known
DirPort ${_external_ipv4}:${_tor_dir_port:-9030}
## Otherwise un-comment the following to make Tor service guess
#DirPort ${_tor_dir_port:-9030}
Address ${_nat_ipv4}
OutboundBindAddress ${_nat_ipv4}
## If NAT IPv4 is used or known
ORPort ${_nat_ipv4}:${_tor_or_port:-9001}
## Otherwise un-comment the following to make Tor service guess
#ORPort ${_tor_or_port:-9001}
DataDirectory /var/lib/tor/tor${_tor_exit_nickname}
PidFile /var/run/tor/tor${_tor_exit_nickname}
Log notic file /var/log/tor/notices${_tor_exit_nickname}.log
RelayBadwidthRate 30 MBytes
RelayBandwidthBurst 100 MBytes
ExcluedSingleHopRelays 1
## Identify/contact info
Nickname ${_tor_exit_nickname}
#MyFamily %MYFAMILY
#ContactInfo https://some_url.some_domain/donate.html <support .AT. some_url .DOT. some_domain
DirFrontPage ${_tor_web_dir}/tor-exit-notice.html
CellStatistics 1
DirReqStatistics 1
ExitPortStatistics 1
ExtraInfoStatistics 1
HiddenServiceStatistics 1
SocksPort 0
SocksPolicy reject *
RunAsDaemon 1
## IPv4 exit policies
ExitPolicy accept *:22		# SSH
ExitPolicy accept *:43		# WHOIS
ExitPolicy accept *:53		# DNS
ExitPolicy accept *:389		# LDAP
ExitPolicy accept *:443		# HTTPS
ExitPolicy accept *:464		# kpasswd
ExitPolicy accept *:531		# IRC/AIM
ExitPolicy accept *:543-544	# Kerberos
ExitPolicy accept *:554		# RTSP
ExitPolicy accept *:563		# NNTP over SSL
ExitPolicy accept *:636		# LDAP over SSL
ExitPolicy accept *:706		# SILC
ExitPolicy accept *:749		# kerberos
ExitPolicy accept *:873		# rsync
ExitPolicy accept *:902-904	# Vmware
ExitPolicy accept *:981		# Remote HTTPS management for firewall
ExitPolicy accept *:989-995	# FTP over SSL, Network Administration System, telnets, IMAP over SSL, ircs, POP3 over SSL
ExitPolicy accept *:1194		# OpenVPN
ExitPolicy accept *:1220		# QT Server Admin
ExitPolicy accept *:1293		# PKT-KRB-IPSec
ExitPolicy accept *:1500		# VLSI Liscense Manager
ExitPolicy accept *:1533		# Sametime
ExitPolicy accept *:1677		# GroupWise
ExitPolicy accept *:1723		# PPTP
ExitPolicy accept *:1755		# RTSP
ExitPolicy accept *:1863		# MSNP
ExitPolicy accept *:4244		# whatsapp
ExitPolicy accept *:5222-5223	# XMPP/Google Talk/Jabber/Apple iChat
ExitPolicy accept *:5228-5230	# Google Cloud Messaging/Whatsapp/threema
ExitPolicy accept *:6679		# IRC SSL
ExitPolicy accept *:8332-8333	# BitCoin
ExitPolicy accept *:8443		# PCsync HTTPS
ExitPolicy accept *:10000		# Network Data Management Protocol
ExitPolicy accept *:11371		# OpenPGP hkp (http keyserver protocol)
ExitPolicy accept *:19294		# Google Voice TCP
ExitPolicy accept *:64738		# MumbleExitPolicy
ExitPolicy reject *:*		# Reject All other unmatched ports
```

If you wish to enable IPv6 exit Tor node here are a set of restrictive policies for just that
```
## IPv6 exit policies
IPv6Exit 1
OutboundBindAddress [${_nat_ipv6}]
ORPort [${_nat_ipv6}]:${_tor_or_port:-9001}
## Otherwise un-comment the following to make Tor service guess
#ORPort ${_tor_or_port:-9001}
DirPort ${_external_ipv6}:${_tor_dir_port:-9030}
## Otherwise un-comment the following to make Tor service guess
#DirPort ${_tor_dir_port:-9030}
ExitPolicy accept6 *:22		# SSH
ExitPolicy accept6 *:43		# WHOIS
ExitPolicy accept6 *:53		# DNS
ExitPolicy accept6 *:389		# LDAP
ExitPolicy accept6 *:443		# HTTPS
ExitPolicy accept6 *:464		# kpasswd
ExitPolicy accept6 *:531		# IRC/AIM
ExitPolicy accept6 *:543-544	# Kerberos
ExitPolicy accept6 *:554		# RTSP
ExitPolicy accept6 *:563		# NNTP over SSL
ExitPolicy accept6 *:636		# LDAP over SSL
ExitPolicy accept6 *:706		# SILC
ExitPolicy accept6 *:749		# kerberos
ExitPolicy accept6 *:873		# rsync
ExitPolicy accept6 *:902-904	# Vmware
ExitPolicy accept6 *:981		# Remote HTTPS management for firewall
ExitPolicy accept6 *:989-995	# FTP over SSL, Network Administration System, telnets, IMAP over SSL, ircs, POP3 over SSL
ExitPolicy accept6 *:1194		# OpenVPN
ExitPolicy accept6 *:1220		# QT Server Admin
ExitPolicy accept6 *:1293		# PKT-KRB-IPSec
ExitPolicy accept6 *:1500		# VLSI Liscense Manager
ExitPolicy accept6 *:1533		# Sametime
ExitPolicy accept6 *:1677		# GroupWise
ExitPolicy accept6 *:1723		# PPTP
ExitPolicy accept6 *:1755		# RTSP
ExitPolicy accept6 *:1863		# MSNP
ExitPolicy accept6 *:4244		# whatsapp
ExitPolicy accept6 *:5222-5223	# XMPP/Google Talk/Jabber/Apple iChat
ExitPolicy accept6 *:5228-5230	# Google Cloud Messaging/Whatsapp/threema
ExitPolicy accept6 *:6679		# IRC SSL
ExitPolicy accept6 *:8332-8333	# BitCoin
ExitPolicy accept6 *:8443		# PCsync HTTPS
ExitPolicy accept6 *:10000		# Network Data Management Protocol
ExitPolicy accept6 *:11371		# OpenPGP hkp (http keyserver protocol)
ExitPolicy accept6 *:19294		# Google Voice TCP
ExitPolicy accept6 *:64738		# MumbleExitPolicy
ExitPolicy reject6 *:*		# Reject All other unmatched ports
```


CLI-Option | Variable | Default value | Alternet values
-----------|----------|---------------|----------------
-Eipv4="" or --external-ipv4="" | _external_ipv4 | Check OpenDNS | 1.2.3.4
-Eipv6="" or --external-ipv6="" | _external_ipv6 | null | f:8:::d:9
-Lipv4="" or --local-ipv4="" | _nat_ipv4 | 192.168.1.5 | 192.168.1.6
-Lipv6="" or --local-ipv6="" | _nat_ipv6 | f:8:::f:9 | f:8:::f:8
-TDP="" or --tor-dir-port="" | _tor_dir_port | 9030 | 9031
-TOP="" or --tor-or-port="" | _tor_or_port | 9001 | 9002
-E="" or --exit-nickname="" | _tor_exit_nickname | Exit_Node | Custom_Exit_Node

CLI-Option | Variable | Notes
-----------|----------|------
-Eipv4="" or --external-ipv4="" | _external_ipv4 | Sets external IPv4 address for Tor exit service to bind to.
-Eipv6="" or --external-ipv6="" | _external_ipv6 | Sets external IPv6 address for Tor exit service to bind to.
-Lipv4="" or --local-ipv4="" | _nat_ipv4 | Sets internally NATed IPv4 address for Tor exit service to bind to.
-Lipv6="" or --local-ipv6="" | _nat_ipv6 | Sets internally NATed IPv6 address for Tor exit service to bind to.
-TDP="" or --tor-dir-port="" | _tor_dir_port | Sets `DirPort` configuration line in torrc exit configuration file.
-TOP="" or --tor-or-port="" | _tor_or_port | Sets `ORPort` configuration line in torrc exit configuration file.
-E="" or --exit-nickname="" | _tor_exit_nickname | Sets `Nickname` configuration line in torrc exit configuration file.

