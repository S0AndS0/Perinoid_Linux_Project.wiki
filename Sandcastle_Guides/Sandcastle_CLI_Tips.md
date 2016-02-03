# Configure Sandcastle.sh without file path

```bash
cd /usr/local/sbin
sudo ln -s /path_to/Sandcastle.sh Sandcastle.sh
```

The above should allow for calling the script pack without defining file path.

The following examples only cover the required values that need setting to preform a required task.

# Configure Tor client node
With Privoxy and Squid3 to load balance 8 connections, and Bind9 to mitigate DNS leaks.

```bash
bash Sandcastle.sh -A=tor,privoxy,squid,bind -C=8 -T=client -I=aptget
```

# Configure Tor client node 
With custom sshd_config files and torrc hidden auth tokens for a remote ssh server at an `~.onion` domain

```bash
bash Sandcastle.sh -A=tor,privoxy,squid,bind -C=8 -T=client -OSP=22 -SHN=hidden_ssh_server -SHD=domain.onion -HAC='hidden_auth_token
```

# Configure Tor privet bridge
With Polipo to proxy connections attaching to IP address assigned via `-Lipv4=192.168.1.5` into and out of Tor.

```bash
bash Sandcastle.sh -A=tor,polipo -T=bridge -TBT=private -Lipv4=192.168.1.5 -B=Bridge_nickname -I=aptget
```

# Configure Tor exit node
With IPv6 enabled and restrictive policies to avoid abuse complaints.
Note you'll need to set `-Eipv4=1.2.3.4` and `-Eipv6=f:8:::9:1` to valid addresses for your system.

```bash
bash Sandcastle.sh -A=tor -T=exit -ipv6=yes -Eipv4=1.2.3.4 -Eipv6=f:8:::9:1 -E=Exit_nickname -I=aptget
```

# All known command line options

Values in `Default Value` collom that contain a value are usually set by `default_variables`, those that are labeled `(dynamic)` are usually set by `Check_host_enviroment` function. 
Any of the following maybe set manually through the use of `CLI Options` or by saving a file with a list of varaibles (one per line) assigned and calling the configuration file via the following command
```bash
bash Sandcastle.sh --var-file=/path_to/custom_configs.sh
```

Note some of the `CLI Options` may change a bit so using the above command is the best way to keep custom scripts working with this script pack. The project Wiki will be updated as new options are added to `Arg_checker` function.

CLI Options | Variable Name 
------------|--------------
`-ep=""` or `--external-parse=""` | `_external_parse` 

Default Value | Notes
--------------|------
`<function_Name>` | Set internally by each function that assigns variables based on bellow options

CLI Options | Variable Name 
------------|--------------
`-A=""` or `--apps-list=""` | `_application_list`

Default Value | Notes
--------------|------
(dynamic) | Sets what applications to check with `Install_apt` function. Used when `-I=aptget` is passed to `Sandcastle.sh` script


CLI Options | Variable Name 
------------|--------------
`-AT=""` or `--apt-target=""` | `_apt_target_release`

Default Value | Notes
--------------|------
(dynamic) | Sets custom `/etc/apt/preferance.d` files on host and jails to prevent accidental kernel upgrades

CLI Options | Variable Name 
------------|--------------
`-AY="" or `--apt-yes=""` | `_auto_yn` 

Default Value | Notes
--------------|------
`no` | Sets `-y` option on scripted `apt-get install` commands if `yes` or `y`. Used when `-I=aptget` is passed to `Sandcastle.sh` script

CLI Options | Variable Name 
------------|--------------
`-ABipv4=""` or `--add-bridge-ipv4=""` | `_bridge_ipv4_to_add`

Default Value | Notes
--------------|------
(user-set) | Sets IPv4 address to write to torrc client node configuration files if client requires bridge as first hop

CLI Options | Variable Name 
------------|--------------
`-ABipv6=""` or `--add-bridge-ipv6=""` | `_bridge_ipv6_to_add`

Default Value | Notes
--------------|------
(user-set) | Sets IPv6 address to write to torrc client node configuration files if client requires bridge as first hop

CLI Options | Variable Name 
------------|--------------
`-ABf=""` or `--add-bridge-finger=""` | `_bridge_finger_print_to_add`

Default Value | Notes
--------------|------
(user-set) | Sets brige finger print to write to torrc client node configuration files if client requires bridge as first hop

CLI Options | Variable Name 
------------|--------------
`-ABt=""` or `--add-bridge-type=""` | `_bridge_type_to_add`

Default Value | Notes
--------------|------
(user-set) | Sets brige type to write to torrc client node configuration files if client requires bridge as first hop

CLI Options | Variable Name 
------------|--------------
`-ABp=""` or `--add-bridge-port=""` | `_bridge_port_to_add`

Default Value | Notes
--------------|------
(user-set) | Sets brige port to write to torrc client node configuration files if client requires bridge as first hop

CLI Options | Variable Name 
------------|--------------
`-aipv4=""` or `--admin-ipv4=""` | `_admin_ipv4`

Default Value | Notes
--------------|------
(user-set) | Sets IPv4 address to not filter through customized iptables filtering chains

CLI Options | Variable Name 
------------|--------------
`-aipv6=""` or `--admin-ipv6=""` | `_admin_ipv6`

Default Value | Notes
--------------|------
(user-set) | Sets IPP6 address to not filter through customized iptables filtering chains

CLI Options | Variable Name 
------------|--------------
`-B=""` or `--bridge-nickname=""` | `_tor_bridge_nickname`

Default Value | Notes
--------------|------
bridge_node | Sets nickname to write to Tor's bridge torrc file. Used when `-T=bridge` is passed to `Sandcastle.sh` script.

CLI Options | Variable Name 
------------|--------------
`-BA=""` or `--btc-address=""` | `_btc_address`

Default Value | Notes
--------------|------
(user-set) | Only used in torrc config files for nonclient & non-hidden service nodes; ie when `-T=bridge,exit,relay` is passed to `Sandcastle.sh` script.

CLI Options | Variable Name 
------------|--------------
`-B9D=""` or `--bind9-dir=""` | `_bind9_dir`

Default Value | Notes
--------------|------
`/etc` | Sets directory to look for `/bind9/` directory, usefull if installing to a chroot jail from host.

CLI Options | Variable Name 
------------|--------------
`-B9U=""` or `--bind9-user=""` | `_bind9_user`

Default Value | Notes
--------------|------
`named` | Sets user/group to run `bind9` under. Useful if installing from source via `-I=source` passed to `Sandcastle.sh` script.

CLI Options | Variable Name 
------------|--------------
`-B9ipv4=""` or `--bind9-ipv4=""` | `_bind9_ipv4`

Default Value | Notes
--------------|------
`127.0.0.1` | Sets IPv4 address to bind to for bind9 service.

CLI Options | Variable Name 
------------|--------------
`-B9P=""` or `--bind9-port=""` | `_bind9_port`

Default Value | Notes
--------------|------
`53` | Sets port for bind9 service to bind to.

CLI Options | Variable Name 
------------|--------------
`-C=""` or `--connections=""` | `_connection_count`

Default Value | Notes
--------------|------
`8` | Sets number of Tor client connections to load balance between.

CLI Options | Variable Name 
------------|--------------
`-chm=""` or `--chroot-mount=""` | `arg_mount`

Default Value | Notes
--------------|------
(dynamic) | Not yet incorporated

CLI Options | Variable Name 
------------|--------------
`-chu=""` or `--chroot-unmount=""` | `arg_un_mount`

Default Value | Notes
--------------|------
(dynamic) | Not yet incorporated

CLI Options | Variable Name 
------------|--------------
`-E=""` or `--exit-nickname=""` | `_tor_exit_nickname`

Default Value | Notes
--------------|------
`exit_node` | Sets nickname value on torrc exit node file.

CLI Options | Variable Name 
------------|--------------
`-EA=""` or `--email-address=""` | `_email_address`

Default Value | Notes
--------------|------
(user-set) | Sets contact info for Tor nodes that are not client or hidden service type; ie when `-T=bridge,exit,relay` is passed to `Sandcastle.sh` script.

CLI Options | Variable Name 
------------|--------------
`-Eipv4=""` or `--external-ipv4=""` | `_external_ipv4`

Default Value | Notes
--------------|------
(user-set) or checks OpenDNS | Sets IPv4 external address for iptables and specific Tor node types that require it.

CLI Options | Variable Name 
------------|--------------
`-Eipv6=""` or `--external-ipv6=""` | `_external_ipv6`

Default Value | Notes
--------------|------
(user-set) | Sets IPv6 external address for iptables and specific Tor node types that require it.

CLI Options | Variable Name 
------------|--------------
`-ex=""` or `--exit=""` | `_exit`

Default Value | Notes
--------------|------
(dynamic) | If `0` logs errors without exiting if a string then exit after writing string to log file.

CLI Options | Variable Name 
------------|--------------
`-FD=""` or `--firejail-dir=""` | `_firejail_dir`

Default Value | Notes
--------------|------
`/etc` | Sets directory to look for `/firejail/` directory, useful if installing within chroot jail from host.

CLI Options | Variable Name 
------------|--------------
`-FSN=""` or `--firejail-service-name=""` | `_firejail_service_name`

Default Value | Notes
--------------|------
`nginx` | Used by 
[`Firejail_signin_privet`](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/firejail/extras/firejail_signin_privet.sh)
 function to start named service via `/etc/init.d/${_firejail_service_name}` command

CLI Options | Variable Name 
------------|--------------
`-FBI=""` or `--firejail-bridge-interface=""` | `_firejail_bridge_interface`
Default Value | Notes
--------------|------
`br0` | Used by 
[`Firejail_setup_jailed_network`](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/firejail/extras/firejail_setup_jailed_network.sh)
 function to setup basic iptables rules between server's interface and one to be jailed

CLI Options | Variable Name 
------------|--------------
`-FBF=""` or `--firejail-bridge-forward=""` | `_firejail_bridge_forward`

Default Value | Notes
--------------|------
`no` | Used by 
[`Order_firejail_install`](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/firejail/order_firejail_install.sh)
 function, if yes then activates 
[`Firejail_setup_jailed_network`](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/firejail/extras/firejail_setup_jailed_network.sh)
 function.

CLI Options | Variable Name 
------------|--------------
`-FHI=""` or `--firejail-host-interface=""` | `_firejail_host_interface`

Default Value | Notes
--------------|------
`eth0` | 

CLI Options | Variable Name 
------------|--------------
`-FBipv4=""` or `--firejail-bridge-ipv4=""` | `_firejail_bridge_ipv4`

Default Value | Notes
--------------|------
`10.10.20.1` | 

CLI Options | Variable Name 
------------|--------------
`-FNipv4=""` or `--firejail-nat-ipv4=""` | `_firejail_nat_ipv4`

Default Value | Notes
--------------|------
`10.10.20.0` | 

CLI Options | Variable Name 
------------|--------------
`-F2BD=""` or `--fail2ban-dir=""` | `_fail2ban_dir`

Default Value | Notes
--------------|------
`/etc` | Not yet incorporated

CLI Options | Variable Name 
------------|--------------
`-HAC=""` or `--hidden-auth-cookie=""` | `_hidden_auth_cookie`

Default Value | Notes
--------------|------
(user-set) | Activated by [`Torrc_client_configs`](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/torrc_writers/torrc_client_configs.sh)
 function which runs [`sh_tor_client_configs`](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/extras/ssh_tor_client_configs.sh)
 function if both `_ssh_host_name` & `_ssh_host_domain` variables have values.

CLI Options | Variable Name 
------------|--------------
`-h=""` or `--help=""` | `_help_args`

Default Value | Notes
--------------|------
(dynamic)/(user-set) | This baybe used by the user to inspect available help documentation for various functions, or this maybe used within functions to print help documentation when errors are encountered.

CLI Options | Variable Name 
------------|--------------
`-I=""` or `--install=""` | `_install_method`

Default Value | Notes
--------------|------
`aptget` | Available options are `source` or `safe` or `experoment`, often `safe` is synonymous with `aptget` but on occasion `source` maybe prefered if this option is selected.
 both `aptget` & `source` overide settings based on `experoment` or `safe`

CLI Options | Variable Name 
------------|--------------
`-ipv6=""` or `--enable-ipv6=""` | `_enable_ipv6`

Default Value | Notes
--------------|------
`no` | Alternative option is `yes`.

CLI Options | Variable Name 
------------|--------------
`-Lipv4=""` or `--local-ipv4=""` | `_nat_ipv4`

Default Value | Notes
--------------|------
(dynamic) | 

CLI Options | Variable Name 
------------|--------------
`-Lipv6=""` or `--local-ipv6=""` | `_nat_ipv6`

Default Value | Notes
--------------|------
(dynamic) | 

CLI Options | Variable Name 
`-MFD=""` or `--metasploit-framework-dir=""` | _metasploit_dir

Default Value | Notes
--------------|------
`/etc` | Not yet incorperated.

CLI Options | Variable Name 
------------|--------------
`-ND=""` or `--nginx-dir=""` | `_nginx_dir`

Default Value | Notes
--------------|------
`/etc` | 

CLI Options | Variable Name 
------------|--------------
`-NHP=""` or `--nginx-http_port=""` | `_nginx_http_port`

Default Value | Notes
--------------|------
`8080` | 

CLI Options | Variable Name 
------------|--------------
`-NI=""` or `--nginx-index=""` | `_nginx_index`

Default Value | Notes
--------------|------
`index.html` | 

CLI Options | Variable Name 
------------|--------------
`-NSN="" `or `--nginx-sevice-name=""` | `_nginx_service_name`

Default Value | Notes
--------------|------
`hidden_service` | 

CLI Options | Variable Name 
------------|--------------
`-NSP=""` or `--nginx-ssl-port=""`| `_nginx_ssl_port`

Default Value | Notes
--------------|------
`8443` | 

CLI Options | Variable Name 
------------|--------------
`-NU=""` or `--nginx-url=""` | `_nginx_url`

Default Value | Notes
--------------|------
(dynamic) | 

CLI Options | Variable Name 
------------|--------------
`-OSP=""` or `--openssh-port=""` | `_openssh_port`

Default Value | Notes
--------------|------
`22` | 

CLI Options | Variable Name 
------------|--------------
`-p=""` or `--passwd=""` | `_passwd`

Default Value | Notes
--------------|------
`12` | Generates *random* passowrd of given leghth. Not yet incorperated.

CLI Options | Variable Name 
------------|--------------
`-PD=""` or `--privoxy-dir=""` | `_privoxy_dir`

Default Value | Notes
--------------|------
`/etc` | 

CLI Options | Variable Name 
------------|--------------
`-PU=""` or `--privoxy-user=""` | `_privoxy_user`

Default Value | Notes
--------------|------
`privoxy` | 

CLI Options | Variable Name 
------------|--------------
`-PoD=""` or `--polipo-dir=""` | `_polipo_dir`

Default Value | Notes
--------------|------
`/etc` | 

CLI Options | Variable Name 
------------|--------------
`-PoU=""` or `--polipo-user=""` | `_polipo_user`

Default Value | Notes
--------------|------
`polipo` | 

CLI Options | Variable Name 
------------|--------------
`-R=""` or `--relay-nickname=""` | `_tor_relay_nickname`

Default Value | Notes
--------------|------
`relay_node` | 

CLI Options | Variable Name 
------------|--------------
`-Rbr=""` or `--relay-bandwidth-rate=""` | `_tor_relay_bandwidth_rate`

Default Value | Notes
--------------|------
`5` | 

CLI Options | Variable Name 
------------|--------------
`-Rbb=""` or `--relay-bandwidth-burst=""` | `_tor_relay_bandwidth_burst`

Default Value | Notes
--------------|------
`10` | 

CLI Options | Variable Name 
------------|--------------
`-SHN=""` or `--ssh-host-name=""` | `_ssh_host_name`

Default Value | Notes
--------------|------
(user-set) | 

CLI Options | Variable Name 
------------|--------------
`-SHD=""` or `--ssh-host-domain=""` | `_ssh_host_domain`

Default Value | Notes
--------------|------
(user-set) | 

CLI Options | Variable Name 
------------|--------------
`-SqD=""` or `--squid-dir=""` | `_squid_dir`

Default Value | Notes
--------------|------
`/etc` | 

CLI Options | Variable Name 
------------|--------------
`-SqU=""` or `--squid-user=""` | `_squid_user`

Default Value | Notes
--------------|------
`squid` | 

CLI Options | Variable Name 
------------|--------------
`-T=""` or `--tor-node-types=""` | `_tor_node_types`

Default Value | Notes
--------------|------
`client` | Accepted values are `bridge`, `client`, `exit`, `relay`, `service`

CLI Options | Variable Name 
------------|--------------
`-TD=""` or `--tor-directory=""` | `_tor_directory`

Default Value | Notes
--------------|------
`/etc` | 

CLI Options | Variable Name 
------------|--------------
`-TU=""` or `--tor-user=""` | `_tor_user`

Default Value | Notes
--------------|------
`debian-tor` | Usefull if installing (modding script) to run on non Debian based Linux distrobutions.

CLI Options | Variable Name 
------------|--------------
`-TBT=""` or `--tor-bridge-types=""` | `_bridge_types`

Default Value | Notes
--------------|------
`private` | Other valid values to set are `public` to allow others to use your bridge as first hop & `authoritative` to be an even better public bridge.

CLI Options | Variable Name 
------------|--------------
`-TCT=""` or `--tor-client-types=""` | `_client_types`

Default Value | Notes
--------------|------
null | Not yet incorperated. May one day include suboptions.

CLI Options | Variable Name 
------------|--------------
`-TDP=""` or `--tor-dir-port=""` | `_tor_dir_port`

Default Value | Notes
--------------|------
`9030` | 

CLI Options | Variable Name 
------------|--------------
`-TET=""` or `--tor-exit-types=""` | `_exit_types`

Default Value | Notes
--------------|------
null | Not yet incorperated. May one day include options for non restrictive exit nodes.

CLI Options | Variable Name 
------------|--------------
`-TRT=""` or `--tor-relay-types=""` | `_relay_types`

Default Value | Notes
--------------|------
null | Not yet incorperated. May one day include suboptions

CLI Options | Variable Name 
------------|--------------
`-TRCP=""` or `--tor-relay-control-port=""` | `_tor_relay_control_port`

Default Value | Notes
--------------|------
`9051` | 

CLI Options | Variable Name 
------------|--------------
`-TST=""` or `--tor-service-types=""` | `_service_types`

Default Value | Notes
--------------|------
(user-set) | 

CLI Options | Variable Name 
------------|--------------
`-TSC=""` or `--tor-service-client=""` | `_tor_service_clients`

Default Value | Notes
--------------|------
(user-set) | 

CLI Options | Variable Name 
------------|--------------
`-TSA=""` or `--tor-service-address=""` | `_tor_hidden_service_addr`

Default Value | Notes
--------------|------
`127.0.0.1` | Used to write web server's listen address to Tor's hidden service torrc configuration files.

CLI Options | Variable Name 
------------|--------------
`-TSP=""` or `--tor-ssh-port=""` | `_tor_ssh_port`

Default Value | Notes
--------------|------
`22422` | 

CLI Options | Variable Name 
------------|--------------
`-TDNSP=""` or `--tor-dns-port=""` | `_tor_dns_port`

Default Value | Notes
--------------|------
`5300` | Used to write DNS port lines to Tor client node torrc files.

CLI Options | Variable Name 
------------|--------------
`-TSBA=""` or `--tor-socks-bind-address=""` | `_tor_socks_bind_address`

Default Value | Notes
--------------|------
`127.0.0.1` | Used to write socks bind address lines to Tor client node torrc files.

CLI Options | Variable Name 
------------|--------------
`-TSLA=""` or `--tor-socks-listen-address=""` | `_tor_socks_listen_address`

Default Value | Notes
--------------|------
`127.0.0.1` | Used to write socks listen address lines to Tor client node torrc files.

CLI Options | Variable Name 
------------|--------------
`-TWP=""` or `--tor-web-port=""` | `_tor_web_port`

Default Value | Notes
--------------|------
`8080` | The same port that your web server or app is listening on.

CLI Options | Variable Name 
------------|--------------
`-TOP=""` or `--tor-or-port=""` | `_tor_or_port`

Default Value | Notes
--------------|------
`8443` | 

CLI Options | Variable Name 
------------|--------------
`-TOP=""` or `--tor-trans-port=""` | `_tor_trans_port`

Default Value | Notes
--------------|------
`9040` | 

CLI Options | Variable Name 
------------|--------------
`-TVAN=""` or `--tor-virtual-addr-network=""` | `_tor_virtual_addr_network`

Default Value | Notes
--------------|------
`10.192.0.0/10` | Used by `privet` sub type Tor bridge nodes to provide a virtual network to bond to.

CLI Options | Variable Name 
------------|--------------
`-t=""` or `--temp-directory=""` | `_temp_dir`

Default Value | Notes
--------------|------
`/tmp/tor_source_download` | Used if `source` installation is prefered for downloading source files to.

CLI Options | Variable Name 
------------|--------------
`-tcp-ports=""` or `--tcp-ports=""` | `_tcp_ports`

Default Value | Notes
--------------|------
(dynamic) | Not yet incorperated. Writes custom list of ports to open with `iptables` script handler.

CLI Options | Variable Name 
------------|--------------
`-vf=""` or `--var-file=""` | `_var_files`

Default Value | Notes
--------------|------
(user-set) | Loads given file's variables into script run time.

CLI Options | Variable Name 
------------|--------------
`-W=""` or `--web-directory=""` | `_tor_web_dir`

Default Value | Notes
--------------|------
`/var/www/tor` | Where Tor's hidden service's network accessable web content

