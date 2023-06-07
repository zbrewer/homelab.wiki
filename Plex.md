# Host setup

I installed Plex in an unprivileged container in Proxmox in order to isolate it from the rest of my services and network.

### Networking

The host NIC is connected to a trunk port and has access to, at a minimum, the `servers` and `DMZ` VLANs. This will allow the Plex server to be placed on the `DMZ` VLAN while other services can run on `servers`. Furthermore, firewall rules, or some other method, must allow access to the Samba share containing media files. This share will be mounted in the host to prevent any direct access from the Plex CT to non-DMZ networks.

### Samba Share Mounting

The `media` SMB share will be mounted in the host at `/mnt/bindmounts/media` and this directory must first be created. A new group with access to the directory must also be created. This group can be called `media-readers` and should have a GID greater than 100000 since Proxmox CT group IDs map into the host as the guest GID + 100000. In this example, I assigned the GID 101000. These steps can be accomplished with the following commands:

```
$ mkdir /mnt/bindmounts
$ mkdir /mnt/bindmounts/media
$ groupadd -g 101000 media-readers
```

From there, `/etc/fstab` must be edited to contain the following line:

```
```

# Installation

