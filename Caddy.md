# Installation

Follow the [install instructions](https://caddyserver.com/docs/install) on the Caddy website. The static binary method using the [Cloudflare binary](https://caddyserver.com/download?package=github.com%2Fcaddy-dns%2Fcloudflare) will be needed if a DNS ACME challenge with Cloudflare will be needed. The specific [instructions](https://caddyserver.com/docs/running#manual-installation) for manual installation include steps to set up Caddy as a systemd service so it starts at boot.

# Upgrade

Run `caddy upgrade` to update.