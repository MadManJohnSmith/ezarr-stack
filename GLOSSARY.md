# ezarr-stack

Public media-stack kit for installing, configuring, backing up, and restoring a self-hosted Jellyfin and *arr stack across Docker and Android chroot hosts.

## Architecture and Runtime

**Deployment Profile**:
The target runtime platform where the stack executes: `Docker` (PC, mini-PC, or Raspberry Pi) or `Android chroot` (repurposed Android device running Ubuntu ARM64 without systemd or Docker).
_Avoid_: target, platform, environment, profile

**Module**:
A user-toggleable functional capability in the kit (such as `media`, `arr`, `subtitles`, `cloud-storage`, `remote-access`, or `guards`).
_Avoid_: component, plugin, add-on, feature

**Preset**:
A curated initial selection of **Modules** (such as `minimal`, `standard`, or `full`), independent of the **Deployment Profile**.
_Avoid_: profile, bundle, tier

**Service**:
An individual managed process or container belonging to a **Module** (such as Jellyfin, Sonarr, Radarr, or qBittorrent).
_Avoid_: app, daemon, container

## Data and Artifacts

**Starter Template**:
A public, secret-free declarative configuration pack of best-practice defaults (quality, audio, and subtitle rules, anti-malware exclusions, initial dashboard layout, and default **Guard** thresholds) safe to version and share.
_Avoid_: backup, snapshot, boilerplate, personal config

**Instance Configuration**:
Host- and user-specific non-secret settings (LAN address, custom domain, host paths, local usernames, timezone) belonging to one installation and rewritten by **Restore Adaptation**.
_Avoid_: template, secrets, app state

**App State**:
Operational databases and runtime metadata owned by each **Service** (such as library databases, watch history, and dashboard state). Included in a **Portable Backup**, never in a **Starter Template** or the public repository.
_Avoid_: config, media, cache

**Secrets**:
Credentials, API keys, OAuth or tunnel tokens, passwords, and encryption keys required by **Services**. Kept outside git, stored `0600` on disk, and encrypted inside a **Portable Backup**.
_Avoid_: env vars, config, app state

**Portable Backup**:
An encrypted, user-owned `.ezarr` archive combining **Instance Configuration**, **App State**, and **Secrets** to back up or migrate an installation across hosts and **Deployment Profiles**.
_Avoid_: template, snapshot, tarball, repo backup

**Media**:
User library files (movies, series, subtitles) and active downloads stored under the **Unified Media Root**, never bundled inside a **Portable Backup**.
_Avoid_: app state, backup data

## Operations and Tooling

**Guard**:
A concrete, portable protective rule (such as disk-space, mount/library, or battery protection) that prevents data loss or hardware faults.
_Avoid_: watchdog, monitor, cron job

**Watchdog**:
The supervisor loop or process that evaluates and enforces **Guards** and recovers unhealthy **Services**.
_Avoid_: guard, healthcheck

**Setup Wizard**:
The local-only (`127.0.0.1`) web interface launched by the **Launcher** to guide non-technical users through installation, configuration, backup, and restore.
_Avoid_: dashboard, control panel, web installer

**Launcher**:
The single copy-pasteable command that starts the **Setup Wizard** or invokes the kit CLI without manual dependency setup.
_Avoid_: installer binary, bootstrap script

**Android Provisioner**:
The PC-driven workflow that connects over ADB with root or TWRP to prepare the Ubuntu ARM64 rootfs, service supervisor, and **Guards** for the `Android chroot` **Deployment Profile**.
_Avoid_: flasher, rooting tool

**Restore Adaptation**:
The deterministic rewriting of **Instance Configuration** (host paths, network address, `AllowedHosts`, dashboard tiles, and `Docker` ↔ `Android chroot` path mappings) performed when restoring a **Portable Backup** onto a different host or **Deployment Profile**.
_Avoid_: migration hack, manual fixup

**Unified Media Root**:
The single logical filesystem root containing both downloads and **Media** libraries so imports remain atomic hardlinks without cross-device (`EXDEV`) copies.
_Avoid_: split mounts, mergerfs root

**Sanitization**:
Replacing real host values, identifiers, or **Secrets** with explicit placeholders, RFC 5737 documentation addresses, `example.invalid` domains, or runtime-generated inputs before anything enters the public repository.
_Avoid_: manual redaction, copy-and-delete
