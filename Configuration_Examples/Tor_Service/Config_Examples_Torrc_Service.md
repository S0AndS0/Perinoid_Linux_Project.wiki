# Tor Hidden Service 

Tor's network allows for a great deal of flexabilaty when setting up a hidden service.
The required fields are as follows;

```
DataDirectory /var/lib/tor
HiddenServiceDir /var/lib/tor/hidden_service/
HiddenServicePort 80 127.0.0.1:80
```

The `DataDirectory` defines 

The `HiddenServiceDir` defines where you'll find your 
new `domain.onion` address in a file named `hostname`
and your service's privet key in a file named `private_key`

The `HiddenServicePort` defines first what port, `80` in this case that Tor will advertize to clients, 
the `address:port` portion of `HiddenServicePort` defines what address and port these connections will be forwarded to.
Note the service, ie Nginx or SSH servers, should be listening at the address and port defined and your remote clients
should connect via Tor advertized port.

## torrc config examples

Torrc Nginx hidden web server
```
# cat ${_tor_dir}/torrc-open-web
ClientOnly 0
ExcludeSingleHopRelays 1
DataDirectory /var/lib/tor_open-web
HiddenServiceDir /var/lib/tor_open-web/hidden_service/
HiddenServicePort ${_nginx_http_port} ${_tor_hidden_service_addr:-127.0.0.1}:${_tor_web_port}
```

Torrc SSH hidden server with auth-cookie required
```
# cat ${_tor_dir}/torrc-auth-ssh
ClientOnly 0
ExcludeSingleHopRelays 1
DataDirectory /var/lib/tor_auth-ssh
HiddenServiceDir /var/lib/tor_auth-ssh/hidden_service/
PublishHidServDescriptors 0
HiddenServiceAuthorizedClient stealth ${_tor_service_clients}
HiddenServicePort ${_openssh_port} 127.0.0.1:${_tor_ssh_port}
```

# Tor hidden service configuration lines notes
```
## Explisitly state this is not a client only torrc
ClientOnly 0
## Dissallow single hop relay connections
ExcludeSingleHopRelays 1
```

Each one of the above are activated individually with `[Activate_torrc_nonclient](https://github.com/S0AndS0/Perinoid_Linux_Project/blob/master/functions/tor/lib_activations/activate_torrc_nonclient.sh)`
 function that runs the following command based on what types of hidden service was selected.
```
sudo install -o ${_tor_user:-debian-tor} -g ${_tor_user:-debian-tor} -m 700 /var/lib/tor_${_tor_node_name:-service} 
```

