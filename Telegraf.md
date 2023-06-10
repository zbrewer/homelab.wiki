Telegraf can export a variety of metrics to a variety of data sinks. In my homelab, I use it to export temperatures from Proxmox nodes to InfluxDB for inclusion on Grafana dashboards.

# Installation

### Lm-sensors

Before setting up Telegraf on a Proxmox node, make sure lm-sensors is installed and configured:

```
$ apt-get install lm-sensors
$ sensors-detect
```

Running `sensors` should now output sensor readings.

# Mellanox Firmware Tools

If installing on a node with a Mellanox NIC that should be monitored, Mellanox Framework Tools should also be installed and configured first. The install and initial configuration instructions can be found [here](https://enterprise-support.nvidia.com/s/article/getting-started-with-mellanox-firmware-tools--mft--for-linux).

In order to start at boot, copy the [mellanox-tools.service](https://github.com/zbrewer/homelab/blob/main/configs/telegraf/hydrogen/mellanox-tools.service) file to the `/etc/systemd/system/` directory and run the following commands to load and enable the service at boot:

```
$ systemctl daemon-reload
$ systemctl enable --now mellanox-tools.service
```
```