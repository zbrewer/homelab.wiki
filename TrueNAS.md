# Overview

I use TrueNAS Scale as my primary NAS. While it is capable of hosting some apps (through modified Kubernetes), I think Proxmox and other solutions are better suited to this task. Instead, I use TrueNAS solely for storage, storage access (Samba), and data backups.

# Installation (Bare Metal)

The ISO for installation can be downloaded from the [TrueNAS website](https://www.truenas.com/truenas-scale/) and written to removable media such as a flash drive. Before booting and installing TrueNAS, it might be a good idea to physically disconnect any drives that contain data that you don't want to lose (such as an existing pool). It should also be noted that a single boot drive can be used or TrueNAS can mirror the installation on multiple for redundancy.

# Configuration

### Create Pool

### Import Existing Pool

### Samba

### Samba Permissions

### Cloud Sync (Backblaze B2)

### Cloud Sync Restore Instructions (Backblaze B2)

### UPS (NUT) Integration

First, set up NUT on a Raspberry Pi per the instructions [here](https://github.com/zbrewer/homelab/wiki/Network-UPS-Tools-(NUT)). Next go to `System Settings > Services` in the left hand menu and click on the configure icon next to `UPS`.

Set the `Identifier` which is the name that was set when configuring NUT. For example, it would be `truenas-ups` if the command `upsc truenas-ups@localhost` is what it used to get the UPS status on the Raspberry Pi. The `UPS Mode` should be set to `Slave`, the `Remote Host` should be set to the IP address of the Raspberry Pi, the `Remote Port` should be `3493`, and the `Port or Hostname` option should be set to `auto`. Finally, the `Monitor User` and `Monitor Password` should be set to those configured when setting up NUT on the Raspberry Pi.

From here, the shutdown behavior can be configured. I like to set the `Shutdown Mode` to `UPS goes on battery`, the `Shutdown Timer` to `60` (this is measured in seconds), and the `Shutdown Command` to `/sbin/shutdown -h`.

Save this and, from the `Services` page, click the slider next to `UPS` to ensure it is running and tick the `Start Automatically` box to ensure that it starts at boot.

At this point, the UPS integration should be successfully configured but you can unplug the UPS for 60s and wait to see if the TrueNAS box successfully starts to shut down.

### Data Protection

These are all configured under the `Data Protection` tab. In addition to the cloud sync tasks (described above) I have the following set up:
* Scrub task at 00:00 on Sunday (weekly)
* Periodic snapshot at 00:00 every day (keep for 2 weeks)
* S.M.A.R.T. Tests on all disks
    * Short test at 00:00 on Saturday
    * Long test at 00:00 on day 1 of the month