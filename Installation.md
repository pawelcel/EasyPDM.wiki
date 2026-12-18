# Installation

EasyPDM is installed **once** — on a single computer in the company (an ordinary
computer that's simply left switched on works fine, it doesn't need to be a dedicated
server). Everyone else connects to it with a regular web browser, at an address visible
only inside your company network.

If EasyPDM is already running at your company, just ask whoever installed it for the
address (something like `http://192.168.1.20:5000`) and skip to
[First login](#first-login) below.

## Windows

No IT knowledge required:

1. Go to the [Releases page](https://github.com/pawelcel/EasyPDM/releases) and download
   the latest `EasyPDM_Windows_v<version>.exe`.
2. Run it — the installation wizard walks you through the rest and leaves a shortcut on
   your desktop.
3. It needs PostgreSQL (the database EasyPDM stores its data in, version 18 recommended)
   installed first. If it can't find it, it lets you point to it or opens the download
   page; run the installer again afterwards. On a first install it asks once for the
   password of PostgreSQL's `postgres` superuser, to create EasyPDM's own database — the
   password is not stored.

Running the installer on a machine that already has an older EasyPDM **updates it in
place** rather than installing a second copy beside it: it recognizes the existing
install, keeps your data and reuses the stored database password without asking again.
Installing an *older* version over a newer one is refused instead of silently
downgrading the database.

## Linux

Some comfort with a terminal is enough. Pick one:

### Docker (recommended if Docker is already installed)

```bash
git clone https://github.com/pawelcel/EasyPDM.git
cd EasyPDM
./install-easypdm-docker.sh
```

### Native install, no Docker

Download the ready-made `EasyPDM-Linux-x64_v<version>.tar.gz` package from the
[Releases page](https://github.com/pawelcel/EasyPDM/releases), or clone the repo
yourself, then:

```bash
mkdir easypdm && tar xzf EasyPDM-Linux-x64_v<version>.tar.gz -C easypdm && cd easypdm   # the archive has no top-level folder
sudo ./install-easypdm-linux.sh
```

This installs PostgreSQL (if missing) and EasyPDM itself as a `systemd` service that
starts automatically with the machine.

## Either way

EasyPDM ends up reachable at `http://localhost:5000` (or the machine's address on your
network, from another computer) — or at the next free port if 5000 is already taken; the
installer prints the address at the end.

For upgrading an existing install, uninstalling, changing the storage location, backup
configuration, or running EasyPDM as a developer (without the installer), see
[`TECHNICAL.md`](https://github.com/pawelcel/EasyPDM/blob/main/TECHNICAL.md) in the
repository — it covers all three install paths in full detail.

## First login

Username `admin`, password `admin` — **change this password right after logging in**
(Settings → Users → find the `admin` account → change password). Until you do, a red banner on
every page reminds you, with a button that takes you there.

A brand new, empty database also gets one sample project on first startup — something
to explore instead of a blank slate. A notification points it out and reminds you to
clear it (Settings → File storage → Danger zone) before real use.

After logging in: pick a project (or create a new one, if you have permission), then
install the add-on or macros for your CAD program — see [CAD Integrations](CAD-Integrations).
