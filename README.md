# Abed Jradeh

Network and full-stack engineer. I run ISP network operations on MikroTik RouterOS at Energy Bridge (Lebanon), lead the network operations desk at Pro Vision, and build the software I want around the network: monitoring, IP management and infrastructure as code. My goal for every system is that I can deploy, monitor, roll back and restore it without a human babysitting it.

## Featured work

Each badge below is the live CI status of that repo. Where a badge is not green, that claim is not proven yet.

| Project | CI | What it is built to prove |
| --- | --- | --- |
| [ipam-asset-tracker](https://github.com/AbedJradeh/ipam-asset-tracker) | ![ci](https://github.com/AbedJradeh/ipam-asset-tracker/actions/workflows/ci-cd.yml/badge.svg) | Full-stack product, end to end. React 19 + TypeScript, Express 5, PostgreSQL 17, nginx with TLS. The pipeline runs tests, browser E2E, multi-arch image builds and a deploy rehearsal with health-gated auto-rollback. Prometheus alert rules with promtool tests and a provisioned Grafana dashboard. |
| [linux-server-hardening](https://github.com/AbedJradeh/linux-server-hardening) | ![ci](https://github.com/AbedJradeh/linux-server-hardening/actions/workflows/ci.yml/badge.svg) | Infrastructure as code. Terraform provisions the server and Ansible hardens it. CI is built to fail unless a second run changes nothing, password SSH is refused, an encrypted off-site PostgreSQL backup restores byte-identical, and a 27-point compliance check passes. |
| [network-observability-stack](https://github.com/AbedJradeh/network-observability-stack) | ![ci](https://github.com/AbedJradeh/network-observability-stack/actions/workflows/ci.yml/badge.svg) | Network monitoring and SRE: synthetic probing, host telemetry, SLO reporting and Telegram alerting in one docker compose up. VictoriaMetrics, vmagent, blackbox, Telegraf, vmalert, Alertmanager, Grafana, all provisioned from files, with alert-rule tests and an end-to-end smoke test. Lab-scale, single site. |

Some of my products are commercial and closed-source (Rust/Tauri desktop and Android apps, network diagnostics). Demos are available on request.

Live: [NetTruth](https://nettruth.nettruth.workers.dev/), a browser-based internet speed test that separates the home network, the provider line, the link abroad and access to services.

## Day job: ISP network operations

- Daily MikroTik RouterOS work: PPPoE, VLANs, firewall filter/NAT/mangle rules, WireGuard, SNMP, RADIUS, client router provisioning for DSL and fiber customers.
- Tower sectors and wireless links (RB912-series boards, SXT): channel and frequency planning, link alignment, signal and interference diagnostics, on-site fault repair.
- Fiber and core equipment: OLT, ONU and PON gear, fiber splicing, Cisco switch configuration backups, Fortinet firewall configuration and backup.
- Monitoring: The Dude and Telegram alert bots on the live network; an in-house Grafana, Telegraf and VictoriaMetrics platform for client latency.
- Support 1,000+ active ISP subscribers across Energy Bridge and Pro Vision. Team lead of a team of 5 on the Pro Vision evening network operations desk; I also guide a junior frontend developer.

Customer and network details from my employers are never published in these repositories. The public projects use synthetic data only.

## How I work

- Automate the proof. A deploy that cannot roll itself back is not finished.
- Observability from day one. Metrics, alerts and dashboards ship with the feature, not after the incident.
- Upgrades keep old data. Migrations are backed up first and can be reversed.
- Security at the boundaries. Validate input, keep secrets out of git, grant least privilege, run containers as non-root.

## Stack

- Network: MikroTik RouterOS, PPPoE, VLAN, WireGuard, SNMP, RADIUS, IPAM, The Dude, Cisco, Fortinet, OLT/ONU/PON
- Frontend: React, TypeScript, Vite
- Backend: Node.js, Express, REST, OIDC, PHP
- Data: PostgreSQL, MySQL, migrations, backup and restore
- Infra: Docker, nginx, Terraform, Ansible, Linux hardening, GitHub Actions
- Observability: Prometheus, VictoriaMetrics, Grafana, Alertmanager, Telegraf
- Also: Rust, Tauri

Open to remote Network, Infrastructure and Full-Stack roles. LinkedIn: [linkedin.com/in/abed-jradeh](https://www.linkedin.com/in/abed-jradeh)

Code in these repositories is published for portfolio review only. All rights reserved.
