# 01 · Ubuntu Server on a Raspberry Pi 5

**Date:** 2026-03 · **Page:** [velislav.dev](https://velislav.dev/#session/pi5-ubuntu-server) · [← all entries](README.md)

Set up my first Linux server. I prepared the Ubuntu Server installation on
Windows 11, booted the Pi, logged in on the console and then connected from
my workstation over SSH.

## What I did

- I use Ubuntu Server. Ubuntu belongs to the Debian family (.deb packages,
  managed with dpkg and APT). It's widely used in production.
- Then I installed it on hardware, a Raspberry Pi 5 (8 GB): prepared the
  installation media on Windows 11, with the initial configuration set before
  the first boot: hostname, user account, network and SSH access.
- Booted the Pi with a monitor and keyboard attached, logged in on the
  console, ran my first commands, then connected from my workstation
  (Windows 11, WezTerm) over SSH.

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

- My first installation of a Linux system, and my first login on a Linux server.
- A Linux distribution is the kernel plus the distribution's own tools and
  configuration. Ubuntu comes with cloud-init: on the first boot, it sets up
  the system with the settings I prepared for the installation (in my case in
  Raspberry Pi Imager).
- With SSH, I can manage a server remotely.

## Result

- Ubuntu Server runs on hardware and is reachable over SSH from my workstation.

## Tags

`hardware` `linux` `server` `ubuntu` `installation` `ssh` `cloud-init` `rpi5`
