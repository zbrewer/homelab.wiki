# Installation

[Homepage](https://gethomepage.dev/latest/) can be installed via the [instructions on their website](https://gethomepage.dev/latest/installation/docker/) and the specific Docker Compose file I use is located [here](https://github.com/zbrewer/homelab/blob/main/configs/docker/homepage/docker-compose.yaml). Note that the config path specified in the compose file (and the icons path, if specified in the `volumes` block for local icons) must already exist before starting the container.

# Configuration

The configuration files are written in YAML and located in the config directory specified in the compose file. My configs are [here](https://github.com/zbrewer/homelab/tree/main/configs/homepage) although it should be noted that the [instructions on the homepage website](https://gethomepage.dev/latest/widgets/) will need to be followed to set some of the widgets back up, primarily by setting up API keys. The `icons` directory may also need to be populated with required icons.

See the [documentation here](https://gethomepage.dev/configs/services/#icons) for built-in icon support.