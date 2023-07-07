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

# Wake-on-LAN (WOL)

Guacamole can send wake-on-lan magic packets to wake up sleeping computers before trying to connect. This allows you to use power-saving features but still connect remotely at any time. In order to set this up, first configure the BIOS of the target computer to enable WOL and then set this functionality up in the target machine's operating system. Many guides exist online discussing how to do this so I won't go into detail here.

With that done, test the WOL configuration by sending a magic packet from another computer (Linux example given). Put the target to sleep and then run the following commands to install and use wakeonlan. This must be done from the same network segment (VLAN) as it relies on broadcast traffic.

```
$ sudo apt-get update && sudo apt-get install wakeonlan
$ wakeonlan <target_mac_address>
```

If the target computer successfully wakes up, its WOL functionality is configured correctly.