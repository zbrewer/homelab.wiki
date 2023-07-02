Wireguard is a relatively easy to configure, performant VPN that is well supported across systems. For that reason, it is the primary VPN solution that I use for remote access to internal systems and encrypting traffic on untrusted networks.

# Prerequisites

### DDNS Server

In order to connect to the VPN remotely, the client config will need to include the public IP of the VPN server. While this IP could be used directly if it is a static IP or if it practically doesn't change, a DDNS setup will allow a (sub) domain to point to the public IP so that it doesn't have to be updated in the config whenever it changes and changes while you are away from the VPN server (and therefore don't know the new IP) don't break the configuration.

A DDNS server can be set up in a variety of ways including using the [OPNsense plugin](https://github.com/zbrewer/homelab/wiki/OPNsense#ddns-server).

### Host OS

I installed Wireguard on an Ubuntu Server VM running on Proxmox. This was a normal installation with only two notable features:

1. I assigned the VM's NIC to the VPN VLAN at provisioning time.
1. I provided the VM with a static IP address on the VPN VLAN subnet.

I could have set up the Wireguard server on my "router" using an OPNsense plugin; however, this would have meant dedicating the entire VPN VLAN to Wireguard (I wanted to share it with Tailscale and OpenVPN) and it would have meant allowing additional connections directly to the router/firewall machine. For these reasons, I decided to host the server on a separate VM instead.

# Installation

Start by installing the `wireguard` package and creating public/private keys:

```
$ sudo apt-get update
$ sudo apt-get install wireguard
$ sudo -i
$ cd /etc/wireguard
$ umask 077; wg genkey | tee privatekey | wg pubkey > publickey
```

Next, create a new Wireguard configuration file at `/etc/wireguard/wg0.conf`. It should contain:

```
[Interface]
Address = 10.0.200.13/32
ListenPort = 41194
PrivateKey = <private_key>
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -A FORWARD -o wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -D FORWARD -o wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o ens18 -j MASQUERADE
```