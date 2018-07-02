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
*/1 * * * * /home/iliad/network-scripts/iptracker.sh -n iliad-forklift-1
*/5 * * * * /home/iliad/network-scripts/power-cycle.sh 

@reboot /usr/bin/tmux new-session -d -s "ngrok" /home/iliad/.local/bin/ngrok start-all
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


