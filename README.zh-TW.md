<h1 align="center">light-container</h1>

<p align="center">
  用 C 寫的小型 rootless Linux container runtime。<br>
  不用 root，就能讓一個指令跑在自己的小小 Linux 裡！
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/C11-00599c?logo=c&logoColor=white" alt="C11">
  <img src="https://img.shields.io/badge/Linux-5.11%2B-fcc624?logo=linux&logoColor=black" alt="Linux 5.11 以上">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2f8a55" alt="MIT 授權"></a>
</p>

<p align="center">
  <img src="docs/images/demo.png" width="780" alt="在 light-container 裡執行指令：有自己的 hostname、PID 是 1、在裡面是 root，用 uid 1000 執行時沒有任何 capability">
</p>

## 容器裡有什麼

- **自己的 namespace**：hostname、PID、IPC、mount、network、cgroup 和 user 都是獨立的，你的指令在裡面就是 PID 1。
- **用完就丟的檔案系統**：rootfs 會變成 overlayfs 唯讀的下層，上面再疊一層 tmpfs；在容器裡寫的東西完全不會碰到 rootfs，結束就消失。
- **私有的 `/proc` 和最小的 `/dev`**：只有 `null`、`zero`、`full`、`random`、`urandom`、`tty`、`pts` 和 `shm`。
- **權限收得很緊**：capability 會被丟掉，seccomp filter 也會擋下有風險的 system call。
- **資源上限**：跑在被委派（delegate）的 cgroup 裡時，`memory.max` 是 1 GiB、`pids.max` 是 64、`cpu.weight` 是 256。
- **可以上網**：有裝 slirp4netns 的話就會自動接上。
- **用起來跟直接跑指令一樣**：指令的 exit status 就是 light-container 的 exit status，Ctrl-C 會傳進容器，SIGTERM 和 SIGHUP 也會轉送進去；light-container 被 kill 的話，容器也會一起結束。

## 快速開始

```sh
make
./light-container -u 0 -m ~/rootfs-alpine -- /bin/ash -c "echo hello light-container!"
```

| 參數 | 意思 |
|---|---|
| `-u <uid>` | 容器裡的 UID。`0` 就是你自己，`1` 到 `65535` 對應到 `/etc/subuid` 裡分配給你的範圍。 |
| `-m <dir>` | 根檔案系統，只要你自己讀得到就可以。 |
| `-v` | 印出 debug log |
| `-- <command>` | 要執行的指令 |

## 容器是怎麼啟動的

light-container 和容器程序之間透過一組 socket pair 溝通。容器會一直等到 ID mapping、cgroup 和網路都設定好才開始動，所以裡面不會有任何東西在沒被限制的狀態下執行。切換成 `-u` 指定的 UID 放在最後一步，因為前面兩步還需要用到 capability。

```mermaid
sequenceDiagram
    participant H as light-container
    participant C as 容器程序
    H->>C: clone()，建立新的 user、mount、PID、IPC、network、UTS namespace
    Note over C: 在 socket 上等待
    H->>H: 用 newuidmap 和 newgidmap 寫入 UID/GID mapping
    H->>H: 把 C 放進自己的 cgroup（有委派的話）
    H->>H: 啟動 slirp4netns（有安裝的話）
    H->>C: ready
    C->>C: 新的 cgroup namespace、設定 hostname、啟用 loopback
    C->>C: 掛上 overlay rootfs、/proc、最小的 /dev，再 pivot_root
    C->>C: 丟掉 capability，載入 seccomp filter
    C->>C: 切換成 -u 指定的 UID
    C->>C: exec 指令
    C-->>H: exit status
```

## 需要的東西

- **Linux 5.11 以上。** 需要注意的是，Linux 6.6 以前的 tmpfs 沒有 user xattr，所以在容器裡刪除或改名一個來自 rootfs 的資料夾會失敗（`EIO`），light-container 會先印出警告。
- **`newuidmap` 和 `newgidmap`。** 雖然容器是 rootless 跑的，但寫入 UID 和 GID mapping 還是需要一點特殊權限。這兩個是有 setuid 權限的小工具，只會對應 `/etc/subuid` 和 `/etc/subgid` 裡分配給你的範圍；大部分的發行版在新增使用者時都會自動建立這些範圍。
- **`libcap`** 用來設定 capability，**`libseccomp`** 用來限制 system call。

Debian 或 Ubuntu 上：

```sh
sudo apt install uidmap libcap-dev libseccomp-dev
```

### cgroup 資源限制（選用）

一般使用者只能在被委派給自己的 cgroup 子樹裡搬動程序。light-container 會在自己所在的 cgroup 底下建立容器的 cgroup，所以要從一個被委派的 cgroup 裡啟動它。使用 systemd 的機器上：

```sh
systemd-run --user --scope -p Delegate=yes ./light-container -u 0 -m ~/rootfs-alpine -- /bin/ash
```

systemd 預設只把 `memory` 和 `pids` 這兩個 controller 委派給使用者。想連 `cpu` 一起委派的話：

```sh
sudo mkdir -p /etc/systemd/system/user@.service.d
printf '[Service]\nDelegate=cpu cpuset io memory pids\n' | sudo tee /etc/systemd/system/user@.service.d/delegate.conf
sudo systemctl daemon-reload
```

沒有委派的話，light-container 會印出警告，容器照樣會跑，只是沒有資源上限。

### AppArmor（Ubuntu 23.10 以後）

Ubuntu 預設會用 AppArmor 限制非特權的 user namespace（`kernel.apparmor_restrict_unprivileged_userns=1`），這會擋掉 light-container 需要的 mount。可以幫執行檔寫一個允許 `userns` 的 AppArmor profile，或是用 `sudo sysctl kernel.apparmor_restrict_unprivileged_userns=0` 把這個限制關掉。

## 網路

有裝 [slirp4netns](https://github.com/rootless-containers/slirp4netns) 的話，light-container 會幫每個容器各啟動一個。容器會拿到一張可以往外連線的 `tap0`，DNS 在 `10.0.2.3`。沒有 slirp4netns 的話，容器就只有 loopback。

```sh
sudo apt install slirp4netns
```

## 測試

```sh
./tests/run.sh
```

這會用 Docker 建一個 Debian 映像檔，在 privileged container 裡以一般使用者的身分跑 end-to-end 測試，檢查 namespace、overlay rootfs、`/dev`、capability 和 seccomp、cgroup 限制、網路、signal 和 exit status。

## 授權

MIT，詳見 [LICENSE](LICENSE)。
