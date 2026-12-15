# Security requirements

What homelab-ares is meant to guarantee, what it leaves to the operator and the services, and where secrets
live. The reasoning behind these requirements is in the [assurance case](assurance-case.md).

## What homelab-ares protects

1. **Only reviewed versions run.** Every image is pinned as `name:tag@sha256:<digest>`. A registry tag
   that is moved or hijacked doesn't change what `docker compose pull` fetches; a new version arrives only
   as a pull request that changes the digest.
2. **No container gets more of the host than it needs.** Every service drops every Linux capability, adds back
   only the ones its image needs (never more than Docker's default set) and can't gain privileges from setuid
   binaries or file capabilities. No service runs privileged, shares the host's network or PID namespace, or
   mounts the Docker socket (which is root on the host), unless the exception is written into the service as a
   reasoned label and reviewed. Where an image allows it, its root filesystem is read-only
   ([Hardening](#hardening)).
3. **No secrets in the repository.** The services keep their logins, API tokens, TLS private keys and the NUT
   login in their own data, outside the repository. `.env` holds settings only. Secret scanning with push
   protection and a gitleaks scan of the whole history in CI back this up.
4. **No host details in the repository.** It is public: no hostnames, IP addresses, domains or host paths are
   committed. Examples use placeholders.
5. **Releases are verifiable.** Release files are listed in a `SHA256SUMS` signed keylessly by the release
   workflow, with SLSA provenance and an SBOM of the pinned images ([verifying-releases.md](verifying-releases.md)).
6. **Backups don't leak.** `scripts/backup.sh` writes archives readable only by the user who ran it (the scheduled
   copy off the host keeps those modes). With `BACKUP_AGE_RECIPIENT` set, that copy is encrypted to an age key whose
   private half isn't on this host, so the backup server holds nothing it can read. `scripts/restore.sh` writes only the mounts the backup's checksummed `MANIFEST` lists and the service still
   has, never the Docker socket.

## Policy

`scripts/check_compose.py` enforces requirements 1 and 2 on the resolved Compose file in CI and before
every release. A service may break a rule only with the label `org.honeybeartech.ares.allow.<rule>` and a
non-empty reason:

| Rule | Fails when a service |
| --- | --- |
| `image` | has no `image` |
| `digest` | uses an image without both a tag and a `sha256` digest |
| `latest` | uses the `latest` tag |
| `build` | builds an image instead of pulling a pinned one |
| `privileged` | sets `privileged: true` |
| `no-new-privileges` | doesn't set `security_opt: [no-new-privileges:true]` |
| `cap-drop` | doesn't drop every capability (`cap_drop: [ALL]`) |
| `cap-add` | adds a capability outside Docker's default set (adding back one of those only narrows the default) |
| `host-network` / `host-pid` | uses the host's network or PID namespace |
| `docker-socket` | mounts the Docker socket |
| `devices` | maps a host device into the container (a GPU reservation under `deploy.resources` is allowed) |
| `healthcheck` | has no health check, or disables it (one defined only in the image isn't visible to the check) |

## Hardening

What each service runs with, beyond the policy. Every service has `cap_drop: [ALL]` and
`no-new-privileges:true`; the smoke test proves each one still starts healthy and survives a backup and restore
with these settings, and that Uptime Kuma can still ping. Every service's container log is capped at 3 files of
10 MB, so logs can't fill the disk and take the proxy down.

| Service | Capabilities added back | Read-only root filesystem | Why |
| --- | --- | --- | --- |
| npm | `CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETUID`, `SETGID`, `KILL`, `NET_BIND_SERVICE` | no | Its init runs as root, creates uid/gid 1000:1000, takes ownership of its data and runs nginx on ports 80 and 443 and its backend as that user; nginx, certbot and the init write all over the image |
| uptime-kuma | `NET_RAW` | yes (`/tmp` in memory) | Runs as uid/gid 1000:1000; the image's `ping` carries the `NET_RAW` file capability, which Linux refuses to run without |
| peanut | none | yes (`/tmp` in memory) | Runs as uid 1000 and writes only its settings directory |
| portainer | none | yes (`/tmp` in memory) | Writes only its data directory and temporary files; it reaches Docker through the socket, which belongs to root |
| autoheal | none | yes (`/tmp` in memory) | Runs as uid/gid 65534:65534; only talks to socket-proxy |
| socket-proxy | none | yes (`/run`, `/tmp` in memory) | Only reads the socket |

Nginx Proxy Manager's init remains root because upstream requires it, while its nginx and backend processes use
[upstream's PUID/PGID support](https://nginxproxymanager.com/advanced-config/#running-processes-as-a-user-group)
to run as uid/gid 1000:1000. Uptime Kuma uses the same user as its
[upstream rootless image stage](https://github.com/louislam/uptime-kuma/blob/2.5.11/docker/dockerfile), with the
existing pinned slim image. PeaNUT already runs as uid 1000; autoheal needs no local privileges because it uses TCP.
The smoke test checks these identities and Uptime Kuma's ping support.

Portainer and socket-proxy remain root to access the host Docker socket across supported Docker installations:
its group ID is host-specific. Giving a different uid access to that socket still grants the same Docker API
permissions. Neither container has Linux capabilities; the proxy's API filter remains its security boundary.
Existing installations must migrate Uptime Kuma's data ownership before deploying this change
([upgrading](upgrading.md#non-root-services)).

## What it doesn't protect

- **The services themselves.** A vulnerability in Nginx Proxy Manager, Uptime Kuma, PeaNUT or Portainer is that
  project's to fix; homelab-ares ships the fixed version once it's released ([dependencies.md](dependencies.md)).
- **Access to the admin UIs.** Each service has its own login, which the operator must set and keep on the LAN
  ([installing.md](installing.md#running-it-securely)). homelab-ares doesn't add single sign-on.
- **What the proxy exposes.** Which services are published, under which names and with which access lists is
  configured in Nginx Proxy Manager, not in this repository.
- **Portainer's reach.** Portainer's server needs the Docker socket (an allowed exception, labelled in
  `compose.yaml`), so it is root on this host, and it controls every Docker host whose agent is paired with it.
  Its login is the most valuable secret on the server.
- **autoheal's reach.** autoheal never holds the socket: `socket-proxy` does (the second allowed exception) and
  passes on only listing, inspecting, restarting and stopping containers, on an internal network with no
  published port. Whoever controls autoheal or the proxy can still stop any container on the host and read
  containers' settings, including their environment; this stack keeps no secrets in environment variables.
- **Restart loops.** autoheal restarts an unhealthy service every few minutes for as long as it stays unhealthy;
  that keeps a hung service available but can hide a real fault. Restarts are logged (and sent to the webhook if
  one is set).
- **Backups off the host from the host itself.** The scheduled backup can delete old backups on the backup
  server, so whoever controls this host can delete or overwrite them too (though not read them, when they're
  encrypted). Snapshots or a versioned copy on the backup server, outside this host's reach, are what protect them;
  a recycle bin may not see deletions made over rsync (Synology's doesn't). The backups in `BACKUP_DIR` on the host
  aren't encrypted.
- **The age private key.** With `BACKUP_AGE_RECIPIENT` set, whoever has it can read every backup copied off the
  host; whoever loses it can read none. Keeping it is the operator's job.
- **The host.** Anyone with root, `docker` group membership or write access to `.env` or the services' data
  controls the stack; those are trusted.
- **Upstream images' internals.** Some images run as root inside the container; that is the image's design and
  is accepted where the image offers nothing else.

## Where secrets live

| Secret | Where | Never in |
| --- | --- | --- |
| Admin logins of every service | each service's data | the repository, `.env`, issues, logs you paste |
| TLS certificates' private keys, ACME account key | Nginx Proxy Manager's `/etc/letsencrypt` | same |
| DNS provider API token (DNS challenge, if used) | Nginx Proxy Manager's data | same |
| Notification tokens (chat webhooks, mail) | Uptime Kuma's database | same |
| NUT server login | PeaNUT's settings | same |
| PeaNUT's own login (bcrypt hash) | PeaNUT's `auth.yaml` in `CONFIG_ROOT/peanut/config` | same |
| autoheal's webhook URL | `autoheal.env` (mode `600`, gitignored) | same |
| The backup push monitor's URL | `backup.env` (mode `600`, gitignored) | same |
| The key for the backup server | the backup user's `~/.ssh` on the host | same |
| The age private key for the backups (`BACKUP_AGE_RECIPIENT`) | off this host, with the operator's recovery secrets | this host, the backup server, anywhere public |
| Backups of the data | on the host and off it mode `600`; off the host encrypted with age when `BACKUP_AGE_RECIPIENT` is set | anywhere public |
