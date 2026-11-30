# AGENTS.md

This repository describes the homelab host: the tailnet policy and the host
notes. Read `README.md` first.

## Rules

- `infrastructure/networking/policy.hujson` replaces the live tailnet policy
  on every push to `main` that touches it. Read
  `infrastructure/networking/README.md` before changing it, and never merge a
  change to it without the owner's explicit approval.
- No application deployment lives here: an application deploys from its own
  repository.
- This repository is public. Never commit secrets or personal data.
- Work on a short branch and open a pull request into `main`. Do not add
  Claude attribution to commits or pull requests.
