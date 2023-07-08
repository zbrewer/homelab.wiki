[Apache Guacamole](https://guacamole.apache.org/) is a clientless (operates completely in the browser) solution for remote desktop connections. This, along with its wide array of supported protocols (RDP, VNC, SSH, etc.) make it a good tool for remote management and some work. That being said, other solutions may work better for other types of remote access, such as gaming.

# Installation

Guacamole can be installed on Docker using Docker Compose. See the [guacamole-docker-compose](https://github.com/boschkundendienst/guacamole-docker-compose) GitHub project for additional documentation and examples.

Start off by creating a new `guacamole` directory to house the new Docker Compose stack. Inside of this directory, create a new directory called `init` that will be used to hold the database initialization script.

```
$ mkdir -p guacamole/init
$ cd guacamole
$ docker run --rm guacamole/guacamole /opt/guacamole/bin/initdb.sh --postgresql > ./init/initdb.sql
```

Now place the [docker-compose.yaml](https://github.com/zbrewer/homelab/blob/main/configs/docker/guacamole/docker-compose.yaml) file for the Guacamole stack in this `guacamole` directory and run it with `$ docker compose up -d`. This will create the database, all other directories, and start the stack.

Once it is running, navigate to `http://<docker-ip>:8080/guacamole` to visit the UI and login. The default username is `guacadmin` and the default password (which should be changed immediately) is also `guacadmin`.

# Use

### Windows

RDP must first be enabled on the host machine and appropriate ports opened on any firewalls. Once that is done, add a new connection to Guacamole.

The connection `Name` can be whatever you want it to be (descriptive name) but the `Protocol` should be `RDP`. Then, under the `Parameters` section, set the `Hostname` to the IP address of the remote computer and the port to the port in use (3389 by default).

Then, under `Authentication`, set the `Security mode` to `NLA` and check the `Ignore server certificate` box. Finally, in this same section, set the `Username` and `Domain` (leaving the `Password` blank will cause Guacamole to prompt for it at connection time).

The `Username` should either be the email address associated with the Microsoft Account used to login or the local username if using a local account. The `Domain` should be `MicrosoftAccount` if using a Microsoft Account or the comouter's hostname (in all caps) if using a local account.

There are several important caveats to make note of. First, the "Home" edition of Windows doesn't support remote connections so a higher SKU like Pro or Education is needed. Second, make sure the user that will be used is listed as allowing remote connections in the Windows settings on the host. Third, if the remote user is the same as the local user, the remote connection will "take over" and the local connection will change to the lock screen; however, all running applications will remain open. This leads to a seamless transition. On the other hand, if a new user is signed in remotely, the local user will be notified and, if they accept, will be signed out so the remote user can be signed in instead.

Finally, if using a Microsoft Account and the password isn't being accepted, make sure that it has been used to log in to the computer since the last time it was changed online. This can be done by just unlocking the computer with the password (as opposed to the PIN) from the lock screen. This will cause it to be cached locally and accepted for RDP connections.

# Wake-on-LAN (WoL)

Guacamole can send wake-on-lan magic packets to wake up sleeping computers before trying to connect. This allows you to use power-saving features but still connect remotely at any time.

### Prerequisites

In order to set this up, first configure the BIOS of the target computer to enable WoL and then set this functionality up in the target machine's operating system. Many guides exist online discussing how to do this so I won't go into detail here.

With that done, test the WoL configuration by sending a magic packet from another computer (Linux example given). Put the target to sleep and then run the following commands to install and use wakeonlan. This must be done from the same network segment (VLAN) as it relies on broadcast traffic.

```
$ sudo apt-get update && sudo apt-get install wakeonlan
$ wakeonlan <target_mac_address>
```

If the target computer successfully wakes up, its WoL functionality is configured correctly.

### WoL in Guacamole

With the target computer set up for WoL functionality and tested, Guacamole can now be configured.

Log in to Guacamole as an administrator and then go to `Settings > Connections` and click on the connection you would like to configure with WoL. Scroll down to the WoL section at the bottom of the connection settings page and tick the `Send WoL packet` box. Then fill in the MAC address of the target computer and set the `UDP port for WoL packet` to `9`. This is the "Discard Protocol" port meaning that it shouldn't be used by anything else and has lead to it becoming an unofficial WoL port.

Next, set the `Host boot wait time` to something reasonable. This is the wait time (in seconds) between waking up the computer and trying to connect. It allows the computer some time to wake up but setting a long timeout causes the user to have to wait and can be annoying. Setting this may require some trial and error but, if in doubt, set it to something relatively large (like 30 seconds).

Finally, if the Guacamole server and the target to be woken up are on the same network segment (VLAN), set the `Broadcast address for WoL packet` to `255.255.255.255`. Save the configuration, put the target computer to sleep, and try to connect from Guacamole. This should cause the target to wake up and Guacamole to establish a connection.

If, on the other hand, the Guacamole server and computer to be woken up are on different network segments (VLANs) then **use the target's IP address** as the `Broadcast address for WoL packet`. Add a firewall rule allowing the Guacamole server to send UDP traffic to the target on port 9 - this will let the WoL packet through. Also configure the router/DHCP server so the target computer has an IP reservation and tell it to create a static ARP table entry.

Now, with those things done, save all configurations and test Guacamole's WoL in the same way described above.

A little explanation about why this works:


real broadcast address for the subnet. This is the largest address in the subnet. For example, if the subnet is `10.0.0.0\16` then the broadcast address is `10.0.255.255` since the parts not masked out are maxed out. Similarly the broadcast address for `192.168.1.0\24` is `192.168.1.255`.

Sending the packet to the broadcast address ensures that it is delivered to all computers on the network. This is important because, once the computer is off/sleeping, it no longer has an L3 network connection (IP) and its entry in the ARP table of the router (this tells the router what MAC address is associated with each IP) will expire and be cleared out. As a result, the router doesn't know where the computer is (the MAC address for that IP) and therefore where to send the packet so we must send it everywhere.

On the other hand, if we are trying to route the WoL packet between networks, we need to send a packet to the specific IP address of the target so that it can be routed. 