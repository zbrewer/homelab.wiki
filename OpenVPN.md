OpenVPN is generally more challenging to setup than other VPN solutions and requires a lot of manual key management. It is also not as performant making it less than ideal for use as a general VPN for things like encrypting traffic on an untrusted network, getting around location-based restrictions, and accessing most internal resources remotely. That being said, there is one large advantage to OpenVPN that justifies the setup cost when used as a secondary or tertiary VPN: L2 bridging. Most VPNs operate at Layer 3 which only works for IP-based protocols. Anything that requires Layer 2 access (such as for device discovery) will not work on other VPNs while a L2 bridge/ethernet bridge/TAP connection with OpenVPN can provide this functionality.

My specific use case involves accessing my Tablo (OTA TV streaming device) remotely; however, other L2 use cases should work too.

> Note: some client devices, such as Android phones and Chromebooks, can't connect to a TAP device and therefore can't take advantage of this setup. That being said, Linux and Windows laptops can which still provides sufficient functionality.

# Prerequisites

### OS Setup

This guide assumes installation on a fresh Ubuntu Server (specifically 22.04) install. In my case, I used a VM running on Proxmox as the OpenVPN server itself and a CT on Proxmox as the machine hosting the certificate authority (more about that below). A vanilla install of Ubuntu on both works as a starting point. They should also be configured to static IP addresses on a `VPN` VLAN/Subnet.

With the basic install completed, non-root users should be added to both for managing their respective services. The usernames can generally be whatever you want although `openvpn` works well for the OpenVPN server. These users can be given `sudo` access as well. The commands for this are:

```
# adduser <username>
# usermod -aG sudo <username>
```

The Ubuntu Firewall should also be enabled to provide some basic hardening of the machines. If SSH access is important that should be allowed through the firewall as well. The steps to see available applications, allow SSH, enable the firewall, and finally see its status are:

```
$ sudo ufw app list
$ sudo ufw allow OpenSSH
$ sudo ufw enable
$ sudo ufw status
```

A more detailed guide (that I used when setting this up initially) can be found [here](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-20-04).

### Certificate Authority

### DDNS Server

# Installation

### Server Installation

### Firewall Setup

# Client Configuration