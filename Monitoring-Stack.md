My monitoring stack consists of Grafana with InfluxDB as the backing time-series datastore. They are hosted as a single Docker Compose stack.

# Installation

After Docker is installed on the host, copy the [monitoring](https://github.com/zbrewer/homelab/tree/main/configs/docker/monitoring) directory over including the docker-compose.yml, .env, and influxdb/config.yml files. Then run `docker compose up -d` from the directory with the docker-compose.yml file.

If necessary, the InfluxDB basic config can be recreated by running `$ docker run --rm influxdb:2.0 influxd print-config > config.yml` in the directory you would like to create it in. See the InfluxDB [Docker Page](https://hub.docker.com/_/influxdb) for more information.

# Configuration

The Grafana UI can be reached at `http://<docker-ip>:3000` and InfluxDB can be reached at `http://<docker-ip>:8086`.

First, go to the InfluxDB UI and complete the setup steps, specifying the organization and bucket names. Once complete, change the bucket retention policy to something like 30 days. From there, create an API key for Grafana with read permissions on the buckets to monitor.

Now, open the Grafana UI logging in with the default username of `admin` and password of `admin`. Change the password when prompted and then go to `Connections > Data Sources`, select `Add New Data Source`, and then select `InfluxDB`. The database can be set up with one of two query languages: the legacy InlfuxQL or the new Flux. A data source for each can be set up using the same API key, if desired.

### Flux

Select `Flux` as the query language and `http://influxdb:8086` as the URL, assuming the config here was used to set up InfluxDB and they are running on the same server. Set the token to the one generated in InfluxDB and the organization/default bucket to the ones created during InfluxDB setup. Save and test the configuration.

### Influx

Select `InfluxQL` as the query language and `http://influxdb:8086` as the URL, assuming the config here was used to set up InfluxDB and they are running on the same server. Add a custom HTTP header called `Authorization` with the value `Token <API token>` where `<API token>` is replaced by the token generated in InfluxDB. Set the database to the bucket that was created and the HTTP method to `GET`. Save and test the connection.