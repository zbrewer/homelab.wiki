[Vikunja](https://vikunja.io/) is a self-hosted app for managing projects and to-do lists. 

# Installation

Vikunja can be installed on Docker using Docker Compose using the [instructions found here](https://vikunja.io/docs/full-docker-example/). See also my [Docker Compose file](https://github.com/zbrewer/homelab/blob/main/configs/docker/vikunja/docker-compose.yaml).

Note that the `files` and `db` directories should already exist when before starting the compose stack and that the user with UID `1000` should have read/write access to them. If running Docker on a dedicated host/vm, your non-root user likely has this UID already (meaning that, if the directories were created as that user, there is nothing left to do). This can be checked with the `id -u username` shell command.

Also note that the variables in the Docker Compose file must be set. These can be done through the web interface under the `Environment Variables` section is using Portainer to setup this stack or in a `.env` file in the same directory. The passwords specified can be any (strong) passwords and the `VIKUNJA_SERVICE_JWTSECRET` can be generated with a random secret generator. One possible way to do this is with the following command: `openssl rand 60 | base64`. Finally, note that the `VIKUNJA_SERVICE_PUBLICURL` should be the **public** URL that will be used to access Vikunja. This is not the IP:port if you are using a reverse proxy. In my case, this is `https://todo.brew.foo`.