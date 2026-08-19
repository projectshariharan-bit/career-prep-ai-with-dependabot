# Dependabot monitoring and email notifications

This project now includes:

- `.github/dependabot.yml`
  - Checks npm dependencies under `frontend-next/` daily.
  - Checks pip dependencies under `backend/` daily.
  - Dependabot creates pull requests for available updates.
  - No automatic merge is configured.

- `.github/workflows/dependabot-notify.yml`
  - Sends an email when a Dependabot pull request is opened, reopened, or updated.
  - The workflow does not merge or modify dependencies.

## GitHub repository secrets

Add these repository secrets under:

Settings → Secrets and variables → Actions → New repository secret

Required:

- `SMTP_HOST` — SMTP server hostname
- `SMTP_PORT` — SMTP port, usually `465` for SMTPS
- `SMTP_USERNAME` — SMTP username
- `SMTP_PASSWORD` — SMTP password/app password
- `SMTP_FROM` — sender email address
- `NOTIFICATION_EMAIL` — email address that should receive Dependabot notifications

## Important

Dependabot itself creates the pull request. The notification workflow only sends an email about that PR.

The dependency is not changed in the default branch unless the Dependabot PR is manually merged.

If you do not want an update, simply close the Dependabot PR.

No dependency is automatically installed, merged, or deployed by this configuration.
