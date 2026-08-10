# Service Level Management Blueprint

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/mlakhoua-rgb/service-level-management-blueprint)](https://github.com/mlakhoua-rgb/service-level-management-blueprint/commits/main)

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

```mermaid
flowchart TB
    subgraph P1["1 · Service Definition"]
        S1[Service Catalog as Code]
        S2[Ownership & Criticality]
        S3[Dependencies & Blast Radius]
    end

    subgraph P2["2 · Agreement Hierarchy"]
        A1[SLA – Customer / Business]
        A2[OLA – Internal teams]
        A3[UC – Underpinning contracts]
    end

    subgraph P3["3 · Measurement Model"]
        M1[SLIs → SLOs → Error Budgets]
        M2[Provider vs Customer responsibility]
        M3[IaaS / PaaS / CaaS patterns]
    end

    subgraph P4["4 · Automation & AI"]
        T1[Continuous monitoring]
        T2[Predictive breach detection]
        T3[Automated remediation & escalation]
    end

    subgraph P5["5 · Visibility"]
        D1[Executive dashboard]
        D2[Service health & OLA views]
        D3[Error budget & trend analysis]
    end

    subgraph P6["6 · Continuous Improvement"]
        C1[Post-incident & post-period reviews]
        C2[Service rationalization]
        C3[Feedback into architecture]
    end

    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> P5
    P5 --> P6
    P6 -.feeds back into.-> P1
```

| Pillar | Document | Core idea |
|--------|----------|-----------|
| Service Definition | [docs/service-definition-model.md](docs/service-definition-model.md) | How a service is formally defined, owned, and catalogued |
| **Service Catalog Automation** | [docs/service-catalog-automation.md](docs/service-catalog-automation.md) | **How to build and keep the catalog accurate at scale (golden paths, discovery, GitOps, AI)** |
| Agreement Design | [docs/sla-ola-design.md](docs/sla-ola-design.md) | SLA vs OLA vs UC, structure, and negotiation principles |
| Cloud Patterns | [docs/hyperscaler-patterns.md](docs/hyperscaler-patterns.md) | How major public cloud platforms typically structure availability for IaaS / PaaS / CaaS (genericized) |
| Automation | [docs/automation-and-observability.md](docs/automation-and-observability.md) | State-of-the-art monitoring, AI assistance, and remediation |
| Dashboards | [docs/dashboards-and-reporting.md](docs/dashboards-and-reporting.md) | Executive and operational views that actually drive decisions |
| Lifecycle | [docs/slm-lifecycle-and-processes.md](docs/slm-lifecycle-and-processes.md) | End-to-end processes from definition to continuous improvement |

Architecture Decision Records: [adr/](adr/)

---

## Core concepts at a glance

**Service**  
A discrete capability offered to one or more consumers (internal or external), with a clear owner, defined interfaces, dependencies, and measurable quality attributes.

**SLA (Service Level Agreement)**  
The external (or business-facing) commitment: what the consumer can expect, how it is measured, and what happens when the commitment is missed (usually service credits or other remedies).

**OLA (Operational Level Agreement)**  
Internal agreements between teams (e.g., Platform vs Application teams, Network vs Compute) that underpin the ability to meet the external SLA.

**UC (Underpinning Contract)**  
Contracts with external suppliers (including the major public cloud platforms themselves) that supply the foundational capacity and services.

**SLI / SLO / Error Budget**  
- **SLI**: quantitative measure of some aspect of service (availability, latency, correctness…)
- **SLO**: the target value or range for that SLI
- **Error Budget**: the allowed amount of unreliability; the primary control for balancing reliability work vs feature velocity

---

## How major public cloud platforms typically approach the topic (genericized)

Across the leading public cloud platforms the patterns are remarkably consistent:

- **Availability commitments** are expressed as Monthly Uptime Percentages, usually in the 99.9 % – 99.99 % range for multi-zone / multi-AZ deployments of compute and managed container platforms.
- **Single-instance** or single-zone deployments frequently carry lower or no financial SLA.
- The **only standard remedy** is service credits (a percentage of the monthly charge for the affected service). Credits almost never cover consequential business loss.
- The **customer is responsible** for claiming credits within a defined window and for providing evidence. Architecture choices (multi-zone, multi-region, redundancy) determine whether the higher commitment tiers are even reachable.
- **Shared responsibility** is explicit: the platform guarantees the underlying infrastructure and managed control planes; the customer remains responsible for application architecture, configuration, and the services they themselves operate on top.

This blueprint treats those provider commitments as **Underpinning Contracts** and shows how to build internal SLOs and OLAs that are stricter (or deliberately looser) than the provider baseline according to business criticality.

---

## State-of-the-art automation stance

Manual spreadsheet tracking of SLAs is obsolete. The target state is:

1. **Service Catalog as Code** — every service is declared with ownership, criticality, dependencies, and intended SLIs/SLOs.
2. **Observability-native measurement** — SLIs are derived from the same telemetry (metrics, traces, logs) used for day-to-day operations (OpenTelemetry + Prometheus-compatible backends).
3. **Continuous evaluation** of both provider-facing and internal SLOs with error-budget accounting.
4. **Predictive signals** — anomaly detection and simple forecasting to surface rising risk of breach before the period ends.
5. **Automated escalation and limited remediation** — where safe, triggered by policy rather than human ticket queues.
6. **Single pane of glass** that serves both operators (detailed service health) and executives (compliance, trend, risk).

---

## Operating principles

1. **A service without an owner is not a service.** Accountability is named, not role-based.
2. **SLOs are internal; SLAs are contractual.** Never copy a provider’s percentage straight into a customer-facing SLA without understanding the measurement window, exclusions, and architecture preconditions.
3. **Error budgets are the primary reliability currency.** When the budget is exhausted, reliability work takes priority over features.
4. **Measure what the user experiences**, not what the infrastructure reports.
5. **OLAs exist to protect the SLA.** Internal hand-offs must be tighter than the external commitment.
6. **Automation first, tickets second.** Detection, classification, and first-level response should be machine-driven wherever the blast radius is understood.
7. **Visibility without action is theatre.** Dashboards must drive decisions and reviews, not just status reporting.

---

## What this blueprint is NOT

- ❌ A ready-to-sign legal SLA template
- ❌ A product or commercial SaaS offering
- ❌ Vendor-specific implementation guides for any named cloud platform
- ❌ A replacement for ITIL or ISO process frameworks — it is complementary and cloud-native

---

## Author

**Mohamed Ben Lakhoua** — Global Senior Service Level Manager  
25+ years contracting and governing SLAs on Cloud IaaS/CaaS/PaaS platforms, platform engineering, and regulated environments across government, financial services, and large-scale consumer platforms. MIT Sloan + CSAIL AI Business Strategy. ITIL Service Management certified. Focus areas: FinOps, compliance, platform engineering, and AI-augmented operations.

[metafive.ai](https://www.metafive.ai) · [github.com/mlakhoua-rgb](https://github.com/mlakhoua-rgb)

---

⭐ If this blueprint helps your organisation or your consulting practice, a star makes it easier for other platform leaders to find it. Issues and discussions with your own patterns are welcome.

*Educational and consulting reference. Align every pattern with your regulatory obligations, risk appetite, and contractual reality before adoption.*
