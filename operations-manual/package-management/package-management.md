# Package management on Linux

**Date created:** 2026-12-15 · **Last updated:** 2026-12-15
**Type:** Operations manual
**Systems:** Ubuntu Server 24.04 LTS · Fedora Sway Atomic

## Contents
1. [Description](#1-description)
2. [Fundamentals](#2-fundamentals)
3. [Which package manager does this system use?](#3-which-package-manager-does-this-system-use)
4. [General process](#4-general-process)
5. [Per system](#5-per-system)
6. [Execution records](#6-execution-records)
7. [Definitions](#7-definitions)
8. [Sources and links](#8-sources-and-links)

---

## 1. Description
Package management on Linux: refresh the package information, search for software, show information about it, install it, run it, verify it, remove it and its leftovers, and verify the removal.

It covers: Ubuntu Server (`apt`) · Fedora Sway Atomic (`rpm-ostree`).

---

## 2. Fundamentals

### Area and tool
- **Area:** package management
- **Tool:** the package manager of the system (`apt`, `rpm-ostree`)

### What a package manager is
On Linux, software is installed with a **package manager**: a tool that gets software onto the system. It is used through specific commands.

### It depends on the distribution
Each distribution family has its own package format and package manager:
- **Debian family** (Debian, Ubuntu): `.deb` packages, `apt`
- **Red Hat family** (Fedora, RHEL): `.rpm` packages, `dnf`. Fedora Atomic systems use `rpm-ostree`.
- **Arch:** `pacman`

On the systems in this manual: Ubuntu Server → `apt` (Advanced Package Tool) · Fedora Sway Atomic → `rpm-ostree`.

**Fedora Sway Atomic works differently:** `rpm-ostree` is a "hybrid image/package system" (`man rpm-ostree`): OSTree for the system image, RPM for the packages. The running system is not changed. Installing or removing a package builds a new **deployment** (a new version of the system), which becomes active after a reboot. The previous deployment stays on disk as the way back.

### How it works: repositories
The package manager downloads packages from **repositories**: servers that host packages.
- **Ubuntu:** `apt` gets the list of available packages from Ubuntu's official repositories and downloads them from there. *main* is fully supported by Canonical, *universe* is maintained by the Ubuntu community. `apt show <name>` shows where a package comes from. What to look for:

| Field | What it shows |
|---|---|
| `Section` | the repository component: `main` (Canonical) or `universe` (community) |
| `Origin` | who ships the package (`Ubuntu` = Ubuntu's own repositories) |
| `Maintainer` | who maintains the package |
| `APT-Sources` | the repository it is downloaded from |
| `Depends` | the other packages it needs (dependencies) |
| `Homepage` | the project behind the software |
| `APT-Manual-Installed` | `yes` = installed on purpose, not as a dependency |

- **Fedora Sway Atomic:** `rpm-ostree` gets packages from the repositories configured in `/etc/yum.repos.d/`. Only repositories with `enabled=1` are used; `rpm-ostree refresh-md` lists them. `gpgcheck=1` means packages are checked against the publisher's signing key. `rpm-ostree status` shows the signature of the system image (`GPGSignature`), `rpm -qi <name>` the vendor and signature of a package.

### Important: trusted sources only
Official repositories are maintained by the distribution and its community. Packages from outside them are not: the Arch wiki, for example, warns that packages in the Arch User Repository (AUR) are unofficial, not thoroughly vetted, and used at your own risk. Install only from trusted sources, and check where a package comes from before installing it.

### Basic tasks
Refresh the package information · search · show information · install · run · verify · remove · remove leftovers · verify the removal

---

## 3. Which package manager does this system use?
Found with the one-line documentation (man pages) and the system's own directories.

| Question | Where to look | Ubuntu Server | Fedora Sway Atomic |
|---|---|---|---|
| Which distribution, which family? | `/etc/os-release` (`ID`, `ID_LIKE`) · `man os-release` | `ID=ubuntu`, `ID_LIKE=debian` → Debian family → `apt` | `ID=fedora`, no `ID_LIKE`, `VARIANT="Sway Atomic"` → `rpm-ostree` |
| Which package tools have a man page? | `man -k package` | `dpkg` ("package manager for Debian"), `apt-get`, `apt-mark` · `apt` itself is not listed: its description doesn't contain the word "package" | `rpm-ostree` |
| Where does the package manager keep its configuration? | directories under `/etc` (`ls` sorts alphabetically) | `/etc/apt/`: `sources.list`, `sources.list.d/` (repositories: `ubuntu.sources`, `tailscale.list`) · `keyrings/`, `trusted.gpg.d/` (signing keys) · `/etc/dpkg/` | `/etc/yum.repos.d/` (repositories) · `/etc/rpm-ostreed.conf` (daemon; automatic updates off by default) |
| Where does it keep its records? | `/var/log` | `dpkg.log`, `apt/` | no package log; `/var/log/README` → the journal (`journalctl`) · state: `rpm-ostree status` |

---

## 4. General process
The basic sysadmin task for package management, on any distribution:

1. **Prepare:** What is needed, and how is it used to complete the task? How is the result verified? How is the task closed (documentation)?
2. **Refresh** the package information.
3. **Search** for the package to make sure it exists.
4. **Show** information about it: what it is, where it comes from.
5. **Install** it.
6. **Run** it.
7. **Verify** that it's installed.
8. **Remove** it, then **remove its leftovers**.
9. **Verify** that it's gone.
10. **Document** the run.

**Fedora Sway Atomic:** install and remove take effect only after a reboot (`systemctl reboot`), because they create a new deployment.

**`sudo`:** installing and removing change the system, so they need root privileges. Searching and showing package information work without `sudo` (see section 6, execution records).

### Help: man pages
Read, understand, do, document. Man pages open in the pager `less`, so these keys work in every man page:

| Key | What it does |
|---|---|
| `Space` or `f` | next page |
| `b` | previous page |
| `↓` or `j` / `↑` or `k` | one line down / up |
| `g` / `G` | start / end of the page |
| `/word` | search forward |
| `?word` | search backward |
| `n` / `N` | next / previous match |
| `-N` then `Enter` | line numbers on / off |
| `h` | help: all keys |
| `q` | quit |

---

## 5. Per system
`<name>` = the package name.

| Step | Ubuntu Server (`apt`) | Fedora Sway Atomic (`rpm-ostree`) | Documentation |
|---|---|---|---|
| Refresh | `sudo apt update` | `sudo rpm-ostree refresh-md` | `man apt` → `/update` · `man rpm-ostree` → `/refresh-md` |
| Search | `apt search <name>` | `rpm-ostree search <name>` | |
| Show | `apt show <name>` | not available before install (no `dnf` on the host) → `rpm -qi <name>` after install | `man rpm` → `/query` |
| Install | `sudo apt install <name>` | `sudo rpm-ostree install <name>` → `systemctl reboot` | `man rpm-ostree` → `/install` |
| Run | `<name>` | `<name>` | |
| Verify | `<name> --version` · `apt list --installed` (very long list: needs a filter, KubeCraft 01.08) | `rpm-ostree status` (`LayeredPackages`) · `rpm -q <name>` · `<name> --version` | |
| Remove | `sudo apt remove <name>` | `sudo rpm-ostree uninstall <name>` → `systemctl reboot` | `man rpm-ostree` → `/uninstall` |
| Remove leftovers | `sudo apt purge <name>` | not needed for the system part; settings in the home directory stay (check `~/.config`) | |
| Verify removal | `<name> --version` → error | `<name> --version` → `command not found` · `rpm -q <name>` → `not installed` | |
| Way back | install again | boot the previous deployment: `rpm-ostree rollback` | `man rpm-ostree` → `/rollback` |

---

## 6. Execution records

### Task
Find and install a package, run it, verify it, then remove it and verify the removal.

**Source:** Free Linux course (Skool), Module 3: Package Management, 01.03 Installing Software · YouTube, Learn Linux on the Command Line, 2:02:09 "Installing software with apt and sudo"

### Ubuntu Server
**Package used in this run:** `hyfetch` (system information tool)

| # | Command | What it showed |
|---|---|---|
| 1 | `sudo apt update` | package information refreshed (routine first step) |
| 2 | `apt search neofetch` | `hyfetch/noble 1.4.11-1 all`: Command-line Tool that Presents System Info |
| 3 | `apt show hyfetch` | `Section: universe/utils` · `Origin: Ubuntu` · `Depends: … neowofetch` |
| 4 | `sudo apt install hyfetch` | `1 newly installed`, from `noble/universe` |
| 5 | `hyfetch` | system information: OS, host, kernel, shell, CPU, memory |
| 6 | `hyfetch --version` | `Version is 1.4.11` |
| 7 | `apt list --installed` | every installed package: a very long list, needs a filter (KubeCraft 01.08) |
| 8 | `apt remove hyfetch` | `E: Could not open lock file … (13: Permission denied)` |
| 9 | `sudo apt remove hyfetch` | `Removing hyfetch (1.4.11-1)` · `neowofetch` no longer required → `sudo apt autoremove` suggested |
| 10 | `apt purge hyfetch` | `Permission denied` (lock file) |
| 11 | `sudo apt purge hyfetch` | `Package 'hyfetch' is not installed, so not removed` |
| 12 | `hyfetch --version` | `-bash: /usr/bin/hyfetch: No such file or directory`: removed |
| 13 | `man -k package` | `dpkg` ("package manager for Debian", the low-level tool), `apt-get`, `apt-mark` · `apt` not listed: its description lacks the word "package" |
| 14 | `ls /etc` | `apt`, `dpkg` (sorted alphabetically) |
| 15 | `ls /etc/apt` | `sources.list`, `sources.list.d` (repositories) · `keyrings`, `trusted.gpg.d` (signing keys) |
| 16 | `ls /etc/apt/sources.list.d` | `ubuntu.sources` (Ubuntu's own) · `tailscale.list` (third party) |

Rows 13–16: which package manager and where its configuration is (section 3), checked on 2026-12-15.

**Note:** `apt search` and `apt show` worked without `sudo`; `apt remove` and `apt purge` stopped at the lock file until run with `sudo`.

Manual pages for this task: `man apt`, `man sudo`

### Fedora Sway Atomic
**Package used in this run:** `hyfetch` (system information tool)

| # | Command | What it showed |
|---|---|---|
| 1 | `man -k package` | the package tools with a man page: found `rpm-ostree` |
| 2 | `ls /etc` | configuration directories, sorted alphabetically: `rpm`, `rpm-ostreed.conf`, `yum.repos.d` |
| 3 | `ls -a /etc/rpm` | `.` `..`: empty |
| 4 | `ls /etc/yum.repos.d` | repository files: Fedora's own + third party (Google Chrome, RPM Fusion, Copr: community builds) |
| 5 | `cat /etc/yum.repos.d/google-chrome.repo` | `enabled=0`: present but switched off · `gpgcheck=1` + `gpgkey`: packages are checked against a signing key |
| 6 | `cat /etc/rpm-ostreed.conf` | daemon settings, all defaults commented out; points to `rpm-ostreed.conf(5)` |
| 7 | `man 5 rpm-ostreed.conf` | `AutomaticUpdatePolicy` default `none`: automatic updates disabled |
| 8 | `ls /var/log` | no package log (no `dpkg.log` / `apt/` equivalent) |
| 9 | `cat /var/log/README` | classic text logs replaced by the journal → `journalctl` |
| 10 | `journalctl -u rpm-ostreed` | the daemon's history: first entries show an upgrade started by the user right after installation |
| 11 | `cat /etc/os-release` | `ID=fedora`, no `ID_LIKE`, `VARIANT="Sway Atomic"` |
| 12 | `rpm-ostree status` | baseline: 2 deployments with the same base image · layered: `pass stow tmux` / `pass stow` · base image signature valid |
| 13 | `sudo rpm-ostree refresh-md` | enabled repositories: `fedora-cisco-openh264`, `updates`, `fedora`, `updates-archive` (Fedora's own only) |
| 14 | `man rpm-ostree` → `/search` | `search` exists: searches the enabled repositories |
| 15 | `rpm-ostree search hyfetch` | `hyfetch : Customizable Linux System Information Script` |
| 16 | `command -v dnf` | no output: no `dnf` on the host → no "show" step before install |
| 17 | `sudo rpm-ostree install hyfetch` | `hyfetch-2.1.0-1.fc44` added, `perl-libnet 3.15 → 3.17` upgraded (dependency) · `Changes queued for next boot` |
| 18 | `rpm-ostree status` | 3 deployments: new staged (`Diff: 1 upgraded, 1 added`) · booted · old |
| 19 | `hyfetch --version` | `bash: hyfetch: command not found`: not active before the reboot |
| 20 | `systemctl reboot` | booted into the new deployment |
| 21 | `rpm-ostree status` | booted: `hyfetch pass stow tmux` · previous: `pass stow tmux` · old `pass stow` deployment dropped at boot |
| 22 | `rpm -q hyfetch` | `hyfetch-2.1.0-1.fc44.x86_64` |
| 23 | `rpm -qi hyfetch` | Vendor `Fedora Project`, built on a Fedora build host · signature Key ID `dbfcf71c6d9f90a6` = the key that signs the base image |
| 24 | `hyfetch` | first run: interactive setup (colors, logo) |
| 25 | `hyfetch --version` | *(not recorded)* |
| 26 | `sudo rpm-ostree uninstall hyfetch` | *(not recorded)* |
| 27 | `systemctl reboot` | booted into the deployment without hyfetch |
| 28 | `rpm-ostree status` | booted: `pass stow tmux` (baseline layering) · previous: `hyfetch pass stow tmux` (way back) |
| 29 | `hyfetch --version` | `bash: hyfetch: command not found` |
| 30 | `rpm -q hyfetch` | `package hyfetch is not installed` |
| 31 | `ls -a ~/.config` | no `hyfetch` entry |

**Note:** install and uninstall changed nothing on the running system: each created a new deployment, active only after the reboot. The same Fedora key signs the system image and the layered package.

Manual pages for this task: `man rpm-ostree`, `man 5 rpm-ostreed.conf`, `man rpm`, `man journalctl`, `man os-release`

---

## 7. Definitions
- **Package:** software bundled with the information about what it needs.
- **Dependency:** another package that a piece of software needs to run.
- **Package manager:** a tool that installs, updates and removes software on a system. It depends on the distribution.
- **Repository:** a server hosting packages that the package manager downloads from.

---

## 8. Sources and links
- Man pages (one-line documentation): `man apt` · `man sudo` · `man os-release` · `man rpm-ostree` · `man 5 rpm-ostreed.conf` · `man rpm` · `man journalctl` · `man less` (pager keys)
- ULSAH: *UNIX and Linux System Administration Handbook*, 5th ed., further reading:
  - 1.10 Ways to find and install software, p. 21: is it already installed?
  - Ch. 6 Software Installation and Management, managing packages: why packages and package managers exist
  - Ch. 6, Linux package management systems: low-level tools `rpm` and `dpkg`
  - Ch. 6, high-level package management: APT, repository configuration (`sources.list`), `yum`
- KubeCraft Linux Fundamentals, 01.03 Installing Software: https://www.kubecraft.dev/facts
- Free Linux course (Skool), Module 3: Package Management, 01.03 Installing Software: https://www.skool.com/linux/classroom
- YouTube: Learn Linux on the Command Line (Full 8-Hour Hands-On Course), 2:02:09 "Installing software with apt and sudo": https://www.youtube.com/watch?v=t8ImptcC0zk&t=7329s
- Ubuntu wiki, Repositories: https://wiki.ubuntu.com/Repositories
- Fedora Sway Atomic: https://fedoraproject.org/atomic-desktops/sway/
- Arch wiki, Arch User Repository (warning on unofficial packages): https://wiki.archlinux.org/title/Arch_User_Repository
