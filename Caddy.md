# Installation

Follow the [install instructions](https://caddyserver.com/docs/install) on the Caddy website. The static binary method using the [Cloudflare binary](https://caddyserver.com/download?package=github.com%2Fcaddy-dns%2Fcloudflare) will be needed if a DNS ACME challenge with Cloudflare will be needed. The specific [instructions](https://caddyserver.com/docs/running#manual-installation) for manual installation include steps to set up Caddy as a systemd service so it starts at boot.

# Configuration

Changes made to the `Caddyfile` can be applied by running `systemctl reload caddy`. Cloudflare configuration [instructions](https://github.com/caddy-dns/cloudflare) can be found on GitHub and general documentation can be found on the Caddy [website](https://caddyserver.com/). My specific config can be found [here](https://github.com/zbrewer/homelab/blob/main/configs/caddy/Caddyfile) but the API key placeholder must be replaced by a valid Cloudflare API key before use.

# Update

Run `caddy upgrade` to update.