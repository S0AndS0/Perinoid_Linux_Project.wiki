These configurations should be sutable for most Tor client nodes.

```
SocksPort 100${_tor_count}0
SocksBindAddress ${_tor_socks_bind_address}
SocksListenAddress ${_tor_socks_listen_address}
SocksPolicy accept ${_tor_socks_bind_address}
## If bind and listen addresses are differant un-comment the following
#SocksPolicy accept ${_tor_socks_listen_address}
SocksPolicy reject *
AllowUnverifiedNodes middle,rendezvous
DNSPort ${_tor_dns_port}
AutomapHostsOnResolve 1
AutomapHostsSuffixes .exit,.onion
SafeSocks 1
TestSocks 1
WarnUnsafeSocks 1
Log notify syslog
RunAsDaemon 1
User ${_tor_user}
Group ${_tor_user}
CircuitBuildTimeout 30
NumbEntryGaurds 6
KeepalivePeriod 60
NewCircuitPeriod 15
ClientOnly 1
#LongLivedPorts 21, 22, ...
ExcudeSingleHopRelays 1
DataDirectory /var/lib/tor_clients
PidFile /var/run/tor/tor_client-${_tor_count}.pid
ControlPort 9${_tor_count}51
```

If using a bridge to connect to Tor append the following depending on bridge type. 
Note these configurations within `Sandcastle.sh` script are handled by [Append_torrc_use_bridges] function under [~/functions/tor/extras/] directory; 
additinally the `_bridge_finger_print_to_add` variable only needs to be set if the bridge your client is connecting to uses a finger print.
```
UseBridges 1
```

If bridge type is not defined & IP address is version 4
```
Bridge ${_bridge_ipv4_to_add}:${_bridge_port_to_add} ${_bridge_finger_print_to_add}
```

If bridge to be connected to is obfs3 type & IP address is version 4
```
ClientTransportPlugin obfs3 exec /usr/bin/obfsproxy managed
Bridge obfs3 ${_bridge_ipv4_to_add}:${_bridge_port_to_add} ${_bridge_finger_print_to_add}
```

If bridge type is not defined & IP address is version 6
```
Bridge ${_bridge_ipv6_to_add} ${_bridge_finger_print_to_add}
```

If bridge to be connected to is obfs3 type & IP address is version 6
```
ClientTransportPlugin obfs3 exec /usr/bin/obfsproxy managed. Note the use of `[` & `]` around IP address variable.
Bridge obfs3 [${_bridge_ipv6_to_add}]:${_bridge_port_to_add} ${_bridge_finger_print_to_add}
```

If planning to use Tor to connect to a remote SSH server that is a hidden service, these are the `ssh_config` lines tha should be appended. 
Note these configruations within `Sandcastle.sh` script are handled by [Ssh_tor_client_configs] function under [~/functions/tor/extras/] directory

```
host ${_ssh_host_name}
    hostname ${_ssh_host_domain}
    proxyCommand ncat --proxy 127.0.0.1:9050 --proxy-type sock5 %h %p
    HidServAuth ${_ssh_host_domain} ${_hidden_auth_cookie}
```

To mitigate DNS leaks with privoxy and bind9 the `/etc/hosts` file should include a line for each Tor client connection configured
```
127.0.0.1 localhost
## If more than one client configured then uncomment the following
#127.0.0.1 localhost_${_hosts_count}
```


The `Sandcastle.sh` script pack utilizes the following commandline options for client nodes to assigne variable values, these maybe assigned via command line or through the use of variable/configuration file loading command;
```bash
bash Sandcastle.sh --var-file=/path_to/client_variables.sh
```

Functions that are used for building Tor client node configurations

- [Append_torrc_use_bridges](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/extras/append_torrc_use_bridges.sh)

- [Mod_hosts_file](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/extras/mod_hosts_file.sh)

- [Ssh_tor_client_configs](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/extras/ssh_tor_client_configs.sh)

- [Torrc_client_configs](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/torrc_writers/torrc_client_configs.sh)


CLI-Option | Variable | Default value | Alternet values
-----------|----------|---------------|----------------
-C="" or --connections="" | _connection_count | 8 | Number 1 to 9
-T="" or --tor-node-types="" | _tor_node_types | client | bridge,client,relay,exit,service
-TD="" or --tor-directory="" | _tor_directory | /etc | /chroot_jails/tor_chroot/etc
-TDNSP="" or --tor-dns-port="" | _tor_dns_port | 5300 | 53
-TU="" or --tor-user="" | _tor_user | debian-tor | tor
-TSBA="" or --tor-socks-bind-address="" | _tor_socks_bind_address | 127.0.0.1 | 10.10.20.15
-TSLA="" or --tor-socks-listen-address="" |	_tor_socks_listen_address | 127.0.0.1 | 10.10.20.16
-ABipv4="" or --add-bridge-ipv4="" | _bridge_ipv4_to_add | null | Externall_IPv4_address_of_Bridge
-ABipv6="" or --add-bridge-ipv6="" | _bridge_ipv6_to_add | null | Externall_IPv6_address_of_Bridge
-ABf="" or --add-bridge-finger="" | _bridge_finger_print_to_add | null | Bridge_fingerprint
-ABt="" or --add-bridge-type="" | _bridge_type_to_add | null | obfs3
-ABp="" or --add-bridge-port="" | _bridge_port_to_add | null | 9030
-SHN="" or --ssh-host-name="" | _ssh_host_name | null | Hidden_SSH_server1
-SHD="" or --ssh-host-domain="" | _ssh_host_domain | null | s0m3d0t.ontion

CLI-Option | Variable | Notes
-----------|----------|------
-C="" or --connections="" | _connection_count | Sets `SocksPort` & `ControlPort` torrc port values & pid config `PidFile` & `${_hosts_count}` hosts configurations based on internal `_tor_count` variable within `for` loop to write the corect port number to the correct torrc-client file.
-T="" or --tor-node-types="" | _tor_node_types | If bridge is passed then activate funtions required to write configs.
-TD="" or --tor-directory="" | _tor_directory | If modifying a chroot jailed installation, point this to that jailed `/etc` directory.
-TDNSP="" or --tor-dns-port="" | _tor_dns_port | Sets related torrc configuration file's DNS port and is used by iptables script for opening specifide port.
-TU="" or --tor-user="" | _tor_user | If installing on non-Debian Linux distrobutions this may allow for writing error free torrc files.
-TSBA="" or --tor-socks-bind-address="" | _tor_socks_bind_address | Sets `SocksBindAddress` & `SocksPolicy accept` IP address values in related torrc configuration files.
-TSLA="" or --tor-socks-listen-address="" |	Sets `SocksListenAddress` & `SocksPolicy accept` IP address values in related torrc configuration files.
-ABipv4="" or --add-bridge-ipv4="" | _bridge_ipv4_to_add | Sets IP address for `Bridge` in torrc client configs
-ABipv6="" or --add-bridge-ipv6="" | _bridge_ipv6_to_add | Sets IP address for `Bridge` in torrc client configs
-ABf="" or --add-bridge-finger="" | _bridge_finger_print_to_add | Sets fingerprint to use for `Bridge` in torrc client configs
-ABt="" or --add-bridge-type="" | _bridge_type_to_add | If `obfs3` is set then this is written as `Bridge obfs3` in torrc client configs
-ABp="" or --add-bridge-port="" | _bridge_port_to_add | If set then this is also written to `Bridge` in torrc client configs
-SHN="" or --ssh-host-name="" | _ssh_host_name | Writes custom `ssh_config` file with this as the name to use with proxied Tor SSH connections
-SHD="" or --ssh-host-domain="" | _ssh_host_domain | Writes custom `ssh_config` file with this as the target domain name that should be resolved over Tor client connections.


