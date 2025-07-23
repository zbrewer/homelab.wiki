I use Pi-hole as my ad-blocking DNS server with Unbound DNS (running on OPNsense) as my upstream DNS server.

# Installation

A normal, unprivileged, container based on Debian or Ubuntu Server can be created and updated on Proxmox for Pi-hole installation. This should be placed on the `Servers` VLAN and the firewall should be configured to allow access to the Pi-hole server's IP address over TCP/UDP port 53 from all client IP address ranges/networks.

Next, the installation instructions [here](https://docs.pi-hole.net/main/basic-install/) can be followed to complete the installation using the install script.

# Configuration

The Pi-Hole management console can be accessed at https://<pi-hole_ip_address>/admin.

### Upstream DNS Configuration

The upstream DNS server used by Pi-hole can be set on the `Setting > DNS` configuration page on the web UI. This should be set to the address of the Unbound DNS server if using both in conjunction. The `Use Conditional Forwarding` option on this page can also be checked, specifying the gateway IP address and the local network address space (such as `10.0.0.0/8`) in order to try to resolve hostnames in Pi-hole.

### Cross-Subnet Support

By default, the Pi-Hole will only respond to queries from the same subnet. In order to allow queries from all subnets, go to `Setting > DNS` in the Pi-Hole admin console and, under `Interface Settings` select `Respond only on interface eth0` or `Permit all origins`.

### Router/Client Setup

In order to use Pi-hole as the DNS resolver for client devices, they must be configured to use the Pi-hole as their DNS server. This can be done by specifying the Pi-hole's IP address on each client device in the network settings or by specifying it as the DNS server in the DHCP configuration on the DHCP server. DHCP clients will need to disconnect and reconnect to the network to pick up the changes.

### Adlists

The default adlist works fine but there are a few I prefer to enable instead (and disable the default):

* [OISD Blocklist](https://oisd.nl/) - a good general purpose blocklist
* [Developer Dan's Hosts](https://www.github.developerdan.com/hosts/) - some more aggressive and targeted lists


The main addresses to add for these are given below:

```
https://big.oisd.nl/
https://www.github.developerdan.com/hosts/lists/ads-and-tracking-extended.txt
```

Remember to `Tools > Update Gravity` after adding the adlists.

### Client Groups

Client groups can be configured so that the adlists which apply to certain clients can be specified more specifically.

First, add some groups, with whatever names you want, under the `Groups` tab. Then, go back to the `Adlists` page to assign adlists to the groups they should apply to. Finally, go to the `Clients` tab and add clients to the groups they should be in. A specific IP address can be specified or a subnet in CIDR notation. MAC addresses can only be used if the Pi-hole is also acting as the DHCP server.

### Whitelist

In order to allow basic shopping on Google search, a few URLs should be added to the whitelist on the `Domains` page. Specifically:

```
ad.doubleclick.net
adservice.google.com
googleadservices.com
```

### Forcing Pi-hole Use (for IoT Devices)

Some (typically IoT) devices have hard-coded DNS servers. In order to force these to use the Pi-hole, a forwarding rule can be created in OPNsense.

Under `Firewall > NAT > Port Forward`, add an entry with the interface set to the IoT VLAN interface (or the interface to which you would like the rule to apply), the protocol set to `TCP/UDP`, the source address/ports set to `*`, the destination set to `IoT net` (or appropriate), the destination port set to `53`, `Destination/Invert` enabled, the redirect target IP set to that of the Pi-hole, and the redirect target port set to `DNS` (53). Save the rule and apply. This will also automatically create the necessary firewall rule.

# Monitoring

Monitoring PiHole with InfluxDB and Grafana can be accomplished with the [avojak/pihole-influxdb-monitor](https://github.com/avojak/pihole-influxdb-monitor) GitHub project. This is a simple Docker container that reads statistics from PiHole(s) and published them to InfluxDB. It also includes a Grafana Dashboard configuration. Instructions are given in the README of that project but I'm running this as its own Docker Compose stack configured directly in Portainer for simplicity.

# High Availability

It is possible to run 2 instances of PiHole on separate hardware so that DNS queries continue to work when one instance goes offline. This is particularly useful in order to keep the network up when intentionally taking the primary PiHole offline for things like maintenance.

### Setup

First install PiHole on a second host following the instructions above.

After that, we need to ensure that the two configurations stay in sync. This can be done using [nebula sync](https://github.com/lovelaze/nebula-sync), or any similar tool that automatically uses PiHole's built-in teleporter to sync the two (or more) instances. This can run on a Docker host. See [my Docker Compose file here](https://github.com/zbrewer/homelab/blob/main/configs/docker/pihole-sync/docker-compose.yaml).

Two notes with Nebula sync:

1) An app password should  be used rather than the admin password. This can be enabled and set by going to `Settings > Web interface / API` and toggling the `Expert` mode on. Then click `Configure app password` to see and then enable the app password.
2) `webserver.api.app_sudo` will need to be enabled, at least on the replicas. See [here](https://github.com/lovelaze/nebula-sync?tab=readme-ov-file#app-passwords-and-authentication-errors) for instructions and details.

Next, install keepalived to handle the failover (`apt install keepalived`). This needs to be installed on both the primary and backup servers. Create a config file at `/etc/keepalived/keepalived.conf` and add the contents from [here](https://github.com/zbrewer/homelab/blob/main/configs/keepalived/pihole.conf). Note that the primary server should have its state set to `MASTER` and the backup should have its state set to `BACKUP`. The master should also have a higher priority. Configure the IP addresses, including the virtual IP address. Finally, set a password for `auth_pass` and make sure it is the same for both the primary and backup.

With the configuration file ready, run `systemctl enable keepalived` to enable the service on both servers. Check the status with `systemctl status keepalived` to make sure it is running. You may also need to verify the config file with `keepalived -t` which should print any errors.

Finally, run a DNS query against the virtual IP to ensure that it is working. For example `nslookup google.com <ip_addr>`. Shut down the master and make sure that still works. Reboot the master and shut down the backup. Make sure the query works. Assuming this all looks good, you can use the virtual IP ad the DNS IP on your network.
