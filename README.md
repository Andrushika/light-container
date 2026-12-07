<h1 align="center">light-container</h1>

<p align="center">
  A small rootless Linux container runtime, written in C.<br>
  Give a command its own little Linux, no root needed!
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/C11-00599c?logo=c&logoColor=white" alt="C11">
  <img src="https://img.shields.io/badge/Linux-5.11%2B-fcc624?logo=linux&logoColor=black" alt="Linux 5.11+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2f8a55" alt="MIT License"></a>
</p>

<p align="center">
  <img src="docs/images/demo.png" width="780" alt="Running commands in light-container: its own hostname, PID 1, root inside, and no capabilities as uid 1000">
</p>

## What the container gets

- **Its own namespaces**: hostname, PID, IPC, mount, network, cgroup and user. Your command runs as PID 1.
- **A throwaway filesystem**: the rootfs becomes the read-only lower layer of an overlayfs with a tmpfs on top, so writes inside the container never reach the rootfs and are gone on exit.
- **A private `/proc` and a minimal `/dev`**: `null`, `zero`, `full`, `random`, `urandom`, `tty`, `pts` and `shm`.
- **Fewer privileges**: capabilities are dropped and a seccomp filter blocks risky system calls.
- **Resource limits** when it runs in a delegated cgroup: `memory.max` 1 GiB, `pids.max` 64 and `cpu.weight` 256.
- **Network access** through slirp4netns, if it is installed.
- **It behaves like the command**: the command's exit status becomes light-container's, Ctrl-C goes to the container, SIGTERM and SIGHUP are forwarded, and if light-container is killed the container goes with it.

## Quick start

```sh
make
./light-container -u 0 -m ~/rootfs-alpine -- /bin/ash -c "echo hello light-container!"
```

| Option | Meaning |
|---|---|
| `-u <uid>` | UID inside the container. `0` is you; `1` to `65535` come from your range in `/etc/subuid`. |
| `-m <dir>` | The root filesystem. It only needs to be readable by you. |
| `-v` | Debug logs |
| `-- <command>` | The command to run |

## How a container starts

light-container and the container process talk over a socket pair. The container waits until its ID maps, cgroup and network are in place, so nothing inside it ever runs unconfined. Switching to the `-u` UID comes last, because the two steps before it still need capabilities.

```mermaid
sequenceDiagram
    participant H as light-container
    participant C as container process
    H->>C: clone() into new user, mount, PID, IPC, network and UTS namespaces
    Note over C: waits on the socket
    H->>H: write UID/GID maps with newuidmap and newgidmap
    H->>H: move C into its own cgroup (if delegated)
    H->>H: start slirp4netns (if installed)
    H->>C: ready
    C->>C: new cgroup namespace, hostname, loopback up
    C->>C: overlay rootfs, /proc, minimal /dev, pivot_root
    C->>C: drop capabilities, load the seccomp filter
    C->>C: switch to the -u UID
    C->>C: exec the command
    C-->>H: exit status
```

## Requirements

- **Linux 5.11 or later.** Before Linux 6.6, tmpfs has no user xattrs, so deleting or renaming a directory that comes from the rootfs fails with `EIO` inside the container; light-container warns about it.
- **`newuidmap` and `newgidmap`.** The container runs rootless, but writing its UID and GID mappings still needs a small helper with setuid permission. These two map only the ranges listed for you in `/etc/subuid` and `/etc/subgid`, which most distributions create when you add a user.
- **`libcap`** for setting capabilities, and **`libseccomp`** for the system call filter.

On Debian or Ubuntu:

```sh
sudo apt install uidmap libcap-dev libseccomp-dev
```

### cgroup limits (optional)

An unprivileged user can only move processes inside a cgroup subtree delegated to them. light-container creates the container's cgroup under the cgroup it runs in, so start it in a delegated one. On systemd hosts:

```sh
systemd-run --user --scope -p Delegate=yes ./light-container -u 0 -m ~/rootfs-alpine -- /bin/ash
```

systemd delegates only the `memory` and `pids` controllers to users by default. To delegate `cpu` too:

```sh
sudo mkdir -p /etc/systemd/system/user@.service.d
printf '[Service]\nDelegate=cpu cpuset io memory pids\n' | sudo tee /etc/systemd/system/user@.service.d/delegate.conf
sudo systemctl daemon-reload
```

Without delegation, light-container prints a warning and runs the container without limits.

### AppArmor (Ubuntu 23.10 and later)

Ubuntu restricts unprivileged user namespaces with AppArmor by default (`kernel.apparmor_restrict_unprivileged_userns=1`), which blocks the mounts light-container needs. Either give the binary an AppArmor profile that allows `userns`, or turn the restriction off with `sudo sysctl kernel.apparmor_restrict_unprivileged_userns=0`.

## Networking

If [slirp4netns](https://github.com/rootless-containers/slirp4netns) is installed, light-container starts it for each container. The container then gets a `tap0` interface with outbound access, and DNS at `10.0.2.3`. Without slirp4netns, the container has only a loopback interface.

```sh
sudo apt install slirp4netns
```

## Tests

```sh
./tests/run.sh
```

This builds a Debian image with Docker and runs end-to-end tests as an unprivileged user inside a privileged container. They check the namespaces, the overlay rootfs, `/dev`, capabilities and seccomp, cgroup limits, networking, signals and exit status.

## License

MIT. See [LICENSE](LICENSE).
