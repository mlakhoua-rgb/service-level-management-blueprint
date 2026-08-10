# Service Definition Model

A service is the fundamental unit of Service Level Management. Without a rigorous definition, SLAs and OLAs become marketing statements rather than operable commitments.

## Minimum viable service record

Every service in the catalog **must** carry at least the following attributes (stored as code, ideally in a structured format that can be queried and versioned):

| Attribute | Purpose |
|-----------|---------|
| **Unique identifier** | Stable ID (e.g. `payments-api`, `identity-platform`) |
| **Display name & short description** | Human-readable |
| **Owner / Team** | Named team or individual accountable for reliability and evolution |
| **Criticality tier** | e.g. Tier-0 (business critical), Tier-1, Tier-2, Tier-3 |
| **Consumers** | Who depends on it (other services, external customers, internal users) |
| **Interfaces** | APIs, events, UI entry points, data contracts |
| **Dependencies** | Upstream services and infrastructure components (with criticality of each dependency) |
| **Intended SLIs** | The signals that will be used to judge health |
| **Target SLOs** | The numerical objectives linked to those SLIs |
| **Error budget policy** | What happens when the budget is burned (freeze features, escalate, etc.) |
| **Runbook / playbook links** | Operational knowledge |
| **Lifecycle stage** | Experimental / Beta / GA / Deprecated |

## Service criticality and blast radius

Criticality is not a vanity label. It drives:

- Required SLO tightness
- Review and change-management rigor
- On-call expectations
- Investment priority for reliability work
- Whether multi-region or active-active architectures are mandatory

A practical model used in many mature organisations:

- **Tier 0** — Direct revenue or regulatory impact; outage is immediately visible to customers or regulators.
- **Tier 1** — Significant internal or partner impact; recovery within minutes to low hours expected.
- **Tier 2** — Important but degradable; longer recovery windows acceptable.
- **Tier 3** — Best-effort or internal tooling.

*In practice, differentiated tiering is what makes a single shared platform serve dozens of clients honestly — sustaining one contractual availability number for six consecutive years across 50+ client entities on shared Tier-4 infrastructure only worked because each entity's criticality tier, not the platform's headline number, actually drove its SLO tightness and review cadence.*

## Service Catalog as Code

Prefer a declarative approach (YAML / JSON / CUE / Terraform) that can be:

- Validated in CI
- Queried by dashboards and automation
- Diffed and reviewed like any other change
- Synchronised with discovery mechanisms (OpenTelemetry service graphs, Kubernetes labels, cloud resource tags)

The catalog becomes the single source of truth for ownership, intended reliability, and dependency maps.

## Relationship to the three agreement layers

```
Customer / Business SLA
        ▲
        │ underpinned by
Internal OLAs (Platform ↔ App teams, Network ↔ Compute, etc.)
        ▲
        │ underpinned by
Underpinning Contracts (major public cloud platforms + other suppliers)
```

A service’s external SLA can never be stronger than the weakest link in its dependency chain plus the OLAs that govern the teams responsible for those links.
