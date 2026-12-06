# Installation

capsule is one static program with no dependencies of its own. It runs on Linux; see [[Supported Systems]] for the distributions it is tested on.

## In one line

On the Linux host:

```sh
curl -fsSL https://runcapsule.io/install.sh | sudo sh
```

On Debian, Ubuntu, Fedora, the RHEL family, openSUSE and Alpine it adds capsule's signed package repository and installs the package with the distribution's own package manager, so capsule is upgraded with the rest of the system. On other distributions it downloads the latest release's archive, checks it against the release's SHA-256 list and runs the installer described below. Run it again to upgrade.

| To | Add |
|---|---|
| Remove capsule, keeping settings and data | `... \| sudo sh -s -- remove` |
| Remove it with settings and data | `... \| sudo sh -s -- remove --purge` |
| Install another release | `... \| sudo CAPSULE_VERSION=0.17.0 sh` |
| Use the archive even where there is a package | `... \| sudo CAPSULE_METHOD=archive sh` |

On Alpine, as root: `wget -qO- https://runcapsule.io/install.sh | sh`.

To look first, [read the script](https://github.com/efops/capsule/blob/main/site/install.sh).

## With your package manager

The one line does this for you.

Debian and Ubuntu:

```sh
sudo curl -fsSL -o /usr/share/keyrings/capsule.gpg https://runcapsule.io/apt/capsule.gpg
echo "deb [signed-by=/usr/share/keyrings/capsule.gpg] https://runcapsule.io/apt stable main" | sudo tee /etc/apt/sources.list.d/capsule.list
sudo apt update && sudo apt install capsule
```

Fedora, Rocky Linux, AlmaLinux and RHEL (`yum` where there is no `dnf`):

```sh
sudo curl -fsSL -o /etc/yum.repos.d/capsule.repo https://runcapsule.io/rpm/capsule.repo
sudo dnf install capsule
```

openSUSE:

```sh
sudo zypper addrepo https://runcapsule.io/rpm/capsule.repo
sudo zypper --gpg-auto-import-keys refresh capsule && sudo zypper install capsule
```

Alpine, as root:

```sh
wget -qO /etc/apk/keys/capsule.rsa.pub https://runcapsule.io/apk/capsule.rsa.pub
echo https://runcapsule.io/apk >> /etc/apk/repositories
apk add capsule
```

A package puts the program in `/usr/bin`; the archive's installer, below, puts it in `/usr/local/bin`. Settings (`/etc/capsule`) and data (`/var/lib/capsule`) are the same either way. The repository key's fingerprint is `3A80 DB57 513D FD65 CC9B  0B9D 0BFD EB3C B2E7 42C6`. There is no snap: capsule makes namespaces and cgroups itself, which a snap's confinement does not allow.

## From a release, by hand

Download the archive for your machine from the [latest release](https://github.com/efops/capsule/releases/latest): `amd64` for x86-64 (`uname -m` prints `x86_64`), `arm64` for `aarch64`.

```sh
tar xzf capsule-0.17.0-linux-amd64.tar.gz
cd capsule-0.17.0-linux-amd64
sudo sh dist/install.sh capsule
capsule version
```

Check the download against `SHA256SUMS` from the same release first:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

## From source

You need Go 1.26 or newer. The build machine does not have to be the host.

```sh
git clone https://github.com/efops/capsule && cd capsule
make linux
sudo sh dist/install.sh bin/capsule-linux-amd64     # or bin/capsule-linux-arm64
```

## What the installer does

| Step | Where |
|---|---|
| Installs the program | `/usr/local/bin/capsule` |
| Creates the settings and data folders | `/etc/capsule/`, `/var/lib/capsule/` |
| Installs the systemd units (or the OpenRC script on hosts without systemd) | `/etc/systemd/system/`, `/etc/init.d/capsule` |
| Creates the `capsule` group and turns on the helper's socket | `/run/capsule-helper.sock` |
| Loads the AppArmor profile where it is needed | `/etc/apparmor.d/capsule` |

It changes nothing else and is safe to run again to upgrade. `sudo sh dist/uninstall.sh` removes it.

## What the host needs

| Need | Check |
|---|---|
| Linux kernel 5.11 or newer | `uname -r` |
| cgroup v2 | `stat -fc %T /sys/fs/cgroup` prints `cgroup2fs` |
| systemd, for every feature; or OpenRC, for running capsules as root | `systemctl --version` |

Some features need a package or two (WireGuard tools, `cryptsetup`, `e2fsprogs`). The exact install line for each distribution is on [[Supported Systems]].

Next: [[Quick Start]]. The full version of this page is [docs/INSTALL.md](https://github.com/efops/capsule/blob/main/docs/INSTALL.md).
