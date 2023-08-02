[Authentik](https://goauthentik.io/) is an identity provider that provides centralized user authentication. This allows me to support SSO and centralized user management.

# Installation

Authentik can be installed on Docker Compose by following the instructions [here](https://goauthentik.io/docs/installation/docker-compose). This involves setting a few environment variables (password, secret key, ports, etc.) and downloading the latest Docker Compose file from their website. The guide includes instructions for configuring all environment variables; however, the config I use (with secrets redacted) can be found [here](https://github.com/zbrewer/homelab/blob/main/configs/authentik/env).

After initial installation and admin user setup (per the guide), Caddy can be redirected to point to the Authentik server as normal (see the example Caddyfile). This allows Authentik to be accessed via reverse proxy.