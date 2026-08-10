# Dashboards & Reporting

Dashboards exist to drive decisions, not to decorate walls.

*Getting the "single source of truth" principle below wrong is expensive — and easy to get wrong. Running per-team operational dashboards and strategic leadership dashboards off different pipelines, rather than the same evaluation engine, is how a quarterly business review and a 3am page end up disagreeing about the same number. That discipline, not the dashboard tooling, is what makes the layered view below actually trustworthy.*

## Recommended views

### 1. Executive / Leadership Dashboard

- Overall SLA / SLO compliance by criticality tier (current period + trend)
- Aggregate error budget consumption across Tier-0 and Tier-1 services
- Number of services at risk of breach before period end
- Major incidents impacting external commitments (with business impact summary)
- Provider credit claims status (if material)

### 2. Service Health & OLA Dashboard (Platform / SRE)

- Per-service SLO compliance and remaining error budget
- Dependency health and blast-radius visualisation
- OLA compliance between teams (response times, change success, capacity, etc.)
- Burn-rate alerts and predicted breach dates
- Ownership and on-call coverage gaps

### 3. Operational Deep-Dive

- Detailed SLI charts with annotations for deployments, incidents and configuration changes
- Latency, error rate and saturation breakdowns
- Comparison of user-experienced availability vs infrastructure-reported availability

## Design principles for useful dashboards

- **Single source of truth** — numbers come from the same evaluation engine that triggers alerts.
- **Actionable** — every red or amber indicator should have a clear next step or owner.
- **Contextual** — show the target, the current value, the trend, and the remaining budget together.
- **Layered** — executives see aggregates; operators can drill to the exact service and time window.
- **Honest** — surface measurement gaps and known limitations rather than inventing false precision.

## Reporting cadence

- Real-time / near-real-time for operators
- Daily or continuous for platform leadership
- Weekly / monthly formal reviews with business stakeholders (error budget, major incidents, improvement actions)
- Quarterly service portfolio review (rationalisation, criticality re-assessment, investment decisions)
