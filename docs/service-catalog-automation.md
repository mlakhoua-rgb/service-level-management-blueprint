# Service Catalog Automation

> **Goal**: Make the Service Catalog the single, trustworthy, machine-readable source of truth for ownership, criticality, dependencies, SLIs/SLOs and operational metadata — and keep it accurate by construction rather than by heroism.

This document is written to be **rollout-ready**. It contains the target architecture, data model, automation patterns, tooling guidance, and a phased implementation plan that can be used directly in consulting engagements or internal platform programmes.

---

## 1. Why automation is non-negotiable

Manual service catalogs (wikis, spreadsheets, static CMDB entries) fail for three predictable reasons:

1. **Drift** — production reality changes faster than humans update documentation.
2. **Incomplete ownership** — services without named owners become unowned liabilities.
3. **Missing reliability metadata** — without declared SLIs/SLOs and criticality, error-budget management and prioritised reliability work cannot scale.

The only sustainable model is **Catalog as Code + continuous discovery + human-governed enrichment**.

---

## 2. Target architecture

```mermaid
flowchart TB
    subgraph Creation
        GP[Golden Path / Scaffolder]
        NEW[New Service Request]
    end

    subgraph Discovery
        K8S[Kubernetes labels & annotations]
        OTEL[OpenTelemetry service graph]
        GIT[Git repositories + CODEOWNERS]
        CI[CI/CD pipelines]
        CLOUD[Cloud resource tags]
    end

    subgraph Control Plane
        CAT[Service Catalog<br/>Git as Source of Truth]
        PR[Pull Request / Approval Gate]
        VAL[Schema + Policy Validation]
    end

    subgraph Consumers
        SLO[SLO Evaluation Engine]
        DASH[Dashboards & Scorecards]
        ONCALL[On-call & Escalation]
        INC[Incident Management]
        FIN[FinOps / Cost Attribution]
    end

    NEW --> GP
    GP -->|writes catalog-info.yaml| CAT

    K8S --> PR
    OTEL --> PR
    GIT --> PR
    CI --> PR
    CLOUD --> PR

    PR --> VAL
    VAL -->|merge| CAT

    CAT --> SLO
    CAT --> DASH
    CAT --> ONCALL
    CAT --> INC
    CAT --> FIN
```

**Core design decisions**:

- Git (or an equivalent versioned store) is the **authoritative source of truth**.
- Discovery agents never write directly to the live catalog; they open pull requests (or equivalent change proposals).
- Ownership and criticality changes always require human (or policy) approval.
- Technical facts (language, frameworks, observed dependencies, traffic) can be auto-enriched more aggressively.
- The same catalog feeds SLOs, dashboards, on-call routing, incident enrichment and cost attribution.

---

## 3. Canonical Service Entity Schema

Every service **must** be representable with the following fields. The schema is deliberately tool-agnostic (it maps cleanly to Backstage `catalog-info.yaml`, Port blueprints, OpsLevel entities, Cortex entities, or a custom YAML store).

```yaml
# catalog-info.yaml (example — adapt field names to your chosen tool)
apiVersion: backstage.io/v1alpha1   # or equivalent
kind: Component
metadata:
  name: payments-api                    # stable unique ID
  title: Payments API
  description: >
    Core payment initiation and status API used by checkout and billing journeys.
  tags:
    - tier-0
    - payments
    - public-api
  annotations:
    # Discovery & linking
    github.com/project-slug: org/payments-api
    backstage.io/techdocs-ref: dir:.
    # Observability
    prometheus.io/rule: payments-api
    # Ownership shortcuts
    pagerduty.com/service-id: "PXXXXXX"

spec:
  type: service                         # service | website | library | data-pipeline | etc.
  lifecycle: production                 # experimental | beta | production | deprecated
  owner: group:payments-platform        # named team or individual (never just a role)
  system: payments                      # higher-level system / domain
  dependsOn:                            # explicit dependencies (can be enriched by OTel)
    - component:identity-platform
    - component:ledger-service
    - resource:payments-db
  providesApis:
    - api:payments-v1
  consumesApis:
    - api:identity-v2

  # --- SLM-specific extensions (custom fields or annotations) ---
  criticality: tier-0                   # tier-0 | tier-1 | tier-2 | tier-3
  businessImpact: >
    Direct revenue path. Outage blocks checkout for all customers.
  
  sli:
    - name: availability
      description: Successful HTTP responses (non-5xx) over total requests
      query: |                           # example PromQL / OTel query
        sum(rate(http_requests_total{service="payments-api",code!~"5.."}[5m]))
        /
        sum(rate(http_requests_total{service="payments-api"}[5m]))
    - name: latency_p99
      description: 99th percentile request latency
      query: histogram_quantile(0.99, ...)

  slo:
    - sli: availability
      target: 99.95                     # %
      window: 30d
      errorBudgetPolicy: freeze-features-when-exhausted
    - sli: latency_p99
      target: 350                       # ms
      window: 30d

  oncall:
    primary: payments-platform-oncall
    secondary: platform-sre

  environments:
    - name: production
      cluster: prod-eu-1
      namespace: payments
    - name: staging
      cluster: staging-eu-1

  links:
    - title: Runbook
      url: https://...
    - title: Architecture Decision Records
      url: https://...
    - title: Dashboard
      url: https://...
```

**Minimum required fields for a service to be considered “catalogued”**:

- Stable `name`
- `owner` (named team or person)
- `criticality`
- At least one intended SLI + SLO (even if still “draft”)
- Lifecycle stage

Everything else can be enriched progressively.

---

## 4. Automation patterns in detail

### 4.1 Golden Path / Scaffolder (prevent orphans at birth)

This is the highest-leverage control.

**Flow**:
1. Developer requests a new service via portal / CLI / ticket.
2. Platform template (Backstage Software Template, Port Action, custom workflow) collects:
   - Service name & description
   - Owning team
   - Criticality tier
   - Language / framework preferences
   - Initial SLIs (or defaults by tier)
3. Template creates:
   - Git repository (with CODEOWNERS, branch protection, required checks)
   - `catalog-info.yaml` already populated
   - CI pipeline that validates the catalog entity on every PR
   - Kubernetes deployment manifest skeleton with required labels/annotations
   - Initial SLO recording rules (or placeholders)
4. First merge to main → catalog entry appears automatically.

**Rule**: No production deployment is allowed unless a corresponding catalog entity exists and passes validation.

### 4.2 Continuous discovery + PR-based reconciliation

Discovery agents run periodically (or event-driven) and propose changes:

| Source | Typical signals extracted | Suggested action |
|--------|---------------------------|------------------|
| Kubernetes | Labels (`app.kubernetes.io/name`, `owner`, `tier`), annotations, namespace | Create missing entity or update runtime location |
| OpenTelemetry | Service name, dependency edges, latency/error rates | Enrich `dependsOn`, suggest SLIs |
| Git + CODEOWNERS | Recent committers, language, frameworks, README | Suggest / update owner, description, tech stack |
| CI/CD | Deployment frequency, environments, last deploy | Update lifecycle & environment list |
| Cloud tags | Cost centre, environment, application ID | Link infrastructure resources |

**Important governance rule**:  
Discovery may auto-merge *purely technical* enrichments (observed dependencies, language, last-seen timestamp).  
Changes to **owner** or **criticality** always open a PR that requires human approval.

### 4.3 AI-assisted enrichment (optional but high value)

Modern platforms and custom pipelines can:

- Generate concise, accurate descriptions from code + README
- Propose missing owners by analysing CODEOWNERS + commit history + on-call rotations
- Detect duplicate / near-duplicate services
- Flag services that lack SLOs, runbooks or dashboards (scorecard gaps)
- Suggest criticality based on traffic volume, dependency fan-in, and business tags

Treat AI suggestions as **proposals**, not automatic truth. Keep the human (or policy) gate for ownership and criticality.

### 4.4 Scorecards & completeness enforcement

Define progressive scorecards, for example:

**Level 1 – Registered**  
- Has stable name + owner + criticality

**Level 2 – Observable**  
- Has at least one SLI + SLO defined  
- Linked to a dashboard or recording rules

**Level 3 – Operable**  
- Has runbook  
- Has on-call mapping  
- Dependencies declared

**Level 4 – Mature**  
- Error budget policy defined  
- Automated tests / canaries linked  
- Architecture decision records present

Scorecards feed both dashboards and soft/hard gates (e.g. “Tier-0 services must reach Level 3 within 30 days of creation”).

---

## 5. Integration with the rest of SLM

Once the catalog is trusted:

- **SLO evaluation engine** reads the declared SLIs/SLOs and evaluates them continuously.
- **Dashboards** are generated or filtered by criticality, owner, system, etc.
- **On-call & escalation** routes are derived from the `owner` + `oncall` fields.
- **Incident tools** automatically attach service context, criticality and recent error-budget burn.
- **FinOps** can attribute cost to the owning team / system via the same identity.
- **Change management** can gate high-risk changes when the service’s error budget is exhausted.

The catalog becomes the **control plane** for reliability, not just a directory.

---

## 6. Tooling decision matrix (2026)

*Transparency on provenance: the metrology and ITSM stack referenced throughout this blueprint (Prometheus, Grafana, Datadog, CloudWatch, the Atlassian ecosystem) reflects tools operated hands-on across 25+ years of SLM delivery. The catalog platforms below are evaluated on current market merits for a team starting a catalog-as-code programme in 2026 — not all personally run in production. Treat this matrix as a landscape view, and the operational guidance elsewhere in this blueprint as lived.*

| Criterion                        | Backstage (OSS)      | Port (SaaS)          | OpsLevel (SaaS)      | Cortex (SaaS)        | Custom Git + Controllers |
|----------------------------------|----------------------|----------------------|----------------------|----------------------|--------------------------|
| Time to first value              | Medium–High          | Low                  | Low                  | Low                  | Medium                   |
| Catalog automation strength      | High (with work)     | Very High            | Very High (AI Engine)| High                 | High (you build it)      |
| Scorecards / standards           | Plugin               | Native               | Native               | Core strength        | You build                |
| Self-service / golden paths      | Excellent (Templates)| Excellent            | Good                 | Good                 | You build                |
| Operational overhead             | High                 | Low                  | Low                  | Low                  | Medium–High              |
| Customisation depth              | Highest              | High                 | Medium               | Medium               | Highest                  |
| Best fit                         | Large platform teams | Speed + good UX      | Ownership focus      | Standards focus      | Regulated / cost-sensitive |

**Consulting recommendation**:

- **< 150–200 engineers, want speed** → Port or OpsLevel
- **Strong platform team + need deep customisation** → Backstage (or Roadie managed Backstage)
- **Primary pain is standards & maturity visibility** → Cortex
- **Heavy regulatory constraints or desire for full control** → Custom GitOps catalog + discovery controllers

Many organisations successfully run a hybrid (e.g. Backstage or Port as the developer-facing portal, with the underlying entities still stored as code).

---

## 7. Phased rollout plan (practical)

### Phase 0 – Foundations (1–2 weeks)
- Agree the minimum viable schema (name, owner, criticality, lifecycle, one SLI/SLO).
- Choose the storage & UI approach.
- Define the ownership model (what “owner” means and how it is updated).

### Phase 1 – Stop the bleeding (2–4 weeks)
- Implement golden-path scaffolder for **new** services.
- Require catalog entity + basic validation before production deployment.
- Manually seed the top 20–50 most critical existing services.

### Phase 2 – Discovery & enrichment (4–8 weeks)
- Deploy Kubernetes label conventions + discovery agent.
- Add OpenTelemetry resource attribute conventions.
- Turn on PR-based reconciliation for technical fields.
- Introduce first scorecards (Registered → Observable).

### Phase 3 – Operationalise (ongoing)
- Wire catalog → SLO evaluation → dashboards → on-call.
- Add AI enrichment (optional).
- Expand scorecards and start using them in team goals / OKRs.
- Run regular “catalog hygiene” reviews (orphans, missing owners, stale tier-0 services).

### Phase 4 – Optimise
- Dependency-aware blast-radius analysis.
- Automated suggestions for criticality changes based on real traffic and fan-in.
- Feedback loops into architecture and investment decisions.

---

## 8. Common anti-patterns to avoid

- Letting discovery agents directly overwrite ownership or criticality.
- Creating a catalog that is only a pretty UI with no machine-readable contract.
- Requiring perfect data before allowing any automation (perfection is the enemy of progress).
- Treating the catalog as an ITSM CMDB clone instead of a living engineering artefact.
- Having no enforcement that new services must be registered at creation time.
- Ignoring the “last seen / last deployed” signals — stale entries destroy trust.

---

## 9. Success metrics

Track these from day one:

- % of production services that have a catalog entry with named owner
- % of Tier-0 / Tier-1 services that have declared SLOs
- Median time from service creation to catalog registration
- Number of orphan / unowned services (should trend to zero)
- Scorecard distribution (how many services at each maturity level)
- Reduction in “who owns this?” incidents and escalations

---

## 10. Relationship to other blueprint documents

- [service-definition-model.md](service-definition-model.md) — conceptual model this automation implements
- [automation-and-observability.md](automation-and-observability.md) — how SLIs are measured once declared
- [dashboards-and-reporting.md](dashboards-and-reporting.md) — how the catalog feeds visibility
- [adr/0001-service-catalog-as-code.md](../adr/0001-service-catalog-as-code.md) — foundational decision

---

*This guide is intended to be used as-is in client workshops and implementation programmes. Adapt the schema field names and tool choices to the organisation’s constraints, but keep the core principles: Git as source of truth, discovery proposes, humans (or policy) decide on ownership and criticality, and the catalog drives the rest of the reliability control plane.*
