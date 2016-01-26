By default this script pack will output cofiguration file upon error free run.
These maybe used latter to replicate an identical setup or with a little moddification a very similar setup as what was just compleated.

The examples that follow will need modification befor loading with the following command but may help you in writing one from scratch for a custom setup too.

```bash
bash Sandcastle.sh -vf=<your_config_file>
```

# Configure Tor client node

```bash
_application_list="tor,privoxy,squid,bind"
_install_method="safe"
_tor_node_type="client"
_connection_count="8"
_tor_dns_port="5300"
_tor_socks_bind_address="127.0.0.1"
_tor_socks_listen_address="127.0.0.1"
_enable_ipv6="no"
#_bridge_ipv4_to_add=""
#_bridge_ipv6_to_add=""
#_bridge_finger_print_to_add=""
#_bridge_type_to_add=""
#_bridge_port_to_add=""
```

# Configure Tor privet bridge node

```bash
_application_list="tor,polipo"
_install_method="safe"
_tor_node_type="bridge"
_bridge_types="private"
_tor_or_port="443"
_enable_ipv6="no"
#_external_ipv4=""
#_external_ipv6=""
#_nat_ipv4=""
#_nat_ipv6=""
```

# Configure Tor exit node

```bash
_application_list="tor"
_install_method="safe"
_tor_node_type="exit"
_enable_ipv6="no"
#_external_ipv4=""
#_external_ipv6=""
```

