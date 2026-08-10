# SLM Lifecycle & Processes

Service Level Management is a continuous loop, not a one-time contract exercise.

## High-level lifecycle

1. **Identify & Define** — Discover or declare services, assign ownership and criticality, capture intended SLIs.
2. **Agree** — Negotiate / set SLAs (external), OLAs (internal) and map UCs (provider contracts).
3. **Monitor** — Continuously evaluate SLIs against SLOs; track error budgets and OLA performance.
4. **Report & Review** — Dashboards + formal period reviews with stakeholders.
5. **Improve** — Feed findings into architecture, capacity, process and automation improvements; update the catalog and targets.
6. **Retire or Rationalise** — Services that no longer justify their reliability investment are deprecated or merged.

## Key process artefacts

- Service Catalog (as code)
- SLO / Error Budget policy per criticality tier
- OLA matrix between teams
- Incident → Error Budget burn linkage
- Monthly / Quarterly SLM review pack
- Architecture decision records that affect reliability posture

## Integration with other practices

- **Incident Management** — every significant incident should declare its impact on the relevant error budgets.
- **Change Management** — high-risk changes can be gated by remaining error budget.
- **Capacity & FinOps** — reliability investments and multi-region designs have cost implications that must be visible.
- **AI / Automation governance** — automated remediation and predictive models follow the same accountability rules as any other production change.

## Maturity progression (consulting view)

| Level | Characteristics |
|-------|-----------------|
| 1 – Ad-hoc | Spreadsheets, tribal knowledge, reactive firefighting |
| 2 – Defined | Written SLAs/OLAs, basic monitoring, monthly reports |
| 3 – Managed | Service catalog, SLO/error-budget practice, automated evaluation |
| 4 – Automated | Predictive signals, catalog-as-code, limited auto-remediation, integrated dashboards |
| 5 – Optimising | Continuous feedback into architecture and product decisions; reliability treated as a product feature |

Most organisations engaging a consultant sit between levels 2 and 3. The goal of this blueprint is to accelerate movement toward level 4 while keeping human accountability intact.

*This progression isn't theoretical staging — it's the same path walked repeatedly across 25+ years and 100+ contracts: ad-hoc shared platforms formalised into audited, tiered SLA/OLA portfolios, then instrumented into the continuous, catalog-driven model this blueprint describes. The hardest transition is 2→3 — writing the SLA is easy; building the catalog and measurement discipline that makes it true every day is the actual work.*
