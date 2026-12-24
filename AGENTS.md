# AGENTS.md

This repository describes the homelab host: the tailnet policy and the host
notes. Read `README.md` first.

## Rules

- `infrastructure/networking/policy.hujson` is an old copy. The live tailnet
  policy is edited in the Tailscale admin console: never apply the file, and
  never restore a workflow that does, without the owner's explicit approval.
- No application deployment lives here: an application deploys from its own
  repository.
- This repository is public. Never commit secrets or personal data.
- Work on a short branch and open a pull request into `main`. Do not add
  Claude attribution to commits or pull requests.
