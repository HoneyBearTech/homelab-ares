# Changelog

All notable changes to homelab-ares are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Upgrading

- Before deploying the non-root Uptime Kuma configuration, back up, stop Uptime Kuma and recursively change
  `CONFIG_ROOT/uptime-kuma/config` to owner `1000:1000` ([instructions](docs/upgrading.md#non-root-services)).
  On a host following `main`, prepare this ownership before merging; the previous root configuration also
  works with it. Repeat after restoring data from an older root-owned backup.
- **Move each service's data into its folder under `CONFIG_ROOT` before deploying this, then add `CONFIG_ROOT` to
  `.env`** (required; see `.env.example`). Stop the services first (`docker compose stop npm uptime-kuma peanut
  portainer`; every site behind the proxy is unreachable until the stack is up again) and leave them stopped until
  this is deployed, since what they write to the old place after the copy is lost. Then move or copy, keeping the
  files' owners:

  | Service | Old location | New folder |
  | --- | --- | --- |
  | npm | the `NPM_DATA_PATH` directory | `CONFIG_ROOT/npm/config` |
  | npm | the `NPM_LETSENCRYPT_PATH` directory | `CONFIG_ROOT/npm/letsencrypt` |
  | npm | the `<project>_npm-logrotate` volume (`homelab-ares_npm-logrotate`) | `CONFIG_ROOT/npm/logrotate` |
  | uptime-kuma | the `UPTIME_KUMA_VOLUME` volume | `CONFIG_ROOT/uptime-kuma/config` |
  | peanut | the `PEANUT_CONFIG_PATH` directory | `CONFIG_ROOT/peanut/config`, owned by uid 1000 (PeaNUT runs as it) |
  | portainer | the `PORTAINER_VOLUME` volume | `CONFIG_ROOT/portainer/config` |

  A directory can simply be moved (`sudo mv`, which keeps owners). For a volume, Uptime Kuma's for example:

  ```sh
  . ./.env && mkdir -p "$CONFIG_ROOT/uptime-kuma/config" && docker run --rm --network none \
    -v "$UPTIME_KUMA_VOLUME:/from:ro" -v "$CONFIG_ROOT/uptime-kuma/config:/to" busybox cp -a /from/. /to/
  ```

  Add `CONFIG_ROOT` to `.env` only once the data is in place (a deploy with it set but the folders empty starts the
  services empty, the proxy without its hosts and certificates). A deploy without it stops at
  `docker compose config` and changes nothing. Afterwards drop `NPM_DATA_PATH`, `NPM_LETSENCRYPT_PATH`,
  `UPTIME_KUMA_VOLUME`, `PEANUT_CONFIG_PATH` and `PORTAINER_VOLUME` from `.env` (no longer read) and, once the
  services run from `CONFIG_ROOT`, remove the old volumes (`docker volume rm`) and directories.
- Backups taken while the data was in volumes and the old directories restore as they are: `scripts/restore.sh` puts
  each archive into the service's folder under `CONFIG_ROOT`.

### Added

- Opt-in `compose.profiles.yaml` for smaller installations: select Uptime Kuma, PeaNUT, Portainer and autoheal
  (with socket-proxy) through `COMPOSE_PROFILES` in `.env`. The existing full-stack deployment stays the default;
  backups and restores follow the selection. See [optional services](docs/interfaces.md#optional-services).

- An encrypted copy off the host for the scheduled backup: with `BACKUP_AGE_RECIPIENT` (an age public key) in
  `backup.env`, only `backup.tar.age` and its `SHA256SUMS` leave the host, and only the private key's holder can
  read them (`age -d -i <key> backup.tar.age | tar -x`). Needs `age` on the host; optional, and without it the
  backup is copied as before. The smoke test checks that only the archive leaves, that the key opens it into the
  backup `scripts/restore.sh` reads, and that another key doesn't.

### Changed

- Renovate may open its weekly updates during the whole of Monday instead of only before 06:00
  America/Chicago, a window its runs could miss. New major versions of the Compose images no longer merge by
  themselves: Renovate opens the pull request and the maintainer merges it.
- Renovate's pull requests merge automatically once every required check passes, after a three-day wait: patch,
  minor and major updates and image rebuilds alike (rebuilds and vulnerability fixes skip the wait). Portainer is
  still updated by hand, with its agents.

### Fixed

- Every container's log is capped at 3 files of 10 MB. Docker keeps container logs without limit by default, so they
  could fill the disk and stop the proxy. Upgrading recreates each container once, which deletes its old log.
- Renovate now tracks the pinned busybox helper and actionlint, gitleaks and Trivy images in workflow commands,
  including digest updates. Python updates use `pip-compile` to regenerate a consistent hash-locked dependency
  set from exact direct pins; weekly lock-file maintenance refreshes transitive dependencies.
- The smoke test's restore into a removed config directory also runs for a stack built from this one where only one
  service keeps its data in `CONFIG_ROOT/<service>/config`; it used to fail with "no service keeps only its config
  directory". Ares has several such services and isn't affected.
- CI's smoke test always logs out of Docker Hub after pulling the images, also when it pulled anonymously on a runner
  image that comes with a Docker Hub entry of its own.
- `scripts/backup.sh` no longer leaves a service down when stopping it fails. A process that can't exit in time
  (stuck writing to a network share) made the stop fail while its container was still on its way down; the backup
  gave up, started the services again at once (Compose skipped the container, which still ran) and the service stayed
  stopped once it exited, as `restart: unless-stopped` doesn't restart after a stop. The rest of the backup and the
  copy off the host were never made. Now the backup waits up to `BACKUP_STOP_WAIT` seconds (default 120) for the
  container to exit and carries on; if it still runs then, the backup fails and waits once more before starting
  anything. Every service that was running when the backup began must be running again at the end, or the backup
  fails and names it (the scheduled backup reports that to the push monitor).
- `scripts/backup.sh` and `scripts/restore.sh` no longer race a deploy by the pull agent: before stopping anything
  they wait for a deploy in progress to finish (up to 30 minutes, then they fail with nothing stopped), and they
  hold the agent's lock until they exit, so the agent skips its runs meanwhile and deploys right after. On a host without the agent (no `homelab-pull/ares` state directory) nothing changes; where
  it runs, `flock` is needed ([docs/installing.md](docs/installing.md#deploy-lock)).
- `scripts/restore.sh` stops a service that bind-mounts a folder inside a mount it restores, and starts it again
  afterwards. Such a container kept seeing the folder the restore had replaced, deleted, until it restarted (found on
  homelab-hyperion, whose Steerhouse worker reads the API's Galaxy folder). No service here does that today; the smoke
  test now checks it with a test container that follows another service's folder.

### Changed

- Uptime Kuma runs as uid/gid 1000:1000 without `DAC_OVERRIDE`; autoheal runs as 65534:65534. Nginx Proxy
  Manager uses upstream PUID/PGID support for nginx and its backend as 1000:1000, keeping its required root init.
  PeaNUT remains non-root; Portainer and socket-proxy retain their host socket access. The smoke test checks
  process identities and ping support with realistically owned data directories.
- Dependabot auto-merge uses the Dependabot secret `AUTO_MERGE_TOKEN` when set (falling back to `GITHUB_TOKEN`), so
  updates that change workflow files can merge and a merge starts the push workflows. See `docs/dependencies.md`.
- The smoke test runs a stack's own steps from `scripts/smoke-stack.sh` when that exists (`smoke_prepare` before the
  services start, `smoke_check` once they are healthy and again after the restore), gives a `*_SUBNET` setting a free
  address range, and leaves a service with Docker secrets out of the restore's "recreated with older settings" check.
  None of these is in use here; they keep the stacks' tooling the same.

- Portainer CE 2.45.3, a patch of the 2.45 long-term-support release. It fixes 4 of the image scan's 9 findings
  in Portainer (Go standard library, `x/net`); the containerd, BuildKit, `docker/cli` and `go-archive` ones wait for
  upstream. Its agents on other hosts can stay on 2.45.2 (same release line).
- Every service's data moves to one host directory, `CONFIG_ROOT`, one folder per service: its settings and database
  in `CONFIG_ROOT/<service>/config`, still mounted at the same container path, and Nginx Proxy Manager's
  certificates and log-rotation state beside them in `CONFIG_ROOT/npm/letsencrypt` and `CONFIG_ROOT/npm/logrotate`
  (the maintainer's decision, 2026-10-15, the same layout in every homelab stack). The new required setting
  `CONFIG_ROOT` replaces `NPM_DATA_PATH`, `NPM_LETSENCRYPT_PATH`, `UPTIME_KUMA_VOLUME`, `PEANUT_CONFIG_PATH` and
  `PORTAINER_VOLUME`, and `compose.yaml` no longer declares any Docker volumes: `docker volume prune` deletes every
  volume no container mounts as a volume, including one a service bind-mounts by its `_data` path, so service data
  no longer lives in volumes. The docs warn never to point a path setting into `/var/lib/docker/volumes`
  ([docs/installing.md](docs/installing.md#where-data-lives)). `scripts/restore.sh` writes each archive to what the
  service mounts at that container path now, creating a missing directory and recreating a container that predates
  `compose.yaml`, so backups of the old volumes and directories restore into the new folders.
- Docs: the quick start no longer says "once releases exist", and the roadmap records what's done (cutover, pull
  deploys, rebuild rehearsal, both badges).
- Docs: the maintainer's server now follows `main` with a pull agent instead of running a release tag, so a merge
  deploys within about two minutes, Dependabot's automatic merges included. Rollback is a revert pull request; a
  server is held on a version by checking out that commit, which pauses the agent. Release tags stay as signed,
  verified snapshots ([docs/upgrading.md](docs/upgrading.md#following-main)).
- Dependabot's major updates now merge automatically too (owner 2026-10-14), once every required check passes, so
  they deploy to the maintainer's server unattended; the nightly backup is the way back for a major that migrates a
  service's data one way. Every Portainer update, and any update Dependabot can't classify, is still merged by hand
  ([docs/dependencies.md](docs/dependencies.md#tracking-dependencies)).

## [0.4.0] - 2026-10-14

### Added

- Label `org.honeybeartech.ares.backup.skip`: container paths a backup never archives and a restore refuses to
  write (a media library or a cache, for example). No service uses it yet.
- Policy rule `devices` (from homelab-deimos): no host device mapped into a container (a GPU reservation under
  `deploy.resources` is allowed). No service maps one.

### Changed

- Dependabot's image rebuilds (the same tag moving to a new digest: a rebuild of the same app version, with newer
  base packages) now merge automatically once every required check passes, as on homelab-atlas. The rule merges only
  a pull request whose one changed file is `compose.yaml`, whose changed lines are all `image:` lines, and whose
  image tags stay the same. Portainer's rebuilds wait, like its version updates.
- `scripts/backup.sh` stops each service only while its data is copied, and compresses the copies after starting
  it again, with `pigz` on every core when it's installed (else `gzip`): the services are down for a shorter time.
  Services that Compose stopped along with the one being backed up are started again too, and the copy runs
  without a log driver, so Docker no longer writes the whole archive into the copying container's log.
- `org.honeybeartech.ares.backup.exclude` takes comma-separated paths at any depth inside a data mount (it was
  entries directly inside one, separated by spaces). npm's `/data/logs` stays as it is. A path outside every data
  mount, or with `..` or a pattern character, still fails the backup and the restore before anything stops.
- A mount inside another mount is archived on its own and left out of the outer mount's archive, and a restore of
  the outer mount leaves it in place.
- The nightly backup runs in the best-effort I/O class at the lowest priority instead of the idle class, which
  could keep a stopped service waiting behind every other disk user on the host. Re-install the systemd units
  after upgrading (`docs/installing.md#scheduled-backups`).

## [0.3.0] - 2026-10-10

### Added

- `.gitlab-ci.yml` for the copy of the repository on the maintainer's self-hosted GitLab. GitHub stays the
  project's home and its Actions the required checks; on GitLab a scheduled job mirrors `main` and the tags from
  GitHub (fast-forward only, with a project access token in a masked, protected CI/CD variable), and every
  commit that arrives gets the checks that need no Docker daemon: ruff, yamllint, shellcheck, the unit tests
  with the coverage floor, gitleaks over the whole history, actionlint and the Compose policy check.

### Changed

- [docs/rebuilding.md](docs/rebuilding.md#rehearsing-a-rebuild), from the first rehearsal: clear clashing container
  names, ports and the proxy's address range on the scratch machine first; relay the copy through the live host;
  pause Uptime Kuma's monitors before its first start (no false alerts); check sites behind an access list from
  the proxy network's gateway on Docker Desktop; services that trust the proxy by address (Home Assistant's
  `trusted_proxies`) are listed under what a backup doesn't bring back.

### Removed

- Portainer's port 8000, the tunnel for Edge agents, is no longer published: its agents connect the standard way
  (Portainer to the agent's port 9001), so nothing used it. Add it back only for an Edge agent.

## [0.2.5] - 2026-10-10

### Fixed

- Nginx Proxy Manager rotates its logs weekly again after an upgrade. logrotate's record of the last rotation
  lived in the container, so each new container started the week again and the logs kept growing. It now lives
  in the volume `homelab-ares_npm-logrotate`, which Compose creates on the first `docker compose up`; there is no
  new setting.

## [0.2.4] - 2026-10-09

### Changed

- Portainer CE 2.45.2, the current long-term-support release (from 2.39.8). Its agents on other hosts move to 2.45.2
  at the same time ([docs/upgrading.md](docs/upgrading.md#portainer-and-its-agents)). Portainer migrates its database
  on the first start, one way: back up first.

## [0.2.3] - 2026-10-09

**Correction (2026-10-10):** the `v0.2.3` tag points at a commit that also contains the Portainer 2.45.2 update
released as 0.2.4: its `compose.yaml` and docs are the same as 0.2.4's, only this changelog differs. Deploying 0.2.3
upgrades Portainer from 2.39.8 to 2.45.2 and migrates its database, one way; read 0.2.4's notes first, and prefer
0.2.4. The release's signatures and provenance are valid; the tag can't be moved.

### Fixed

- The scheduled backup's report to Uptime Kuma is retried for two minutes instead of 25 seconds. When the push
  monitor is this stack's own Uptime Kuma, the backup has just restarted it, and the report failed with 502 until
  it was answering again.

## [0.2.2] - 2026-10-09

### Added

- Label `org.honeybeartech.ares.backup.exclude`: container paths, each directly inside one of the service's data
  mounts, that `scripts/backup.sh` leaves out and `scripts/restore.sh` leaves as they are. The smoke test checks
  both.

### Changed

- Backups leave out Nginx Proxy Manager's logs (`/data/logs`). They grow without limit (hundreds of megabytes on a
  long-running proxy), aren't needed to rebuild it, and kept the proxy down for half a minute or more while they
  were archived; now it's down for seconds. A restore keeps the current logs.

## [0.2.1] - 2026-10-09

### Fixed

- PeaNUT saves its login in its settings directory (`AUTH_FILE_PATH=/config/auth.yaml`). PeaNUT 6.0.0 saves it
  inside the container instead, where the read-only root filesystem stops it: the login created on the setup page
  was never saved, and signing in failed. Fixed upstream but not released yet. The smoke test checks it.

## [0.2.0] - 2026-10-09

Hardened services, nightly backups copied off the host, and a rebuild guide that recreates the proxy's network as
it was.

### Upgrading

- Every service now runs without Linux capabilities (except the few Nginx Proxy Manager and Uptime Kuma add back)
  and with a read-only root filesystem. Data adopted from another installation must be owned as each image
  expects: Portainer's volume by root, PeaNUT's settings directory by uid 1000. A service that fails with
  "permission denied" on its first start usually has data with an unexpected owner.

### Added

- Scheduled backups: `scripts/scheduled-backup.sh` takes a backup, copies it off the host with rsync, keeps the
  newest few here and there, and reports to an Uptime Kuma push monitor. Settings in the optional, gitignored
  `backup.env` (template `backup.env.example`); systemd user units in `deploy/systemd/` run it nightly
  (docs/installing.md#scheduled-backups). The smoke test runs it against a stand-in backup server.

### Changed

- Each backup also records `NETWORKS`, the address range and gateway of every network the stack uses but doesn't
  create (the proxy's), and `VERSION`, the checkout's `git describe`, so a rebuilt host can recreate the proxy's
  network as it was. The smoke test checks both.
- docs/rebuilding.md: fetching the newest complete backup from the backup server, recreating the proxy's network
  from `NETWORKS`, what to check after the restore, and how to rehearse a rebuild on a scratch machine without
  disturbing the live host.
- `scripts/backup.sh` stops one service at a time, only while its own data is archived, instead of the whole stack;
  services with nothing to archive (autoheal, socket-proxy) keep running. The proxy is down for seconds.
- docs/installing.md#scheduled-backups: older backups need snapshots or a versioned copy on the backup server that
  the backup user can't reach; a recycle bin isn't enough, since Synology's doesn't keep files deleted over rsync.
  The backup key is installed with `restrict,from=...`, and a Synology also needs its rsync and user home
  services on.

### Security

- Every service drops every Linux capability and runs with `no-new-privileges`; Nginx Proxy Manager and Uptime
  Kuma add back only the capabilities they need, from Docker's default set. Every service except Nginx Proxy
  Manager has a read-only root filesystem. The table is in docs/security.md#hardening.
- The policy check enforces it: new rules `no-new-privileges` and `cap-drop`, and `cap-add` now fails only on a
  capability outside Docker's default set.
- The smoke test also checks that Uptime Kuma can still ping.

## [0.1.0] - 2026-10-07

The first release: the Ares stack as a Compose file, every image pinned by version tag and digest for
`linux/arm64`, with health checks, autoheal, backups and release signing around it.

### Upgrading

- Uptime Kuma's slim image has no Chromium: change any "Real Browser" monitor to another type before upgrading.
- PeaNUT 6 runs as uid 1000 (`chown 1000:1000` its settings directory), puts its web UI and API behind a login it
  asks for on first start, and its metrics then need that login (HTTP Basic auth works for Prometheus).
- Portainer updates are no longer merged automatically: the server and its agents are updated together.

### Added

- `compose.yaml` with 6 services: Nginx Proxy Manager 2.16.0, Uptime Kuma 2.5.5 (slim), PeaNUT 6.0.0 and
  Portainer CE 2.39.8 (Alpine variant), each pinned by version tag and digest for `linux/arm64`, plus autoheal and
  socket-proxy. Data paths, volumes and the proxy's network come from settings (`NPM_DATA_PATH`,
  `NPM_LETSENCRYPT_PATH`, `PROXY_NETWORK`, `UPTIME_KUMA_VOLUME`, `PEANUT_CONFIG_PATH`, `PORTAINER_VOLUME`), so an
  existing installation's data can be adopted; the proxy's network is created outside the stack, so its address
  range survives rebuilding it.
- A health check for every service, and autoheal, which restarts any service whose health check fails and can
  post each restart to a webhook (`WEBHOOK_URL` in the optional, gitignored `autoheal.env`). It reaches Docker only
  through `socket-proxy`, which allows listing, inspecting, restarting and stopping containers and nothing else,
  on an internal network with no published port. Labelled policy exceptions: `docker-socket` for Portainer and
  socket-proxy, `latest` for autoheal.
- The smoke test replaces `*_VOLUME` and `*_NETWORK` settings with throwaway ones, and checks that autoheal
  restarts a container that turns unhealthy.
- Project policies (`SECURITY.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`) and
  docs: quick start, installing, upgrading, rebuilding, architecture, interfaces, security requirements,
  assurance case, dependencies, roadmap and verifying releases.
- `scripts/check_compose.py`: the stack's policy check (every image pinned as `name:tag@sha256:<digest>`, no
  `latest`, no build, nothing privileged, no added capabilities, host network or PID namespace, no Docker
  socket mount, a health check on every service, unless a service's `org.honeybeartech.ares.allow.<rule>`
  label gives the reason), and the CycloneDX SBOM of the images for releases; tests with a 90 % branch-coverage
  floor.
- `scripts/backup.sh` and `scripts/restore.sh`: back up every service's read-write data mounts and the
  settings files with a manifest and checksums (readable only by the user who ran it), and restore them after
  verifying the checksums and asking first. `scripts/smoke-test.sh` starts the stack with throwaway settings,
  waits until every service is healthy and runs a backup and restore round trip.
- CI on every change: ruff, yamllint, shellcheck, actionlint, gitleaks over the whole history, the checker's
  tests, the policy check and the smoke test on an arm64 runner. CodeQL,
  OpenSSF Scorecard, dependency review, a DCO check and a weekly image scan (Trivy) also run.
- Dependabot for the images, the Python tools and the Actions; patch and minor updates merge automatically
  once every required check passes, major updates wait for the maintainer.
- A release workflow that publishes a source archive, the SBOM, `SHA256SUMS` signed keylessly with cosign,
  and SLSA build provenance ([docs/verifying-releases.md](docs/verifying-releases.md)).

### Security

- Triage of the first image scan (2,525 HIGH and CRITICAL alerts with a fix upstream): Uptime Kuma moves to the
  slim image, without Chromium and the embedded MariaDB (1,890 → 146 alerts); Nginx Proxy Manager 2.16.0 (503 → 92);
  PeaNUT 6.0.0 (87 → 26, three critical issues in its web framework fixed); Portainer 2.39.8 (60 → 8). What's left,
  and why: [docs/dependencies.md](docs/dependencies.md#current-findings).

[Unreleased]: https://github.com/HoneyBearTech/homelab-ares/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/HoneyBearTech/homelab-ares/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/HoneyBearTech/homelab-ares/releases/tag/v0.3.0
[0.2.5]: https://github.com/HoneyBearTech/homelab-ares/releases/tag/v0.2.5
[0.2.4]: https://github.com/HoneyBearTech/homelab-ares/releases/tag/v0.2.4
[0.2.3]: https://github.com/HoneyBearTech/homelab-ares/releases/tag/v0.2.3
[0.2.2]: https://github.com/HoneyBearTech/homelab-ares/releases/tag/v0.2.2
[0.2.1]: https://github.com/HoneyBearTech/homelab-ares/releases/tag/v0.2.1
[0.2.0]: https://github.com/HoneyBearTech/homelab-ares/releases/tag/v0.2.0
[0.1.0]: https://github.com/HoneyBearTech/homelab-ares/releases/tag/v0.1.0
