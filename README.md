# Ansible

Two playbooks:

- `local.yml` configures my local development environment: zsh, zsh autosuggestions, oh-my-zsh, tmux, nvm, node
  latest and node 20.10.
- `server.yml` sets up a fresh Ubuntu or Debian server for Docker apps (below).

## Server setup (`server.yml`)

What it does:

- updates the system and installs git, curl, and Docker Engine with the Compose plugin (from Docker's own apt
  repository);
- creates one admin user, asking for the name and password when it starts, in the `sudo` and `docker` groups;
- turns off root login over SSH. Password login stays on; `-e ssh_password_login=false` makes logins key-only;
- turns on the firewall with only ports 22, 80 and 443 open, and fail2ban: a 1-hour ban after 5 failed SSH logins.

It doesn't make swap or deploy any app.

### First run

1. Install Ansible on your Mac: `brew install ansible`.
2. Let Ansible log in as root with your SSH key. This asks for the root password once:
   ```sh
   ssh-copy-id root@SERVER_IP
   ```
   The new user gets the same key, so later runs can log in too.
3. Run the playbook and answer its questions (user name, then the password twice):
   ```sh
   ansible-playbook -i "SERVER_IP," -u root server.yml
   ```
   Keep the comma after the IP: it makes a list of one server.
4. Log in as the new user: `ssh NAME@SERVER_IP`. If the last message says so, reboot once with `sudo reboot`.

### Later runs

Root can't log in any more, so connect as the admin user:

```sh
ansible-playbook -i "SERVER_IP," -u NAME --ask-become-pass server.yml
```

It asks for the user name and password again and sets the password to what you type. Run only one part with
`--tags`: `base`, `docker`, `user`, `ssh`, `firewall` or `fail2ban`.

### Good to know

- Docker publishes container ports past the firewall. Publish only what should be public.
- The password is hashed on your Mac and isn't saved anywhere. Don't pass it with `-e admin_password=...`, because
  that skips the hashing.
- Tested on a local Ubuntu 24.04 container (arm64) set up like a fresh cloud server:
  - root is refused afterwards, with its key and with its password;
  - the new user logs in with its password, uses sudo, and runs Docker containers;
  - a second run changes nothing.
