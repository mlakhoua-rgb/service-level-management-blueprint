# ADR 0001: Service Catalog as Code

## Status

Accepted

## Context

Service ownership, criticality, intended SLIs/SLOs and dependencies are frequently trapped in wikis, spreadsheets or people’s heads. This makes automated monitoring, accurate dashboards and reliable escalation impossible at scale.

## Decision

Treat the service catalog as a version-controlled, machine-readable artefact (YAML/JSON/CUE or equivalent). Changes to ownership, criticality or reliability targets follow the same review process as code changes. The catalog is the authoritative source for automation and reporting.

## Consequences

Positive: single source of truth, auditability, automatic attachment of SLOs and routing rules, dependency analysis becomes feasible.

Negative: initial migration effort; requires discipline to keep the catalog current (mitigated by discovery tooling and CI validation).
