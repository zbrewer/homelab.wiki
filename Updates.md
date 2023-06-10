Below are update instructions for all services hosted in my homelab.

### UniFi Controller

Updated with a script available [here](https://community.ui.com/questions/UniFi-Installation-Scripts-or-UniFi-Easy-Update-Script-or-UniFi-Lets-Encrypt-or-UniFi-Easy-Encrypt-/ccbc7530-dd61-40a7-82ec-22b17f027776). In one line:

```
$ rm unifi-update.sh &> /dev/null; wget https://get.glennr.nl/unifi/update/unifi-update.sh && bash unifi-update.sh
```

### Pi-hole

```
$ pihole -up
```

### Plex

Updated with the normal package manager as long as the instructions [here](https://support.plex.tv/articles/235974187-enable-repository-updating-for-supported-linux-server-distributions/) are followed to enable repository updates on Linux.