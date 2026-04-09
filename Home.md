# AWSault

**Post-compromise AWS enumeration and analysis tool for penetration testers.**

You have valid AWS credentials. AWSault tells you what those credentials can access, what is misconfigured, and where the secrets are.

---

**Author:** [baeziy](https://github.com/baeziy) | **Contact:** mustfakmalik@gmail.com | **License:** GPL-3.0

---

## What it does

AWSault automates the tedious post-compromise enumeration workflow. Given a set of AWS credentials, it:

1. **Surface scans** 120+ AWS services with 500+ read-only API calls to map what you can access
2. **Deep enumerates** discovered resources — pulls IAM policies, S3 configs, Lambda env vars, EC2 user data, and more
3. **Audits security** with 16 detection rules covering OWASP-style cloud misconfigurations
4. **Extracts loot** from 7 secret sources (Secrets Manager, SSM, Lambda, EC2, ECS, CodeBuild, CloudFormation)
5. **Maps your identity** — enumerates every policy on your principal, discovers assumable roles, and detects 14 known IAM privilege escalation paths
6. **Suggests next steps** — generates 240+ context-aware AWS CLI commands across all services based on what access you have

## Quick example

```bash
# surface scan with default credentials
awsault

# full assault with HTML report
awsault --godeep --all-regions --output report.html

# check what IAM permissions you have from last scan
awsault --show iam

# drill into the actual data
awsault --show iam --detail list_users
```

## Wiki contents

| Page | Description |
|------|-------------|
| [Installation](Installation) | All install methods + PATH setup for every platform |
| [Quick Start](Quick-Start) | Get scanning in 60 seconds |
| [Credentials](Credentials) | How AWSault finds and validates AWS credentials |
| [Surface Scan](Surface-Scan) | Phase 1 — bulk permission checking across all services |
| [Deep Enumeration](Deep-Enumeration) | Phase 2 — resource chaining and config pulling |
| [Security Audit](Security-Audit) | Phase 3 — 16 detection rules and what they catch |
| [Loot Extraction](Loot-Extraction) | Phase 4 — secret and credential harvesting |
| [Identity Recon](Identity-Recon) | Phase 5 — full identity permission mapping |
| [Privilege Escalation](Privilege-Escalation) | 14 IAM privesc techniques detected |
| [Browsing Results](Browsing-Results) | Using `--show` and `--detail` to explore scan data |
| [Suggested Next Steps](Suggested-Next-Steps) | Context-aware CLI commands for every accessible service |
| [Output Formats](Output-Formats) | JSON, CSV, and HTML report details |
| [Service Registry](Service-Registry) | All 120+ supported AWS services |
| [CLI Reference](CLI-Reference) | Every flag and option |
| [Architecture](Architecture) | Codebase structure and data flow |
| [Extending AWSault](Extending-AWSault) | Adding services, chains, rules, loot sources, and suggestions |

## Platform support

Works on **Linux**, **macOS**, and **Windows**. Requires Python 3.8+ and valid AWS credentials.
