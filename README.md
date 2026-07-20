# .github

Shared GitHub Actions workflows for orangewk repositories.

## Workflows

- **gitleaks.yml** — reusable secret-scanning workflow. Runs the gitleaks CLI
  directly (pinned + checksum-verified) instead of `gitleaks/gitleaks-action`,
  whose owner-type API lookup can fail closed during GitHub outages and abort
  the scan with a spurious license error (observed 2026-07-20). Callers:

  ```yaml
  jobs:
    scan:
      uses: orangewk/.github/.github/workflows/gitleaks.yml@main
  ```

  Repo-root `.gitleaks.toml` / `.gitleaksignore` in the calling repository are
  honored automatically. Version bumps happen here once, for all repos.
