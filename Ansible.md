# Installation

Ansible can be installed in Ubuntu using apt: `sudo apt update && sudo apt install ansible`.

### Password-Protected Private Keys

In order to use password-protected private keys they will need to be added to ssh-agent so that Ansible can use them reliably. The result of these steps is that, when running a playbook, you will be prompted for the password associated with your private key. The command will then run without re-prompting for the next hour (the key timeout can be changed in the `~/.bashrc` `ssh-add` commands below.

The first step is to define a new systemd user service at `~/.config/systemd/user/ssh-agent.service` with the following contents:

```
[Unit]
Description=SSH key agent

[Service]
Type=simple
Environment=SSH_AUTH_SOCK=%t/ssh-agent.socket
ExecStart=/usr/bin/ssh-agent -D -a $SSH_AUTH_SOCK

[Install]
WantedBy=default.target
```

This will cause the `ssh-agent` to start automatically. In addition, the following will need to be appended to your `~/.bashrc` file (with the path to your private key updated as necessary):

```
# Setup ssh-add for Ansible so that private keys with passwords work correctly.
export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/ssh-agent.socket"
command -v ansible > /dev/null &&
            alias ansible='ssh-add -l > /dev/null || ssh-add -t 1h ~/.ssh/id_ed25519 2> /dev/null && ansible'
command -v ansible-playbook > /dev/null &&
            alias ansible-playbook='ssh-add -l > /dev/null || ssh-add -t 1h ~/.ssh/id_ed25519 2> /dev/null && ansible-playbook'
```