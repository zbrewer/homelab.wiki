[UpSnap](https://github.com/seriousm4x/UpSnap) is a web application for sending WoL magic packets. Since it sends to the network's broadcast address, it must be running on the same VLAN as the computers I want to wake up. For me, these are primarily on the `Users` VLAN so I created a new Docker host there to run it.

# Installation

Once Docker is set up on the correct network segment, create a `data` directory for the container (likely under an `upsnap` parent directory) and edit the [docker-compose.yaml](https://github.com/zbrewer/homelab/blob/main/configs/docker/upsnap/docker-compose.yaml) file to point to this directory.

### OpenID Connect Authentication

I use [Authentik](https://github.com/zbrewer/homelab/wiki/Authentik) as my identity management provider and for SSO. This can be setup to work with UpSnap by logging into UpSnap as the admin user and navigating to `https://upsnap.domain/_/#/settings/auth-providers` (`https://wol.brew.foo/_/#/settings/auth-providers` for me). Login with the same admin credentials and configure the first `OpenID Connect` provider in the list. Now, create an Oauth2/OpenID provider and application in Authentik and set the redirect URI to `https://upsnap.domain/api/oauth2-redirect`. For me, this is `https://wol.brew.foo/api/oauth2-redirect`. Once you have finished setting up the provider, clicking on it will provide all of the URLs necessary to finish setting up the OpenID provider in UpSnap (set the name to something human readable).

You should now be able to login to UpSnap using Authentik, which will create the user using the username from Authentik. This user will initially have no permissions so log back into UpSnap as the admin and assign appropriate permissions to the new user(s).