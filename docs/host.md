# The host

One machine, reachable only through the tailnet.

## Disks

| Mount | Size | Holds |
| --- | --- | --- |
| `/` | 234 GB | System |
| `/srv` | 938 GB | Projects, Docker (`/srv/docker`) and containerd (`/srv/containerd`), see [host-docker-storage](runbooks/host-docker-storage.md) |
| `/backups` | 916 GB | Local backups (restic). A separate disk, not off-site |

## Kernel pin

`GRUB_DEFAULT` pins `7.0.0-38-generic` since 2026-11-06. On `7.0.0-42`, the
AppArmor profile of the k3s containerd (`cri-containerd.apparmor.d`) denied
signals inside a container and PostgreSQL never finished starting. That profile
belonged to k3s, which is gone; Docker containers use `docker-default`. Before
dropping the pin, boot a newer kernel once and check that the Docker
PostgreSQL containers start and that journald shows no AppArmor denial for
`comm="postgres"`.

## Nightly reboot

`nightly-reboot.timer` (system unit, root) reboots the host at 05:00. Its script
lives in the agent platform repository (`host/nightly-reboot.sh`): it waits for
running agent work, stops the Hermes gateway, then reboots. Services come back
by their restart policy (`unless-stopped` for the Docker stacks, user timers for
the rest).

## Leftovers of the k3s cluster

`/srv/kubernetes` (root, group `k3s-admin`) is the empty data directory of the
removed k3s. It can be deleted together with the `k3s-admin` group.
