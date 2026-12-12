# When was each system installed?

**Date:** 2026-12-12 · **Page:** not on the site yet · [← all entries](README.md)

The installation date of each system, read from the log files the
installation left behind. It works for the workstation; on the Pi, the
dates can't be trusted.

## Result

| System | Set up by | Log | Created |
|---|---|---|---|
| Workstation (Fedora) | Anaconda (Fedora installer) | `/var/log/anaconda` | 2026-10-21 |
| Server (Ubuntu on the Pi) | cloud-init (first boot) | `/var/log/cloud-init.log` | not readable from timestamps (see Notes) |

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

## Commands

Everything I typed for this task, in order. The Pi (over SSH) and the
workstation were open in separate terminal windows.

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

## Notes

- `Birth` is set once, when a file is created; `Modify` changes each time it
  is written.
- On the workstation, all timestamps of `/var/log/anaconda` are from the same
  evening: the installer wrote it once.
- On the Pi, the files cloud-init created at the first boot show a date
  before the Pi arrived: the clock had no correct time yet. So the Pi's
  installation date can't be read from timestamps, and `2026-09-09` above is
  not the first boot (`/var/log` also holds older, rotated cloud-init logs).
  More in a separate entry on the Pi's clock (coming).

## Open

- [ ] Screenshots of the outputs (`ls /var/log`, `man -k filesystem`, `stat`)
- [ ] Link to my own installation documentation (Fedora, Pi)
- [ ] Link to the entry on the Pi's clock, once it exists
- [ ] Challenge the work, the entry and the documentation (review)

## Sources

- `man hier`, `man stat`, `man man`

## Tags

`linux` `fedora` `ubuntu` `rpi5` `filesystem` `logs` `stat` `man-pages`
