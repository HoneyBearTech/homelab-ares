# Roadmap

Where homelab-ares is going over roughly the next twelve months (from October 2026). Plans change; this
file changes with them, in the same pull request.

## Now: the stack in git

- Done: the checks, backup and restore scripts, smoke test, release signing and documentation around the stack.
- Done: `compose.yaml` with Nginx Proxy Manager, Uptime Kuma, PeaNUT and Portainer, every image pinned by tag and
  digest for `linux/arm64`, a health check for each service, autoheal behind a filtering socket proxy, and the
  smoke test proving health, backup and restore, and autoheal's restarts on arm64 in CI.
- Done: first release (0.1.0) before Ares switches over, so the server is first deployed from a signed, verified
  version.
- Done: Ares runs the stack from a checkout of this repository, adopting the existing data, ports and networks
  so nothing that reaches the server noticed.
- Done: Ares follows `main` with a pull agent, so a merge deploys within minutes
  ([upgrading.md](upgrading.md#following-main)); backups and restores share the agent's lock so they never run
  during a deploy.

## Next: safe upgrades and rebuilds

- Done: the documented rebuild ([rebuilding.md](rebuilding.md)) rehearsed on a scratch machine from a real
  backup.
- Done: scheduled backups copied off the host (`scripts/scheduled-backup.sh`, a systemd timer), reported to Uptime
  Kuma.

## Service hardening and optional installs

- Done: Uptime Kuma and PeaNUT run as uid 1000, autoheal as uid 65534, and Nginx Proxy Manager's nginx and
  backend as uid 1000 behind its root init. Docker socket consumers retain their required socket access
  ([security.md](security.md#hardening)); existing Uptime Kuma data needs the documented ownership migration
  ([upgrading.md](upgrading.md#non-root-services)).
- Done: optional services as opt-in Compose profiles, so a smaller installation can leave them out without
  changing existing full-stack deployments ([interfaces.md](interfaces.md#optional-services)).

## Security and project health

Infrastructure verified on 14 November 2026. Keeping checks green, maintaining badges and signing future
releases are continuing obligations, rather than features that can be completed once.

- Keep CI, CodeQL, Scorecard, dependency review and the DCO check green on every change.
- Done: branch protection on `main` with required checks; private vulnerability reporting; secret scanning with
  push protection.
- Keep the OpenSSF Best Practices **Passing** and **Silver** badges (both reached) and **OSPS Baseline** Levels 1
  and 2 (met).
- Keep signing releases with checksums, SBOM and SLSA provenance (every release since 0.1.0).
- The smoke test's check that a service has no `/run/secrets` mount passes when `docker inspect` itself fails
  (an empty container id, for example), so it can pick a service with secrets for the settings-folder test. Found by the
  security review of `shellcheck-grep-pipes`; it predates that change. Make the check fail when `docker inspect` fails.
- Remove `ubuntu-26.04-arm` from `.github/actionlint.yaml` once a newer actionlint knows that runner name
  (added 20 November 2026, while actionlint 1.7.12 was the newest release).

## What homelab-ares will not do

- **Build or patch images.** It runs upstream images unchanged; bugs in the services go to their projects.
- **Configure the services' internals** (proxy hosts, certificates, monitors, Portainer environments). Those are
  configured in each service and live in its data, which the backups cover.
- **Store secrets.** No logins, tokens or private keys in the repository, encrypted or not.
- **Auto-update from registries.** Every version change is a commit in `main` that passed CI; the server applies
  only those.
- **Run the monitoring stack** (Grafana, Prometheus, Loki). It has its own project, even where it shares the host.
- **Be a general-purpose homelab distribution.** It describes one server; others are welcome to fork or borrow
  from it, but options that only another setup needs are out of scope.
