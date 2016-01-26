On Debian based distrobutions of Linux the default location of Tor's configuration files maybe found with;
```bash
ls -al /etc/tor/torrc*
```

Configurations sutable for either private, public, or authoritative bridges. 
The variables (`${_var_name}`) should be changed to real values before deploying in your torrc files and are provided with `Sandcastle.sh` script notes for context.
```
User ${_tor_user}
RunAsDaemon 1
DataDirectory /var/lib/tor_${_tor_node_name}
PidFile /var/run/tor_${_tor_node_name}.pid
AvoidDiskWrites 1
BridgeRelay 1
RelayBandwidthRate 100 Kbytes
RelayBandwidthBurst 200 Kbytes
BandwidthRate 300 Kbytes
BandwidthBurst 350 Kbytes
AccountingStart month 1 00:00
AccountingMax 80 GB
ORPort ${_tor_or_port}
ClientOnly 0
ExcludeSingleHopRelays 1
Exitpolicy reject *:*
## Only uncomment next line if geoip support is confermed
#GeoIPFile ${_tor_dir}/geoip
```

Append the following if running a private bridge
```
PublishServerDescriptor 0
Address ${_nat_ipv4}
ORListenAddress ${_nat_ipv4}:${_tor_or_port}
VirtualAddrNetwork 10.192.0.0/10
AutomapHostsOnResolve 1
TransPort 9040
TransListenAddress ${_nat_ipv4}
DNSPort ${_tor_dns_port}
DNSListenAddress ${_nat_ipv4}
```

Append the following if running a public bridge
```
PublishServerDescriptor 1
Address ${_external_ipv4}
OutboundBindAddress ${_external_ipv4}
ORListenAddress ${_external_ipv4}:${_tor_or_port:-443}
SocksPort 0
```

Append the following if running an authoritative bridge
```
AuthoritativeDirectory 1
BridgeAuthoritativeDir 1
```

The `Sandcastle.sh` script pack utilizes the following commandline options for bridge nodes to assigne variable values, these maybe assigned via command line or through the use of variable/configuration file loading command;
```bash
bash Sandcastle.sh --var-file=/path_to/bridge_variables.sh
```

CLI-Option | Variable | Default value | Alternet values
----------|-----------|---------------|-----------------
-B="" or --bridge-nickname="" 		| _tor_bridge_nickname 	| bridge 			| My_Custom_Bridge
-T="" or --tor-node-types="" 		| _tor_node_types 		| client 			| bridge,client,relay,exit,service
-TDNSP="" or --tor-dns-port="" 		| _tor_dns_port 		| 5300 				| 53
-TD="" or --tor-directory="" 		| _tor_directory 		| /etc 				| /chroot_jails/tor_chroot/etc
-TU="" or --tor-user="" 			| _tor_user 			| debian-tor 		| tor
-TBT="" or --tor-bridge-types="" 	| _bridge_types 		| private 			| private,public,authoritative
-TOP="" or --tor-or-port="" 		| _tor_or_port 			| 443 				| 80
-Lipv4="" or --local-ipv4=""		| _nat_ipv4				| Read from host 	| 192.168.1.4
-Eipv4="" or --external-ipv4="" 	| _external_ipv4 		| Read from OpenDNS | 1.2.3.4

CLI-Option | Variable | Notes
----------|-----------|------
-B="" or --bridge-nickname="" 		| _tor_bridge_nickname 	| Sets internall variable `${_tor_node_name}` and if set to non-space string, this will cause torrc-bridge to be renamed as well as what start/stop script will controll it's processes.
-T="" or --tor-node-types="" 		| _tor_node_types 		| If bridge is passed then activate funtions required to write configs.
-TDNSP="" or --tor-dns-port="" 		| _tor_dns_port 		| Sets related torrc configuration file's DNS port and is used by iptables script for opening specifide port.
-TD="" or --tor-directory="" 		| _tor_directory 		| If modifying a chroot jailed installation, point this to that jailed `/etc` directory.
-TU="" or --tor-user="" 			| _tor_user 			| If installing on non-Debian Linux distrobutions this may allow for writing error free torrc files.
-TBT="" or --tor-bridge-types="" 	| _bridge_types 		| Tells [Torrc_bridge_configs] function to write customized lines to torrc file based on prefferances. 
-TOP="" or --tor-or-port="" 		| _tor_or_port 			| Sets the `ORPort` configuration line in related torrc file as well as writes iptables rules to allow incoming connections on the definded port.
-Lipv4="" or --local-ipv4=""		| _nat_ipv4				| Sets the `Address` & `ORListenAddress` & `TransListenAddress` configuration lines in related torrc file as well as writing iptables rules to allow incoming connections on the defined port.
-Eipv4="" or --external-ipv4="" 	| _external_ipv4 		| Set this to inpruve script run time and avoid quaring DNS servers for your IP address.

