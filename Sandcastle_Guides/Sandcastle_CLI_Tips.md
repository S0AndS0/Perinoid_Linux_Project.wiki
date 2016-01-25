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


