I use [Wavelog](https://www.wavelog.org/) as a self-hosted contact logging software for ham radio.

# Installation
I installed Wavelog using their instructions for [installing via Docker](https://github.com/wavelog/wavelog/wiki/Installation-via-Docker). Specifically, I created a new stack using Portainer and [this](https://github.com/zbrewer/homelab/blob/main/configs/docker/wavelog/docker-compose.yaml) Docker Compose file. Make sure to set the `MARIADB_PASSWORD` environment variable.

Before visiting your new Wavelog instance in a browser, setup any reverse proxy that you will be using. Then visit this new URL to walk through the setup guide.