# Installation and Basic Config

Ansible can be installed in Ubuntu using apt: `sudo apt update && sudo apt install ansible`. A config directory, such as `~/ansible` should then be created and basic `inventory` and `ansible.cfg` files should be placed within it. For example, the following is a basic `ansible.cfg` (paths should be replaced as necessary):

```
[defaults]
inventory = ~/ansible/inventory
private_key_file = ~/.ssh/id_ed25519
```

A basic [inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html#intro-inventory) file might look like:

```
[group]
hostname ansible_user=username
```

### Password-Protected Private Keys

If you are using a password-protected private key(s), it will need to be added to ssh-agent so that Ansible can use it reliably. The result of these steps is that, when running a playbook, you will be prompted for the password associated with your private key. The command will then run without re-prompting for the next hour (the key timeout can be changed in the `~/.bashrc` `ssh-add` commands below.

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

### Testing

In order to see if your config is working and all hosts can be reached, use the `ansible all -m ping` command from your `~/ansible` directory. This will try to connect to each host and should print a success message for each. If it does, they are all reachable and you are ready to move on.