# Automation & Observability for SLM

Manual tracking of service levels is neither scalable nor trustworthy. The target operating model is continuous, telemetry-driven, and increasingly AI-assisted.

*Field-tested at scale: a multi-tool metrology architecture — Datadog, Prometheus, Grafana and CloudWatch run side by side, not as redundant choices but because per-team operational dashboards and strategic dashboards for leadership need different tools underneath the same numbers — on a platform sustaining 99.99% measured availability across 6M+ database operations/sec, validated by quarterly chaos engineering rather than assumed from the SLO document.*

## Measurement foundation

- **OpenTelemetry** (or equivalent) as the instrumentation standard for metrics, traces and logs.
- **Prometheus-compatible** metric backends for high-cardinality SLI evaluation.
- SLIs derived from user-facing signals (request success rate, latency percentiles, correctness indicators) rather than pure infrastructure “up” signals wherever possible.
- Recording rules or continuous evaluation engines that compute SLO compliance and error-budget remaining in near real time.

## Service Catalog integration

The service definition (see [service-definition-model.md](service-definition-model.md)) should be machine-readable. Automation then:

- Discovers or validates services against the catalog
- Attaches the correct SLO targets and alert policies automatically
- Builds dependency graphs for blast-radius analysis
- Feeds ownership information into incident routing and on-call schedules

## Predictive and intelligent layers

State-of-the-art additions include:

- Anomaly detection on SLI time series to surface degradation before the error budget is exhausted
- Simple forecasting of remaining error budget given current burn rate
- Correlation of provider status signals with internal telemetry
- Policy-driven automated remediation for well-understood, low-blast-radius failure modes (with human approval gates for higher tiers)
- Automatic generation of evidence packages for credit claims when a provider commitment appears to have been missed

These capabilities sit comfortably alongside the AI-governed engineering patterns described in the companion [AI Governance Platform Blueprint](https://github.com/mlakhoua-rgb/ai-governance-platform-blueprint).

## Escalation and ticketing

Automation should own first-line detection and classification. Tickets and human escalation are reserved for:

- Situations where the automated diagnosis confidence is low
- Actions that require human judgment or change authority
- Communication with external stakeholders

## Safety constraints

- Fail-closed for any automated change that could increase blast radius
- Clear audit trail of every automated decision
- Easy human override and circuit-breaker mechanisms
