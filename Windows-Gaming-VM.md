Setup for a Windows 11 VM running in Proxmox that can be used for self-hosted "cloud" gaming.

# Prerequisites for Installation on Proxmox

This relies on using PCIe passthrough to provide the VM with access to a dedicated GPU installed in the host. When set up in this manner, the GPU can't be used for other functions including host console output. The gaming VM will also need a sufficient amount of RAM and storage which may put constraints on the host. With that out of the way, here are the necessary steps. This is based on this [Gaming VM Guide](https://forum.proxmox.com/threads/windows-11-vm-for-gaming-setup-guide.137718/) on the Proxmox forums and the Craft Computing headless GPU in a VM instructions [here](https://drive.google.com/drive/folders/1W4Qf0woR3vnaDQB60ope-YvZ1X2TwiUB).

### Enabling and verifying IOMMU

First, enable IOMMU on the server per the [instructions from the Proxmox wiki](https://pve.proxmox.com/wiki/PCI(e)_Passthrough#_general_requirements). Pay special attention when [updating the kernel command line](https://pve.proxmox.com/wiki/Host_Bootloader#sysboot_edit_kernel_cmdline) to whether you are using Grub or Systemd-boot as your boot loader as the instructions are different. As a tip - ZFS installations will be using Systemd-boot.

With IOMMU enabled (and verified), use the following shell command to list all PCIe devices and their IOMMU group:

```
for d in /sys/kernel/iommu_groups/*/devices/*; do n=${d#*/iommu_groups/*}; n=${n%%/*}; printf 'IOMMU group %s ' "$n"; lspci -nns "${d##*/}"; done
```

In order for this to work for GPU passthrough, the GPU must be in its own IOMMU group (it can be in the same group as its audio device, which is often split out separately, and potentially a PCI controller).

### Preparing Device

With IOMMU set up, a few more steps will likely need to be completed before PCIe passthrough can be used. These steps are generally outlined on the Proxmox wiki [here](https://pve.proxmox.com/wiki/PCI(e)_Passthrough#_host_device_passthrough).

In order to make sure that the GPU is able to be reset properly by the guest VM, and that the host doesn't depend on it for some reason, we must make sure that it isn't used by the host at all. First, run `lspci -nnk` and identify the GPU that you'd like to use.

Check the `Kernel driver in use` field and see if it is used by any other devices. If it isn't, the entire driver can be blacklisted to prevent the host OS (Proxmox) from interacting with it. That can be done by adding `blacklist <driver_name>` to a new file in `/etc/modprobe.d/` where `<driver_name>` is the name of the driver you just found. This is the most common case and a new file can likely be created such as `/etc/modprobe/modprobe.d/` with the following contents:

```
blacklist nvidiafb
blacklist nouveau
blacklist nvidia*
```

If, on the other hand, the driver is in use by some other device (like another GPU that is used by the host), you will need to force the device to use the `vfio-pci` driver instead to effectively blacklist the device itself. These instructions can be found on the Wiki page for [setting up ARM](https://github.com/zbrewer/homelab/wiki/Automatic-Ripping-Machine) as it is a much more likely scenario for SATA controllers.

With the drivers blacklisted, update the initramfs by running `update-initramfs -u -k all` and reboot (it may be prudent to run `update-initramfs -u` in order to avoid updating older/fallback kernel versions until you are confident in the changes you have made).

After the system reboots, check that the driver in use is now missing (if all drivers were blacklisted) or that it is `vfio-pci`. This can be done with `lspci -nnk` or with `lspci -nnk -s <device_address>` to just see the output for the device we care about.

### VM Setup
