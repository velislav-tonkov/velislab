# When was each system installed?

**Date:** 2026-12-12 · **Page:** [velislav.dev](https://velislav.dev/#session/install-dates) · [← all entries](README.md)

The installation date of each system, read from the log files the setup
left behind. On my workstation, the installer's log gives the date. On my
Pi, the files from the first boot carry dates that are too early, because
the clock had no correct time yet; the date comes from my notes instead.

## Result

| System | Installed / set up by | Log | Installation date |
|---|---|---|---|
| Workstation (Fedora) | Anaconda (Fedora installer) | `/var/log/anaconda` | 2026-10-21 (the log's `Birth`) |
| Server (Ubuntu on my Pi) | Raspberry Pi Imager (wrote the image), cloud-init (applied the settings at the first boot) | `/var/log/cloud-init.log` | not readable from timestamps (see Notes); 2026-03 from my notes |

## What I did

- Looked for the logs: `ls /`, `ls /var`, `ls /var/log`. `man hier` (found
  with `man -k filesystem`) describes `/var/log` as miscellaneous log files.
- Found the setup logs: `anaconda` on Fedora, `cloud-init.log` on the Pi.
- Read the creation time of each with `stat` (the `Birth` line).

## Procedure

To find when a Linux system was installed:

1. Find out which tool installed or set up the system (the installer, or a
   first-boot tool such as cloud-init). My own installation notes say which.
2. Find that tool's log: `ls /var/log`. (`man hier`: `/var/log` holds log
   files.)
3. Read the log's creation time: `stat /var/log/<log>`, the `Birth` line.
4. Check the date against what I know from the installation (my notes).
   `Birth` is the date the file was created; `Modify` is not the
   installation date.

This works only if the clock was correct when the system was set up, and
the log is still the original file, not a newer one created by log
rotation. On my Pi, the clock was wrong at the first boot, and older,
rotated cloud-init logs exist (see Notes).

## Commands

Everything I typed for this task, in order. The Pi (over SSH) and the
workstation were open in separate terminal windows.
Rows 17–18: checked again on 2026-12-13 for the Notes.

| # | Command | On | What it showed |
|---|---|---|---|
| 1 | `ls /` | Pi | the top-level directories |
| 2 | `man etc` | Pi | no manual entry: there is no page per directory |
| 3 | `ls /etc` | Pi | configuration files |
| 4 | `ls /boot` | Pi | files to start the system (kernel files for two versions), not records |
| 5 | `man -k filesystem` | Pi | `hier (7)`: description of the filesystem hierarchy |
| 6 | `man man` | Pi | the SYNOPSIS conventions; `-k` searches page names and descriptions |
| 7 | `man hier` | Pi | `/var`: files which may change in size · `/var/log`: miscellaneous log files |
| 8 | `ls /var` | Pi | `log` |
| 9 | `ls /var/log` | Pi | `cloud-init.log` |
| 10 | `cat README` | Pi | no such file: the name is relative to the current directory |
| 11 | `cat /var/log/README` | Pi | the README in `/var/log` (absolute path) |
| 12 | `stat /var/log/cloud-init.log` | Pi | `Birth: 2026-09-09` |
| 13 | `ls /` · `ls /var` | Fedora | the same layout, with Fedora's own directories under `/var` |
| 14 | `ls /var/log` | Fedora | `anaconda` |
| 15 | `stat /var/log/anaconda` | Fedora | `Birth: 2026-10-21` |
| 16 | `man stat` | Fedora | `Birth` = the time the file was created |
| 17 | `stat /etc/ssh/ssh_host_ed25519_key.pub` | Pi (13.12) | `Birth: 2026-02-10`: a file cloud-init created at the first boot |
| 18 | `ls /var/log` | Pi (13.12) | `cloud-init.log`, `cloud-init.log.1`, `cloud-init.log.2.gz` |

Keys in the man pager:

| Key | What for |
|---|---|
| `/word` + `Enter` | search forward for `word` (e.g. `/var`) |
| `n` | jump to the next match |
| `q` | quit the page |

## Terminal

Workstation · bash

```
$ stat /var/log/anaconda
  File: /var/log/anaconda
  ...
Modify: 2026-10-21 21:47:41 +0200
 Birth: 2026-10-21 21:47:41 +0200
```

Server · bash

```
$ stat /var/log/cloud-init.log
  File: /var/log/cloud-init.log
  ...
Modify: 2026-11-28 01:42:21 +0100
 Birth: 2026-09-09 22:47:53 +0200
```

Server · bash (checked again on 2026-12-13, output shortened)

```
$ stat /etc/ssh/ssh_host_ed25519_key.pub
  File: /etc/ssh/ssh_host_ed25519_key.pub
  ...
 Birth: 2026-02-10 04:01:20.077999993 +0100

$ ls /var/log
... cloud-init-output.log  cloud-init.log  cloud-init.log.1  cloud-init.log.2.gz ...
```

## Notes

- `Birth` is set once, when a file is created; `Modify` changes each time it
  is written.
- On the workstation, all timestamps of `/var/log/anaconda` are from the same
  evening: the installer wrote it once.
- On my Pi, the SSH host key, which cloud-init created at the first boot,
  shows `Birth: 2026-02-10`, almost a month before the Pi arrived (2026-03-09): the
  clock had no correct time yet. So the Pi's installation date can't be read
  from timestamps, and `2026-09-09` above is not the first boot: `/var/log`
  also holds older, rotated cloud-init logs (`cloud-init.log.1`,
  `cloud-init.log.2.gz`). More in a separate entry on the Pi's clock (coming).

## Open

- [ ] Screenshots of the outputs (`ls /var/log`, `man -k filesystem`, `stat`)
- [ ] Link to my own installation documentation (Fedora, Pi)
- [ ] Link to the entry on the Pi's clock, once it exists
- [ ] Challenge the work, the entry and the documentation (review)

## Sources

- `man hier`, `man stat`, `man man`

## Tags

`linux` `fedora` `ubuntu` `rpi5` `filesystem` `logs` `stat` `man-pages`
