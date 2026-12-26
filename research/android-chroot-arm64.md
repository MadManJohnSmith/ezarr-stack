# Android chroot provisioning constraints (Ubuntu ARM64 without `systemd`)

Research date: 2026-12-26  
Scope: technical constraints for provisioning an **Android chroot** **Deployment Profile** (Ubuntu 24.04 ARM64 without `systemd` or Docker).

## Executive Summary

An **Ubuntu 24.04 LTS (`arm64`)** chroot on Android can run the full media stack (`Jellyfin`, `Sonarr`, `Radarr`, `Prowlarr`, `Bazarr`, `Homarr`, `qBittorrent-nox`, `FlareSolverr`, `rclone`, `mergerfs`, plus supporting **Services** such as `Redis`, `Tailscale`, `Nginx`, and `cron`) **without `systemd`**, provided the host kernel and provisioner account for six structural constraints:

1. **Architecture and `glibc`**: `ubuntu-base` ARM64 ships no kernel and runs directly on the Android host kernel; `glibc 2.39` only requires Linux `>= 3.7` on `aarch64` as a historical baseline, but an older Android kernel (`4.14.x`) omits or disables modern subsystems (`nf_tables`, `PID_NS`, `USER_NS`, `CGROUP_PIDS`, `CGROUP_DEVICE`) and triggers known warnings/bugs such as `ARM64-COW-BUG` in Redis.
2. **No `systemd` and foreign PID 1**: PID 1 is `/system/bin/init`; even if `systemctl`/`systemd-analyze` binaries are present in the rootfs, no service manager or unified cgroup v2 exists. Supervision falls to an orchestrator script (`arr-stack`), `cron` (with `flock -n -o` and `timeout`), custom **Watchdogs** and **Guards**, `oom_score_adj`, and a RAM-backed (`tmpfs`) kill-switch.
3. **Packaging incompatible with `snap` or native Docker**: Ubuntu 24.04 turns `chromium-browser` into a Snap bridge package (requiring `systemd`/`snapd`), unusable in a chroot; `FlareSolverr` officially recommends Docker for ARM64, so native execution requires a native Chromium `.deb` + matched ChromeDriver (e.g., `ppa:xtradeb/apps`) and `/dev/shm`. Native Docker is also unviable on `4.14` kernels lacking `PID_NS`/`USER_NS`/`CGROUP_PIDS`/`CGROUP_DEVICE`.
4. **FUSE and `EXDEV` in merged storage**: `rclone` and `mergerfs` rely on `/dev/fuse` and `fuse3` (`fusermount3`); hardlinks and renames across distinct `mergerfs` branches return `EXDEV`.
5. **Android networking and `/dev` quirks**: the TUN node lives at `/dev/tun` (requiring a `/dev/net/tun -> /dev/tun` symlink), `iptables` may require the `iptables-legacy` backend when `CONFIG_NF_TABLES` is absent, the kernel clock may not persist without a stable RTC (requiring HTTP/NTP sync at boot), and `/dev/fd` may be missing if chroot setup does not link it.
6. **Key differences between TWRP recovery and rooted Android (Magisk / KernelSU)**: TWRP bypasses the Android lifecycle (no Doze, no Phantom Process Killer, no `ActivityManager`, and typically `permissive` SELinux), simplifying 24/7 persistence and protecting against normal-boot hardware faults on affected boards. In exchange, it requires maintaining a custom boot hook, lacks Android connectivity frameworks and user-space power/Wi-Fi management, and depends on vendor-specific `sysfs` nodes.

> **Method and privacy note:** Software requirements come from official documentation and primary sources listed at the end. Empirical observations come from a strictly **read-only** inspection of an inspected reference Linux 4.14 ARM64 Android chroot, omitting all private IPs, domains, credentials, remote identifiers, device codenames, and usernames.

---

## 1. Base requirements: Ubuntu Base ARM64, `glibc`, and Linux kernel

| Layer | Official requirement / primary source | Observed in reference chroot | Provisioning implication |
| :--- | :--- | :--- | :--- |
| Base rootfs | `ubuntu-base-24.04.x-base-arm64.tar.gz` is a minimal tarball (`apt`, `dpkg`, `bash`) with no kernel ([Ubuntu cdimage][1]). | `Ubuntu 24.04.5 LTS (Noble Numbat)`, `arm64`. | Reusable across ARM64 Android devices; kernel and modules depend on the device. |
| `glibc` | Ubuntu 24.04 ships `glibc 2.39`; upstream historical baseline for `aarch64` is kernel `>= 3.7`, though newer features invoke later syscalls (`clone3`, `openat2`, etc.) ([Ubuntu packages][2], [`glibc` / Linux baseline][3]). | `glibc 2.39` on Linux `4.14.x` (`aarch64`, `SMP PREEMPT`). | Works on Android 4.14+ kernels, but provisioning must tolerate missing modern syscalls/features. |
| `systemd` (unused) | `systemd v255` (in Ubuntu 24.04) requires kernel `>= 3.15` and recommends `>= 4.15` for full cgroup v2 (`cpu` controller, `cgroup-bpf`) ([systemd v255 README][4]). | PID 1 = `/system/bin/init second_stage`. `systemd` **inactive** even though `/usr/bin/systemctl` and `/usr/bin/systemd-analyze` exist. | Do not depend on `.service` units, `journald`, timers, or `snapd`; launch **Services** directly or replace Snap packages. |
| Base RAM and disk | Ubuntu minimal/server ARM64 recommends `1–2 GiB` RAM and `>= 2.5–4 GiB` disk; unpacked `ubuntu-base` is ~50–100 MB ([Ubuntu Docs][5]). | 8 ARMv8 cores (`fp asimd aes pmull sha1 sha2 crc32 atomics lrcpc dcpop asimddp`), `7.4 GiB` RAM, `4.0 GiB` swap (`2 GiB zram0` + `2 GiB swapfile`), `227 GiB` `/data` on `f2fs` (`36%` used, `4%` inodes). | `.NET`, Node, and Chromium **Services** raise real requirements well above the Ubuntu Base minimum. |
| Containers / namespaces | Docker/Podman/LXC and strict sandboxes commonly require `PID_NS`, `USER_NS`, `CGROUP_PIDS`, `CGROUP_DEVICE`, `MEMCG`, `OVERLAY_FS`. | Present: `CONFIG_NET_NS=y`, `CONFIG_UTS_NS=y`, `CONFIG_OVERLAY_FS=y`, `CONFIG_FUSE_FS=y`, `CONFIG_MEMCG=y`, `CONFIG_BLK_CGROUP=y`, `CONFIG_BPF_SYSCALL=y`, `CONFIG_CGROUP_BPF=y`, `CONFIG_SECCOMP_FILTER=y`. **Absent (`is not set`)**: `CONFIG_PID_NS`, `CONFIG_USER_NS`, `CONFIG_CGROUP_PIDS`, `CONFIG_CGROUP_DEVICE`, `CONFIG_NF_TABLES`. `/proc/self/ns` exposes only `cgroup`, `mnt`, `net`, `uts`. | Portable provisioning **cannot assume native Docker** on older Android kernels (`4.14.x`); it must support native container-free installation. |
| `cgroup` | cgroup v1 vs. unified v2. | `/proc/cgroups` shows `cpuset`, `cpu`, `cpuacct`, `schedtune`, `blkio`, `freezer` (no `memory` or `pids` there; `cmdline` includes `cgroup.memory=nokmem,nosocket`, `cgroup_disable=pressure`, `androidboot.memcg=1`). | Do not rely on `systemd-run`, `MemoryMax`, or `TasksMax` to cap memory or process leaks. |
| Redis on older ARM64 kernels | Redis 5.0.14+ / 6.0+ aborts upon detecting (or failing to test) the `madvise(..., MADV_FREE)` + `fork()` bug on unpatched ARM64 kernels (`ARM64-COW-BUG`) ([Redis upstream][6]). | Configured with `ignore-warnings ARM64-COW-BUG` and `appendonly no`, started with `--ignore-warnings ARM64-COW-BUG`. | On Android 4.x ARM64 kernels, document `BGSAVE` corruption risk (or disable persistence when used purely as ephemeral cache). |

---

## 2. Per-Service stack requirements (primary sources vs. reference chroot)

All verified binaries in the inspected reference Linux 4.14 ARM64 Android chroot are **64-bit `AArch64` ELF**, except Python scripts and wrappers.

| Service | Official ARM64 requirements / runtime / deps | Behavior without `systemd` and observed reference state | Constraints or friction points |
| :--- | :--- | :--- | :--- |
| **Jellyfin** | Official APT repository for Ubuntu `arm64` (enable `universe`). Requires `jellyfin-ffmpeg` for transcoding/tone-mapping. `.NET` runtime requires `libicu`, `libssl`, and `glibc >= 2.23` ([Jellyfin docs][7], [Microsoft .NET Linux deps][8]). Since **10.11.0**, checks for `>= 2 GiB` free space in data/tmp directories before starting ([Jellyfin releases][9]). | `Jellyfin.Server 12.1.0.0`, `AArch64` ELF, self-contained (`net10.0`, `Microsoft.NETCore.App` / `AspNetCore` `10.0.12`, `System.GC.Server: false`). Uses `jellyfin-ffmpeg6` (`6.0.1-8-noble`) symlinked into `/usr/local/bin/{ffmpeg,ffprobe}`. Launched with explicit `--datadir`, `--cachedir`, `--configdir`, `--logdir`, `--webdir`, `--ffmpeg`, and `oom_score_adj = -300`. | Fails to start if `/data` drops below `2 GiB` free. On ARM64 SoCs without RKMPP/VAAPI/NVENC, hardware acceleration is not supported the same way as RK3588 or discrete GPUs; `/dev/video*` (`android_media`), `/dev/dri/{card0,renderD128}`, and vendor GPU nodes exist, but general transcoding falls back to CPU. |
| **Sonarr** | Official `linux-arm64` self-contained `.NET` tarball. Native deps: `libicu`, `openssl`/`libssl`, `libsqlite3` ([Sonarr][10], [Microsoft .NET Linux deps][8]). | `AArch64` ELF, self-contained in `/opt/Sonarr/Sonarr`, launched with `-nobrowser -data=/var/lib/sonarr`. **`runtimeconfig.json` reports `net6.0` (`6.0.13`)**. | `.NET 6` is EOL; although self-contained with `libicu74` and `libssl3t64`, the gap versus Radarr/Prowlarr (`.NET 10`) matters for future upgrades and security patches. |
| **Radarr** | Official `linux-arm64` self-contained `.NET` tarball; same native deps (`libicu`, `libssl`, `libsqlite3`) ([Radarr][11], [Microsoft .NET Linux deps][8]). | `AArch64` ELF, self-contained in `/opt/Radarr/Radarr`, `-nobrowser -data=/var/lib/radarr`. **`runtimeconfig.json`: `net10.0` (`10.0.16`)**. | A mount **Guard** stops Radarr and Sonarr when remote storage is unhealthy, preventing them from marking **Media** as deleted. |
| **Prowlarr** | Official `linux-arm64` self-contained `.NET` tarball; same native deps ([Prowlarr][12], [Microsoft .NET Linux deps][8]). | `AArch64` ELF, self-contained in `/opt/Prowlarr/Prowlarr`, `-nobrowser -data=/var/lib/prowlarr`. **`runtimeconfig.json`: `net10.0` (`10.0.16`)**. | Indexers behind Cloudflare protection depend on `FlareSolverr`. |
| **Bazarr** | Python `>= 3.10`, `python3-dev`/`python3-pip`, `libxml2-dev`, `libxslt1-dev`, `python3-lxml`, `ffmpeg`, `unrar-free`/`unrar`, `libatlas-base-dev` (PEP 668 recommends a `venv` or APT packages) ([Bazarr Wiki][13]). | `v1.6.1`, runs on `/usr/bin/python3` (`3.12.3`) with `--config /var/lib/bazarr --no-update` (no dedicated `venv` in `/opt/Bazarr`). `requirements.txt` pins `numpy>=1.12.0,<2.4.0` (avoids segfaults on older ARM CPUs), `webrtcvad-wheels>=2.0.10`, and `Pillow>=9.0.0 --only-binary=Pillow`. | **Critical no-`systemd` gotcha**: must run with `PATH=/usr/local/bin:/usr/bin:/bin`. Without `/usr/local/bin`, it fails to find `ffprobe` (symlink to `jellyfin-ffmpeg`), loops at 100% CPU on one core, and never opens port `6767`. |
| **Homarr** | Officially `linux/amd64` and `linux/arm64` (`arm/v7` unsupported), minimum `500 MB` RAM, `600 MB` disk, writable `/appdata`. Docker is the recommended path; standalone requires Node.js and manual dependency/update upkeep ([Homarr Docs][14]). | `/opt/homarr` holds an **extracted Alpine Linux 3.24.1 (`musl`) rootfs** (including unused `/opt/homarr/usr/local/bin/node`), **while the running process invokes Ubuntu's `glibc` `/usr/bin/node` (`v20.20.2`)** from `/opt/homarr/app/apps/nextjs` (`exec node server.js`) with `DB_DRIVER=better-sqlite3`, local Redis, and `NODE_EXTRA_CA_CERTS`. | **Mixed-ABI risk**: `ldd` confirms `/opt/homarr/app/build/better_sqlite3.node` and `sharp-linuxmusl-arm64-0.35.3.node` link **both** `libc.musl-aarch64.so.1` (symlinked to `/usr/lib/aarch64-linux-musl/libc.so`) and `libc.so.6`. Works via a `musl` shim, but fragile and unsuitable as a portable provisioning pattern. |
| **qBittorrent-nox** | Headless ARM64 binary (distro or static) linked against Qt (`qt6-base` or minimal) and compatible `libtorrent-rasterbar`; requires accepting the legal notice (`Accepted=true` in `qBittorrent.conf`) before automation ([qBittorrent GitHub][15]). | `v4.6.3`, `AArch64` ELF at `/usr/bin/qbittorrent-nox`, launched with `HOME=/root nice -n 10 ionice -c 2 -n 7` to avoid starving Jellyfin or imports on CPU/I/O. | Without `systemd`, abrupt `pkill -9` skips flushing torrent resume data cleanly. Explicit `HOME=/root` is required when config resides under `/root`. |
| **FlareSolverr** | Official README restricts source installs to `x64` (Python 3.11+, Chrome/Chromium on Linux, `Xvfb`) and directs other architectures to Docker (`linux/arm64`); containers commonly require `libseccomp2 >= 2.5` and RAM headroom for multiple Chromium processes ([FlareSolverr README][16]). | `v3.5.2`, runs natively in `/opt/FlareSolverr/venv` (`Python 3.12.3`), `HOST=127.0.0.1`, with `selenium==4.47.0`, `bottle`, `waitress`, `xvfbwrapper`. Uses **native `.deb` `chromium 156.0.8078.159-1xtradeb1.2404.1`**, `chromium-driver`, and `chromium-sandbox` from `ppa:xtradeb/apps`, symlink `/app/chromedriver -> /usr/bin/chromedriver`, `tmpfs` `/dev/shm`, and `oom_score_adj = +300`. | **Critical Ubuntu 24.04 chroot gotcha**: `apt install chromium-browser` installs a **Snap** wrapper, unusable without `systemd`/`snapd` ([Ubuntu/xtradeb][17]). A native `.deb` avoids Snap but retains RAM pressure and requires strict version pairing between Chromium and ChromeDriver. |
| **rclone** | Official Go `linux-arm64` binary; `rclone mount` requires **FUSE 3** (`fuse3` / `fusermount3`) and `user_allow_other` in `/etc/fuse.conf` for non-root mounts ([rclone install][18], [rclone mount][19]). | `rclone v1.76.1`, `AArch64` ELF in `/usr/local/bin/rclone`. Mounted as `root` with `--allow-other`, `--vfs-cache-mode full`, `25G` cache cap, `--umask 002`, loopback RC. `fuse3 3.14.0-5build1` and `libfuse2t64` installed; `/etc/fuse.conf` unmodified (not needed as `root`). | Without `systemd`, the mount script must clean stale/zombie FUSE mounts (`ENOTCONN`) via `umount -l` / `fusermount -uz`, probing RC health before killing processes. |
| **mergerfs** | C++ over standard FUSE; supports `arm64` natively. Needs `allow_other` for multi-user access. `link()` and `rename()` across distinct branches return **`EXDEV`** unless configured otherwise or kept within one branch/mount ([mergerfs docs][20]). | `mergerfs 2.33.5`, `AArch64` ELF, merging local and remote branches at `/data/media` (`fuse.mergerfs`, `default_permissions,allow_other`). | Hardlinks from downloads outside the **Unified Media Root** into `/data/media` fail with `EXDEV` (only work within the same physical filesystem). |
| **Support: Tailscale / Redis / Nginx / cron** | Tailscale requires `/dev/net/tun` for kernel TUN mode. Nginx and Vixie cron run natively on ARM64 without `systemd`. | `tailscaled 1.106.6` (`AArch64` ELF) links `/dev/net/tun -> /dev/tun` and sets `tailscale set --accept-dns=false` to leave `/etc/resolv.conf` untouched. `cron` reads `/etc/localtime` only at startup (restart if timezone changes). | Without `systemd`, cron `flock` invocations must live on the crontab line with `-n -o` plus `timeout` so long-lived child daemons never inherit the lock descriptor. |

---

## 3. Observed environment constraints in the reference Android chroot

### 3.1 Boot, PID 1, and supervision without `systemd`
- The chroot does not control kernel boot; the host runs `/system/bin/init second_stage`. From inside the chroot, `/system`, `/vendor`, `/firmware`, `/persist`, `/twres`, and `/sbin/recovery` are **not** mounted or visible, though `/proc/1/exe` still points to `/system/bin/init`.
- All **Services** launch detached via `nohup ... </dev/null >log 2>&1 &` from an orchestrator script (`arr-stack`) managing a fixed service list (`cron`, `network_check`, `redis`, `avahi`, `nginx`, `qbittorrent-nox`, `jellyfin`, `prowlarr`, `radarr`, `sonarr`, `bazarr`, `homarr`, `flaresolverr`, `cloudflared`, `tailscale`, plus any optional local utilities).
- Stopping via `pkill -f` / `pkill -x` requires bracket-class patterns (e.g., `[/]opt/Bazarr/bazarr`, `[f]laresolverr`) so SSH sessions do not match and kill themselves.
- **Memory management without `MemoryMax`**: alongside selective `oom_score_adj` (`-300` Jellyfin, `+300` FlareSolverr, `0` `cloudflared`/`tailscaled`), a 30 s RAM-only loop (`freeze-guard.sh`) reads only `/proc/loadavg` and `/proc/meminfo` and writes logs to `/dev/shm/freeze-guard.log` (`tmpfs`) so it stays responsive when data storage stalls on I/O.
- Hierarchical `swap`: `/dev/zram0` (`2 GiB`, priority `10`) ahead of `/data/swapfile` (`2 GiB`, priority `-2`).

### 3.2 Minimal mounts and `/dev` nodes
Observed `/proc/mounts` entries and provisioning requirements:

| Path / node | Observed type and options | Practical note |
| :--- | :--- | :--- |
| `/proc` | `proc rw,nosuid,nodev,relatime,gid=3009,hidepid=2` | `hidepid=2` is inherited from Android; hides other UIDs' processes if a **Service** ever runs non-root. |
| `/sys` | `sysfs rw,seclabel,nosuid,nodev,relatime` | Required for thermal sensors (`thermal_zone*`), battery (`power_supply/*`), and link state. `/sys/fs/selinux/enforce` is not mounted inside the chroot. |
| `/dev` | `tmpfs rw,seclabel,nosuid,relatime,mode=755` | Provides `/dev/null`, `/dev/zero`, `/dev/random`, `/dev/urandom`, `/dev/tty`, `/dev/console`, `/dev/fuse` (`10,229`, `0666`), `/dev/loop-control`, `/dev/ashmem`, `/dev/binder -> /dev/binderfs/binder`. |
| `/dev/pts` | `devpts rw,seclabel,relatime,mode=600,ptmxmode=000` | Needed for SSH and PTYs; `ptmxmode=000` blocks direct `ptmx` opens for non-root users. |
| `/dev/shm` | `tmpfs rw,seclabel,nosuid,nodev,relatime` (`3.7G`) | Required by Chromium/FlareSolverr and RAM-backed logs (`freeze-guard`). `arr-stack` mounts it explicitly if absent. |
| `/dev/fd` | **Missing** (`No such file or directory`) | Even when `/dev/stdin`, `/dev/stdout`, and `/dev/stderr` link to `/proc/self/fd/{0,1,2}`, missing `/dev/fd -> /proc/self/fd` breaks `bash` process substitution (`<(...)`). Portable bootstrap must create it. |
| `/dev/net/tun` | Symlink `/dev/net/tun -> /dev/tun` (`10,200`, `1000:1016`, `0660`) | Android places the node at `/dev/tun` instead of `/dev/net/tun`; Tailscale and `tun2socks` need this symlink (or `mknod c 10 200`). |
| `/dev/video*`, `/dev/dri/*`, vendor GPU nodes, `/dev/ion` | V4L2 nodes (`video0..2`, `video32..34`, `android_media` group), DRI (`card0`, `renderD128`), vendor GPU node, `ion`. | Exposed via `/dev` bind, but effective Ubuntu use depends on ARM/vendor userspace drivers not shipped by default in `ubuntu-base`. |
| `/data` and `/mnt/local_storage` | `f2fs rw,lazytime,seclabel,nosuid,nodev,noatime,inlinecrypt,reserve_root=32768,resuid=0,resgid=1065,fsync_mode=nobarrier` | Private bind `/mnt/local_storage` avoids viewing overlaid FUSE mounts on `/data/media`. `nosuid,nodev` precludes setuid binaries under `/data`. |

### 3.3 Networking, firewall, and clock
- **Firewall backend**: `/etc/alternatives/iptables` and `ip6tables` point to `iptables-legacy` (`v1.8.10`). `nft list ruleset` fails with `netlink: Error: cache initialization failed: Invalid argument` because `CONFIG_NF_TABLES` is absent. Native `nftables` rules cannot run on this `4.14` kernel.
- **Interfaces**: `lo`, `eth0` (LAN IPv4 plus global/link-local IPv6), and `tailscale0` (alongside virtual Android interfaces: `bond0`, `dummy0`, `ip_vti0`, `ip6_vti0`, `sit0`, `ip6tnl0`).
- **DNS**: `/etc/resolv.conf` is managed explicitly with public resolvers (e.g., `1.1.1.1`, `8.8.8.8`, `1.0.0.1`) and `tailscale set --accept-dns=false`; the `100.100.100.100` stub is not used.
- **Clock without persistent RTC**: on boot, `sync-clock.sh` reads an HTTP `Date` header and sets `date -s` keyed on `/proc/sys/kernel/random/boot_id` so TLS, `rclone`, `apt`, and `cloudflared` do not fail.

### 3.4 Storage (`f2fs`) and FUSE
- Internal storage uses `f2fs` on `/dev/block/dm-6` (`inlinecrypt`). When `f2fs` exhausts free segments, garbage collection (GC) stalls and processes hang in uninterruptible sleep (`D`), so disk **Guards** must pause downloads before reaching `90%`.
- `rclone` (`fuse.rclone`) and `mergerfs` (`fuse.mergerfs`) stack on `/data/remote` and `/data/media`. Stopping a single **Service** must never unmount `/data/media` or `/data/remote`.

### 3.5 Power, battery, and thermals (`sysfs`)
- Under `/sys/class/power_supply/battery/`:
  - `input_suspend`: `-rw-r--r--` (**writable**; used by the battery **Guard** to hold charge between 50% and 60% and suspend charging at `temp >= 42.0 °C`).
  - `charge_control_limit` and `constant_charge_current_max`: `-r--r--r--` (**read-only** even as `root` on this kernel).
  - Under `/sys/class/power_supply/usb/`: monitor `present` rather than `online`, because `online` drops to `0` when `input_suspend=1`.
- Thermal sensors exposed under `/sys/class/thermal/thermal_zone*` (`aoss*`, `cpu-*`, `gpuss-0-usr`, `cwlan-usr`).

---

## 4. Comparison: chroot under TWRP recovery vs. rooted Android (Magisk / KernelSU)

| Dimension | Chroot under **TWRP recovery** | Chroot under **rooted Android (Magisk / KernelSU)** |
| :--- | :--- | :--- |
| **Lifecycle and boot** | Boots directly into minimal recovery; the reference setup invokes a recovery hook to start the chroot without loading Android. | Magisk runs scripts in `/data/adb/service.d/` (`late_start service`) with bootloop protection after two failed `boot_completed` boots ([Magisk docs][21]). KernelSU runs `service.sh` in `late_start service` with its own BusyBox ([KernelSU docs][22]). |
| **SELinux** | Typically `permissive` (confirmed via `cmdline`: `androidboot.selinux=permissive`). Fewer `avc: denied` failures when mounting FUSE, opening sockets, or touching `sysfs`. | Normally `enforcing` ([Android SELinux][23]). Binaries in `/data` need proper contexts, `sepolicy.rule` entries (supported by Magisk and KernelSU), or explicit exceptions; otherwise `/dev/fuse`, `/dev/tun`, or `sysfs` access fails. |
| **Mount namespaces** | Single global mount tree owned by recovery; bind mounts and FUSE are directly visible to chroot and `adbd`. | Android isolates mount namespaces per app. Magisk needs `su --mount-master` (`-t 0`) to act in the global namespace ([Magisk tools][24]); KernelSU uses systemless mounts via metamodules (`meta-overlayfs`) in `post-fs-data` ([KernelSU docs][22]). |
| **Process survival (PPK / Doze / LMK)** | **No** `ActivityManager`, Doze, or Phantom Process Killer. Only the kernel OOM killer and `CONFIG_ANDROID_LOW_MEMORY_KILLER` apply. | Android 12+ enforces **Phantom Process Killer** (default global cap of 32 background child processes killed with `SIGKILL` / signal 9) ([Android docs / Issue Tracker][25]), plus Doze, App Standby, and userspace LMK; requires disabling PPK (`device_config` / module) and holding wakelocks. |
| **`adbd` access and recovery** | `adbd` runs as root independent of Android framework; if the chroot fails, physical/ADB recovery stays reachable. | `adbd` depends on Android developer settings (can be lost on reset or without prior auth), though Magisk Safe Mode mitigates module bootloops. |
| **Networking (Wi-Fi / Ethernet / DNS)** | Relies on kernel + custom scripts (`udhcpc`/static IP/USB dongle/tunnel); no Android connectivity stack fighting routes and no `netd` rewriting `iptables`. | Wi-Fi, cellular, and USB tethering work natively via Android, but `netd` enforces routing policies (`ip rule` per table/UID), Private DNS, and per-network firewalls that clash with `iptables-legacy`/Tailscale/Nginx. |
| **Power, battery, and thermals** | No vendor Android thermal/battery daemon (only kernel/PMIC behavior); control stays in explicit **Guard** scripts. | Vendor daemons may overwrite charging `sysfs` nodes or enforce thermal throttling and automatic shutdown. |
| **Hardware and risks** | On boards with hardware faults during normal Android boot (e.g., sudden-death / SDS risk on affected models), recovery avoids triggering normal boot. Saves ~300–1500 MB RAM vs. full Android framework. | Preserves Android utilities (apps, sensors, complex Wi-Fi), at higher baseline RAM/CPU cost and without bypassing normal-boot hardware risk on affected devices. |
| **Device portability** | Requires compatible TWRP image and recovery auto-boot mechanism; newer A/B or FBE devices often lack maintained TWRP builds. | More portable on modern GKI devices (KernelSU 5.10+) or Magisk, at the cost of handling SELinux, PPK, `mount-master`, and `netd`. |

---

## 5. Device-specific constraints vs. portable Android ARM64 constraints

### Specific to the inspected reference device (do not assume elsewhere)
- **No-normal-Android-boot constraint (SDS)**: physical board fault on certain devices where only `adb reboot recovery` is safe.
- **Concrete Linux `4.14.x` kernel build**: missing `CONFIG_NF_TABLES`, `CONFIG_PID_NS`, `CONFIG_USER_NS`, `CONFIG_CGROUP_PIDS`, `CONFIG_CGROUP_DEVICE`; `ARM64-COW-BUG` present in Redis; `androidboot.selinux=permissive`; `/proc/cmdline` with `cgroup.memory=nokmem,nosocket`.
- **Vendor PMIC charging nodes**: `input_suspend` writable and `charge_control_limit` / `constant_charge_current_max` read-only; `usb/present` vs. `usb/online` (other PMICs use `charging_enabled`, `battery_charging_enabled`, or vendor-specific names).
- **Recovery auto-boot hook**: model-specific TWRP startup hook mechanism.
- **Physical storage and network layout**: `227 GiB` `f2fs` (`inlinecrypt`), `2 GiB zram0` + `2 GiB swapfile`, USB Ethernet interface `eth0` (other phones expose `wlan0` or `rndis0`), and vendor V4L2/GPU device nodes.
- **Inherited packaging drift**:
  - `Sonarr` still on `.NET 6.0.13` (EOL) while `Radarr`/`Prowlarr`/`Jellyfin` run `.NET 10.0`.
  - `Homarr` extracted from an Alpine (`musl`) image running under `glibc` Node via a `/lib/libc.musl-aarch64.so.1` shim.
  - `Bazarr` installed without a dedicated `venv` in `/opt/Bazarr`.
  - Monolithic launcher script using `pkill -9` and a fixed local service list.

### Portable across Android ARM64 chroots (Ubuntu 24.04)
- `ubuntu-base-24.04-base-arm64.tar.gz` plus native `AArch64` ELF binaries (no Docker dependency).
- Supervision without `systemd`: single orchestrator, `cron` with `flock -n -o` + `timeout` on the crontab line, HTTP healthchecks, selective `oom_score_adj`, and a `tmpfs`-logged kill-switch.
- Chroot mount bootstrap: `/proc`, `/sys`, `/dev`, `/dev/pts`, `/dev/shm` (`tmpfs`), symlink `/dev/fd -> /proc/self/fd` (if missing), and symlink `/dev/net/tun -> /dev/tun` (if TUN lives at `/dev/tun`).
- Native ARM64 dependencies per **Service**:
  - `.NET` apps (`Jellyfin`, `Sonarr`, `Radarr`, `Prowlarr`): `libicu`, `libssl`, `libsqlite3`, and `>= 2 GiB` free for Jellyfin 10.11+.
  - `Bazarr`: Python `>= 3.10`, dedicated `venv` recommended, `ffmpeg`/`ffprobe` strictly on `PATH` (`PATH=/usr/local/bin:/usr/bin:/bin`), `numpy < 2.4.0` for older ARM CPUs.
  - `FlareSolverr`: avoid Ubuntu 24.04's `chromium-browser` Snap stub; use native ARM64 `.deb` + paired `chromedriver` + `/dev/shm`.
  - `rclone` + `mergerfs`: `fuse3` (`fusermount3`), `/dev/fuse`, stale-mount (`ENOTCONN`) cleanup, and `EXDEV` awareness for hardlinks.
  - `qBittorrent-nox`: `Accepted=true`, `nice`/`ionice`, explicit `HOME`.
  - `Tailscale`: `--accept-dns=false` via `tailscale set` when the chroot manages `/etc/resolv.conf`.
- Boot-time clock sync (HTTP `Date` or NTP) without trusting a persistent RTC, plus dynamic firewall backend detection (`nft` vs. `iptables-legacy`).
- Flash protection strategy (`f2fs` or similar): pause downloads below `90%` usage to preserve GC headroom and avoid `D`-state hangs.

---

## 6. Open questions / fog discovered (`Not yet specified`)

1. **Clean `Homarr` ARM64 provisioning without Docker**: decide between building from source against `glibc` Node (rebuilding `better-sqlite3` and `sharp` for `glibc`), running inside a true Alpine sub-chroot using `/opt/homarr/usr/local/bin/node`, or selecting a lighter dashboard that avoids mixing `musl` and `glibc`.
2. **Maintainable native ARM64 `FlareSolverr` lifecycle**: upstream officially supports Docker only for ARM64; define how to pin and update `chromium` + `chromedriver` together (e.g., `ppa:xtradeb/apps` vs. Debian `bookworm`/`trixie` packages) without breaking `selenium`/`undetected_chromedriver`.
3. **`Sonarr` runtime alignment**: validate upgrading `Sonarr` off `.NET 6.0` (EOL) onto `.NET 8+`/`10+` and reproducing ARM64 tarball checksums.
4. **Unified chroot bootstrap contract**: define one idempotent script mounting `/proc`, `/sys`, `/dev`, `/dev/pts`, `/dev/shm`, creating `/dev/fd` and `/dev/net/tun`, usable from both TWRP hooks and Magisk/KernelSU `service.d`/`service.sh` (including `su --mount-master` and `sepolicy.rule`).
5. **Android GKI kernels (5.10+ / 6.1+)**: on newer devices with KernelSU, `CONFIG_NF_TABLES` may be enabled without `iptables-legacy`, and cgroup v2/Docker may behave differently; provisioning should probe capabilities (`zcat /proc/config.gz`, `nft list ruleset`, `/proc/cgroups`) instead of assuming `4.14`.
6. **Hardware video acceleration across ARM64 SoCs**: validate whether V4L2/Venus (`/dev/video*`) or GPU paths on Qualcomm/MediaTek/Rockchip SoCs justify the complexity over software transcoding paired with Direct Play and universally compatible audio.

---

## 7. Primary sources

[1]: https://cdimage.ubuntu.com/ubuntu-base/releases/24.04/release/
[2]: https://packages.ubuntu.com/noble/libc6
[3]: https://www.kernel.org/doc/html/latest/arm64/
[4]: https://github.com/systemd/systemd/blob/v255/README
[5]: https://ubuntu.com/server/docs
[6]: https://github.com/redis/redis
[7]: https://jellyfin.org/docs/general/installation/linux/
[8]: https://learn.microsoft.com/en-us/dotnet/core/install/linux
[9]: https://github.com/jellyfin/jellyfin/releases/tag/v10.11.0
[10]: https://sonarr.tv/
[11]: https://radarr.video/
[12]: https://prowlarr.com/
[13]: https://wiki.bazarr.media/Getting-Started/Installation/Linux/linux/
[14]: https://homarr.dev/docs/getting-started/installation/
[15]: https://github.com/qbittorrent/qBittorrent
[16]: https://github.com/FlareSolverr/FlareSolverr
[17]: https://launchpad.net/~xtradeb/+archive/ubuntu/apps
[18]: https://rclone.org/install/
[19]: https://rclone.org/commands/rclone_mount/
[20]: https://github.com/trapexit/mergerfs
[21]: https://topjohnwu.github.io/Magisk/guides.html
[22]: https://kernelsu.org/guide/module.html
[23]: https://source.android.com/docs/security/features/selinux
[24]: https://topjohnwu.github.io/Magisk/tools.html
[25]: https://issuetracker.google.com/issues/205156966

- Ubuntu Base 24.04 LTS (`arm64`): https://cdimage.ubuntu.com/ubuntu-base/releases/24.04/release/
- Ubuntu 24.04 (`noble`) `libc6` (`glibc 2.39`): https://packages.ubuntu.com/noble/libc6
- `systemd v255` `README` (kernel and cgroup v2 requirements): https://github.com/systemd/systemd/blob/v255/README
- Ubuntu Server Docs (baseline requirements): https://ubuntu.com/server/docs
- Redis (`ARM64-COW-BUG` / `ignore-warnings`): https://github.com/redis/redis
- Jellyfin Linux installation & `jellyfin-ffmpeg`: https://jellyfin.org/docs/general/installation/linux/
- Jellyfin `v10.11.0` (`2 GiB` free-space check): https://github.com/jellyfin/jellyfin/releases/tag/v10.11.0
- Microsoft .NET Linux prerequisites (`glibc`, `libicu`, `libssl`): https://learn.microsoft.com/en-us/dotnet/core/install/linux
- Sonarr / Radarr / Prowlarr (official `linux-arm64` sites): https://sonarr.tv/ , https://radarr.video/ , https://prowlarr.com/
- Bazarr Linux installation Wiki: https://wiki.bazarr.media/Getting-Started/Installation/Linux/linux/
- Homarr Installation Docs: https://homarr.dev/docs/getting-started/installation/
- qBittorrent upstream: https://github.com/qbittorrent/qBittorrent
- FlareSolverr README / official repository: https://github.com/FlareSolverr/FlareSolverr
- XtraDeb Apps PPA (native Chromium `.deb` for Ubuntu 24.04): https://launchpad.net/~xtradeb/+archive/ubuntu/apps
- rclone install and `rclone mount` (`fuse3`/`fusermount3`): https://rclone.org/install/ , https://rclone.org/commands/rclone_mount/
- mergerfs (`trapexit/mergerfs`, FUSE, `allow_other`, `EXDEV`): https://github.com/trapexit/mergerfs
- Magisk Developer Guides & Tools (`service.d`, `boot_completed`, `sepolicy.rule`, `--mount-master`): https://topjohnwu.github.io/Magisk/guides.html , https://topjohnwu.github.io/Magisk/tools.html
- KernelSU Module Guide (`service.sh`, `metamount.sh`, SELinux): https://kernelsu.org/guide/module.html
- Android SELinux Docs: https://source.android.com/docs/security/features/selinux
- Android Phantom Process Killer (`ActivityManager`, official Issue Tracker): https://issuetracker.google.com/issues/205156966
- Read-only empirical inspection of a reference Linux 4.14 ARM64 Android chroot conducted on `2026-12-26` (`uname -a`, `/proc/config.gz`, `/proc/mounts`, `/proc/cgroups`, `/proc/self/ns`, `/proc/cmdline`, `/proc/swaps`, `/dev/*`, `/sys/class/power_supply/*`, `iptables-legacy`/`nft`, `runtimeconfig.json`, `ldd` on Homarr native modules, `dpkg`, and sanitized service launcher/guard structure).
