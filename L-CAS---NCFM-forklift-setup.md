# Connecting to the NCFM system

You may also check http://lcas.lincoln.ac.uk/iptracker to connect directly within UoL networks

## web services:

* TMuLE server on NCFM control server is at http://tmule.iliad-ncfm-server.ngrok.lcas.group:8080/ (should autostart)
* TMuLE server on forklift is at http://tmule.iliad-forklift-1.ngrok.lcas.group:8080/ (if running)


## remote SSH

* NCFM server: `ssh -p 10013 iliad@ngrok.lcas.group`
* Forklift: `ssh -p 10011 iliad@ngrok.lcas.group`

## OpenVPN:

* install the provided configuration (ask mhanheide@lincoln.ac.uk for the certificates etc) and configure as described in https://github.com/marc-hanheide/setup-simple-openvpn/wiki#l-cas-instructions
* connect to the NCFM server with this open-vpn installation
* IP accessible in this setup:
  * `192.168.100.100` the "Kolmorgen Vehicle Server", 
    * access the web interface at http://192.168.100.100
    * access KM Nav Server via telnet at `telnet 192.168.100.100 5432`
  * `192.168.100.101` the Alienware PC, running all the ILIAD software.
    * use this as your ROS master, by downloading [`ros-network.sh`](https://github.com/marc-hanheide/network-scripts/blob/master/ros-network.sh) and running is as `source ./ros-network.sh  192.168.100.101` on your own computer

# Forklift

Alienware PC

## Network

* installed openvpn from https://github.com/marc-hanheide/setup-simple-openvpn
* installed network scripts from https://github.com/marc-hanheide/network-scripts

the current crontab is
```
*/1 * * * * /home/iliad/network-scripts/iptracker.sh -n iliad-forklift-1
*/5 * * * * /home/iliad/network-scripts/power-cycle.sh 

@reboot /usr/bin/tmux new-session -d -s "ngrok" /home/iliad/.local/bin/ngrok start-all
```

### /etc/rc.local (configured mostly by https://github.com/marc-hanheide/setup-simple-openvpn)
```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -I INPUT -p tcp --dport 10012 -j ACCEPT

iptables -t nat -A POSTROUTING -s 192.168.2.0/24 -d 0.0.0.0/0 -o enp3s0 -j MASQUERADE
#default firewall in centos forbids these
iptables -I FORWARD -i enp3s0 -j ACCEPT
iptables -I FORWARD -o enp3s0 -j ACCEPT

#not sure if these are really necessary, they probably are the default.
iptables -t nat -P POSTROUTING ACCEPT
iptables -t nat -P PREROUTING ACCEPT
iptables -t nat -P OUTPUT ACCEPT

# routing for local network
iptables -t nat -A POSTROUTING -s 10.0.0.0/8 -d 0.0.0.0/0 -o enp3s0 -j MASQUERADE
```


# NCFM server

An Intel NUC installed to run as central coordinator node
## Network

* installed openvpn from https://github.com/marc-hanheide/setup-simple-openvpn
* installed network scripts from https://github.com/marc-hanheide/network-scripts

the current crontab is
```
SHELL=/bin/bash


*/5 * * * * /home/iliad/network-scripts/iptracker.sh -n iliad-ncfm-server

@reboot /home/iliad/crontab-autostart.sh
```

### ~/crontab-autostart.sh (stub, used by crontab)

```
#!/bin/bash

# this can be put in crontab as `@reboot PATH/crontab-autostart.sh`

SESSION=autostart-$USER

tmux new-session -d -s $SESSION || true
# Setup a window for tailing log files
tmux new-window -t $SESSION:0 -n 'ngrok' || true
tmux new-window -t $SESSION:1 -n 'tmule' || true

tmux select-window -t $SESSION:0
tmux send-keys  C-c
tmux send-keys  C-c
tmux send-keys "/home/iliad/.local/bin/ngrok start-all" C-m

tmux select-window -t $SESSION:1
tmux send-keys  C-c
tmux send-keys  C-c
tmux send-keys "# will start tmule etc" C-m 

# Set default window
tmux select-window -t $SESSION:0 
```


### /etc/rc.local (entirely configured by https://github.com/marc-hanheide/setup-simple-openvpn)
```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -I INPUT -p tcp --dport 10014 -j ACCEPT

iptables -t nat -A POSTROUTING -s 192.168.2.0/24 -d 0.0.0.0/0 -o enp0s25 -j MASQUERADE
#default firewall in centos forbids these
iptables -I FORWARD -i eth0 -o tun0 -j ACCEPT
iptables -I FORWARD -i tun0 -o eth0 -j ACCEPT

#not sure if these are really necessary, they probably are the default.
iptables -t nat -P POSTROUTING ACCEPT
iptables -t nat -P PREROUTING ACCEPT
iptables -t nat -P OUTPUT ACCEPT
```


