## Abed Jradeh

**Full-stack engineer (React · Node.js · PostgreSQL) and network engineer (MikroTik).**
I build systems that I can deploy, monitor, roll back and restore without a human babysitting them.
The pipeline proves every claim in these repos: if a CI job doesn't check it, it isn't in the README.

### Featured work

| Project | What it proves |
|---|---|
| [**ipam-asset-tracker**](https://github.com/AbedJradeh/ipam-asset-tracker) | Full-stack product, end to end. React 19 + TypeScript, Express 5, PostgreSQL 17, nginx with TLS. The GitHub Actions pipeline runs tests, E2E, multi-arch (amd64/arm64) image builds and a deploy rehearsal. **Health-gated auto-rollback**, also proven for releases that crash on boot. Prometheus alert rules with promtool tests and a provisioned Grafana dashboard. |
| [**linux-server-hardening**](https://github.com/AbedJradeh/linux-server-hardening) | Infrastructure as code. Terraform provisions the server and Ansible hardens it. CI applies the playbook to a fresh VM and fails unless a second run changes nothing, password SSH is refused, an encrypted off-site PostgreSQL backup restores byte-identical, and a 27-point compliance check passes. |
| [**network-observability-stack**](https://github.com/AbedJradeh/network-observability-stack) | Network monitoring and SRE: synthetic probing, host telemetry, SLO/availability reporting and Telegram alerting in one `docker compose up`. VictoriaMetrics, vmagent, blackbox, Telegraf, vmalert, Alertmanager, Grafana. Everything is provisioned from files, with alert-rule tests and an end-to-end smoke test. |

Some of my products are commercial and closed-source (Rust/Tauri desktop + Android apps, network diagnostics). Demos are available on request.

### How I work

- **Automate the proof.** A deploy that can't roll itself back isn't finished.
- **Observability from day one.** Metrics, alerts and dashboards ship with the feature, not after the incident.
- **Upgrades keep old data.** Migrations are backed up first and can be reversed.
- **Security at the boundaries.** Validate input, keep secrets out of git, grant least privilege, and run containers as non-root.

### Stack

**Frontend:** React, TypeScript, Vite · **Backend:** Node.js, Express, REST, OIDC · **Data:** PostgreSQL, migrations, backup/restore
**Infra:** Docker, nginx, Terraform, Ansible, Linux hardening, GitHub Actions · **Observability:** Prometheus, VictoriaMetrics, Grafana, Alertmanager
**Network:** MikroTik RouterOS, IPAM, routing, synthetic monitoring · **Also:** Rust, Tauri

<sub>Code in these repositories is published for portfolio review only. All rights reserved.</sub>
