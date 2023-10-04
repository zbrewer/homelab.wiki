[Automatic Ripping Machine](https://github.com/automatic-ripping-machine/automatic-ripping-machine) (ARM for short) enables quick and easy ripping of media content from optical disks.

# Prerequisites for Installation on Proxmox

Installing on bare metal is relatively simple - all that is needed is a CD, DVD, or Blu-Ray drive; however, installing in a virtualized environment is more challenging. These prerequisites exist for installing ARM in an Ubuntu Server VM running on Proxmox 8.

First, enable IOMMU on the server per the [instructions from the Proxmox wiki](https://pve.proxmox.com/wiki/PCI(e)_Passthrough#general_requirements). Pay special attention when [updating the kernel command line](https://pve.proxmox.com/wiki/Host_Bootloader#sysboot_edit_kernel_cmdline) to whether you are using Grub or Systemd-boot as your boot loader as the instructions are different. As a tip - ZFS installations will be using Systemd-boot.

With IOMMU enabled (and verified), use the following shell command to list all PCIe devices and their IOMMU group:

```
for d in /sys/kernel/iommu_groups/*/devices/*; do n=${d#*/iommu_groups/*}; n=${n%%/*}; printf 'IOMMU group %s ' "$n"; lspci -nns "${d##*/}"; done
```

In order for this to work with ARM - a dedicated SATA controller is needed for the optical drive(s) that will be used and this controller needs to be in its own IOMMU group. If it isn't (as the case may be for an integrated controller), or if it has other devices attached, a new PCIe controller will likely need to be added.