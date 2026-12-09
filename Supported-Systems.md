# Supported Systems

Every test suite is run on each of these before a release, as root and without root.

| Distribution | Kernel | Notes |
|---|---|---|
| Ubuntu 22.04, 24.04, 25.04, 26.04 | 5.15 to 7.0 | x86-64; 25.04 also on arm64 |
| Debian 12 | 6.1 | For orders without root, also install `dbus-user-session` |
| Rocky Linux 9 (and so the RHEL 9 family) | 5.14 | SELinux enforcing. Encryption uses dm-crypt and needs `cryptsetup` |
| Fedora 43 | 6.17 | SELinux enforcing |
| openSUSE Leap 15.6 | 6.4 | |
| Arch Linux (rolling) | 7.3 | Installed with pacman from capsule's own repository (package `runcapsule-bin`, since 0.20.0) |
| Alpine 3.23 | 6.18 | No systemd: OpenRC and capsule's own services do its part (below) |

Other distributions with a kernel of 5.11 or newer and cgroup v2 should work but have not been tested. Not tested: arm64 on distributions other than Ubuntu, and RHEL itself. For Nix and NixOS there is a flake with a module: `nix run github:efops/capsule`; see INSTALL.md in the repository.

## Packages

These cover every feature:

| Distribution | Install |
|---|---|
| Ubuntu, Debian | `sudo apt-get install -y uidmap wireguard-tools cryptsetup-bin e2fsprogs nftables curl` |
| Rocky, Alma, RHEL | `sudo dnf install -y epel-release && sudo dnf install -y shadow-utils wireguard-tools cryptsetup e2fsprogs nftables curl` |
| Fedora | `sudo dnf install -y shadow-utils wireguard-tools cryptsetup e2fsprogs nftables curl` |
| openSUSE | `sudo zypper install -y shadow wireguard-tools cryptsetup e2fsprogs nftables curl` |
| Alpine | `doas apk add shadow-uidmap wireguard-tools cryptsetup e2fsprogs nftables util-linux curl` |

## Alpine and other hosts without systemd

Mount cgroup v2 first: set `rc_cgroup_mode="unified"` in `/etc/rc.conf`, then `rc-update add cgroups boot && rc-service cgroups start`.

Since 0.19.0 everything then works as it does with systemd, as root and without root. What systemd does elsewhere, these do here:

| systemd gives | Without it |
|---|---|
| A user's session, with a cgroup they may manage | The helper gives each run of a member of the `capsule` group a cgroup of its own |
| `capsule-helper.socket` | The service `capsule-helper`, which the installer turns on |
| A transient unit for a capsule an order or the tissue starts | A keeper: one process of capsule's per such capsule |
| `capsule-orders.timer` | The service `capsule-orders`, not turned on until you do; for a user's capsules, a link `capsule-orders.<user>` |

To run without root there, be in the `capsule` group and have entries in `/etc/subuid` and `/etc/subgid`, which `adduser` does not make on Alpine. A capsule runs as a service through the installed OpenRC script:

```sh
ln -s capsule /etc/init.d/capsule.notes
rc-update add capsule.notes default && rc-service capsule.notes start
```

## Other operating systems

capsule is built on Linux kernel features, so capsules run only on Linux. On macOS the commands that need no Linux kernel work (`keygen`, `init`, `build`, `render`, `seal`, `approve`, `verify`, `inspect`, `card`, `delegate`), so capsules can be built and signed on a laptop and run on Linux hosts.
