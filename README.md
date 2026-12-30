# Nomadintosh

<img src="logo.png" alt="Nomadintosh Logo" width="200" height="225"  />

An Ansible playbook for deploying [Nomad](https://developer.hashicorp.com/nomad/docs) + [Consul](https://developer.hashicorp.com/consul/docs) on a macOS cluster.

**[Nomad](https://developer.hashicorp.com/nomad/docs)** is a workload orchestrator by HashiCorp. It schedules and runs containerised and bare-metal applications across a cluster of machines, similar in spirit to Kubernetes but can run natively on macOS.

**[Consul](https://developer.hashicorp.com/consul/docs)** is a service mesh and service discovery tool, also by HashiCorp. It provides a distributed key-value store, health checking, and DNS-based service discovery. Nomad integrates with Consul natively to handle cluster membership and service registration.

## Scope

This playbook (like its [Nomaduntu](https://github.com/Cosmonautical-Cloud/Nomaduntu) counterpart and the [Nomadable](https://github.com/Cosmonautical-Cloud/Nomadable) parent that composes them) provisions the Nomad + Consul **agents** themselves — it intentionally does not deploy the job specs those agents run. An Ansible role that used to template and register Nomad job specs directly (a `gh_actions` role rendering `actions-runner.nomad.hcl`, etc.) was removed 2026-09-05 once job deployment moved to dedicated repos: [`Jellify/Nomad-Jobs`](https://github.com/anultravioletaurora/Nomad-Jobs) (Terraform-managed) and a legacy hand-deployed `nomad-jobs` repo. If you're looking to add or change a running job, it belongs in one of those, not here.

<details>
<summary><strong>Why I built this</strong></summary>

I wanted a job orchestrator to keep my homelab workloads organised, but Kubernetes doesn't run natively on macOS or Apple Silicon — it requires a Linux VM intermediary, which adds overhead and complexity.

My previous homelab was a 3-node [Rancher Harvester](https://harvesterhci.io/) cluster. I wanted to experiment with Apple Silicon to evaluate performance-per-watt as an alternative, and Nomad was the natural fit: it runs as a native macOS binary, supports scheduling workloads directly on the host without a container runtime, and is significantly simpler to operate than Kubernetes at homelab scale.

A bonus of running bare-metal jobs is easy access to full hardware acceleration — no passthrough configuration needed.

Longer term, Nomad's multi-platform support means I can add Linux or Windows agents to the same cluster if needed — for example, running [Exact Audio Copy](https://www.exactaudiocopy.de/) on a Windows node for lossless CD ripping.

![Six rack-mounted Mac minis labelled orion, taurus, cassiopeia, galileo, hopper and lovelace](cluster.jpg)
*"cosmonautical" — servers orion, taurus and cassiopeia on top, with galileo, hopper and lovelace below*


</details>

## Built on Macible

The general-purpose macOS roles (Software Update, Homebrew packages and taps, NFS mounts, the Apple Container, Podman and Docker Desktop runtimes, release archives, the Android SDK, Xcode, `brew cleanup` and reboots) live in [Macible](https://github.com/Cosmonautical-Cloud/Macible) (`cosmonautical.macible`). Workstations use them too. This collection depends on it and keeps only what's specific to the cluster: Consul, Nomad and its task-driver plugins, SeaweedFS, sysctl tuning, the Thunderbolt link, UID normalization and datacenter facts. The inventory variables are the same either way.

## Requirements

- Ansible installed on the control machine (`brew install ansible`)
- Ansible collections:
  ```
  ansible-galaxy collection install -r collections/requirements.yml
  ```

## Inventory

Each host's Nomad [**datacenter**](https://developer.hashicorp.com/nomad/docs/configuration#datacenter) is its DNS domain label (`hopper.jellify.app` → `jellify`), and the Consul datacenter is the Consul servers' domain label — so hosts must be listed by fully qualified name. Inventory groups are freeform: use them for roles and Nomad job targeting, mixing hosts across datacenters. See [inventory/README.md](inventory/README.md) for full instructions on how to populate `inventory/hosts.yml`.

**Host variables:**

| Variable | Values | Purpose |
|---|---|---|
| `server.enabled` | `true` / _(absent)_ | Configures the host as a Nomad/Consul server |
| `container.enabled` | `true` / `false` / _(absent)_ | Installs/removes Apple's [Container](https://github.com/apple/container) CLI, its LaunchAgent, and the Nomad `nomad-driver-container` plugin |
| `podman.enabled` | `true` / `false` / _(absent)_ | Installs/removes Podman, its machine, its LaunchAgent, and the Nomad `nomad-driver-podman` plugin |
| `docker.enabled` | `true` / `false` / _(absent)_ | Installs/removes Docker Desktop and the Nomad `docker` plugin config |
| `volumes` | list of `{name, path}` | Configures [Nomad host volumes](https://developer.hashicorp.com/nomad/docs/configuration/client#host_volume) on the client |
| `nas_host` | NAS address | **Required** whenever `nfs_mounts_shares` is set — the NFS server to mount from. No default; set it in your inventory or extra vars |
| `nfs_mounts_shares` | list of `{share_export_path}` | NFS shares to mount from `nas_host` via a watchdog LaunchDaemon. Mount point is always `volume_mount_path` (`/Volumes`) + `/<name>`, `<name>` being `share_export_path`'s final path component — matches the SMB paths these shares replace |
| `seaweedfs.master.enabled` / `seaweedfs.volume.enabled` | `true` / _(absent)_ | Installs SeaweedFS; an enabled volume registers a `seaweedfs-data` Nomad host volume |
| `thunderbolt_link` | `{interface, address, peer}` | Static point-to-point address on one Thunderbolt port, outside the Thunderbolt Bridge, for MLX distributed inference over RDMA — see the [`thunderbolt_link` role's README](roles/thunderbolt_link/README.md) |
| `reverse_proxy.enabled` | `true` / `false` / _(absent)_ | Installs traefik and hardens it with a fail2ban + `pf` jail; `false` tears both down — see the [`reverse_proxy` role's README](roles/reverse_proxy/README.md) |
| `android_sdk.enabled` | `true` / _(absent)_ | Installs a JDK and the Android SDK command-line tools, accepts SDK licenses, and pre-installs `android_sdk_packages` — see Macible's `android_sdk` role's [README](https://github.com/Cosmonautical-Cloud/Macible/blob/main/roles/android_sdk/README.md) |
| `release_archives` | list of `{name, version, url, dest}` | Version-pinned tools installed from release archives into `<dest>/<version>` with a `<dest>/current` symlink — see Macible's `release_archives` role's [README](https://github.com/Cosmonautical-Cloud/Macible/blob/main/roles/release_archives/README.md) |
| `nomad_client_meta` | dict | Extra Nomad client `meta` keys. Every client also gets `meta.inventory_groups` (its inventory groups, comma-separated) automatically |
| `directories` | list of `{path, owner?, group?, mode?}` | Directories to create, owned by the deploy user by default, including inside root-owned `/opt` — see Macible's `directories` role's [README](https://github.com/Cosmonautical-Cloud/Macible/blob/main/roles/directories/README.md) |
| `php_extensions` | list of `{name, version, brew_packages?}` | Version-pinned pecl extensions built for Homebrew's `php@8.4` and enabled in its `php.ini` — see Macible's `php_extensions` role's [README](https://github.com/Cosmonautical-Cloud/Macible/blob/main/roles/php_extensions/README.md) |
| `additional_homebrew_packages` / `additional_homebrew_taps` | lists | Extra formulae and taps. A fully qualified formula (`user/tap/formula`) taps **and trusts** its tap automatically; `{name, exclusive: true}` removes other versions of that formula first — see Macible's `homebrew_packages` role's [README](https://github.com/Cosmonautical-Cloud/Macible/blob/main/roles/homebrew_packages/README.md) |
| `existing_consul_datacenter` | _(absent)_ | Fixes Consul's `datacenter` when this run's own inventory doesn't include the real servers — see the `consul` role's README |
| `existing_cluster_servers` | list of hostnames/IPs | Extra hosts merged into Consul's and Nomad's `retry_join`, for the same reason as above |

List variables (`additional_homebrew_packages`, `additional_homebrew_taps`, `directories`, `release_archives`, `php_extensions`, `directories`) and `nomad_client_meta` are **merged** with every variable named `<name>__<suffix>` visible to the host. Ansible replaces lists across group/host precedence rather than merging them, so this is how a group adds its own packages without repeating the `all`-level list — e.g. a `ci` group setting `additional_homebrew_packages__ci`.

Example host definition:

```yaml
galileo.jellify.app:
  server:
    enabled: true
  container:
    enabled: true
  podman:
    enabled: true
```

### Magic groups

Inventory groups are freeform, but the playbook gives a few group names a meaning of their own. Adding a host to one is enough; there's no variable to set:

| Group | What the playbook does for its hosts |
|---|---|
| `github_runners` | Installs Apple's WWDR intermediate certificate for iOS signing, using the [`apple_wwdr_certificate`](roles/apple_wwdr_certificate/README.md) role. Installs Xcode and gets it ready for headless builds and the iOS Simulator, using [`cosmonautical.macible.xcode`](https://github.com/Cosmonautical-Cloud/Macible/blob/main/roles/xcode/README.md): installs it from the App Store, selects it, accepts its license, runs its first-launch setup and downloads an iOS simulator runtime. **Before the first run, sign in to the App Store on each of these Macs**, in the GUI, as `ansible_user`. mas can't sign in by itself, and the deploy stops on a host where Xcode is still missing. Override `xcode_simulator_platforms` (default `[iOS]`) to download other runtimes |
| `iot` | Installs Silicon Labs' CP210x VCP driver extension with the [`cp210x_driver`](roles/cp210x_driver/README.md) role, for USB Zigbee/Z-Wave coordinators such as the Nortek HUSBZB-1, but only on hosts that need it: a stick is plugged in that macOS's own driver doesn't handle. **After the first run, approve the driver on the Mac's own screen** (System Settings → General → Login Items & Extensions → Driver Extensions), logged in as `ansible_user`. macOS won't activate it otherwise. The deploy warns until it's active |

The rest of a runner's toolchain (runner binary, Maestro, Android SDK and so on) is ordinary variables that a parent project such as [Nomadable](https://github.com/Cosmonautical-Cloud/Nomadable) sets for this group. Every group, magic or not, is also published as Nomad node meta (`inventory_groups`) for job constraints.

## Playbooks

Ansible Galaxy has no synopsis/description field for playbooks shipped inside a collection (unlike roles, which get one from `meta/main.yml`), so this is the canonical place either one is documented:

| Playbook | Description |
|---|---|
| `playbooks/deploy.yml` | Full deployment — installs and configures Consul, Nomad, and every optional role (`container`, `podman`, `docker_desktop`, `release_archives`, `php_extensions`, `android_sdk`, `apple_wwdr_certificate`, `xcode`, `seaweedfs`, `sysctl`, `thunderbolt_link`, `cp210x_driver`, `nfs_mounts`, `software_update`) according to each host's inventory variables. See [What it does](#what-it-does) below for the full breakdown. Idempotent — safe to rerun. |
| `playbooks/reboot.yml` | Reboots every host in the inventory one at a time (`serial: 1`) via Ansible's `reboot` module, waiting up to 5 minutes for each to come back before moving to the next. Used to clear macOS's lingering stale IPv6 `utunN` routes and pick up Command Line Tools / OS updates — see Macible's `reboot` role's [README](https://github.com/Cosmonautical-Cloud/Macible/blob/main/roles/reboot/README.md). Does not run the full deployment; pair it with `playbooks/deploy.yml` if a deploy is also needed. |
| `playbooks/uid_normalize.yml` | Changes `ansible_user`'s UID to a fixed value and re-owns their known local directories to match — needed on hosts using the Jellify NFS export. **Not part of a normal deployment pass** — mutates a live user account's numeric identity; run it deliberately, one host at a time, with `--limit`. See the `uid_normalize` role's [README](roles/uid_normalize/README.md) before using it. |
| `playbooks/clean.yml` | Runs `brew cleanup` to prune old Homebrew Cellar versions and cached downloads left behind by upgrades — see Macible's `clean` role's [README](https://github.com/Cosmonautical-Cloud/Macible/blob/main/roles/clean/README.md). Does not run the full deployment. |

### Running them

Run a full deployment:

```zsh
./deploy.zsh
```

Dry-run in check + diff mode to preview changes without applying them:

```zsh
./check.zsh
```

Serial Reboot all hosts in the inventory:

```zsh
./reboot.zsh
```

Prune stale Homebrew residue on all hosts:

```zsh
./clean.zsh
```

To limit execution to a single host or group, you can also pass `--limit` directly to the underlying playbook:

```zsh
ansible-playbook -i inventory/hosts.yml playbooks/deploy.yml --limit <hostname>
```

## What it does

For every host, the playbook performs the following steps. Steps 2 and 5–12 are Macible roles.

1. **Facts** — asserts the host is listed by fully qualified name, and sets the `datacenter` (Nomad: this host's domain label) and `consul_datacenter` (the Consul servers' domain label, or `existing_consul_datacenter`) facts.
2. **Software Update** — downloads all pending macOS system updates via `softwareupdate`, installs any available Command Line Tools for Xcode, and warns if a restart is required.
3. **Sysctl tuning** — deploys a LaunchDaemon that applies `kern.ipc.somaxconn = 1024` (macOS's default of 128 causes connection refusals under concurrent load).
4. **CP210x driver** _(hosts in the [`iot`](#magic-groups) group with a USB stick that needs it)_ — installs Silicon Labs' CP210x VCP DriverKit extension from a DMG shipped in the role, launches its host app to request activation, and warns until it's approved on the Mac's screen.
5. **NFS mounts** _(hosts with `nfs_mounts_shares`)_ — deploys a watchdog LaunchDaemon that mounts each host's `nfs_mounts_shares` and remounts any that go missing.
6. **Homebrew** — [Homebrew](https://brew.sh/) is the package manager of choice for this project. The playbook merges `additional_homebrew_packages`/`additional_homebrew_taps` with any `__<suffix>` variants, trusts every third-party tap they name (Homebrew 7+ refuses untrusted ones), removes other versions of `exclusive` formulae, installs Homebrew if not present, taps `hashicorp/tap` plus the resolved taps, and installs the packages. All system packages — including Consul, Nomad, Podman, and the Apple Container CLI — are managed exclusively through Homebrew.
7. **Apple Container** _(hosts with `container: true`)_ — installs Apple's [Container](https://github.com/apple/container) CLI via Homebrew and registers a LaunchAgent that starts the container system at login. On the Nomad side, the playbook downloads and installs [`nomad-driver-container`](https://github.com/anultravioletaurora/nomad-driver-container) — a custom Nomad task driver that integrates Nomad's scheduling with Apple's Container runtime. This allows Nomad jobs to run OCI containers natively on macOS using Apple's Virtualization.framework, without Docker Desktop or a Podman VM. The driver is configured in `nomad.d/server.hcl` with garbage collection enabled and log collection active.
8. **Docker Desktop** _(hosts with `docker: true`)_ — installs and configures Docker Desktop.
9. **Podman** _(hosts with `podman: true`)_ — installs Podman, initialises the machine, and installs the [`nomad-driver-podman`](https://developer.hashicorp.com/nomad/plugins/drivers/podman) plugin.
10. **Directories** _(hosts with `directories`)_ — creates each listed directory (owned by the deploy user, `staff`, `0755` unless set), using `become` so it can live in root-owned `/opt`.
11. **Release archives** _(hosts with `release_archives`)_ — downloads each pinned archive into `<dest>/<version>`, points `<dest>/current` at it, and prunes earlier versions.
12. **PHP extensions** _(hosts with `php_extensions`)_ — builds each pinned pecl extension for Homebrew's `php@8.4` (skipping ones already at their version) and enables it in `php.ini`.
13. **Android SDK** _(hosts with `android_sdk.enabled`)_ — installs a JDK, bootstraps the SDK command-line tools, accepts licenses, and pre-installs `android_sdk_packages`.
14. **Apple WWDR certificate** _(hosts in the [`github_runners`](#magic-groups) group)_ — installs Apple's WWDR G3 intermediate certificate in the System keychain, so CI can sign iOS builds.
15. **Xcode** _(hosts in the [`github_runners`](#magic-groups) group)_ — installs Xcode from the App Store with [Macible](https://github.com/Cosmonautical-Cloud/Macible)'s `xcode` role, selects it, accepts its license, runs its first-launch setup and downloads any missing simulator runtimes.
16. **SeaweedFS** _(hosts with `seaweedfs.master.enabled` / `seaweedfs.volume.enabled`)_ — installs SeaweedFS via Homebrew and creates the host's volume directory.
17. **Reverse Proxy** _(hosts with `reverse_proxy.enabled`)_ — installs traefik via Homebrew (the Nomad job just execs this binary, see `Nomad-Jobs`' `traefik/README.md`) and hardens it with a dedicated fail2ban jail + `pf` anchor, banning an IP that trips too many 403/404/418/999 responses — see the [`reverse_proxy` role's README](roles/reverse_proxy/README.md).
18. **Consul** — creates config/data directories, installs Consul via Homebrew, templates [`server.hcl`](https://developer.hashicorp.com/consul/docs/reference/agent/configuration-file) with datacenter, node name, server/client mode, and [`retry_join`](https://developer.hashicorp.com/consul/docs/reference/agent/configuration-file/general#retry_join) derived from inventory (or `existing_consul_datacenter`/`existing_cluster_servers`, if this run's inventory doesn't include the real servers — see the `consul` role's README), and registers a LaunchAgent.
19. **Nomad** — creates config/data directories, installs Nomad via Homebrew, templates [`server.hcl`](https://developer.hashicorp.com/nomad/docs/configuration) (including [`bootstrap_expect`](https://developer.hashicorp.com/nomad/docs/configuration/server#bootstrap_expect) and [`retry_join`](https://developer.hashicorp.com/nomad/docs/configuration/server_join), also honoring `existing_cluster_servers`), configures any enabled task driver plugins (`nomad-driver-container`, `nomad-driver-podman`), publishes the host's inventory groups as `meta.inventory_groups` (plus any `nomad_client_meta`), and registers a LaunchAgent.

Services are managed as macOS LaunchAgents (Nomad, Consul, and optionally the Podman machine and Apple Container system). Consul and Nomad are restarted only when their config or package actually changed, and those restarts roll one host at a time — each restarted agent, and the server cluster's autopilot health, must report healthy before the next host is restarted, so a run that changes every server never takes more than one of them out of quorum. UID normalization is not part of this playbook — see `playbooks/uid_normalize.yml` above.

## Notifications

A reusable webhook task file is available at [`tasks/notify.yml`](tasks/notify.yml). Import it anywhere in a playbook to POST a notification on completion:

```yaml
- name: Send completion notification
  ansible.builtin.import_tasks: notify.yml
  vars:
    webhook_message: "nomadintosh deployment completed"
```

Store `notify_webhook_url` in Ansible Vault. The default body format is Discord-compatible (`content` + `username`); override with `webhook_body` for other platforms.

## Remarks

- **Platform** — This playbook is tested against Apple Silicon running macOS 26 Tahoe. Intel Macs should work as Consul/Nomad hosts for `raw_exec` jobs (not yet tested end to end): `homebrew_dir` follows the CPU, so Homebrew lands in `/usr/local`. Apple `container` is Apple silicon only, and the playbook refuses `container.enabled` on Intel.
- **Bare-metal preference** — Where possible, workloads are deployed as native bare-metal jobs rather than containers. This is a deliberate choice to optimise performance on macOS — specifically to avoid the memory overhead of the Linux VM that Docker Desktop and Podman require on macOS, and to take advantage of native hardware acceleration (Metal, VideoToolbox, Core ML) which is unavailable or requires passthrough configuration inside a container runtime.
- **`nomad-driver-container` is experimental** — The [nomad-driver-container](https://github.com/anultravioletaurora/nomad-driver-container) plugin is an early-stage, lightly tested project. It may behave unexpectedly, and is not recommended for workloads where stability is critical.
- **Companion project** — [Nomaduntu](https://github.com/Cosmonautical-Cloud/Nomaduntu) is the Ubuntu counterpart to this playbook. Nomad's multi-platform support means both clusters can participate in the same datacenter if desired — set `existing_consul_datacenter`/`existing_cluster_servers` on either side when a group's own inventory run doesn't include the real Consul servers (e.g. Semaphore running each OS group separately). Nomaduntu's inventory/README.md documents the same two variables.


## Special Thanks

- **[Jeff Geerling](https://www.jeffgeerling.com/)** — for his extensive work on [Ansible for DevOps](https://www.ansiblefordevops.com/), his [open-source Ansible roles](https://github.com/geerlingguy), and his deep-dive coverage of [Apple Silicon in homelabs](https://www.youtube.com/@JeffGeerling) that helped inspire this project.
- **[HashiCorp](https://www.hashicorp.com/)** — for building [Nomad](https://developer.hashicorp.com/nomad/docs) and [Consul](https://developer.hashicorp.com/consul/docs), making native macOS workload orchestration possible.
- **[Homebrew contributors](https://github.com/Homebrew/brew/graphs/contributors)** — for maintaining the package manager that makes the entire software stack on this project possible. Every binary this playbook installs — from Nomad and Consul to Podman and the Apple Container CLI — is delivered and kept up to date through Homebrew.
- **[nomad-driver-podman contributors](https://github.com/hashicorp/nomad-driver-podman)** — for the Podman task driver plugin that enables rootless container workloads on Nomad.
