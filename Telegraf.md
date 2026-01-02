Telegraf can export a variety of metrics to a variety of data sinks. In my homelab, I use it to export temperatures from Proxmox nodes to InfluxDB for inclusion on Grafana dashboards.

# Installation

### Lm-sensors

Before setting up Telegraf on a Proxmox node, make sure lm-sensors is installed and configured:

```
$ apt-get install lm-sensors
$ sensors-detect
```

Running `sensors` should now output sensor readings.

### Mellanox Firmware Tools

If installing on a node with a Mellanox NIC that should be monitored, Mellanox Framework Tools should also be installed and configured first. The install and initial configuration instructions can be found [here](https://enterprise-support.nvidia.com/s/article/getting-started-with-mellanox-firmware-tools--mft--for-linux).

> Note that if the Mellanox NIC being used isn't recognized by MFT (when the `mst start` command is run) you may have to use version **4.22.1-406-LTS** of MFT. Click on the `Archive Versions` tab in the MFT download center on Nvidia's website to find this version. See [this Reddit post](https://www.reddit.com/r/homelab/comments/18a0mzk/comment/ky81yf8/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button) for more details.
<br>
Also note that older versions of MFT use an outdated Makefile directive for the kernel modules: `EXTRA_CFLAGS`.
<br>
To fix this, first run the install script as normal. This will fail and the root cause will be `fatal error: nnt_ioctl.h: No such file or directory`.
<br>
Next, go to the DKMS directory, `/var/lib/dkms/kernel-mft-dkms/4.22.1` and delete the `build` directory there. Then, in the `source/mst_backward_compatibility` directory, modify the Makefile in all 3 subdirectories to replace `EXTRA_CFLAGS=` with `ccflags-y :=`.
<br>
Finally, run `dkms autoinstall`, which should now succeed. You can then re-run the mft install script with the `--without-kernel` flag to skip installing the kernal module (since that was just done). You should now be able to run `mft start` and use Mellanox Firmware Tools as normal.

In order to start at boot, copy the [mellanox-tools.service](https://github.com/zbrewer/homelab/blob/main/configs/telegraf/proxmox/mellanox_nic/mellanox-tools.service) file to the `/etc/systemd/system/` directory and run the following commands to load and enable the service at boot:

```
$ systemctl daemon-reload
$ systemctl enable --now mellanox-tools.service
```

### Telegraf

Install Telegraf on the Proxmox node with the following commands:

```
$ wget -q https://repos.influxdata.com/influxdata-archive_compat.key
$ echo '393e8779c89ac8d958f81f942f9ad7fb82a25e133faddaf92e15b16e6ac9ce4c influxdata-archive_compat.key' | sha256sum -c && cat influxdata-archive_compat.key | gpg --dearmor | tee /etc/apt/trusted.gpg.d/influxdata-archive_compat.gpg > /dev/null
$ echo 'deb [signed-by=/etc/apt/trusted.gpg.d/influxdata-archive_compat.gpg] https://repos.influxdata.com/debian stable main' | sudo tee /etc/apt/sources.list.d/influxdata.list
$ apt-get update
$ apt-get install telegraf
```

If using a Proxmox Version (9+) based on Debian 13 (Trixie) or newer, you'll want to use the new deb822 repository style (instead of the legacy `.list` files). Upgrading from the old repository style can also be done with the `apt modernize-sources` command. Installing telegraf using the new deb822 style would look like:

```
$ wget -q https://repos.influxdata.com/influxdata-archive_compat.key
$ echo '393e8779c89ac8d958f81f942f9ad7fb82a25e133faddaf92e15b16e6ac9ce4c influxdata-archive_compat.key' | sha256sum -c && cat influxdata-archive_compat.key | gpg --dearmor | tee /etc/apt/trusted.gpg.d/influxdata-archive_compat.gpg > /dev/null
$ cat > /etc/apt/sources.list.d/influxdata.sources << EOF
Types: deb
URIs: http://repos.influxdata.com/debian/
Suites: stable
Components: main
Signed-By: /etc/apt/trusted.gpg.d/influxdata-archive_compat.gpg
EOF
$ apt update
$ apt install telegraf
```

After installation, make sure the correct telegraf config file is copied over to `/etc/telegraf/telegraf.conf`. Make sure to replace the API token placeholder for InfluxDB with a token that has write permissions. Then run `systemd enable --now telegraf` to start telegraf and make sure it restarts at boot. Metrics should now be available in InfluxDB and viewable in the query builder.

**Note:** If exporting metrics from the Proxmox built-in external metric server integration and Telegraf, metric conflicts may exist (both try to write different values to the same metric for the same host). To avoid this, ensure that duplicate metrics aren't exported, set the `hostname` in `telegraf.conf` to overwrite the system hostname, or write data to different buckets.

If using telegraf to export Mellanox NIC temperatures on a node with the Mellanox Firmware Tools installed, copy the [sudoers file](https://github.com/zbrewer/homelab/blob/main/configs/telegraf/proxmox/mellanox_nic/telegraf-sudoers) to `/etc/sudoers.d/telegraf` in order to enable telegraf to have access to `mget_temp` without a password. The device ID in the `exec` command in the telegraf config might also have to be changed to match the installed device. Mellanox devices can be listed with `mst status` and the `exec` command can be tested from the command line with the new device ID before updating the telegraf config.

# Reload Config File

After making a change to the telegraf config, reload the service with `systemctl restart telegraf`.

# Updates

Updates are accomplished through the typical `apt` package management.