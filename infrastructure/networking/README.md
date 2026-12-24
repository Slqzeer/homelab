# Tailnet networking

## Where the policy lives

**The Tailscale admin console is authoritative**: edit the policy at
<https://login.tailscale.com/admin/acls>. It names people, and this repository
is public, so the live policy is not copied here.

`policy.hujson` is an old copy, kept for reference. Never paste it into the
console: it would replace the live policy wholesale.

`.github/workflows/tailscale-acl.yaml` only checks that the file parses and
passes its ACL tests on pull requests. Nothing in this repository applies it.

## Secrets of the workflow

The workflow uses an OAuth client held as `TS_OAUTH_CLIENT_ID` and
`TS_OAUTH_SECRET`, Environment secrets on the `homelab` GitHub Actions
environment (<https://github.com/Slqzeer/homelab/settings/environments>). A job
reads them only if it declares `environment: homelab`.

## What the old copy grants

- Members' devices and the `tle` host (`tag:hermes-host`) reach each other.
- Members reach the Hermes dashboard, published as the Tailscale Service
  `svc:hermes` on `tcp:443`, auto-approved for `tag:hermes-host`.
- Tailscale SSH in check mode to one's own devices and to the `tle` host.

`tle` is the host's MagicDNS name. `tag:hermes-host` is its existing policy
tag, and `svc:hermes` names the Hermes service; neither is the host name.

The k3s-era tags (`tag:k8s`, `tag:k8s-operator`, `tag:tle-ci`) are gone.
