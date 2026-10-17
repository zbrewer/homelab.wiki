This wiki contains documentation for the setup of my homelab, namely how to install and configure services, which are listed below.

# [Update Instructions](https://github.com/zbrewer/homelab/wiki/Updates)

# Services

### Hypervisors/Container Hosting

* [Proxmox](https://github.com/zbrewer/homelab/wiki/Proxmox): Primary bare-metal hypervisor.
* [Docker](https://github.com/zbrewer/homelab/wiki/Docker): Container hosting.

### Networking Infrastructure

* [OPNsense](https://github.com/zbrewer/homelab/wiki/OPNsense): Primary firewall.
* [Brocade ICX-7250](https://github.com/zbrewer/homelab/wiki/Brocade-ICX-7250): Primary switch.
* [UniFi Controller](https://github.com/zbrewer/homelab/wiki/Unifi-Controller): Controller application for WiFi APs.
* [~~Omada Controller~~](https://github.com/zbrewer/homelab/wiki/Omada-Software-Controller): This is informational only as I currently use UniFi APs.
* [Pi-Hole](https://github.com/zbrewer/homelab/wiki/Pi%E2%80%90Hole): Ad-blocking DNS server.
* [Caddy](https://github.com/zbrewer/homelab/wiki/Caddy): Reverse proxy. Used to allow secure access to internal resources.

### Identity Management

* [Authentik](https://github.com/zbrewer/homelab/wiki/Authentik): Centralized identity management system.

### VPNs

* [Wireguard](https://github.com/zbrewer/homelab/wiki/Wireguard): Highest performance and medium setup complexity. Used as primary VPN on core devices (phone & laptop).
* [Tailscale](https://github.com/zbrewer/homelab/wiki/Tailscale): Extremely easy to setup and configure which makes it ideal for installation on a wide range of devices. It does require trusting Tailscale to manage network nodes although [Headscale](https://github.com/juanfont/headscale) provides a self-hosted alternative. Slightly slower/less efficient than pure Wireguard due to user-space implementation (v.s. kernel-space) but it's getting better.
* [OpenVPN](https://github.com/zbrewer/homelab/wiki/OpenVPN): Low performance but widely supported. Used for L2 bridging capability. Most complex setup.

### Storage

* [TrueNAS](https://github.com/zbrewer/homelab/wiki/TrueNAS): Primary storage solution. Provides a nice UI for managing storage features easily (backups, snapshots, ZFS pool scrubs, etc.).
* [TrueCommand](https://github.com/zbrewer/homelab/wiki/TrueCommand): Centralized management dashboard for TrueNAS systems.

### Container Management

* [Watchtower](https://github.com/zbrewer/homelab/wiki/Watchtower): Automatic container updating.
* [Portainer](https://github.com/zbrewer/homelab/wiki/Portainer): Container management web interface.

### Monitoring & Alerting

* [Grafana/InfluxDB](https://github.com/zbrewer/homelab/wiki/Monitoring-Stack): Monitoring dashboard (Grafana) and backing time-series datastore (InfluxDB).
* [Telegraf](https://github.com/zbrewer/homelab/wiki/Telegraf): Supports sending a vide array of data to monitoring databases. Extremely useful when there is no built-in support for exporting monitoring data. Primarily used with InfluxDB as data sink.
* [Network UPS Tools](https://github.com/zbrewer/homelab/wiki/Network-UPS-Tools-(NUT)): Monitoring and management of uninterruptible power supplies (UPSs) that don't include their own networking features.
* [Eaton UPS](https://github.com/zbrewer/homelab/wiki/Eaton-UPS): Specific monitoring/alerting configs relating to my Eaton UPS and its SNMP interface.
* [Mesh-Mini](https://github.com/zbrewer/homelab/wiki/Mesh%E2%80%90Mini-(MeshCommander)): Intel vPro management.
* [Uptime Kuma](https://github.com/zbrewer/homelab/wiki/Uptime-Kuma): Uptime monitoring and alerting.
* [Pushover](https://github.com/zbrewer/homelab/wiki/Pushover): Notifications platform.

### Media

* [Plex](https://github.com/zbrewer/homelab/wiki/Plex): Media server.
* [Tautulli](https://github.com/zbrewer/homelab/wiki/Tautulli): Statistics and monitoring for Plex.
* [Automatic Ripping Machine](https://github.com/zbrewer/homelab/wiki/Automatic-Ripping-Machine): Rip movies, music, etc. from optical media automatically.
* [Tablo on Plex](https://github.com/zbrewer/homelab/wiki/Tablo-on-Plex): View live, OTA, TV on Plex from a Tablo tuner.

### Remote Desktop

* [Guacamole](https://github.com/zbrewer/homelab/wiki/Guacamole): Clientless (entirely in the browser) remote desktop gateway. Supports RDP, VNC, and SSH.
* [Sunshine & Moonlight](https://github.com/zbrewer/homelab/wiki/Sunshine-&-Moonlight): High-performance remote desktop for applications where image quality and latency are more critical. The canonical use-case is for video game streaming but it is useful for other tasks like photo editing as well.

### Wake-on-LAN
* [UpSnap](https://github.com/zbrewer/homelab/wiki/UpSnap-(WoL)): Web app for sending WoL packets.

### Home Automation
* [Home Assistant](https://github.com/zbrewer/homelab/wiki/Home-Assitant): Home automation platform.
* [Home Assistant Kiosk](https://github.com/zbrewer/homelab/wiki/Home-Assistant-Kiosk): Setting up a Surface Pro 3 as a Home Assistant control kiosk.
* [Xcel Energy Monitoring](https://github.com/zbrewer/homelab/wiki/Xcel-Smart-Meter): Monitor electrical usage from my smart meter.
* [Wyze Bridge](https://github.com/zbrewer/homelab/wiki/Wyze-Bridge): Web interface and local streams for Wyze cameras.
* [~~Homebridge~~](https://github.com/zbrewer/homelab/wiki/Homebridge): Bridge Nest devices (using Homebridge Nest) to Home Assistant.

### User Apps

* [Code-Server](https://github.com/zbrewer/homelab/wiki/Code-Server): VS Code editor in the browser.
* [Firefox](https://github.com/zbrewer/homelab/wiki/Firefox): Browser in a browser. Useful when needing to access a site from a different computer, to get around internet browsing restrictions (as long as VPNs aren't blocked), etc.
* [Homepage](https://github.com/zbrewer/homelab/wiki/Homepage): Convenient landing page providing links to other services running in my homelab.
* [Vikunja](https://github.com/zbrewer/homelab/wiki/Vikunja): Project management and to-do lists.
* [Speedtest](https://github.com/zbrewer/homelab/wiki/Speedtest): Self-hosted speedtest.
* [Actual Budget](https://github.com/zbrewer/homelab/wiki/Actual-Budget): Budgeting and financial tool.
* [Wiki.js](https://github.com/zbrewer/homelab/wiki/Wiki.js): Self-hosted wiki.
* [Your Spotify](https://github.com/zbrewer/homelab/wiki/Your-Spotify): Spotify listening statistics.
* [Calibre Web Automated](https://github.com/zbrewer/homelab/wiki/Calibre-Web-Automated): Web-based e-book library and management platform.
* [Snapp](https://github.com/zbrewer/homelab/wiki/Snapp): URL shortener.
* [Bento PDF](https://github.com/zbrewer/homelab/wiki/Bento-PDF): PDF tools.
* [Mazanoke](https://github.com/zbrewer/homelab/wiki/Mazanoke): Image resizing tools.
* [ConvertX](https://github.com/zbrewer/homelab/wiki/ConvertX): File type conversion tools.
* [IT Tools](https://github.com/zbrewer/homelab/wiki/IT-Tools): Lots of small, useful, utilities.
* [Redlib](https://github.com/zbrewer/homelab/wiki/Redlib): Alternative frontend for Reddit.

### Amateur Radio
* [Ham Clock](https://github.com/zbrewer/homelab/wiki/Ham-Clock): Browser-based dashboard for ham radio operators.
* [Wavelog](https://github.com/zbrewer/homelab/wiki/Wavelog): Self-hosted contact logging software with integration support for popular online platforms.

### Virtual Desktops
* [Cloud Gaming VM](https://github.com/zbrewer/homelab/wiki/Windows-Gaming-VM): Play games running on a remote VM hosted on Proxmox.

### Management
* [Ansible](https://github.com/zbrewer/homelab/wiki/Ansible): Task automation.

# Hardware
* [Supermicro X10SDV-4C-TLN2F](https://github.com/zbrewer/homelab/wiki/Supermicro-X10SDV%E2%80%904C%E2%80%90TLN2F): Xeon D-1500 series motherboard for primary NAS.