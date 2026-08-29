# Service Level Management Blueprint

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/metafive-ai/service-level-management)](https://github.com/metafive-ai/service-level-management/commits/main)

A practical, opinionated **reference architecture and consulting blueprint** for modern **Service Level Management (SLM)** in cloud-native and multi-cloud environments.

It covers how to define services, design and operationalize **SLAs / OLAs / Underpinning Contracts**, monitor them with state-of-the-art observability and automation, and present clear executive and operational dashboards — while remaining vendor-agnostic with respect to the major public cloud platforms.

> **How do you turn availability percentages and credit clauses into a living, automated management system that actually protects business outcomes?**

---

## Where this comes from

This isn't a synthesis of the SRE literature and vendor SLA pages — it's the operating model behind 25+ years running SLA/OLA portfolios for regulated, mission-critical platforms: sovereign Tier-3/4 datacenters serving 50+ government and financial-sector entities, cloud PaaS/CaaS transformations for public-sector agencies under BSI IT-Grundschutz, and a consumer platform sustaining 99.99% measured availability across 6M+ database operations/sec. 100+ contracts brought into one coherent SLA/OLA discipline, 17 consecutive years of compliance audits with zero critical findings, MTTR held under 15 minutes at 8M-user scale. The patterns in this blueprint are what survived contact with all of that — not what should theoretically work.

---

## ⚠️ Intellectual property & sanitization notice

This repository is deliberately sanitized. Product names, exact contractual schedules, proprietary thresholds, and client-specific configurations from major public cloud providers are withheld or replaced with generic equivalents. What is published is the **governance, process, and technical architecture** — not a copy of any provider’s legal documents. See [DISCLAIMER.md](DISCLAIMER.md).

---

## Who this is for

- **CTOs / VPs of Engineering / Platform leaders** building or maturing a multi-cloud platform practice
- **SRE, Observability & Reliability teams** who need to move from reactive tickets to error-budget and SLO-driven operations
- **Service Delivery & ITSM leaders** aligning classic SLM with cloud-native realities
- **Consultants and Fractional CTOs** who need a reusable, high-quality model for client engagements
- **Risk, Compliance & Audit** stakeholders mapping operational controls to resilience regulations (DORA, NIS2, ISO 22301, etc.)

---

## The six pillars

See the original architecture diagrams and pillar table in this repository under `docs/`.

| Pillar | Document |
|--------|----------|
| Service Definition | [docs/service-definition-model.md](docs/service-definition-model.md) |
| Service Catalog Automation | [docs/service-catalog-automation.md](docs/service-catalog-automation.md) |
| Agreement Design | [docs/sla-ola-design.md](docs/sla-ola-design.md) |
| Cloud Patterns | [docs/hyperscaler-patterns.md](docs/hyperscaler-patterns.md) |
| Automation | [docs/automation-and-observability.md](docs/automation-and-observability.md) |
| Dashboards | [docs/dashboards-and-reporting.md](docs/dashboards-and-reporting.md) |
| Lifecycle | [docs/slm-lifecycle-and-processes.md](docs/slm-lifecycle-and-processes.md) |

Architecture Decision Records: [adr/](adr/)

---

## Author

**Mohamed Ben Lakhoua** — Fractional CTO · Platform & FinOps

[metafive.ai](https://www.metafive.ai) · [github.com/metafive-ai](https://github.com/metafive-ai) · [linkedin.com/in/benlakhoua](https://linkedin.com/in/benlakhoua)

---

⭐ If this blueprint helps your organisation or your consulting practice, a star makes it easier for other platform leaders to find it.
