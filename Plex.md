I installed Plex in an unprivileged container in Proxmox in order to isolate it from the rest of my services and network. The host Proxmox server required some initial configuration in order to provide media files and other capabilities as described below. Note that these steps prevent snapshots of the container from being taken and do open up some permissions on the host Proxmox machine for the container/guest. That being said, this is still preferable to running an unprivileged container. If mounting the SMB share directly in the guest is acceptable, a VM can be used instead of a container and PCI passthrough can provide GPU access for hardware transcoding (SR-IOV must be supported by the GPU in order to still use it in the host or in other VMs).

# Host Setup

### Networking

The host NIC is connected to a trunk port and has access to, at a minimum, the `servers` and `DMZ` VLANs. This will allow the Plex server to be placed on the `DMZ` VLAN while other services can run on `servers`. Furthermore, firewall rules, or some other method, must allow access to the Samba share containing media files. This share will be mounted in the host to prevent any direct access from the Plex CT to non-DMZ networks.

### Samba Share Mounting

The `media` SMB share will be mounted in the host at `/mnt/bindmounts/media` and this directory must first be created. A new group with access to the directory must also be created. This group can be called `media-readers` and should have a GID greater than 100000 since Proxmox CT group IDs map into the host as the guest GID + 100000. In this example, I assigned the GID 101000. These steps can be accomplished with the following commands:

```
$ mkdir /mnt/bindmounts
$ mkdir /mnt/bindmounts/media
$ groupadd -g 101000 media-readers
```

From there, `/etc/fstab` must be edited to contain the following lines (at the end of the file):

```
# Mount the media CIFS share for use by Plex
//10.0.20.10/media /mnt/bindmounts/media cifs ro,credentials=/root/.media_credentials,uid=root,gid=media-readers,file_mode=0550,dir_mode=0550,x-systemd.after=network-online.target,x-systemd.automount 0 0
```

This specifies the server address (10.0.20.10 in the example above), the share name (media), the mount location (the directory that was created above), the fact that this is a cifs/Samba share, specifies that it should be mounted as read only (ro instead of rw), provides the location of a file with the credentials to use, specifies the user and root that own the mounted directory, specifies the unix file permissions, specifies that the mount shouldn't be attempted until after the network is online (prevents mount errors at boot), and specifies that the mount should happen automatically.

After the fstab is edited, the credentials file specified (`/root/.media_credentials` in the above example) should be created. Since this contains the login credentials for the Samba server, read permissions should be limited. The contents of this credentials file should be formatted as below (with `<username>` and `<password>` replaced by the appropriate values).
```
username=<username>
password=<password>
```

At this point, the `mount -a` command can be run to try to mount the SMB share. Listing the directory contents of the media directory should now work, and `ls -l /mnt/bindmounts` should show the ownership and permissions set in fstab. Rebooting can also be tested to ensure that the mount is created automatically, as expected.

# Client Setup

# Installation

# Hardware Transcoding

# Local Access with VLANs