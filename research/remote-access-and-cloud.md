# Remote access and cloud storage options for non-technical users (Docker and Android chroot)

> Research report based strictly on official documentation and primary sources (Cloudflare, Tailscale, rclone, Google OAuth / Drive, mergerfs, and Docker). No production code or personal data.

## Executive Summary

1. **Lowest-friction remote access (both Deployment Profiles):** **Tailscale** in private mode (`tailnet` + **MagicDNS** + **Tailscale Serve** + *node sharing*) requires the fewest manual steps, costs **$0** (*Personal* plan up to 6 users and unlimited user devices), requires no custom domain purchase or DNS migration, and avoids Cloudflare CDN video-streaming restrictions.
2. **Cloudflare Tunnel** is free (*Zero Trust Free* plan, up to 50 users and 1,000 tunnels) and works well on both Docker and ARM64 via remotely managed tunnels using a token, but **requires a custom domain** managed on Cloudflare DNS for stable URLs and **conflicts with the CDN Service-Specific Terms** if used for heavy video streaming or large files without paid services (*Stream*, *R2*, or *Enterprise*). **Quick Tunnels** (`*.trycloudflare.com`) are unsuitable as permanent URLs (ephemeral, capped at 200 concurrent requests, and no reliable SSE support).
3. **Cloud storage in Docker and for non-technical users:** mounting **Google Drive via `rclone` + `mergerfs`** currently presents a high barrier for non-technical users (`rclone`'s built-in shared `client_id` is being retired in `rclone/rclone#9580`, creating a custom OAuth client in Google Cloud Console requires manual browser setup, and leaving the app in *Testing* mode expires refresh tokens every **7 days**), alongside **hard incompatibilities in Docker Desktop** (macOS and Windows/WSL2): `mergerfs` does not support macOS or Windows, `shared`/`rshared` bind mount propagation exists only on native Linux, and managed Docker Engine plugins target Linux only.
4. **Recommendation for the v1 accessible kit:** use **private Tailscale** as the default remote-access **Module** and **100% local storage under a single Unified Media Root** (to preserve hardlinks and atomic moves without `EXDEV`), leaving Cloudflare Tunnel and cloud offload/mounting as optional advanced **Modules** (with no `mergerfs` or FUSE propagation on Docker Desktop).

---

## 1. Remote access: Tailscale vs. Cloudflare Tunnel

### Primary-source comparison

| Criterion | Tailscale (Serve / private network) | Tailscale Funnel (public) | Named Cloudflare Tunnel (remote) | Cloudflare Quick Tunnel |
| :--- | :--- | :--- | :--- | :--- |
| **Base cost** | **$0** *Personal* plan (non-commercial use): up to **6 users**, unlimited user devices, 50 tagged resources ([Tailscale Pricing](https://tailscale.com/pricing), [KB 1154](https://tailscale.com/kb/1154/free-plans-discounts/)). | Included in *Personal* plan (non-commercial use) ([KB 1223](https://tailscale.com/kb/1223/funnel/)). | **$0** *Zero Trust Free* plan (up to **50 users** and **1,000 tunnels**), **plus annual custom domain cost** ([Zero Trust Plans](https://www.cloudflare.com/plans/zero-trust-services/), [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)). | **$0**, no account ([Quick Tunnels](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/quick-tunnels/)). |
| **Requires custom domain?** | **No.** Provides `*.ts.net` names and automatic HTTPS via MagicDNS ([KB 1081](https://tailscale.com/kb/1081/magicdns/), [KB 1312](https://tailscale.com/kb/1312/serve/)). | **No.** Uses `*.ts.net` ([KB 1223](https://tailscale.com/kb/1223/funnel/)). | **Yes.** Stable URLs require a domain whose DNS zone is managed by Cloudflare ([Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)). | **No.** Generates an ephemeral random `*.trycloudflare.com` subdomain that changes on restart ([Quick Tunnels](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/quick-tunnels/)). |
| **Client requirement (TV/phone/PC)** | Install the Tailscale app and sign in (or accept a *node sharing* invite link, [KB 1084](https://tailscale.com/kb/1084/sharing/)). | Browser only (public). | Browser only (or *Cloudflare Access* login if gated). | Browser only. |
| **Media streaming limits / ToS / bandwidth** | Encrypted point-to-point WireGuard traffic within the *tailnet*; no CDN restriction on personal video. | Routed through Tailscale relays with **unconfigurable, unpublished bandwidth limits**; public ports restricted to **443, 8443, and 10000**. Not intended for heavy continuous streaming ([KB 1223](https://tailscale.com/kb/1223/funnel/)). | CDN *Service-Specific Terms* (*Free, Pro, Business*) restrict serving video and large non-HTML files over the CDN unless on *Enterprise* or using paid services (*Stream*, *Images*, *Developer Platform* / R2) ([Service-Specific Terms](https://www.cloudflare.com/service-specific-terms-application-services/)). | Maximum **200 concurrent in-flight requests** (excess returns `429`); unsuitable for production or persistent streaming / SSE ([Quick Tunnels](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/quick-tunnels/)). |
| **Sharing with external people (family/friends)** | *Node sharing*: shares one quarantined node via link with external Tailscale accounts, one-way access, without exposing the rest of the LAN ([KB 1084](https://tailscale.com/kb/1084/sharing/)). | Open public URL with no tunnel-level auth (the app must authenticate). | Public by URL or protected by *Cloudflare Access* (up to 50 free users via email OTP / IdP) ([Zero Trust Plans](https://www.cloudflare.com/plans/zero-trust-services/)). | Temporary public URL (not recommended for ongoing sharing). |
| **LAN access without client on every device** | *Subnet router* reaches LAN hosts from Tailscale clients ([KB 1019](https://tailscale.com/kb/1019/subnets/)). | Not applicable. | Possible via Cloudflare One private routes (requires WARP client on each device). | Not applicable. |

### Cloudflare Terms of Service detail (video streaming)

The former section 2.8 of the *Self-Serve Subscription Agreement* moved into the **Service-Specific Terms** under *Content Delivery Network (Free, Pro, or Business)* ([Service-Specific Terms](https://www.cloudflare.com/service-specific-terms-application-services/)). The current text states that the standard CDN is designed to cache and serve web pages and websites, and outside *Enterprise* plans you must use dedicated paid services (such as *Stream*, *Images*, or the Developer Platform) to distribute video and other large files over the CDN. Cloudflare reserves the right to throttle or disable access when a domain violates those terms. Accordingly, an accessible media-stack kit **should not build home video streaming on top of free Cloudflare Tunnel**.

### Deployment Profile specifics (Docker and Android chroot)

- **Tailscale on `Docker` ([KB 1282](https://tailscale.com/kb/1282/docker/), [KB 1112](https://tailscale.com/kb/1112/userspace-networking/)):**
  - By default, the official image uses **userspace networking** (`TS_USERSPACE=true` / `--tun=userspace-networking`), requiring neither `/dev/net/tun` nor `CAP_NET_ADMIN`, at the cost of lower throughput and requiring SOCKS5/HTTP proxy config for *outbound* tailnet connections.
  - Kernel mode (`TS_USERSPACE=false`) delivers native performance but requires mounting `/dev/net/tun` plus `NET_ADMIN` and `NET_RAW` capabilities.
  - With *auth keys* (`tskey-...`, [KB 1085](https://tailscale.com/kb/1085/auth-keys/)), the container can authenticate headlessly in repeatable deployments.
- **Tailscale on `Android chroot` without `systemd` ([KB 1081](https://tailscale.com/kb/1081/magicdns/), [KB 1112](https://tailscale.com/kb/1112/userspace-networking/)):**
  - `tailscaled` runs directly without `systemd` using `/dev/net/tun` (when exposed by the kernel) or *userspace* mode.
  - **Critical DNS pitfall (`100.100.100.100`):** when MagicDNS is enabled and the node keeps the default `--accept-dns=true` without `systemd-resolved` or NetworkManager, `tailscaled` overwrites `/etc/resolv.conf` to point at the local stub `100.100.100.100` (Quad100). In minimal chroots or containers this commonly breaks public DNS resolution. Tailscale documents disabling it per node with `--accept-dns=false` to preserve host DNS while Tailscale IPs and routes keep working (resolving `*.ts.net` names explicitly or via `/etc/hosts` when needed).
- **Cloudflare Tunnel (`cloudflared`) on `Docker` and ARM64 ([Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)):**
  - Official `arm64` binaries and Docker images exist.
  - In **remotely managed** mode via Zero Trust, the daemon needs no local `config.yml` or `cloudflared tunnel login` on the target host: it takes only the **tunnel token** (preferably via a token file to avoid exposing it in process listings).
  - The real friction for non-technical users is not the binary, but **buying a domain, delegating nameservers to Cloudflare, and configuring each *Public Hostname* in the dashboard**.

### Remote-access verdict for non-technical users

- **Lowest total friction (`Docker` and `Android chroot`):** **Tailscale (private network + MagicDNS + Serve + *node sharing*)**. It requires only creating an account, signing in on server/clients (or accepting an invite link), and enabling HTTPS/MagicDNS in the admin console; no domain, DNS migration, or router port forwards are needed.
- **Practical limitation of Tailscale:** if an older smart TV or console lacks a Tailscale app, it cannot consume `Serve` directly; use local LAN there (or a *subnet router* from another compatible device on a remote network). *Funnel* does not replace `Serve` for heavy video because of unconfigurable relay limits.
- **When to offer Cloudflare Tunnel:** only as an optional advanced **Module** for users who **already own a domain** and need browser-only access to lightweight admin UIs protected by *Cloudflare Access*, explicitly documenting the CDN *Service-Specific Terms* video restriction.

---

## 2. Cloud storage: Google Drive (`rclone` + `mergerfs`) vs. local / simple offload

### Critical barrier in Google Drive with `rclone` (OAuth)

Per official `rclone` documentation and the upstream tracking issue:

1. **Retirement of the shared Google Drive `client_id`:** `rclone` warns that its built-in `client_id`/`client_secret` is being retired due to Google API cost and quota changes ([issue rclone/rclone#9580](https://github.com/rclone/rclone/issues/9580), [rclone Drive: Making your own client_id](https://rclone.org/drive/#making-your-own-client-id)). The docs state each user must create their own OAuth credentials in Google Cloud Console (new project, enable *Google Drive API*, configure consent screen, create *Desktop app* credential).
2. **7-day token expiration in *Testing* mode:** Google documents that if an *External* OAuth consent screen remains in **Testing** status, any offline *refresh token* **automatically expires after 7 days** (`invalid_grant`) ([Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2)). To avoid weekly re-authentication for personal use, users must click *Publish App* (*In production*) and accept an "unverified app" warning screen when authorizing their own account.
3. **Hard Google Drive limits:** maximum **750 GB/day** upload/copy per user and **5 TB** maximum single file size ([Google Drive upload limits](https://support.google.com/a/users/answer/9331189)). As object storage, Drive has **no POSIX inodes or hardlinks**.
4. **Headless authorization flow:** on servers without a browser (or inside containers), `rclone config` requires running `rclone authorize "drive"` on another computer with a browser and pasting the JSON token back ([rclone Remote Setup](https://rclone.org/remote_setup/)).

For a non-technical user, creating a Google Cloud Console project and publishing an OAuth consent screen is the highest-abandonment and highest-support step in the entire stack.

### VFS modes and FUSE drivers for `rclone mount`

Per official documentation ([rclone mount](https://rclone.org/commands/rclone_mount/)):

- **`--vfs-cache-mode off`** (default): no local cache; random writes and many standard apps fail.
- **`--vfs-cache-mode minimal`**: caches only files opened read+write (`O_RDWR`).
- **`--vfs-cache-mode writes`**: caches writes and `O_RDWR`, while read-only files stream directly.
- **`--vfs-cache-mode full`**: caches both reads and writes locally using **sparse files**, enabling smooth media seeking and avoiding full re-downloads. Requires a local cache filesystem supporting sparse files (e.g., `ext4`, `APFS`, `NTFS`; not `FAT`/`exFAT`).
- **RC refresh:** with `--rc`, `rclone rc vfs/refresh` updates the cached directory tree after external changes without waiting for directory expiry.
- **Host FUSE dependencies by OS:** Linux (`fuse`/`fuse3`), macOS (`macFUSE` with kernel extensions/permissions, or NFS-based `fuse-t` without kexts), and Windows (`WinFsp`). On Linux/macOS, `--allow-other` generally requires enabling `user_allow_other` in `/etc/fuse.conf`.

### Compatibility matrix: FUSE, `mergerfs`, propagation, and Docker by platform

| Capability / software | Native Linux (Docker Engine) | Android chroot (Linux ARM64) | Docker Desktop macOS | Docker Desktop Windows (WSL2) |
| :--- | :--- | :--- | :--- | :--- |
| **`rclone mount` with host FUSE** | Supported (`fuse3`). | Supported when kernel provides `/dev/fuse`. | Requires `macFUSE` or `fuse-t` on host; sharing into containers crosses a VM layer. | Requires `WinFsp` on Windows or FUSE inside WSL2; crossing the VM boundary adds friction. |
| **Managed `rclone/docker-volume-rclone` plugin** | Supported (`amd64`/`arm64`), requires `/dev/fuse` and `CAP_SYS_ADMIN` ([rclone Docker](https://rclone.org/docker/), [Docker Engine plugins](https://docs.docker.com/engine/extend/)). | Not applicable without Docker Engine; native `rclone serve docker` is Linux-only ([rclone Docker](https://rclone.org/docker/)). | Managed mode only (native mode unavailable on macOS/Windows); Engine managed plugins are documented for Linux ([Docker Engine plugins](https://docs.docker.com/engine/extend/)). | Unsupported on Windows daemons; under Docker Desktop it relies on the internal VM and lacks host propagation ([Docker Engine plugins](https://docs.docker.com/engine/extend/), [rclone Docker](https://rclone.org/docker/)). |
| **Mount propagation (`shared` / `rshared`)** | **Supported** (Linux kernel feature) ([Docker Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/)). | Supported at kernel level depending on parent mount propagation into the chroot. | **Does not work.** Docker documents *mount propagation* as Linux-only and unavailable in Docker Desktop ([Docker Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/)). | **Does not work in Docker Desktop.** The utility VM blocks bidirectional `rshared` propagation (`path ... is not a shared mount`) ([Docker Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/)). |
| **`mergerfs`** | **Primary supported platform** (with `use_ino`, `ignorepponrename=true`, `/dev/fuse` + `CAP_SYS_ADMIN` when containerized) ([mergerfs options](https://trapexit.github.io/mergerfs/latest/config/options/)). | Supported (Linux kernel with FUSE). | **Unsupported** by `mergerfs`. | **Unsupported** by `mergerfs` (FreeBSD is secondary/experimental). |
| **Bind-mount performance and file semantics** | Native. | Native (subject to flash/`f2fs` behavior). | **VirtioFS** or **gRPC FUSE** layer between APFS and the Linux VM; subtle latency, locking, UID/GID, and hardlink differences ([Docker Desktop](https://docs.docker.com/desktop/)). | Keep data inside the WSL2 Linux filesystem, **not** under `/mnt/c/...`, for performance and `inotify` events ([Docker Desktop WSL2](https://docs.docker.com/desktop/features/wsl/#best-practices)). |

> **Note on Docker without Docker Desktop on Windows:** WSL2 documentation distinguishes between *Docker Desktop* (isolated utility VM) and native *Docker Engine* inside a WSL2 Linux distribution. For **non-technical users**, however, requiring manual Docker daemon installation and upkeep inside WSL2 without Docker Desktop's UI conflicts with the accessibility goal.

### Hardlinks and `EXDEV` errors (three distinct causes)

A hardlink or atomic move (`rename`) **can never cross filesystem or mount-point boundaries** (POSIX returns `EXDEV`). This appears in three documented cases:

1. **Multiple bind mounts in Docker:** even on the same physical disk, mounting downloads and library folders as separate volumes makes them distinct devices inside the container. Media managers catch `EXDEV` and silently fall back to **copy + delete** (slow and doubles disk usage while seeding). **Fix:** mount a single **Unified Media Root** containing both downloads and library subfolders ([Docker Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/), POSIX semantics).
2. **Between local disk and `rclone mount`:** Google Drive lacks inodes and hardlinks; linking between local disk and an `rclone` mount crosses filesystems (`EXDEV`). Copying or syncing to the cloud breaks hardlinks and uploads independent copies ([rclone mount](https://rclone.org/commands/rclone_mount/)).
3. **Between `mergerfs` branches:** path-preserving policies (`ep*`, such as `epmfs`) can return `EXDEV` on `rename`/`link` when the destination path does not exist on the source file's physical branch. Official docs provide **`ignorepponrename=true`** (or non-path-preserving `category.create` policies such as `mfs`) to keep links and renames inside the same branch ([mergerfs options](https://trapexit.github.io/mergerfs/latest/config/options/)).

### Comparison: `rclone mount` + `mergerfs` vs. local + simple offload

| Approach | Non-technical complexity | Docker Desktop compatibility (macOS/Win) | Internet-outage risk | `EXDEV` / hardlinks |
| :--- | :--- | :--- | :--- | :--- |
| **Local-only (Unified Media Root)** | **Very low** (no extra cloud account). | **Full** (using WSL2 Linux filesystem on Windows). | **None** for local library. | **No `EXDEV`** with a single root mount. |
| **Local + batch offload/backup (`rclone copy`)** | Medium (requires cloud setup + custom OAuth for Google Drive). | **High** (no FUSE or `rshared`; runs in a container or scheduled job). | **Low** (**Services** keep reading local disk; uploads merely wait). | **No `EXDEV`** locally; remote receives copies without hardlinks. |
| **`rclone mount` + `mergerfs` (live union)** | **High** (Google Cloud OAuth + *In production* + FUSE + VFS + debugging dropped mounts). | **Unviable / broken** (`mergerfs` lacks macOS/Win support and `rshared` fails in Docker Desktop). | **High** (a hung mount can freeze scans or empty libraries without **Guards**). | Requires `ignorepponrename=true` and never hardlinking straight to the cloud branch. |

---

## 3. Mandatory human browser intervention vs. safe automation

| Step / task | Requires human browser? | Why / primary source | Safe to automate |
| :--- | :--- | :--- | :--- |
| **Tailscale account and initial login** | **Yes** | SSO/identity authentication and initial approval in console ([Tailscale Pricing](https://tailscale.com/pricing), [KB 1084](https://tailscale.com/kb/1084/sharing/)). | Bootstrapping with a temporary *auth key* (`tskey-...`), setting `--accept-dns=false` in chroots without `systemd-resolved`, and network health checks. |
| **Enabling MagicDNS, HTTPS certificates, and Funnel ACLs** | **Yes** | Policy toggles in the Tailscale admin console ([KB 1081](https://tailscale.com/kb/1081/magicdns/), [KB 1312](https://tailscale.com/kb/1312/serve/), [KB 1223](https://tailscale.com/kb/1223/funnel/)). | Verify from the client that the `*.ts.net` name/certificate responds before exposing **Services**. |
| **Approving *subnet routes* or *node sharing*** | **Yes** | Explicit authorization and security decision in the web console ([KB 1019](https://tailscale.com/kb/1019/subnets/), [KB 1084](https://tailscale.com/kb/1084/sharing/)). | Clear single-step reminders and interactive prompts waiting for user confirmation. |
| **Domain purchase and DNS delegation to Cloudflare** | **Yes** | Billing, domain verification, and *nameserver* changes ([Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)). | Nothing; never automate purchases or DNS changes without explicit confirmation. |
| **Creating a remote Cloudflare Zero Trust tunnel and *Public Hostnames* / *Access*** | **Yes** (web dashboard or browser-based `cloudflared tunnel login`) | Account auth and obtaining the tunnel token ([Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)). | Installing the `arm64`/`amd64` binary/container, storing the token with restricted permissions, and verifying tunnel health with a single process. |
| **Creating a Google Cloud project, enabling Drive API, setting OAuth consent (*In production*), generating `client_id`/`client_secret`** | **Yes** | Google Cloud Console + terms acceptance + unverified-app warning ([rclone Drive](https://rclone.org/drive/#making-your-own-client-id), [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2)). | Check that config uses a custom `client_id` (warn on the retiring shared ID) and test connectivity before mounting. |
| **Authorizing `rclone` on Google (*headless*)** | **Yes** | Requires browser OAuth flow (`rclone authorize "drive"` on another computer) and pasting back the token ([rclone Remote Setup](https://rclone.org/remote_setup/)). | Step-by-step guidance, writing `rclone.conf` mode `0600`, detecting `invalid_grant` (possible 7-day *Testing* expiry), and warning before destructive operations. |
| **Local mounts, folder layout, and anti-`EXDEV` Guards** | **No** | Purely local system operations. | **Fully automatable:** create a single **Unified Media Root**, detect OS/runtime (native Linux, chroot, Docker Desktop macOS/Windows), probe `/dev/fuse` and `/dev/net/tun`, size VFS cache caps from free disk space, and pause library scans when remote storage is unavailable. |

---

## 4. Concrete recommendations for the v1 accessible kit

*(Product/scope design only; no production code.)*

1. **Default remote-access Module = private Tailscale (`Serve` + MagicDNS + *node sharing*).**
   - Uses the same logical architecture across both `Docker` and `Android chroot` **Deployment Profiles**.
   - Avoids buying a domain, DNS migration, router port forwards, and conflicts with Cloudflare CDN video terms.
   - On `Android chroot` (or containers without `systemd-resolved`), default to `--accept-dns=false` so `/etc/resolv.conf` is not overwritten with `100.100.100.100`.
   - On `Docker`, prefer kernel mode (`/dev/net/tun` + `NET_ADMIN`) when supported and offer *userspace networking* as an unprivileged fallback (with a clear throughput caveat).
   - **Exclude** `Quick Tunnels` (`*.trycloudflare.com`) and `Tailscale Funnel` as default video-streaming paths.

2. **Cloudflare Tunnel = optional advanced Module (not default in v1).**
   - Reserve for users who already own a domain and need browser-only access on devices where Tailscale cannot be installed.
   - Use **remotely managed** token-based tunnels (no local `config.yml`), explicitly documenting that CDN *Service-Specific Terms* restrict heavy video streaming on *Free/Pro/Business* plans.

3. **Default v1 storage = local-only under a single Unified Media Root.**
   - Guarantees hardlinks and atomic moves (zero `EXDEV`), working identically on Linux, `Android chroot`, macOS Docker Desktop, and Windows WSL2 (keeping data inside the WSL2 Linux filesystem, not `/mnt/c/`).
   - Zero dependency on Google Cloud Console, 7-day expiring tokens, or internet outages.

4. **Layered cloud storage (optional, post-v1 or advanced profile):**
   - **Do not use `mergerfs` or `rshared` propagation on Docker Desktop (macOS/Windows):** unsupported and generates hard-to-diagnose daemon errors for non-technical users.
   - On **Docker Desktop**, if cloud storage is enabled, limit it to **batch offload or backup** (`rclone copy`) without live FUSE mounts.
   - On **native Linux or `Android chroot`**, document `rclone mount` (`--vfs-cache-mode full`, RC `vfs/refresh`, explicit cache cap, sparse-file check) + `mergerfs` (`ignorepponrename=true`) only with a prominent warning about custom Google Cloud OAuth credentials and publishing the consent screen *In production*.
   - Add an automatic preflight capability check (platform, `/dev/fuse`, `/dev/net/tun`, free space, `rshared` support) in the **Setup Wizard** that **hides or disables** incompatible options instead of exposing daemon errors.

---

## 5. Open questions / fog discovered (`Not yet specified`)

- **Cloud providers beyond Google Drive without custom OAuth console setup:** primary sources for API-key or app-password alternatives (e.g., S3-compatible storage, WebDAV/Nextcloud, Backblaze B2, Cloudflare R2) that bypass Google Cloud Console setup after `rclone`'s shared `client_id` retirement.
- **Playback on smart TVs / devices without a Tailscale app:** define expected UX when a non-technical user wants to watch remotely on a TV lacking a Tailscale client (e.g., HDMI streaming stick with app support, mobile casting, or an external proxy/VPS with cost trade-offs).
- **Exact user/device cap and guided onboarding with *node sharing* vs. tailnet members:** verify whether families larger than 6 people should rely strictly on *node sharing* (individual external accounts) and how to explain/automate first sign-in.
- **Real throughput and power draw of Tailscale *userspace networking* vs. kernel TUN on ARM64:** no primary measurements yet on constrained hardware.
- **Backup and rotation of Secrets outside Google Drive:** guide non-technical users to keep `rclone.conf`, *auth keys*, and tunnel tokens backed up outside the same cloud folder.
- **Renewal lifecycle and alerts when Google OAuth stays in *Testing* mode:** detect and translate `invalid_grant` into a plain-English notification.
- **Native Docker Engine in WSL2 vs. Docker Desktop on Windows:** decide whether v1 officially excludes `rclone mount`/`mergerfs` on Windows or offers an advanced Linux/WSL2 path without Docker Desktop.

---

## Primary sources consulted

- Cloudflare Tunnel (architecture and remote management): https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/
- Cloudflare Quick Tunnels (200 concurrent request cap and ephemeral nature): https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/quick-tunnels/
- Cloudflare Zero Trust & SASE Plans (50 free users): https://www.cloudflare.com/plans/zero-trust-services/
- Cloudflare Service-Specific Terms (CDN *Free, Pro, Business* and video/large-file restriction): https://www.cloudflare.com/service-specific-terms-application-services/
- Tailscale Pricing: https://tailscale.com/pricing
- Tailscale Free plans and discounts (KB 1154): https://tailscale.com/kb/1154/free-plans-discounts/
- Tailscale MagicDNS (KB 1081): https://tailscale.com/kb/1081/magicdns/
- Tailscale Serve (KB 1312): https://tailscale.com/kb/1312/serve/
- Tailscale Funnel (KB 1223): https://tailscale.com/kb/1223/funnel/
- Tailscale Subnet routers (KB 1019): https://tailscale.com/kb/1019/subnets/
- Tailscale Node sharing (KB 1084): https://tailscale.com/kb/1084/sharing/
- Tailscale Auth keys (KB 1085): https://tailscale.com/kb/1085/auth-keys/
- Tailscale Userspace networking (KB 1112): https://tailscale.com/kb/1112/userspace-networking/
- Tailscale in Docker (KB 1282): https://tailscale.com/kb/1282/docker/
- rclone Google Drive (making your own `client_id`): https://rclone.org/drive/#making-your-own-client-id
- rclone issue #9580 (retirement of built-in Google Drive and Google Photos `client_id`): https://github.com/rclone/rclone/issues/9580
- rclone Remote Setup (*headless* authorization): https://rclone.org/remote_setup/
- rclone mount (VFS modes, *sparse files*, RC, FUSE drivers): https://rclone.org/commands/rclone_mount/
- rclone Docker Volume Plugin (managed vs. Linux native mode): https://rclone.org/docker/
- Google OAuth 2.0 (7-day *refresh token* expiry in *Testing* mode): https://developers.google.com/identity/protocols/oauth2
- Google Drive upload limits (750 GB/day, 5 TB/file): https://support.google.com/a/users/answer/9331189
- mergerfs options (`ignorepponrename`, `EXDEV`, creation policies): https://trapexit.github.io/mergerfs/latest/config/options/
- Docker Engine bind mounts (`shared`/`rshared` propagation Linux-only, not Docker Desktop): https://docs.docker.com/engine/storage/bind-mounts/
- Docker Engine managed plugins (Linux-only, `/dev/fuse`, `CAP_SYS_ADMIN`): https://docs.docker.com/engine/extend/
- Docker Desktop (architecture and file sharing): https://docs.docker.com/desktop/
- Docker Desktop WSL 2 best practices (Linux filesystem vs. `/mnt/c/`): https://docs.docker.com/desktop/features/wsl/#best-practices
