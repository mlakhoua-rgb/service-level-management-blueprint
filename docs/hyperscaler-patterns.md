# Hyperscaler Patterns (Genericized)

This document summarises the **common structural patterns** observed across the major public cloud platforms for availability commitments on IaaS, PaaS and CaaS services. Exact percentages, credit tables and contractual wording are omitted; they change and are provider-specific.

## Common structural traits

1. **Monthly Uptime Percentage** is the dominant metric.
2. **Multi-failure-domain deployment** (Availability Zones / Zones / equivalent) is almost always a precondition for the highest commitment tiers.
3. **Single-instance / single-zone** deployments frequently have lower commitments or none at all.
4. **Service credits** are the standard remedy; they are calculated as a percentage of the charges for the affected service in the month and are usually applied as future invoice credits.
5. **Customer-initiated claims** with evidence and strict time windows are the norm.
6. **Exclusions** typically include customer-caused outages, planned maintenance (sometimes), force majeure, and issues outside the provider’s control plane.
7. **Shared responsibility** is explicit: the provider guarantees the platform; the customer is responsible for how they use it.

## IaaS patterns

- Compute instances: highest commitments require instances spread across multiple independent failure domains within a region.
- Block / object storage: durability and availability figures are published separately; availability of the storage service itself is usually high, but application-level access depends on networking and identity.
- Networking constructs (load balancers, gateways) often have their own commitments that interact with compute.

## PaaS patterns

- Managed databases, caches, messaging systems and application platforms usually publish a service-level commitment for the managed control plane and data plane.
- Many offer higher commitments when multi-AZ or multi-region configurations are enabled.
- Performance SLAs (latency, throughput) are rarer than pure availability SLAs and often limited to specific tiers or regions.

## CaaS / Managed Container patterns

- Control plane availability is typically covered at a high percentage.
- Worker node / compute availability inherits many of the IaaS rules.
- The platform usually does **not** guarantee individual pod or application availability — that remains a customer (or platform-team) responsibility via proper anti-affinity, PodDisruptionBudgets, readiness probes, and multi-zone placement.

## Practical implication for consultants and platform teams

Treat every provider commitment as an **Underpinning Contract**. Then design internal SLOs and customer-facing SLAs that:

- Are realistic given the architecture actually deployed
- Include an error budget buffer
- Explicitly call out the residual risks that sit with the customer (or the platform team)
- Are backed by OLAs that make the internal hand-offs reliable enough to support the external number

Never present a provider’s headline percentage to a business stakeholder as “our SLA” without the architectural and measurement caveats.
