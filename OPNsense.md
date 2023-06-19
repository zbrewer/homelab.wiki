# Hardware/Prerequisites



I use a virtualized [OPNsense](https://opnsense.org/) instance as my primary router/firewall. Virtualization allows me to utilize the hardware as more than just a firewall; for example, I can run a DNS server and UniFi controller on it as well. In addition, this allows me to take snapshots of the OPNsense VM for easy restore-ability if something goes wrong when changing configurations. That being said, there are downsides to this approach well documented on the internet such as taking down the entire network (router) whenever the host needs to reboot.

Specifically, I am running OPNsense on a [Project TinyMiniMicro node: a Lenovo M920q](https://forums.servethehome.com/index.php?threads/lenovo-thinkcentre-thinkstation-tiny-project-tinyminimicro-reference-thread.34925/). Inside I have 16GB of RAM, an Intel i7-8700T processor (6c, 12t), and a 512 GB m.2 SSD. This is not only a physically compact machine but its power draw is relatively low and, under normal circumstances, it is relatively quiet.

In addition to the basic components, I chose the M920q (or the M720q) due to the fact that it can support up to a PCIe 3.0 x8 slot. This requires a proprietary riser (P/N 01AJ940) but it is readily available on eBay. Details are given on the STH forums [here](https://forums.servethehome.com/index.php?threads/lenovo-thinkcentre-thinkstation-tiny-project-tinyminimicro-reference-thread.34925/). This allowed me to install a Mellanox ConnectX-3 dual 10G SFP+ NIC and use one port for the LAN connection and one for WAN. Specifically, I went with an MCX312B (the pro model) but a MCX312A or any of the vendor-branded versions of either would also work fine. These cards both require custom baffles to secure to the back of the chassis but STL files for 3D printed parts are available on Thingiverse ([MCX312A](https://www.thingiverse.com/thing:5859788), [MCX312B](https://www.thingiverse.com/thing:5869388)).

The Mellanox (and other) 10G NICs do tend to run a bit hot so following the instructions for temperature monitoring on the [Telegraf](https://github.com/zbrewer/homelab/wiki/Telegraf) page is recommended. That being said, the maximum junction temperature for these NICs is **105dC** so as long as they are operating below that they should be fine. Do note too that copper transceivers will generate more heat than DACs or fiber.

Finally, I use OPNsense to segment my network into multiple VLANs so the LAN interface on the Mellanox card must be VLAN aware in Proxmox. This requires a bit of extra configuration to make sure that the correct VLAN IDs are available. See the instructions on the [Proxmox page](https://github.com/zbrewer/homelab/wiki/Proxmox#mellanox-nic) for more details.

# Installation