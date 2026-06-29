# Impermanence setup

All hosts are configured with impermanence by default. This ensures that the system stays declarative and clean.

## Setting a password

You must use `mkpasswd -m sha-512 | sudo tee /persist/passwords/alec` or `sudo install -Dm600 <(mkpasswd -m sha-512) /mnt/persist/passwords/alec` on a new system.
This is required since the password in /etc/shadow is not persisted.
