# Ubuntu Server on a Raspberry Pi 5

**Date:** 2026-03 · **Page:** [velislav.dev](https://velislav.dev/#session/pi5-ubuntu-server) · [← all entries](README.md)

My first Linux server: Ubuntu Server on a Raspberry Pi 5, reachable over SSH
from my workstation.

## Result

- Ubuntu Server 24.04 LTS runs on the Pi and is reachable over SSH from my
  workstation.

## What I did

1. Wrote Ubuntu Server (64-bit) to a microSD card with Raspberry Pi Imager on
   my workstation (Windows 11 at the time).
2. Set the first-boot settings in the Imager before writing: hostname, user
   account, Wi-Fi and SSH access.
3. Booted the Pi with a monitor and keyboard attached. On the first boot,
   cloud-init applied the settings from step 2.
4. Logged in on the console with the user account from step 2.
5. Connected from my workstation over SSH and checked the installed system
   with `cat /etc/os-release`.

## Terminal

Server · bash

```
$ ssh <user>@<host>
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.8.0-1065-raspi aarch64)

$ cat /etc/os-release
PRETTY_NAME="Ubuntu 24.04.4 LTS"
VERSION="24.04.4 LTS (Noble Numbat)"
ID=ubuntu
ID_LIKE=debian
```

## Notes

- My first installation of a Linux system, and my first login on a Linux
  server.
- SSH uses password login for now; key-based login comes next.
- The files created at the first boot show a date before the Pi arrived: the
  clock had no correct time until the first network time sync. More in a
  separate entry (coming).

## Open

- [ ] SSH: key-based login, then password login off
- [ ] Link to the entry on the Pi's clock, once it exists

## Sources

- Free Linux Course: [skool.com/linux](https://www.skool.com/linux)

## Tags

`hardware` `linux` `server` `ubuntu` `installation` `ssh` `cloud-init` `rpi5`
