Welcome to the Perinoid_Linux_Project wiki!

The authors and editors are still working to retranslate documentation to GitHub's WiKi system. There will be spelling mistakes and formating mistakes for a little while.
Some helpfull links to resources currently used to make the scripts and documentation maybe found listed by package name.
Further documentation and discussion maybe found at the following links.

[StackExchange](https://unix.stackexchange.com/a/255023/149903) : Directions for how to take usefull sections from current script pack and rewrite for spiciffic perpos.

[Tor-Talk](https://lists.torproject.org/pipermail/tor-talk/2016-January/039981.html) : Discussion and itroduction of project goals to Tor comunity.

# S0AndS0's To-Do list

- add options beyond [-C=...] for setting socks port in Tor client torrc file and Privoxy

- add `RelayBadwidthRate` & `RelayBandwidthBurst` CLI-options and variable controlls to 
[`Torrc_bridge_configs`](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/torrc_writers/torrc_bridge_configs.sh) 
& [`Torrc_exit_configs`](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/torrc_writers/torrc_exit_configs.sh) 
functions

- add `MyFamily` & `ContactInfo` CLI-options and variable controlls to 
[`Torrc_exit_configs`](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/torrc_writers/torrc_exit_configs.sh) 
function

- compleat nginx installation and configuration for hidden service, exit and public bridge node options

- incorperate firewall directory's scipts into `functions/iptables` directory and add parser

- add fail2ban filters and actions for hidden services and exit nodes

- add Whonix installer to main script

- add `KVM` installer to main script

- add `VMWare` installer to main script

- add apparmor and selinux configurations/modifications

- add ModSecurity installation and configurations for exsisting nginx source install options

- add sujestions from requests

