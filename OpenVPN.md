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

As alluded to earlier, a certificate authority is needed to serve as the root source of trust. While it is possible to use the same machine as the OpenVPN server for this, there are some security implications to doing that. Instead, a separate machine (or container in my case) should be used that can be powered-off when not actively signing keys.

The guide [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-ubuntu-20-04) describes the process of setting up a Certificate Authority in more detail but in general the steps are:

Install packages and setup directories (as a non-root user):
```
$ sudo apt-get update
$ sudo apt-get install easy-rsa
$ mkdir ~/easy-rsa
$ ln -s /usr/share/easy-rsa/* ~/easy-rsa/
$ chmod 700 ~/easy-rsa
$ cd ~/easy-rsa
$ ./easyrsa init-pki
```

Set the vars needed for the certificate authority by creating the `~/easy-rsa/vars` file with the following contents (edited as necessary):

```
set_var EASYRSA_REQ_COUNTRY    "US"
set_var EASYRSA_REQ_PROVINCE   "Colorado"
set_var EASYRSA_REQ_CITY       "Denver"
set_var EASYRSA_REQ_ORG        "Brewer"
set_var EASYRSA_REQ_EMAIL      "admin@brew.foo"
set_var EASYRSA_REQ_OU         "Family"
set_var EASYRSA_ALGO           "ec"
set_var EASYRSA_DIGEST         "sha512"
```

The following command can then be run from the `easy-rsa` directory to setup the CA. This will also ask for a password that will be used when signing certificates in the future.

```
$ ./easyrsa build-ca
```

The public and private keys can now be found at `~/easy-rsa/pki/ca.crt` and `~/easy-rsa/pki/private/ca.key` respectively.

### DDNS Server

In order to connect to the VPN remotely, the client config will eventually need to include the public IP of the OpenVPN server. While this IP could be used directly if it is a static IP or if it practically doesn't change, a DDNS setup will allow a (sub) domain to point to the public IP so that it doesn't have to be updated in the config whenever it changes and changes while you are away from the VPN server (and therefore don't know the new IP) don't break the configuration.

A DDNS server can be set up in a variety of ways including using the [OPNsense plugin](https://github.com/zbrewer/homelab/wiki/OPNsense#ddns-server).

# Installation

### Server Installation

### Firewall Setup

# Client Configuration