I'm using the [hamclock-docker](https://github.com/ChrisRomp/hamclock-docker) build by ChrisRomp to install Elwood Downey's Ham Clock in a Docker environment. This was done directly through Portainer without any local config files as Ham Clock is confugured through the UI at first startup.

# Installation
Ham Clock can be set up using [this](https://github.com/zbrewer/homelab/blob/main/configs/docker/hamclock/docker-compose.yml) Docker compose file. With that done, visit `http://dockerhost:8101/live.html` to view the web interface and configure Ham Clock. If the configuration prompt isn't there, visit `http://dockerhost:8100/restart` and then refresh the first page. This should cause Ham Clock to restart so you can enter the configuration wizard.

# Configuration
The main source for setup instructions will be the [Ham Clock User Guide](https://www.clearskyinstitute.com/ham/HamClock/HamClockKey.pdf).

That being said, the second setup page that asks about a `Cluster` deserves a bit more information. If you say yes to this prompt, you can enter a DXCluster address below to show live contacts. You'll want to find a nearby server from https://dxcluster.info/telnet/index.php#291 and put its address/port (in the left most column) in the fields on this setup page. Your callsign is the login.