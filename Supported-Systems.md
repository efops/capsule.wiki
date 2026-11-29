# Supported Systems

Every test suite is run on each of these before a release, as root and without root.

| Distribution | Kernel | Notes |
|---|---|---|
| Ubuntu 22.04, 24.04, 25.04, 26.04 | 5.15 to 7.0 | x86-64; 25.04 also on arm64 |
| Debian 12 | 6.1 | For orders without root, also install `dbus-user-session` |
| Rocky Linux 9 (and so the RHEL 9 family) | 5.14 | SELinux enforcing. Encryption uses dm-crypt and needs `cryptsetup` |
| Fedora 43 | 6.17 | SELinux enforcing |
| openSUSE Leap 15.6 | 6.4 | |
| Alpine 3.23 | 6.18 | No systemd: as root only, with fewer features (below) |

Other distributions with a kernel of 5.11 or newer and cgroup v2 should work but have not been tested. Not tested: arm64 on distributions other than Ubuntu, RHEL itself, and Arch.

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

| Works, as root | Does not work yet |
|---|---|
| The sandbox, policy, volumes, encryption | Running without root |
| Mesh and cells | The helper |
| Scaling | `run` orders |
| The latency profile | The tissue |
| Running as a service, through the OpenRC script | |

The right-hand column relies on systemd; [issue #16](https://github.com/efops/capsule/issues/16) tracks it.

```sh
ln -s capsule /etc/init.d/capsule.notes
rc-update add capsule.notes default && rc-service capsule.notes start
```

## Other operating systems

capsule is built on Linux kernel features, so capsules run only on Linux. On macOS the commands that need no Linux kernel work (`keygen`, `init`, `build`, `render`, `seal`, `approve`, `verify`, `inspect`, `card`, `delegate`), so capsules can be built and signed on a laptop and run on Linux hosts.
