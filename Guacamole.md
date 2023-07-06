[Apache Guacamole](https://guacamole.apache.org/) is a clientless (operates completely in the browser) solution for remote desktop connections. This, along with its wide array of supported protocols (RDP, VNC, SSH, etc.) make it a good tool for remote management and some work. That being said, other solutions may work better for other types of remote access, such as gaming.

# Installation

Guacamole can be installed on Docker using Docker Compose. See the [guacamole-docker-compose](https://github.com/boschkundendienst/guacamole-docker-compose) GitHub project for additional documentation and examples.

Start off by creating a new `guacamole` directory to house the new Docker Compose stack. Inside of this directory, create a new directory called `init` that will be used to hold the database initialization script.

```
$ mkdir -p guacamole/init
$ cd guacamole
$ docker run --rm guacamole/guacamole /opt/guacamole/bin/initdb.sh --postgresql > ./init/initdb.sql
```

Now place the [docker-compose.yaml](https://github.com/zbrewer/homelab/blob/main/configs/docker/guacamole/docker-compose.yaml) file for the Guacamole stack in this `guacamole` directory and run it with `$ docker compose up -d`. This will create the database, all other directories, and start the stack.

Once it is running, navigate to `http://<docker-ip>:8080/guacamole` to visit the UI and login. The default username is `guacadmin` and the default password (which should be changed immediately) is also `guacadmin`.