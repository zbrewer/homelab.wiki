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

### Data Protection