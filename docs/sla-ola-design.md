# SLA / OLA / UC Design

## Definitions (operational, not legal)

- **SLA** — Commitment made to a consumer (external customer or internal business unit). Contains measurable targets, measurement method, exclusions, reporting, and remedies.
- **OLA** — Commitment made between internal teams so that the organisation as a whole can meet its SLAs. Usually stricter and more operationally detailed than the external SLA.
- **UC (Underpinning Contract)** — Contract with an external supplier (including the major public cloud platforms). These form the foundation; they are rarely fully under the customer’s control.

## Design principles for a usable SLA

1. **Define the measurement window and method precisely.** Monthly uptime percentage is the common industry unit, but the exact definition of “downtime” (partial outage? regional? API error rate threshold?) matters more than the headline percentage.
2. **Separate infrastructure availability from application experience.** A platform can be “up” while the customer-facing journey is broken.
3. **Exclusions are as important as the commitment.** Planned maintenance, customer-caused issues, force majeure, and certain regional events are typically excluded by major platforms.
4. **Remedies are almost always credits.** Understand the claim process, evidence requirements, and time limits. Credits rarely compensate for business loss.
5. **Never adopt a provider’s percentage as your customer SLA without adjustment.** Add architectural headroom (error budget) and consider multi-provider or multi-region strategies where business impact justifies the cost.

## OLA design guidelines

OLAs should:

- Be tighter than the external SLA they support (provide buffer).
- Cover the real hand-off points: ticket response, change lead time, capacity provisioning, incident escalation, data restore times, etc.
- Have clear ownership and escalation paths.
- Be measurable with the same observability stack used for SLOs.

Example OLA categories between Platform and Application teams:

- Time to provision a new environment / namespace
- Time to respond to a Sev-1 platform incident
- Change success rate and rollback time
- Capacity headroom guarantees
- Patch / upgrade windows and communication lead time

## What actually breaks a well-designed SLA (field notes)

Every principle above is easy to state and hard to hold under real negotiation and operating pressure. Patterns that recur across a career spent bringing 100+ contracts into a single coherent SLA/OLA discipline:

- **The exclusions clause is where the real negotiation happens, not the headline percentage.** Clients anchor on the number; the harder — and more consequential — conversation is what counts as "down" and who carries the burden of proof.
- **An SLA signed before its OLAs are agreed is a liability with a signature on it.** External commitments negotiated ahead of the internal teams who have to deliver them routinely produce numbers operations can't actually hit.
- **Audits are a design input, not a compliance afterthought.** Sustaining zero critical findings across nearly two decades of audits didn't come from writing a better SLA document — it came from designing every SLA so its evidence already existed as a byproduct of normal operations, not as something assembled under audit pressure.
- **Escalation procedures only prove themselves in the incident where it matters.** Written acknowledgement / mobilisation / communication timelines, tested before the real Sev-1, are what turn "MTTR under 15 minutes" from an aspiration into a repeatable number — at consumer-platform scale (8M+ users, 6M+ database ops/sec) as much as at enterprise scale.

## Mapping to IaaS / PaaS / CaaS

| Layer | Typical provider commitment style | Customer responsibility that affects the real SLA |
|-------|-----------------------------------|---------------------------------------------------|
| **IaaS** (VMs, block storage, basic networking) | Availability of the instance / volume when deployed across multiple failure domains | Architecture (multi-AZ), monitoring, OS & application management |
| **PaaS** (managed databases, messaging, app platforms) | Higher-level availability of the managed service control plane + data plane | Correct configuration, capacity planning, client-side retry & timeout logic |
| **CaaS** (managed Kubernetes / container platforms) | Control plane availability + worker node / pod scheduling under defined conditions | Cluster configuration, workload design (anti-affinity, disruption budgets), application readiness |

In all cases the **highest published commitments require multi-zone or multi-region deployment**. Single-instance or single-zone footprints usually carry reduced or zero financial SLA.
