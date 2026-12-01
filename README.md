# NITW / nitminer.com Security Assessment Archive

> **CONFIDENTIALITY NOTICE:** This repository is a strictly private, authorized security assessment archive for **NIT Warangal (NITW)** / **nitminer.com** (`TrustInn` / `NITMINER`). All findings, evidence, and data dumps contained herein are confidential and must not be shared or distributed outside authorized remediation teams.

## Documented Findings

| ID | Finding | Affected Target / Component | Severity | Report |
| --- | --- | --- | --- | --- |
| 01 | Exposed Production Environment Secrets | `www.nitminer.com` (`env.production`) | Critical | [01-exposed-production-environment-secrets.md](findings/01-exposed-production-environment-secrets.md) |
| 02 | Unauthorized Database Access & Admin Account Provisioning | `www.nitminer.com` (MongoDB / Admin Panel / TrustInn) | Critical | [02-unauthorized-database-and-admin-account-provisioning.md](findings/02-unauthorized-database-and-admin-account-provisioning.md) |
| 03 | Exposed User PII & Credential Hashes | `www.nitminer.com` (`trustinn` `users` collection) | High | [03-exposed-user-pii-and-credential-hashes.md](findings/03-exposed-user-pii-and-credential-hashes.md) |

## Directory Structure

```text
.
├── .gitignore
├── README.md
├── evidence/
│   ├── data/
│   │   └── exposed-users-dump.rtf
│   └── screenshots/
│       ├── exposed-env-production-config.jpg
│       ├── nitminer-admin-panel-access.jpeg
│       ├── poc-admin-user-creation-terminal.jpg
│       └── trustinn-premium-ui-access.jpeg
└── findings/
    ├── 01-exposed-production-environment-secrets.md
    ├── 02-unauthorized-database-and-admin-account-provisioning.md
    └── 03-exposed-user-pii-and-credential-hashes.md
```

> **Note:** The raw `env.production` file is intentionally excluded from version control via `.gitignore` so live production credentials are not committed to Git history.
