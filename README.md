# Ansible

Two playbooks:

- `local.yml` configures my local development environment: zsh, zsh autosuggestions, oh-my-zsh, tmux, nvm, node
  latest and node 20.10.
- `server.yml` sets up a fresh Ubuntu or Debian server for Docker apps (below).

## Server setup (`server.yml`)

What it does:

- updates the system and installs git, curl, and Docker Engine with the Compose plugin (from Docker's own apt
  repository);
- creates one admin user, asking for the name and a password of at least 12 characters when it starts, in the
  `sudo` and `docker` groups. It refuses system accounts such as `www-data` and `nobody`;
- turns off root login over SSH. Password login stays on; `-e ssh_password_login=false` makes logins key-only;
- turns on the firewall with only ports 22, 80 and 443 open, and fail2ban: a 1-hour ban after 5 failed SSH logins.

It doesn't make swap or deploy any app.

**Checks before root login goes off:**
- Before root login goes off, it opens a new SSH login as the admin user and runs `sudo` with the password you
  typed. If either fails, it stops, and root can still log in.
- It then checks the settings sshd will really use, for your address. If another rule would win, it undoes this
  run's change and stops.
- If you ever do get locked out, your provider's web console still takes the root password.

### First run

1. Install Ansible on your Mac: `brew install ansible`.
2. Let Ansible log in as root with your SSH key. This asks for the root password once:
   ```sh
   ssh-copy-id root@SERVER_IP
   ```
   The new user gets the same key. The login check and later runs use it, so this step is required.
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

It asks for the user name and password again and sets the password to what you type. Because the password is
hashed again each run, the user task always shows as changed. Run only one part with `--tags`: `base`, `docker`,
`user`, `ssh`, `firewall` or `fail2ban`.

### Good to know

- Docker publishes container ports past the firewall. Publish only what should be public.
- The password isn't saved anywhere. The server only gets its hash, plus the password itself for the `sudo` check.
  Type it at the prompt: `-e admin_password=...` would leave it in your shell history.
- Tested on a local Ubuntu 24.04 container (arm64) set up like a fresh cloud server, including cloud-init's
  `PasswordAuthentication yes` file:
  - a run through the real prompts;
  - afterwards root is refused, with its key and with its password;
  - the new user logs in with its password, uses sudo, and runs Docker containers;
  - a rerun as the new user, and the key-only switch;
  - a password containing `{{ }}` is taken literally;
  - the stops: a short password, `www-data` and `nobody`, `--tags ssh` before the user exists, and a rule elsewhere
    overriding the SSH settings (a rerun keeps the earlier settings, or puts them back).
