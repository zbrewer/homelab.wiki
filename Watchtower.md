[Watchtower](https://containrrr.dev/watchtower/) is a Docker app that updates other running Docker apps automatically.

# Installation

The install is very simply. Since no bind mounts/host data is needed it can be deplyed directly in Portainer using [this Docker Compose file](https://github.com/zbrewer/homelab/blob/main/configs/docker/watchtower/docker-compose.yaml). The only change relative to the file specified on their website is specifying the timezone.