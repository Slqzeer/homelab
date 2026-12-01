# homelab

What describes the homelab host itself: one Linux machine on a Tailscale
tailnet. The k3s cluster and its GitOps configuration (Argo CD, Vault,
Keycloak, ARC runners, tle-dev) were removed on 2026-11-30; they stay in this
repository's git history.

| Path | Contents |
| --- | --- |
| `infrastructure/networking/` | Tailnet policy (`policy.hujson`), applied to the live tailnet by `.github/workflows/tailscale-acl.yaml` |
| `infrastructure/postgresql-dev/` | Independent PostgreSQL instance for development, published privately through Tailscale Serve |
| `docs/host.md` | The host: disks, kernel pin, nightly reboot |
| `docs/runbooks/host-docker-storage.md` | Why Docker and containerd store their data on `/srv`, and how to move them |

Applications own their deployment. The Last Exam deploys from its own
repository with Docker Compose and a pull-based timer (its `docs/deployment.md`).
