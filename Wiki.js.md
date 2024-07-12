I'm using [Wiki.js](https://js.wiki/) as a way to self-host a copy of this wiki containing all of my homelab instructions.

# Installation

Installation can be accomplished on Docker Compose using [the instructions from their website](https://docs.requarks.io/install/docker) or [my Docker Compose file](https://github.com/zbrewer/homelab/blob/main/configs/docker/wikijs/docker-compose.yaml). Be sure to set the `POSTGRES_PASSWORD` environment variable. Optionally, Authentik is easy to integrate with wiki.js for authentication [using the instructions here](https://docs.goauthentik.io/integrations/services/wiki-js/).