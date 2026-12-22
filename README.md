# zaiov.AI Security Scan — GitHub Action

Run unified AppSec scanning (**Opengrep SAST**, **Trivy CVE/IaC**, **Gitleaks Secrets**, and **Transitive SCA**) directly inside your GitHub Actions runner, enforce severity policy gates, and upload **SARIF 2.1.0** findings natively into GitHub's **Security → Code Scanning** tab.

- **Zero source code leaves your GitHub runner** in `local` mode.
- **Free 5-repo Fix Studio sync** available at [https://zaiov.ai](https://zaiov.ai).
- **Instant Public Repo Grader & README Badge:** [https://zaiov.ai/grade](https://zaiov.ai/grade).

---

## Quick Start (Zero Account Required)

Create `.github/workflows/zaiov-security.yml`:

```yaml
name: zaiov.AI Security Scan

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  security-events: write

jobs:
  appsec:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Run zaiov.AI AppSec Gate
        uses: zaiov-ai/action@v1
        with:
          mode: local
          scanners: semgrep,trivy,gitleaks,sca
          fail-on: HIGH
          upload-sarif: 'true'
```

---

## Sync Findings to zaiov.AI Fix Studio (Free for 5 Repos)

Keep source code inside your GitHub runner while uploading normalized findings & CycloneDX SBOM to [zaiov.AI](https://zaiov.ai/signup) for Fix Studio remediation, Ed25519 attestations, and live README SVG badges:

```yaml
- name: Run zaiov.AI AppSec Gate + Sync Fix Studio
  uses: zaiov-ai/action@v1
  with:
    mode: local
    upload-results: 'true'
    api-url: https://zaiov.ai
    api-key: ${{ secrets.ZAIOV_API_KEY }}
    fail-on: HIGH
```

---

## Inputs

| Input            | Default                      | Description                                                         |
| :--------------- | :--------------------------- | :------------------------------------------------------------------ |
| `mode`           | `local`                      | `local` (scan inside runner) or `remote` (hosted cloud worker)      |
| `target`         | `.`                          | Directory path (`local`) or repository URL (`remote`)               |
| `scanners`       | `semgrep,trivy,gitleaks,sca` | Comma-separated scanner engines                                     |
| `fail-on`        | `HIGH`                       | Policy gate failure threshold (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`) |
| `sarif-output`   | `zaiov-results.sarif`        | Output path for SARIF 2.1.0 report                                  |
| `upload-sarif`   | `true`                       | Upload SARIF directly to GitHub Code Scanning                       |
| `upload-results` | `false`                      | Upload normalized local results to zaiov.AI Fix Studio              |
| `api-url`        | `https://zaiov.ai`           | Control plane URL (or your self-hosted air-gap URL)                 |
| `api-key`        | `""`                         | Least-privilege CI API key (`ZAIOV_API_KEY` secret)                 |
| `cli-version`    | `0.2.0`                      | `@zaiov/cli` npm version executed via `npx`                         |

## License

MIT — © 2026 zaiov LLC
