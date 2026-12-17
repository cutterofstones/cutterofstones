# Matthew Gray (`cutterofstones`)

IT / platform ops portfolio — monitoring signals, triage, remediation, IaC labs, and incident process. Built to show habits used on the job: **read a signal → decide → act → verify**, with tests and CI.

## Observe / run

| Repo | What it demonstrates |
|------|----------------------|
| [ops-compose-lab](https://github.com/cutterofstones/ops-compose-lab) | Compose + observability: /health, /metrics, alert rules, CI |
| [http-health-checker](https://github.com/cutterofstones/http-health-checker) | Synthetic URL checks: status + latency, exit 0/1 |
| [cert-expiry-checker](https://github.com/cutterofstones/cert-expiry-checker) | TLS cert expiry for hosts/PEMs vs day threshold, exit 0/1 |
| [python-log-triage](https://github.com/cutterofstones/python-log-triage) | Python CLI log triage with unit tests + `--fail-on-error` |
| [ops-powershell-toolkit](https://github.com/cutterofstones/ops-powershell-toolkit) | PowerShell log triage + backup health check (exit 0/1) |

## Fix / data

| Repo | What it demonstrates |
|------|----------------------|
| [sql-remediation-lab](https://github.com/cutterofstones/sql-remediation-lab) | SQL firefighting: detect → dry-run → apply → verify (SQLite lab) |


## Identity / access

| Repo | What it demonstrates |
|------|----------------------|
| [identity-audit-lab](https://github.com/cutterofstones/identity-audit-lab) | AD/M365-style control checks on sanitised exports (MFA, privilege, stale/licensed) |

## Infra / process

| Repo | What it demonstrates |
|------|----------------------|
| [terraform-aws-lab](https://github.com/cutterofstones/terraform-aws-lab) | Terraform module: private versioned S3 (validate in CI) |
| [incident-runbooks](https://github.com/cutterofstones/incident-runbooks) | IR / backup-failure runbook templates + sanity check |

Each repo has a README with **when you’d use this**, how to run it, and **GitHub Actions CI** on push to `main`.

## Focus

Remote-friendly ops / SRE-shaped work: monitoring, backups, log triage, data remediation, infra-as-code, and calm incident process — not frontline helpdesk.

## Note

Lab/portfolio demos only — sanitised samples, not production tooling from any employer.
