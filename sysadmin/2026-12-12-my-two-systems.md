# My two systems

**Date:** 2026-12-12 · **Page:** [velislav.dev](https://velislav.dev/#session/my-two-systems) · [← all entries](README.md)

The two Linux systems I work on: a laptop with Fedora as my daily system,
and a Raspberry Pi 5 with Ubuntu Server as my server. I checked the lower
layers of each system from the command line, the parts closest to the
hardware that everything above depends on: storage, CPU architecture and
kernel, and which OS each one runs.

## Systems

| | Workstation | Server |
|---|---|---|
| Role | daily system, study and work | server, managed over SSH |
| Hardware | laptop | Raspberry Pi 5 |
| OS | Fedora Linux 44 (Sway Atomic) | Ubuntu 24.04.4 LTS |
| Architecture | x86-64 | arm64 |
| Storage | NVMe SSD | microSD card |
| Encryption | system partition encrypted (LUKS) | none |

## How I found the commands

My approach when I need a command: I try a name that makes sense to me with
`man <name>`. If a page opens, I read it, check that I understand it and
write it down. If not, I search the man pages by keyword with `man -k`.
Man pages are the first place I look; after that, the handbook and other
sources.

- `hostnamectl`: I knew `hostname` from the lessons: it prints the name of
  the machine I'm on. From `bluetoothctl` I knew that `ctl` stands for
  control. So I tried `man hostnamectl`, and the page was there.
  `man -k hostname` shows it next to the related pages:

  ```
  $ man -k hostname
  hostname (1)          - show or set the system's host name
  hostname (5)          - Local hostname configuration file
  hostnamectl (1)       - Control the system hostname
  systemd-hostnamed (8) - Daemon to control system hostname from programs
  ```

- `lsblk`: I knew it from ejecting my external drives.
  `man -k "block devices"` lists it as `lsblk (8) - list block devices`.
  Section 8 holds system administration commands.
- `-k` itself: `man man` explains it under EXAMPLES: it searches the page
  names and short descriptions for a keyword.

More on finding help and information on the system: a later entry (coming).

## What I did

- Ran `hostnamectl` on each system (`man hostnamectl`): it shows the hostname
  and related settings, among them the OS, kernel and architecture.
- Ran `lsblk` on each system (`man lsblk`): it lists the block devices, disks
  and partitions. A device of type `crypt` is an encrypted one.

## Terminal

Workstation · bash

```
$ hostnamectl
    Operating System: Fedora Linux 44.20261021.1 (Sway Atomic)
              Kernel: Linux 7.2.11-200.fc44.x86_64
        Architecture: x86-64

$ lsblk
NAME               SIZE TYPE  MOUNTPOINTS
nvme0n1          953.9G disk
├─nvme0n1p1        600M part  /boot/efi
├─nvme0n1p2          2G part  /boot
└─nvme0n1p3      951.3G part
  └─luks-<uuid>  951.3G crypt /var/home, /var, /sysroot, /etc …
```

Server · bash

```
$ hostnamectl
    Operating System: Ubuntu 24.04.4 LTS
              Kernel: Linux 6.8.0-1068-raspi
        Architecture: arm64

$ lsblk
NAME        SIZE TYPE MOUNTPOINTS
mmcblk0    29.7G disk
├─mmcblk0p1  512M part /boot/firmware
└─mmcblk0p2 29.2G part /
```

## Notes

- The two systems have different architectures: x86-64 on the laptop, arm64
  on the Pi.
- On the laptop, the system partition is encrypted (`crypt` in `lsblk`).
  `/boot/efi` and `/boot` are separate partitions and not encrypted.
- On the Pi, nothing is encrypted.

## Result

- Both systems documented with real output: OS, kernel, architecture,
  storage and encryption.

## Sources

- `man hostnamectl`, `man lsblk`, `man man`

## Tags

`linux` `fedora` `ubuntu` `rpi5` `hardware` `storage` `encryption` `as-built` `man-pages`
