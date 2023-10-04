[Automatic Ripping Machine](https://github.com/automatic-ripping-machine/automatic-ripping-machine) (ARM for short) enables quick and easy ripping of media content from optical disks.

# Prerequisites for Installation on Proxmox

Installing on bare metal is relatively simple - all that is needed is a CD, DVD, or Blu-Ray drive; however, installing in a virtualized environment is more challenging. These prerequisites exist for installing ARM in an Ubuntu Server VM running on Proxmox 8.

### Enabling and verifying IOMMU

First, enable IOMMU on the server per the [instructions from the Proxmox wiki](https://pve.proxmox.com/wiki/PCI(e)_Passthrough#_general_requirements). Pay special attention when [updating the kernel command line](https://pve.proxmox.com/wiki/Host_Bootloader#sysboot_edit_kernel_cmdline) to whether you are using Grub or Systemd-boot as your boot loader as the instructions are different. As a tip - ZFS installations will be using Systemd-boot.

With IOMMU enabled (and verified), use the following shell command to list all PCIe devices and their IOMMU group:

```
for d in /sys/kernel/iommu_groups/*/devices/*; do n=${d#*/iommu_groups/*}; n=${n%%/*}; printf 'IOMMU group %s ' "$n"; lspci -nns "${d##*/}"; done
```

In order for this to work with ARM - a dedicated SATA controller is needed for the optical drive(s) that will be used and this controller needs to be in its own IOMMU group. If it isn't (as the case may be for an integrated controller), or if it has other devices attached, a new PCIe controller will likely need to be added.

### Preparing Device

With IOMMU set up, a few more steps will likely need to be completed before PCIe passthrough can be used. These steps are generally outlined on the Proxmox wiki [here](https://pve.proxmox.com/wiki/PCI(e)_Passthrough#_host_device_passthrough).

In order to make sure that the SATA controller is able to be reset properly by the guest VM, and that the host doesn't depend on it for some reason, we must make sure that it isn't used by the host at all. First, run `lspci -nnk` and identify the SATA controller that you'd like to use.

Check the `Kernel driver in use` field and see if it is used by any other devices. If it isn't, the entire driver can be blacklisted to prevent the host OS (Proxmox) from interacting with it. That can be done by adding `blacklist <driver_name>` to a new file in `/etc/modprobe.d/` where `<driver_name>` is the name of the driver you just found.

If, on the other hand, the driver is in use by some other device (like another SATA controller), you will need to force the device to use the `vfio-pci` driver instead to effectively blacklist the device itself. In order to do this, you will need the vendor and device IDs for the SATA controller (given in a `xxxx:yyyy` format). These are found in brackets after the device name in the output of the `lspci` command earlier or can be found with `lspci -n -s <device_address>` where `<device_address>` is the far left column from the earlier lspci command.

For example, if the output of `lspci -nnk` is (for the device we care about):

```
0d:00.0 SATA controller [0106]: ASMedia Technology Inc. ASM1062 Serial ATA Controller [1b21:0612] (rev 02)
        Subsystem: ASMedia Technology Inc. ASM1062 Serial ATA Controller [1b21:1062]
        Kernel driver in use: ahci
        Kernel modules: ahci
```

We can see that the `device_address` is `0d:00.0` and the `vendor:device id` is `1b21:0612` (which could also be found with `lspci -n -s 0d:00.0`). In this case, we can also see that the device is using the `ahci` driver.

With this information in hand, create a new file under `/etc/modprobe.d/`, such as `/etc/modprobe.d/vfio.conf` with the following contents:

```
options vfio-pci ids=<xxxx:yyyy>
softdep <driver_name> pre: vfio-pci
```

Replace `<xxxx:yyyy>` with the `vendor:device` ID pair found earlier and <driver_name> with the name of the driver being used (this line can be added multiple times if it ends up defaulting to other drivers before vfio-pci - multiple `vendor:device` IDs can also be separated with commas, if needed). For the example above, this looks like:

```
options vfio-pci ids=1b21:0612
softdep ahci pre: vfio-pci
```

Then, after saving the file, update the initramfs by running `update-initramfs -u -k all` and reboot.

After the system reboots, check that the driver in use is now `vfio-pci`. This can be done with `lspci -nnk` or with `lspci -nnk -s <device_address>` to just see the output for the device we care about (such as `lspci -nnk -s 0d:00.0` for the example above). The output should look something like this:

```
0d:00.0 SATA controller [0106]: ASMedia Technology Inc. ASM1062 Serial ATA Controller [1b21:0612] (rev 02)
        Subsystem: ASMedia Technology Inc. ASM1062 Serial ATA Controller [1b21:1062]
        Kernel driver in use: vfio-pci
        Kernel modules: ahci
```