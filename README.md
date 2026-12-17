# Matthew Gray (`cutterofstones`)

IT / platform ops portfolio — monitoring signals, triage, IaC labs, and incident process. Built to show the habits used on the job: **read a signal → decide → exit clearly**, with tests and CI.

## Ops repos

| Repo | What it demonstrates |
|------|----------------------|
| [ops-powershell-toolkit](https://github.com/cutterofstones/ops-powershell-toolkit) | PowerShell log triage + backup health check (exit 0/1) |
| [python-log-triage](https://github.com/cutterofstones/python-log-triage) | Python CLI log triage with unit tests + `--fail-on-error` |
| [terraform-aws-lab](https://github.com/cutterofstones/terraform-aws-lab) | Terraform module: private versioned S3 (validate in CI) |
| [incident-runbooks](https://github.com/cutterofstones/incident-runbooks) | IR / backup-failure runbook templates + sanity check |
| [http-health-checker](https://github.com/cutterofstones/http-health-checker) | Synthetic URL checks: status + latency, exit 0/1 |
| [cert-expiry-checker](https://github.com/cutterofstones/cert-expiry-checker) | TLS cert expiry for hosts/PEMs vs day threshold, exit 0/1 |
| [ops-compose-lab](https://github.com/cutterofstones/ops-compose-lab) | Compose mini-stack: /health service + synthetic check + CI |

Each repo has a README with **when you’d use this**, how to run it, and **GitHub Actions CI** on every push to `main`.

## Focus

Remote-friendly ops / SRE-shaped work: monitoring, backups, log triage, infra-as-code, and calm incident process — not frontline helpdesk.

## Note

Lab/portfolio demos only — sanitised samples, not production tooling from any employer.
