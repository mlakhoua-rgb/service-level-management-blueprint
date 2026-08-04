# ADR 0002: Error Budget as Primary Reliability Control

## Status

Accepted

## Context

Traditional “five-nines or nothing” thinking creates either chronic over-engineering or chronic under-delivery. Teams need a quantitative way to balance feature velocity against reliability risk.

## Decision

Adopt error budgets derived from SLOs as the primary control mechanism. When a service’s error budget is exhausted (or burning too fast), reliability and stability work takes priority over new features until the budget recovers or the SLO is deliberately renegotiated.

## Consequences

Positive: forces explicit trade-off conversations; aligns engineering effort with business risk; provides an objective signal for “enough reliability”.

Negative: requires cultural adoption and trustworthy measurement; can be gamed if SLIs are poorly chosen.
