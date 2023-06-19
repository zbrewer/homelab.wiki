I use [Proxmox VE](https://www.proxmox.com/en/proxmox-ve) as my primary bare metal hypervisor.

# Installation

Proxmox can be installed by downloading the ISO image from their [downloads](https://www.proxmox.com/en/downloads) page, writing it to removable media (such as a flash drive) and booting into the installer which walks you through the rest of the process.

After the basic install is complete, the web UI will be available at `https://<ip_address>:8006`. Before use, open the web UI and select the node itself in the left-hand panel. Then, on the node's page, select `Repositories` under the `Updates` heading and then press the `Add` button on the page that opens. Select `No-Subscription` in the dropdown and then confirm by pressing `Add`. This enables the No-Subscription Proxmox repository for home (free) use. The package list can then be updated and package updates installed. The system should now be ready for basic use.

# Configuration