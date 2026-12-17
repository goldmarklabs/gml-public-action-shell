# GoldMarkLabs AI & PQC Readiness Audit (GitHub Action)

[![CrispParse AI & PQC Posture](https://radar.goldmarklabs.com/v1/badge.svg?target=https://crispparse.com&label=CrispParse&v=2)](https://radar.goldmarklabs.com/verify?target=https://crispparse.com)

Run an outside-in AI discovery, MCP execution-gating, and TLS/PQC readiness check against any public HTTPS origin and publish results to GitHub's Security tab as SARIF v2.1.0.

## Workflow Usage

```yaml
name: AI & PQC Readiness Audit
on:
  push:
    branches: [main]
  schedule:
    - cron: "0 6 * * 1"
permissions:
  contents: read
  security-events: write
jobs:
  gml-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: goldmarklabs/gml-public-action-shell@v0.1.0
        with:
          target_url: [https://example.com](https://example.com)
          check_mcp: "true"
          fail_under: "70"
          sarif_file: gml-audit.sarif
      - if: always()
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: gml-audit.sarif
```

*Calls the public `POST https://radar.goldmarklabs.com/v1/audit/sarif` endpoint — scoring logic stays hosted on GoldMarkLabs infrastructure. Pin third-party Action tags to commit SHAs for strict supply-chain hygiene before publishing.*
