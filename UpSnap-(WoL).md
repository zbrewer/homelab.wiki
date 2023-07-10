[UpSnap](https://github.com/seriousm4x/UpSnap) is a web application for sending WoL magic packets. Since it sends to the network's broadcast address, it must be running on the same VLAN as the computers I want to wake up. For me, these are primarily on the `Users` VLAN so I created a new Docker host there to run it.

# Installation

Once Docker is set up on the correct network segment, place the [docker-compose.yaml](https://github.com/zbrewer/homelab/blob/main/configs/docker/upsnap/docker-compose.yaml) file in a new directory in the Docker tree. Create a `data` directory in the same parent and then start the container (`$ docker compose up -d`).