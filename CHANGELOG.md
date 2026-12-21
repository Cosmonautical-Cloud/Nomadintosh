# Changelog

All notable changes to this project are documented here. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project follows [semantic versioning](https://semver.org/).

## [6.6.0] - 2026-12-21

### Added

- `apple_wwdr_certificate` role, run for hosts in the `github_runners` magic group. It installs Apple's WWDR G3 intermediate certificate in the System keychain. Without it, signing an iOS build on a runner failed with `errSecInternalComponent`: fastlane only installs the certificate in CI's temporary keychain, under the runner's own `HOME`.

## [6.5.3] - 2026-11-29

### Fixed

- `thunderbolt_link` couldn't follow the cable to another port. After `interface` changed, the old port kept the link's address, and macOS kept routing the /30 through it, so the peer was unreachable over the new port. The script now removes the address from every interface other than `interface`.

## [6.5.2] - 2026-11-25

### Fixed

- `thunderbolt_link` broke the link it set up. Every minute its script ran `route change -host <peer> -interface <iface>`, and on macOS `-interface` makes the gateway the port's own MAC, so it overwrote the peer's ARP entry with this Mac's own address. Traffic to the peer then looped back (`Time to live exceeded` from the local address, `No route to host` on TCP), and MLX's `jaccl` rank 1 couldn't reach the coordinator. The script no longer adds a host route (the /30 already covers the peer), and it deletes a peer ARP entry that points at the port's own MAC, which repairs a host the old script already broke.

## [6.5.1] - 2026-11-24

### Fixed

- Consul failed to install on a fresh Intel Mac with `The following directories are not writable by your user: /usr/local/var/log`. The `sysctl` LaunchDaemon logs into `log_dir`, and since `/usr/local/var/log` doesn't exist before Homebrew does, launchd created it as `root:wheel` `0744`. The deploy now creates `log_dir` (and its parent) owned by `ansible_user` before any role loads a LaunchDaemon, which also repairs a host where launchd already created it.

## [6.5.0] - 2026-11-24

### Added

- `cp210x_driver` role, run for hosts in the new `iot` magic group. It installs Silicon Labs' CP210x VCP DriverKit extension (6.0.3), which USB Zigbee/Z-Wave coordinators such as the Nortek HUSBZB-1 need for a serial device, and launches its host app to request activation. It only does this where the driver is needed: a stick is plugged in whose USB ID the driver matches and macOS's own driver doesn't (208 IDs, matched against `ioreg` in Jinja). A host that already has the driver keeps it up to date. The DMG ships in the role because silabs.com refuses scripted downloads. macOS still needs the driver approved once on the Mac's own screen, and the deploy warns until it is.

## [6.4.1] - 2026-11-24

### Changed

- `homebrew_dir` now follows the host's CPU: `/opt/homebrew` on Apple silicon, `/usr/local` on Intel. That's where `geerlingguy.mac.homebrew` installs Homebrew on each, so an Intel Mac no longer needs a `homebrew_dir` host var to get working Consul and Nomad LaunchAgents. A host var still overrides it.
- `php_extensions_homebrew_prefix` (Macible's `php_extensions`) follows `homebrew_dir` too.

### Fixed

- Building the Podman driver used a hardcoded `/opt/homebrew/bin/go` instead of `homebrew_dir`.
- The deploy now fails up front if `container.enabled` is set on an Intel Mac. Apple's container runtime and the `nomad-driver-container` build are Apple silicon only.

## [6.4.0] - 2026-11-23

### Added

- `thunderbolt_link` role: gives one Thunderbolt port a static point-to-point address outside the Thunderbolt Bridge, re-applied every minute by a LaunchDaemon, for MLX distributed inference over RDMA between two Macs. It does nothing unless a host sets `thunderbolt_link: {interface, address, peer}`. It warns when `ibv_devices` has no `rdma_<interface>`, since RDMA can only be enabled from Recovery (`rdma_ctl enable`).

## [6.3.2] - 2026-11-20

### Changed

- Installs [`nomad-driver-container` 0.5.0-dev-c76321a](https://github.com/anultravioletaurora/nomad-driver-container/releases/tag/v0.5.0-dev-c76321a), up from 0.4.0-dev-6271786. Container tasks now get their `alloc/`, `local/` and `secrets/` directories mounted at `/alloc`, `/local` and `/secrets`, and registry `auth` works.
- The driver's plugin block now sets `volumes { enabled = true }`. Driver 0.5.0 turns host bind mounts off by default and fails any task that uses `volumes` while they're off. Without this setting, every container job with `volumes` (deemix, dispatcharr, romm, seerr) would stop starting.

## [6.3.1] - 2026-11-18

### Changed

- Installs [`nomad-driver-container` 0.4.0-dev-6271786](https://github.com/anultravioletaurora/nomad-driver-container/releases/tag/v0.4.0-dev-6271786), up from 0.3.0-dev-29c1ae0. It exposes the container platform as node attributes (`driver.container.version`, `driver.container.path`, ...) and reports the real CLI version instead of `unknown`.

### Fixed

- Installing a new `nomad-driver-container` binary now restarts Nomad (one host at a time, like a config change). Nomad only loads plugins at agent start, so a driver version bump used to sit on disk while the old plugin kept running.

## [6.3.0] - 2026-11-18

### Fixed

- 6.2.0 runs Macible's `directories` role but required Macible 0.5.0, which shipped without it, so `deploy.yml` failed with a role-not-found error. Requires [`cosmonautical.macible` 0.6.0](https://github.com/Cosmonautical-Cloud/Macible/blob/main/CHANGELOG.md#060---2026-11-18), which adds the role.

## [6.2.0] - 2026-11-18

### Added

- `deploy.yml` runs [Macible](https://github.com/Cosmonautical-Cloud/Macible)'s new `php_extensions` role after Homebrew, for every host (it does nothing unless the host has a `php_extensions` or `php_extensions__<suffix>` list). It builds version-pinned pecl extensions for Homebrew's `php@8.4` and enables them in `php.ini`. These used to be installed by hand, so a new host (orion) had none of them, and Nextcloud jobs placed there failed with `Memcache OC\Memcache\Redis not available`.
- `deploy.yml` also runs Macible's new `directories` role, before release archives, for every host (it does nothing without a `directories` or `directories__<suffix>` list). It creates user-owned directories in root-owned places such as `/opt`. The GitHub Actions runner's `/opt/github-actions` was made by hand on each runner host, so a new one (lovelace) couldn't start its runner.
- Requires [`cosmonautical.macible` 0.5.0](https://github.com/Cosmonautical-Cloud/Macible/blob/main/CHANGELOG.md#050---2026-11-18).

## [6.1.7] - 2026-11-17

### Fixed

- The `consul` role now writes `/etc/resolver/consul` (`nameserver 127.0.0.1`, `port 8600`), so `*.consul` names resolve through the local agent. The existing hosts had this file from a manual setup and no role created it. On a new host (orion), container jobs couldn't resolve `postgres.service.consul`, so dispatcharr hung at startup waiting for PostgreSQL.
- Requires [`cosmonautical.macible` 0.4.4](https://github.com/Cosmonautical-Cloud/Macible/blob/main/CHANGELOG.md#044---2026-11-17). Its `container` role now checks the apiserver in the GUI launchd domain. With container 1.7.1, `container system status` run over SSH looks in the user domain instead, so the check failed for an apiserver that was running fine for Nomad's container driver.

## [6.1.6] - 2026-11-17

### Fixed

- On a fresh host, Nomad exited on start with `failed creating alloc mounts dir: mkdir /opt/alloc_mounts: permission denied`, and launchd restarted it over and over. Nomad's default `alloc_mounts_dir` sits next to `data_dir` in root-owned `/opt`, and Nomad runs as the user. The `nomad` role now creates it, owned by the user. Existing hosts already had it, from an earlier setup.
- Consul and Nomad `retry_join` no longer include the host itself. Joining yourself counts as a successful join, so a new server that couldn't reach its peers on the first try (for example, before macOS Local Network access was approved) stopped retrying and stayed in a cluster of one. `retry_join` is also rendered with `to_json` now, so an empty list renders as `[]` instead of `[""]`.

## [6.1.5] - 2026-11-17

### Fixed

- Requires [`cosmonautical.macible` 0.4.3](https://github.com/Cosmonautical-Cloud/Macible/blob/main/CHANGELOG.md#043---2026-11-17). Its `container` role now loads the Apple Container Launch Agent on every run, not just when `container` was installed or upgraded. A run that failed after installing `container` used to leave every later run failing with `apiserver is not running and not registered with launchd`.

## [6.1.4] - 2026-11-17

### Fixed

- The `consul` and `nomad` roles create `launch_agents_dir` before writing their LaunchAgent plist. A fresh user account has no `~/Library/LaunchAgents` yet, so the template task failed with `Destination directory /Users/<user>/Library/LaunchAgents does not exist`.
- Requires [`cosmonautical.macible` 0.4.2](https://github.com/Cosmonautical-Cloud/Macible/blob/main/CHANGELOG.md#042---2026-11-17), which fixes the same problem in its `container`, `podman` and `shell_env` roles.

## [6.1.3] - 2026-11-17

### Fixed

- Requires [`cosmonautical.macible` 0.4.1](https://github.com/Cosmonautical-Cloud/Macible/blob/main/CHANGELOG.md#041---2026-11-17). On a fresh host, pkg-based casks such as `temurin` failed with `sudo: sorry, you are not allowed to preserve the environment`, because Macible's installer sudoers rule didn't allow the `sudo -E` that Homebrew uses. Macible also now trusts `hashicorp/tap`, which was tapped but never trusted, so Homebrew 7 warned about it on every install and `brew upgrade` skipped Consul and Nomad.

## [6.1.2] - 2026-10-13

### Fixed

- Requires [`cosmonautical.macible` 0.4.0](https://github.com/Cosmonautical-Cloud/Macible/blob/main/CHANGELOG.md#040---2026-10-13). Its `homebrew_packages` role now runs the new `homebrew_installer_sudoers` role first, granting NOPASSWD `sudo` for `/usr/sbin/installer` only. Without it, pkg-based casks (e.g. `temurin`) hang forever: Homebrew shells out to a bare `sudo ... /usr/sbin/installer` itself to install them, bypassing `become`/`--ask-become-pass` entirely.

## [6.1.1] - 2026-10-13

### Fixed

- `reverse_proxy`: deploying the `traefik-abuse` fail2ban jail failed with `Destination directory /opt/homebrew/etc/fail2ban/jail.d does not exist`. Homebrew's fail2ban formula ships a default `filter.d` but not `jail.d`; the role now creates it before templating the jail file into it.

## [6.1.0] - 2026-10-13

### Added

- **New `reverse_proxy` role.** Installs traefik via Homebrew (the `traefik` Nomad job in `Cosmonautical/Nomad-Jobs` just execs this binary, it doesn't manage the package) and hardens it with a dedicated fail2ban jail (`traefik-abuse`) plus a `pf` wildcard anchor, since macOS has no `iptables` for fail2ban's usual ban action. Bans an IP for 8 403/404/418/999 responses within 10 minutes by default. Opt in per host with `reverse_proxy.enabled: true`; `false` tears the whole thing down (both packages, both LaunchDaemons, the `pf.conf` anchor). See `roles/reverse_proxy/README.md` — its `reverse_proxy_traefik_access_log`/`reverse_proxy_fail2ban_status_codes` defaults must be kept in sync by hand with that Nomad job's `accessLog` config, the two repos have no shared source of truth for either.

## [6.0.1] - 2026-10-04

### Fixed

- Requires [`cosmonautical.macible` 0.2.1](https://github.com/Cosmonautical-Cloud/Macible/blob/main/CHANGELOG.md#021---2026-10-04), whose `xcode` role accepts the Xcode license before selecting Xcode. With 6.0.0, the first deploy to a `github_runners` host selected Xcode and then hung on the next task, and every later deploy to that host hung at fact gathering. On a host 6.0.0 already left stuck, run `sudo xcodebuild -license accept && sudo xcodebuild -runFirstLaunch` once before deploying.

## [6.0.0] - 2026-10-04

### Breaking

- **The general-purpose macOS roles moved to [Macible](https://github.com/Cosmonautical-Cloud/Macible)** (`cosmonautical.macible` 0.2.0), so workstations and the cluster share one copy. These role names no longer exist here: `software_update`, `homebrew_packages`, `homebrew_trust`, `release_archives`, `android_sdk`, `docker_desktop`, `podman`, `container`, `nfs_mounts`, `clean` and `reboot`. Use `cosmonautical.macible.<role>` instead. `deploy.yml`, `clean.yml` and `reboot.yml` already do, with the same tags, and every inventory variable keeps its name, so a deploy behaves the same. Nomadintosh keeps `consul`, `nomad` (including the Podman, Container and Docker driver wiring), `seaweedfs`, `set_facts`, `sysctl` and `uid_normalize`.
- **`github_runners` is now a magic group: its hosts get Xcode.** `playbooks/deploy.yml` runs [`cosmonautical.macible.xcode`](https://github.com/Cosmonautical-Cloud/Macible/blob/main/roles/xcode/README.md) (tag `xcode`) on every host in `github_runners`. It installs Xcode from the App Store, selects it, accepts its license, runs its first-launch setup and downloads an iOS simulator runtime, so those hosts are ready for `xcodebuild` and simulator-based tests such as Maestro iOS flows. mas can't sign in on current macOS, so **sign in to the App Store on each `github_runners` Mac before deploying this version**. Otherwise the deploy fails on that host with a message saying so. Hosts outside the group are unaffected.

### Changed

- New dependency on `cosmonautical.macible` (`>=0.2.0`) in `galaxy.yml` and `collections/requirements.yml`.
- `hashicorp/tap` is now set as `homebrew_packages_base_taps` in `playbooks/group_vars/all.yml`, because Macible's `homebrew_packages` defaults that to `[]`.
- `galaxy.yml` gains a `build_ignore` for `inventory/hosts.yml` and `.ansible`, so a local `ansible-galaxy collection build` can't package a credentials-bearing inventory. CI builds from a clean checkout, so published versions never contained it.
- License metadata now matches `LICENSE`: GPL-3.0-only in `galaxy.yml` and every role's `meta/main.yml`. They wrongly said MIT before.

### Docs

- New [Built on Macible](README.md#built-on-macible) and [Magic groups](README.md#magic-groups) README sections, plus a pointer in `inventory/README.md`. `github_runners` is the only magic group so far. Links to the moved roles' READMEs now point at Macible.
- `inventory/hosts.example.yml`: added a `github_runners` example and fixed a comment that still said group names set datacenters (they've come from DNS since 5.0.0).

## [5.0.1] - 2026-10-02

### Fixed

- `release_archives`: tarballs failed on macOS with `Failed to find handler ... GNU tar required`. `ansible.builtin.unarchive` only unpacks tarballs with GNU tar (zips like Maestro's went through `unzip`, so they worked). The role now downloads with `get_url` and unpacks with the system `tar` — bsdtar on macOS, which handles zips and tarballs alike. Behaviour is otherwise unchanged; already-installed versions (with their marker) aren't re-downloaded.

## [5.0.0] - 2026-10-02

### Breaking

- **Datacenters come from DNS instead of inventory group names.** A host's Nomad datacenter is its second-to-last DNS label (`hopper.jellify.app` → `jellify`); the Consul datacenter is the label shared by the `server.enabled` hosts (`existing_consul_datacenter` still overrides it). Hosts must be listed by fully qualified name — the `set_facts` role (previously present but never run) now runs first on every deploy, tagged `always`, and fails on IPs or short names, or on Consul servers spanning more than one domain. Inventory groups are now free for roles and Nomad meta; a host in several groups no longer risks landing in the wrong datacenter. For inventories whose group names already match their hosts' domains (the cosmonautical/jellify layout this was built for), nothing changes.

### Added

- `homebrew_packages` role (replaces the inline `geerlingguy.mac.homebrew` include in `playbooks/deploy.yml`). A fully qualified package (`user/tap/formula`) now taps **and trusts** its tap automatically. Entries can be `{name, exclusive: true}` to uninstall other versions of the same formula first, so pinned versioned formulae that share a binary (e.g. `oven-sh/bun/bun@<version>`) can be bumped without a link conflict. New `additional_homebrew_taps` variable for taps no package names; `hashicorp/tap` was previously the only possible tap.
- `homebrew_trust` role: `brew trust --tap` for third-party taps. Homebrew 7 won't load formulae from an untrusted tap unless the fully qualified name is on that command's own command line, so later upgrades from those taps were silently skipped. Neither `geerlingguy.mac.homebrew` nor `community.general.homebrew` supports `brew trust`.
- `release_archives` role: installs version-pinned tools from release archives into `<dest>/<version>`, with a `<dest>/current` symlink (pointing into the archive's single top-level directory when it has one) and pruning of earlier versions. For tools whose package manager can't pin versions.
- `android_sdk` role (`android_sdk.enabled`): installs a JDK (`openjdk@17`), bootstraps the SDK command-line tools into `android_sdk_root` if missing, accepts SDK licenses, and pre-installs `android_sdk_packages` (only the missing ones, so reruns report no change).
- Merged list variables: `additional_homebrew_packages`, `additional_homebrew_taps`, `release_archives` and `nomad_client_meta` are combined with every `<name>__<suffix>` variable visible to the host, so a group can add to the `all`-level list without repeating it.
- `nomad`: every client publishes its inventory groups as node meta `inventory_groups` (comma-separated, excluding `all`/`ungrouped`/the playbook's own `os_*` groups), so jobs can target any inventory group with a `set_contains` constraint. `nomad_client_meta` adds arbitrary extra keys. **Changes `server.hcl` on every host**, so the first deploy of this version rolling-restarts every Nomad agent.

### Fixed

- `playbooks/deploy.yml`: `--tags` runs did nothing. The OS-discovery `group_by` task had no tags, so any `--tags` run skipped it and the deployment play matched no hosts; it's now tagged `always`. Separately, the `software_update`, `container`, `docker_desktop`, `podman`, `seaweedfs`, `consul` and `nomad` includes didn't `apply` their tags to the included role's tasks, so even with discovery fixed, e.g. `--tags nomad` would skip every Nomad task.

### Docs

- Removed the stale `gh_actions.enabled`/`gh_actions.env` docs from `inventory/README.md` and `inventory/hosts.example.yml` — that role was removed 2026-09-05 and the keys have done nothing since.

## [4.0.0] - 2026-10-02

### Breaking

- `nas_host` no longer has a default. It used to be hardcoded to `10.10.37.32` in `playbooks/group_vars/all.yml`, but it's site-specific, so it now has to be set in your own inventory (`group_vars`/`host_vars`) or as an extra var (e.g. Semaphore variables). The `nfs_mounts` role asserts it's set, before changing anything, on any host with a non-empty `nfs_mounts_shares`; hosts without shares are unaffected.
- `playbooks/deploy.yml`: the `nfs_mounts` role is no longer limited to hosts in groups literally named `cosmonautical` or `jellify` — it now runs for every host and is a no-op unless that host has a non-empty `nfs_mounts_shares`. Hosts in other groups that already set `nfs_mounts_shares` (previously silently ignored) will start mounting them, and need `nas_host` set.

### Changed

- `consul`/`nomad`: restarts after a config or package change now roll one host at a time instead of firing on every host in parallel. Each host's flag is recorded (`consul_restart_needed`/`nomad_restart_needed`), then the first play host loops over the flagged ones, delegating a `launchctl kickstart -k` to each and waiting for it to report healthy before moving on — Consul: `/v1/status/leader` non-empty, then `/v1/operator/autopilot/health` `Healthy`; Nomad: `/v1/agent/health`, then `/v1/operator/autopilot/health` `Healthy`. A host that never gets healthy within `*_restart_retries` × `*_restart_delay` (default 36 × 5s) fails the whole run (`any_errors_fatal`) so nothing else gets restarted on top of it. Previously a config change touching every server restarted all of them at once, dropping quorum.

### Fixed

- `consul`: Consul was never actually restarted after an upgrade or config change. `tasks/start.yml` (imported as "Kickstart Consul services" when the package changed) was an empty file, and the `server.hcl` template result wasn't registered at all — so a Homebrew upgrade left the old binary running until something else bounced it (the "stale Consul binary" failures seen on taurus and hopper on 2026-10-01). It now restarts on either change, through the rolling restart above.
- `consul`: "Check if Consul is already running" (`launchctl list`) now sets `check_mode: false`, matching Nomad's equivalent — in `--check` runs it was skipped, leaving `consul_launchctl.rc` undefined for the tasks that read it.

## [3.1.2] - 2026-10-01

### Fixed

CI's `ansible-lint` job (`profile: moderate`) was failing. Fixing the lowest-tier violation first (`schema[meta]`) revealed that `profile: moderate` makes ansible-lint stop evaluating higher-tier rules entirely once a lower tier ('min') already fails — so `galaxy[tags]`, `meta-runtime[unsupported-version]`, `no-handler`, `no-changed-when`, and `risky-file-permissions` were never actually being checked, not passing. All of the below needed fixing together to get a real passing run, not just the originally-visible `schema[meta]` list:

- `roles/*/meta/main.yml` (all 13 roles): added `galaxy_info.min_ansible_version: "2.15"`, the required property `schema[meta]` was failing on.
- `galaxy.yml`: added the `infrastructure` tag — `galaxy[tags]` requires at least one tag from a fixed allowed set; none of the existing tags (`nomad`, `consul`, `macos`, `homelab`, `hashicorp`) qualified.
- `meta/runtime.yml`: `requires_ansible: ">=2.15"` → `">=2.15.0"` — `meta-runtime[unsupported-version]` requires a full major.minor.patch version.
- `roles/container/meta/main.yml`: trimmed the role description (dropped the redundant word "automatically") to fit `yaml[line-length]`'s 160-character limit.

### Changed

- `.ansible-lint`: added `var-naming[no-role-prefix]` to `skip_list`. The 3 variables it flagged (`volume_mount_path`, `notify_enabled` ×2) are public, cross-role inventory variables the user sets directly in their own `group_vars`/`host_vars` — renaming them to carry a role prefix would break every existing inventory using this collection, so this is a deliberate, permanent suppression rather than something to fix.

## [3.1.1] - 2026-10-01

### Docs

- Fixed stale `anultravioletaurora/Nomaduntu` and `anultravioletaurora/Nomadable` links in `README.md` — both repos moved to the `Cosmonautical-Cloud` GitHub org (see 2.0.0 below); this repo's own README cross-links to them were never updated to match.

## [3.1.0] - 2026-10-01

### Added

- New `clean` role and `playbooks/clean.yml` — runs `brew cleanup` to prune old Homebrew Cellar versions and cached downloads left behind by upgrades (`community.general.homebrew: state: latest`, used throughout `nomad`/`consul`/`podman`, never removes the previous version's files on its own). Added `clean.zsh` wrapper to match the existing scripts. `Nomadable`'s own `playbooks/clean.yml` (added alongside this) composes this with Nomaduntu's equivalent.

### Fixed

- **`playbooks/deploy.yml`, `playbooks/reboot.yml`, `playbooks/uid_normalize.yml`, `playbooks/clean.yml`**: OS filtering moved from a per-task `when: ansible_facts['os_family'] == 'Darwin'` condition to the play level, via a `group_by` discovery play that sorts hosts into `os_Darwin`/`os_Debian` dynamic groups before the real work play runs against `hosts: os_Darwin`. This fixes a real bug in `reboot.yml` and `clean.yml`: against a mixed inventory (the normal case when invoked through `Nomadable`, which passes one shared inventory to both child playbooks), the old `hosts: all` plus unconditional task made every host - including Ubuntu ones - get hit a second time once `Nomadable`'s `playbooks/reboot.yml` also ran Nomaduntu's copy against the same hosts. `deploy.yml`'s tasks were already individually gated and didn't double-run, but the `Seaweedfs` task specifically had no OS gate at all (relied on nobody setting `seaweedfs.*.enabled` on a non-Darwin host) - that gap is closed automatically now too, since the whole second play only ever targets `os_Darwin` regardless of each task's own `when:`.

## [3.0.0] - 2026-10-01

### Changed

- **Breaking:** `playbooks/nomadintosh.yml` renamed to `playbooks/deploy.yml`. Anything invoking it by filename (`ansible-playbook playbooks/nomadintosh.yml`, `deploy.zsh`/`check.zsh`/`lint.zsh`) or by FQCN (`ansible.builtin.import_playbook: cosmonautical.nomadintosh.nomadintosh`, used by `Nomadable`, bumped alongside this) needs updating to `playbooks/deploy.yml` / `cosmonautical.nomadintosh.deploy`.
- **Breaking:** `uid_normalize` is no longer part of `playbooks/deploy.yml` at all — it's now its own playbook, `playbooks/uid_normalize.yml`, dropping the `tags: [uid_normalize, never]` trick it used to rely on to stay out of a plain deploy run. `--tags uid_normalize` against `playbooks/deploy.yml` no longer does anything; use `ansible-playbook playbooks/uid_normalize.yml --limit <host>` instead. Same opt-in-only intent, now expressed as a separate entry point instead of a tag hack.
- `playbooks/reboot.yml` now runs the `reboot` role via `include_role` instead of duplicating its one task inline — the role existed already but the playbook wasn't using it. No behavior change.

## [2.0.2] - 2026-10-01

### Docs

- Added a `## Playbooks` section to the README listing both `playbooks/nomadintosh.yml` and `playbooks/reboot.yml` with a one-line description each. Confirmed (by reading `galaxy_importer`'s `PlaybookLoader.load()`, which never sets a `description` on `schema.Content` the way `RoleLoader.load()` does from `meta/main.yml`) that Galaxy has no synopsis field for playbook content at all — unlike roles, there's no file or format that would make one show up in the Galaxy UI, so the README is the actual canonical place this gets documented. `playbooks/reboot.yml` in particular had no top-level README coverage before this (only `roles/reboot/README.md` mentioned it).

## [2.0.1] - 2026-10-01

### Fixed

- The `nomad`, `consul`, and `podman` LaunchAgent plist templates gained a trailing newline when their `Label`/`ProgramArguments`/path values were extracted into variables in 1.6.3 - the previously-deployed plists on every host end `</plist>` with no trailing newline, so this showed up as a spurious one-time `changed` on the LaunchAgent template task industry-wide (confirmed live via a Semaphore check-mode run against `galileo`/`hopper`). Templates now end byte-for-byte the same as before that refactor; re-rendered and confirmed identical to the already-deployed files.

## [2.0.0] - 2026-10-01

### Changed

- **Breaking:** Galaxy namespace moved from the personal `anultravioletaurora` to the now-approved `cosmonautical` namespace (same one `cosmonautical.notify` already publishes under). The collection's fully-qualified name is now `cosmonautical.nomadintosh` instead of `anultravioletaurora.nomadintosh` — anything installing or importing it (including the `Nomadable` playbook, bumped alongside this) needs its `collections/requirements.yml` pin and `import_playbook`/role references updated to match. The GitHub repo location (`Cosmonautical-Cloud/Nomadintosh`) is unchanged; this is purely the Galaxy identity. Previously published `anultravioletaurora.nomadintosh` versions are left in place on Galaxy, just no longer the publish target.

## [1.6.3] - 2026-10-01

### Changed

- LaunchAgent/LaunchDaemon plists for `nomad`, `consul`, `podman`, `container`, `sysctl`, and `nfs_mounts` no longer hardcode their `Label`, `ProgramArguments`, log paths, or working directory directly in the template — each is now a role-level default in that role's `defaults/main.yml`, set to the value the plist previously hardcoded. Overriding any of them (e.g. to add an agent flag, or rename a log file) no longer means editing the template itself. The task files for the same six roles were updated to reference those same variables too, instead of repeating the literal label/path a second or third time across `template:`/`stat:`/`launchctl` argv.
- Added `launch_agents_dir` (`/Users/{{ ansible_user }}/Library/LaunchAgents`) and `launch_daemons_dir` (`/Library/LaunchDaemons`) to `playbooks/group_vars/all.yml`, replacing the literal path that was repeated across all six roles above.

### Fixed

- `roles/nomad/templates/nomad.d/server.hcl.j2`: the `nomad-driver-container` plugin's `container_path` was hardcoded to `/opt/homebrew/bin/container` instead of using the existing `homebrew_dir` variable (the `nomad-driver-podman` block right next to it already did this correctly). Harmless so far since no host has relocated its Homebrew prefix, but inconsistent and now fixed.
- `roles/podman/templates/LaunchAgents/com.podman.machine.default.plist.j2`: `ProgramArguments`'s last argument was the literal string `podman-machine-default` instead of referencing the existing `podman_machine_name` variable, so a host overriding `podman_machine_name` would have gotten a LaunchAgent pointed at the wrong machine name.
- `roles/consul/templates/LaunchAgents/homebrew.mxcl.consul.plist.j2`: `-config-file` was hardcoded to `/etc/consul.d/server.hcl` instead of using the existing `consul_config_dir` variable, so a host overriding `config_dir` would have gotten a LaunchAgent pointed at the wrong config path.

All plist templates were re-rendered with representative values and parsed back through Python's `plistlib` to confirm byte-for-byte equivalent structure to the pre-refactor output (apart from the three fixes above, which only change behavior for a host that overrides the relevant variable from its default).

## [1.6.2] - 2026-10-01

### Fixed

- `roles/software_update/tasks/main.yml`: the "Install Command Line Tools for Xcode" task was reading `softwareupdate -l`'s *default* listing, which Apple hides `Command Line Tools for Xcode` from entirely unless an on-demand install flag file (`/tmp/.com.apple.dt.CommandLineTools.installondemand.in-progress`) exists first - the same signal `xcode-select --install` drops before it pops its GUI prompt. Without it, this task silently never saw CLT updates at all, not just around a new macOS release. Confirmed live on taurus: Apple had already published Command Line Tools for Xcode 27.0, invisible to `softwareupdate -l` until the flag file was set. The task now sets that flag, picks the newest available CLT label (`sort -V`, not just the first one listed), installs it headlessly, and clears the flag afterward - fully automated, no `xcode-select --install` GUI involved.

## [1.6.1] - 2026-10-01

### Changed

- `roles/consul/tasks/install.yml`, `roles/nomad/tasks/install.yml`: a failed Homebrew *upgrade* of Consul/Nomad is no longer fatal when a working install already exists on the host - it's logged as a warning and the current version keeps running. This is specifically for the window right after a new macOS release where Homebrew has no bottle yet and the installed Command Line Tools can't build the formula from source either (`Your Command Line Tools (CLT) does not support macOS X`); it resolves itself on a later run once a bottle ships, no code change needed. A host with no working install at all still fails hard - this only softens upgrade failures, not first installs. The Homebrew tap remains the only install path; no vendored/direct-download fallback was added.
- `roles/consul/templates/LaunchAgents/homebrew.mxcl.consul.plist.j2`: pointed `ProgramArguments` at `{{ homebrew_dir }}/bin/consul` instead of the Cellar `opt/consul` symlink, matching how the Nomad LaunchAgent already references its binary.

## [1.6.0] - 2026-10-01

### Removed

- `seaweedfs` role no longer installs macFUSE. It was only ever needed to mount SeaweedFS volumes as a local filesystem, and FUSE-mounted SeaweedFS has proven unreliable for latency/consistency-sensitive workloads (Postgres, SQLite) in this homelab - nothing here still depends on that mount path. Installing `seaweedfs` itself (the master/volume/filer/S3 processes) is unaffected. Doesn't uninstall macFUSE from hosts that already have it; that's a manual cleanup if wanted.

## [1.5.2] - 2026-10-01

### Fixed

- `roles/nomad/templates/nomad.d/server.hcl.j2`: pinning `bind_addr` to the literal private IPv4 in 1.5.1 also moved Nomad's HTTP API off `0.0.0.0` by default (Nomad has no separate `client_addr`-style knob - every listener inherits `bind_addr` unless overridden), so `nomad` CLI / anything hitting `localhost:4646` stopped working. Added an explicit `addresses { http = "0.0.0.0" }` block so only the actual cluster gossip/RPC ports (serf/rpc) stay pinned to the literal IP; the HTTP API goes back to listening on loopback + the LAN IP like before.

## [1.5.1] - 2026-10-01

### Fixed

- `roles/consul/templates/consul.d/server.hcl.j2` and `roles/nomad/templates/nomad.d/server.hcl.j2` both set `bind_addr = "0.0.0.0"`, which on macOS produced a dual-stack (IPv6-capable) listener for Consul's serf/raft ports (8300-8302) and Nomad's own bind port, even though `advertise_addr` was already a literal IPv4 address. When a host accumulates stale default IPv6 routes through dead `utunN` interfaces (observed: macOS keeps regenerating these even after manual `route delete`, so they're not a one-time cleanup), Consul's gossip/raft RPC traffic intermittently resolves through one of those dead routes and fails with `no route to host` - which cascaded into raft quorum loss and a Patroni-managed Postgres instance stuck unable to reach its Consul DCS. `bind_addr` is now pinned to the same literal private IPv4 address `advertise_addr` already uses (`ansible_facts['default_ipv4']['address']`), forcing a true IPv4-only socket so cluster gossip/raft no longer depends on IPv6 routing at all. Consul's `client_addr` (HTTP/DNS API, loopback-only traffic from Nomad/Patroni) is left at `0.0.0.0` - it wasn't implicated in the failure chain.

## [1.5.0] - 2026-10-01

### Added

- Restored the `cosmonautical.notify` dependency in `galaxy.yml` and `collections/requirements.yml` now that the `cosmonautical` namespace is approved and `cosmonautical.notify` 0.0.1 is published. Set `notify_enabled: true` in inventory to re-enable notifications - no code changes needed, per the note left in [1.4.2](#142---2026-09-30).

### Fixed

- `roles/nomad/tasks/container_driver.yml` failed under `--check --diff` with `Source ... not found`: the download/extract steps were silently simulated under check mode (nothing ever landed in `/tmp`), so the final `copy` task had no source to stat. Download, extract, and move now run for real under check mode (`check_mode: false`), same as the existing tmp-directory-creation task, while restart/config-diff stay simulated as before.
- The same tasks weren't idempotent across a `nomad_container_driver_version` bump: the extraction step's `creates:` guard pointed at a fixed, unversioned path, so once a version had been extracted once, a later version bump would re-download the new tarball but skip re-extracting it, leaving the old binary in place. The tmp directory is now version-scoped (`nomad_container_driver_tmp_dir`), so a version bump always re-extracts and redeploys.

## [1.4.2] - 2026-09-30

### Changed

- Removed the hard dependency on `cosmonautical.notify` (from `galaxy.yml` and `collections/requirements.yml`) while the `cosmonautical` Galaxy namespace is still pending approval and the collection isn't publishable yet — it was blocking `ansible-galaxy collection install` for anyone pulling this collection fresh. The two call sites (`roles/nomad/tasks/install.yml`, `roles/software_update/tasks/main.yml`) now `include_tasks` their notify logic from a sibling `notify.yml`, gated behind `notify_enabled` (new var, default `false`). Dynamic `include_tasks` means `cosmonautical.notify.discord` is never resolved unless `notify_enabled: true`, so the collection doesn't need to be installed at all by default. Once `cosmonautical.notify` is live on Galaxy: add it back to `galaxy.yml`/`collections/requirements.yml`, and set `notify_enabled: true` in inventory to re-enable notifications — no further code changes needed.

## [1.4.1] - 2026-09-30

### Docs

- Repo moved from `anultravioletaurora/Nomadintosh` to the `Cosmonautical-Cloud` GitHub org. Updated `repository`/`homepage`/`issues` in `galaxy.yml` to match. Galaxy namespace (`anultravioletaurora`) is unaffected — it's tied to the Galaxy account, not the repo's GitHub location.

## [1.4.0] - 2026-09-30

### Changed

- **Breaking:** the `notify` role (webhook notifications) was extracted out to the shared [`cosmonautical.notify`](https://github.com/Cosmonautical-Cloud/ansible-collection-notify) collection, so Nomaduntu can use it too without a circular collection dependency on Nomadable. `roles/notify/` and the unused, drifted `tasks/notify.yml` duplicate were both removed. It's a module there, not a role — the two call sites (`roles/nomad/tasks/install.yml`, `roles/software_update/tasks/main.yml`) now call `cosmonautical.notify.discord` directly on the task (looping over `discord_webhooks`, `delegate_to: localhost`) instead of `include_role: notify` with `notify_webhook_message`. The local `inventory/hosts.yml` `notifications: [{type, url}]` var is renamed `discord_webhooks: [{id, token}]` (the `type` key is redundant now that it's Discord-specific, and `id`/`token` replace the full `url`) — update any fork's inventory accordingly.

## [1.3.0] - 2026-09-30

### Added

- `container.enabled`, `podman.enabled`, and `docker.enabled` are now tri-state: `true` installs/enables as before, `false` actively tears down an existing install (uninstalls the package, unloads and removes its LaunchAgent where applicable, stops/removes the Podman machine where applicable, and removes the corresponding Nomad driver plugin), and leaving the variable absent entirely still means "don't manage this at all" either way. See `roles/container/README.md`, `roles/podman/README.md`, `roles/docker_desktop/README.md`, and `roles/nomad/README.md`.

### Fixed

- Nomad's LaunchAgent is now restarted (`launchctl kickstart -k`) whenever `server.hcl` changes and Nomad is already running, not just when the Nomad package itself was upgraded — previously a config-only change (e.g. a driver plugin enabled/disabled) would template a new `server.hcl` but never actually apply it to the running agent, requiring a manual restart or reboot. Removed `roles/nomad/tasks/start.yml`, which had been empty (and its "Kickstart Nomad services" step consequently a no-op) since the `organize launchagents` commit.

## [1.2.1] - 2026-09-29

### Changed

- **Breaking:** `nfs_mounts_shares` entries now take only `share_export_path` (renamed from `export`). `name` and `mount_point` are gone — the mount point is always `volume_mount_path` (renamed from `nfs_mounts_default_dir`, still `/Volumes`) + `/<name>`, with `<name>` derived from `share_export_path`'s final path component, so a share's name is never spelled out twice. Existing inventory entries need updating: `{name, export, mount_point?}` → `{share_export_path}`.

### Removed

- CockroachDB role inclusion in `playbooks/nomadintosh.yml`, added in 1.1.0 but the `cockroachdb` role itself was never added under `roles/` - every Darwin run failed at that task. Also dropped the stale reference from `README.md`.

## [1.2.0] - 2026-09-29

### Added

- `nfs_mounts_shares` entries no longer require `mount_point`: it now defaults to `nfs_mounts_default_dir` (`/Volumes`) + `/<name>` when omitted — the same path these shares' SMB counterparts used — so a share can be added from an inventory source that only supplies `{name, export}` (e.g. a Semaphore variable group) without also spelling out the mount path every time. Explicit `mount_point` values are unaffected.
- `existing_consul_datacenter` and `existing_cluster_servers` (optional): when this run's own inventory doesn't include the real Consul/Nomad servers — e.g. a Semaphore run scoped to just the `jellify` group, with `cosmonautical`'s three servers living in a separate inventory source entirely — set these to join that already-running control plane instead of bootstrapping an isolated one from an empty server list. Mirrors the same two variables Nomaduntu's Consul/Nomad roles already support. `existing_consul_datacenter` also now falls back to this host's own inventory group name (instead of rendering an empty `datacenter`) if left unset and no `server.enabled` host is found in this run either.

### Docs

- Fixed `roles/nfs_mounts/README.md`, which claimed shares mount under `/Volumes/NFS/<name>` and default to a fixed Cosmonautical/Books/ROMs/Music list — both stale: the actual template mounts at `/Volumes/<name>` directly (the same path SMB used), and the role default is `[]` (no shares).
- Updated `inventory/README.md`, the top-level `README.md`, and the `consul`/`nomad` role READMEs to document `nfs_mounts_shares`, `seaweedfs`, and the new `existing_consul_datacenter`/`existing_cluster_servers` variables — none of which were mentioned since they were added in 1.1.0. Also dropped the stale `minecraft.enabled` row from `inventory/README.md` (that role was removed in 1.1.0).

## [1.1.0] - 2026-09-29

### Added

- `seaweedfs` role: installs SeaweedFS and macFUSE via Homebrew, and creates a host's SeaweedFS volume directory when `seaweedfs.volume.enabled: true`. Wired into `playbooks/nomadintosh.yml` behind `seaweedfs.master.enabled` / `seaweedfs.volume.enabled`, and into the `nomad` role's `server.hcl.j2` template so an enabled volume registers a `seaweedfs-data` Nomad host volume.
- `sysctl` role: applies `kern.ipc.somaxconn = 1024` (macOS's default of 128 was observed causing connection refusals under concurrent load).
- `uid_normalize` role: normalizes `ansible_user`'s UID to a fixed value, opt-in only via `--tags uid_normalize` (tagged `never` so a plain run never touches it).
- `nfs_mounts` role reworked: renders a watchdog script + LaunchDaemon that mounts each host's `nfs_mounts_shares` under `/Volumes/<name>` on boot and remounts if a check finds it missing, so hosts can migrate off SMB shares one at a time. Mount options pin `nfsvers=3` (confirmed 2026-09-21 that the UNAS Pro only speaks NFSv3) and raise `rsize`/`wsize` to 65536 (the practical max macOS's `mount_nfs` will do for v3 — confirmed 2026-09-24 this doesn't help once the NAS's own disk I/O is the bottleneck under concurrent load, but it's a safe, cheap thing to raise regardless) and `timeo` to 100 tenths of a second, up from macOS's default of 10 (confirmed 2026-09-24/25 that a 1.0s timeout was aggressive enough under concurrent-load contention to trigger redundant retransmits onto an already-struggling NAS).
- CockroachDB role inclusion in `playbooks/nomadintosh.yml`, plus tags on every task so individual components can be run with `--tags`.
- Homebrew/sysctl/NFS mounts now also gate correctly for the `jellify` group (previously scoped to `cosmonautical` only).

### Changed

- `config_dir`, `working_dir`, `homebrew_dir`, `log_dir`, `nas_host`, and `nas_user` moved from `inventory/group_vars/all.yml` to `playbooks/group_vars/all.yml`. The latter loads regardless of what inventory source is used to run the playbook (unlike `inventory/group_vars`, which only loads relative to whatever inventory file is actually passed to `ansible-playbook`), so the repo no longer depends on `inventory/hosts.yml` existing — e.g. when Semaphore supplies its own inventory instead.
- Role READMEs (`consul`, `nomad`, `container`, `nfs_mounts`) updated to point at the new `playbooks/group_vars/all.yml` location.

### Fixed

- `seaweedfs.volume.enabled` is now guarded with `| default(false)` in the `seaweedfs` role, so a host with `seaweedfs.master.enabled: true` but no `volume` key doesn't fail with an undefined-variable error.

### Removed

- `minecraft` role.

### Docs

- Added `roles/seaweedfs/README.md` (previously undocumented).

## [1.0.6] and earlier

Not tracked in this changelog. See `git log`.
