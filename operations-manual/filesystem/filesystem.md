# The filesystem on Linux

**Date created:** 2026-12-16

**Last updated:** 2026-12-16

**Type:** Operations manual

**Systems:** Ubuntu Server

**Status:** First version (Ubuntu Server)


## Contents
- [1. Description](#1-description)
- [2. Fundamentals](#2-fundamentals)
- [7. Execution records](#7-execution-records)
- [9. Sources and links](#9-sources-and-links)

---

## 1. Description
The filesystem on Linux: how files and directories are organised, how to do everyday tasks with them, and how to check that a task is done.

This first version covers: everything is a file, on Ubuntu Server. Key directories, paths, the everyday tasks (create, copy, move, delete, find) and Fedora follow.

---

## 2. Fundamentals

### Everything is a file

Disks and running processes show up in the file tree as files and directories. Two examples from Ubuntu Server (Raspberry Pi 5):

**A disk is a file.** The system runs from the SD card `mmcblk0`, not from `/dev/sda` as in the course example: the device name depends on how the disk is connected (`sd` for SCSI disks, `mmcblk` for SD cards). `ls -l /dev/mmcblk0p1` shows the first partition with the type letter `b`: block special file (a device).

**A process is a directory.** Process 1 has the directory `/proc/1`. `cat /proc/1/comm` prints its name: `systemd`.

**In practice:** before any work on a disk, check its name with `lsblk` instead of copying a device name from a guide. To look at a running process, read its directory under `/proc/<PID>`.

---

## 7. Execution records

### Task
Show that a disk and a running process are represented as files.

**Source:** Free Linux course (Skool), Module 4: Navigating the File System · YouTube, Learn Linux on the Command Line, 2:22:51 "Navigating the file system and getting help"

### Ubuntu Server

| # | Command | What it showed |
|---|---|---|
| 1 | `whoami` | `<user>` |
| 2 | `hostname` | `<host>` |
| 3 | `lsblk` | SD card `mmcblk0`: partition `mmcblk0p1` on `/boot/firmware`, `mmcblk0p2` on `/`; `loop` devices = snap packages |
| 4 | `ls -l /dev/mmcblk0p1` | `brw-rw---- 1 root disk 179, 1 <date> /dev/mmcblk0p1` |
| 5 | `ls /proc/1` | a list of entries, e.g. `cmdline`, `comm`, `status` |
| 6 | `cat /proc/1/comm` | `systemd` |
| 7 | `type info` | `info is hashed (/usr/bin/info)` |

---

## 9. Sources and links
- Man pages: `man ls` · `man lsblk` · `man cat` · `man 5 proc` · `man 4 sd`
- `info ls` → "What information is listed" (file type letters)
- KubeCraft Linux Fundamentals, 01.04 Navigating the File System: https://www.kubecraft.dev/facts
- Free Linux course (Skool), Module 4: Navigating the File System: https://www.skool.com/linux/classroom
- YouTube: Learn Linux on the Command Line (Full 8-Hour Hands-On Course), 2:22:51 "Navigating the file system and getting help": https://www.youtube.com/watch?v=t8ImptcC0zk&t=8571s
