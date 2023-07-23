Below are update instructions for all services hosted in my homelab.

### Default

When not listed here, services are updated through the default package manager (such as apt for Debian and Ubuntu).

### UniFi Controller

Updated with a script available [here](https://community.ui.com/questions/UniFi-Installation-Scripts-or-UniFi-Easy-Update-Script-or-UniFi-Lets-Encrypt-or-UniFi-Easy-Encrypt-/ccbc7530-dd61-40a7-82ec-22b17f027776). In one line:

```
$ rm unifi-update.sh &> /dev/null; wget https://get.glennr.nl/unifi/update/unifi-update.sh && bash unifi-update.sh
```

### Pi-hole

```
$ pihole -up
```

### Caddy

```
$ caddy upgrade
```

### Plex

Updated with the normal package manager as long as the instructions [here](https://support.plex.tv/articles/235974187-enable-repository-updating-for-supported-linux-server-distributions/) are followed to enable repository updates on Linux.

### Docker Compose

Docker apps should generally be updated automatically with [Watchtower](https://github.com/zbrewer/homelab/wiki/Watchtower) every 24 hours. The following instructions are how to do this manually, if necessary.

Update a Docker compose stack created natively by ensuring that the image specified refers to the updated version (or something like the latest tag) and then running the following commands from the directory with the docker-compose.yml file:

```
$ docker compose pull
$ docker compose up -d
```

Stacks created through Portainer can be upgraded by using the `Update the stack` button under `Actions` on the stack edit page.

### Code Server

Update by re-running the install script as the user (not root):

```
$ curl -fsSL https://code-server.dev/install.sh | sh
```

Then reboot the container or restart the service.