I use [Proxmox VE](https://www.proxmox.com/en/proxmox-ve) as my primary bare metal hypervisor.

# Installation

Proxmox can be installed by downloading the ISO image from their [downloads](https://www.proxmox.com/en/downloads) page, writing it to removable media (such as a flash drive) and booting into the installer which walks you through the rest of the process.

After the basic install is complete, the web UI will be available at `https://<ip_address>:8006`. Before use, open the web UI and select the node itself in the left-hand panel. Then, on the node's page, select `Repositories` under the `Updates` heading and then press the `Add` button on the page that opens. Select `No-Subscription` in the dropdown and then confirm by pressing `Add`. This enables the No-Subscription Proxmox repository for home (free) use. The package list can then be updated and package updates installed. The system should now be ready for basic use.

# Configuration

### Mellanox NIC

Drivers should work out of the box for Mellanox ConnectX-3 NICs; however, there are a few things to be aware of. For starters, the [instructions on the Telegraf page](https://github.com/zbrewer/homelab/wiki/Telegraf) should be followed for installing Mellanox Firmware tools and monitoring NIC temperatures, if desired.

In addition, if using multiple VLANs with the Mellanox NIC, the "VLAN aware" option should be enabled for the bridge (not physical) network adapter. This will require a system reboot. After that, `/etc/network/interfaces` should be updated to specify only the VLANs needed for the same bridge interface. This is because the Mellanox ConnectX-3 can load a maximum of 128 VLANs at a time so the default configuration will cause it to fail to load any above VLAN 127.

The original file will look something like:
```
auto vmbr1
iface vmbr1 inet manual
        bridge-ports enp1s0
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094
```

And the updated file should look like (for example):
```
auto vmbr1
iface vmbr1 inet manual
        bridge-ports enp1s0
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 20,21,30,40,50,60,90,200,210,254,600,664-668
```

These instructions come from the guide [here](https://s55ma.radioamater.si/2021/01/25/proxmox-mellanox-connect-x3-some-vlans-not-working/) and will also require a reboot.

### InfluxDB Metric Collection

Proxmox includes native support for external metric servers. Specifically, InfluxDB 2 will be used for this purpose. This can be enabled by selecting `Datacenter` in the left-hand column (not the node specifically) and then selecting `Metric Server` in the next column over. From here, select `Add` and `InfluxDB` in the dropdown. The `Name` can be whatever you would like, the `Server` should be the IP address of the InfluxDB server, the `Port` should be the port number InfluxDB is configured with (typically 8086), and the `Protocol` should be `HTTP`. At this point, make sure `Enabled` is selected and fill in the `Organization` and `Bucket` from InfluxDB. Finally, create an API token in InfluxDB with write permissions in the bucket selected and copy that into the `Token` field. This should complete the setup.