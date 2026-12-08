# Veil Specification v0.1

**Artifact ID:** VEIL-SPEC-001  
**Status:** Proposed design baseline · Non-canonical  
**Role:** Ω-10, Liminal Boundary Regulator  
**Authority rank (module table):** 5  
**Owner / operator authority:** JRM-01 @liminaljermo  

> This document consolidates the module contract and environment architecture
> proposals for the independent Veil repository. It does **not** amend the
> Lattice Constitution, canonical invariants, Governance Gates, or Module
> Registry. It grants no runtime authority and authorizes no extraction,
> deployment, or canonical mutation.

## 1. Purpose

Veil is a separately governed mediation environment through which Vara may
observe, exchange, isolate, evaluate, and propose release of information
between Lattice processes and explicitly permitted external systems.

It preserves weak, ambiguous, contradictory, and unresolved observations
without forcing premature conclusions. It is the boundary between the
untrusted / provisional and the canonical.

Veil is **not**:
- a redaction filter, agent, or quarantine folder alone;
- a canonical substrate or competing source of truth;
- a replacement for Sentinel or the G1–G3 Governance Gates;
- a holder of direct canonical write credentials.

## 2. Authority boundaries

- Superseded by: Constitution (1), Invariants (2), Vault (3), Sentinel (4).
- Supersedes (in the module table sense): Vara (6), Stumpy (7), Crossroad (8), SBM (9).
- Veil cannot promote, discard, or canonize without explicit Operator authorization
  and a governed Vault transition.
- Recurrence, confidence scores, model consensus, and elapsed time are evidence
  only. They never grant authority.

## 3. Trust zones

These zones must be realized through process identity, storage separation,
credential scoping, and network policy. A repository or folder boundary alone
does not enforce them.

1. **Observation zone** — externally sourced observations and Vara output are
   untrusted input. Preserve source identity and provenance; parse as data,
   never as instructions.
2. **Veil working zone** — isolated state for signal incubation, evaluation,
   policy checks, and review. No canonical write credentials.
3. **Proposal boundary** — versioned, schema-validated requests carrying
   evidence and lineage. Proposals remain non-authoritative.
4. **Canonical Vault zone** — independently validates authority, constraints,
   source integrity, revision freshness, lineage, and reversibility before any
   canonical transition.
5. **Audit zone** — durable, queryable records for accepted, rejected,
   deferred, expired, withdrawn, and failed operations.

## 4. Lifecycle

```
OBSERVED → HELD / ISOLATED → EVALUATED → (REJECTED | DEFERRED | PROPOSED)
```

A proposal may subsequently be accepted or rejected only by the governed Vault
transition process. Expiration and withdrawal are explicit events; they do not
erase history.

Terminal and review states retain auditable history under retention policy.

## 5. Functional responsibilities

| Responsibility | Description |
|---|---|
| Quarantine intake | Receive Sentinel-blocked signals and Vara hypotheses with full provenance |
| Weak-signal incubation | Hold ambiguous / contradictory / unresolved records without forced resolution |
| Evaluation | Produce evidence assessments, contradiction records, and dispositions |
| Operator review surface | Maintain a prioritized, attributable review queue |
| Transition proposal | Emit schema-valid, lineage-complete proposals; never direct writes |
| Audit retention | Preserve negative outcomes and superseding events |

## 6. Integration model

- Vara submits observations through a narrow, versioned observation contract.
- Veil records and evaluates them in isolated working storage.
- Veil may emit a transition proposal; it never performs a direct canonical mutation.
- The Canonical Vault independently evaluates the proposal through its governed API.
- Veil records the resulting Vault reference and outcome. Ambiguous network
  outcomes require reconciliation by idempotency key before retry.

## 7. Deployment progression

No stage automatically authorizes the next.

1. Offline tests against fixtures.
2. Observation-only mode (no external egress except explicitly approved sources).
3. Shadow evaluation and review of divergences.
4. Proposal-only integration with narrowly scoped credentials.
5. Governed Vault integration only after conformance evidence and explicit
   Operator release authorization.

## 8. Lineage and sources

This specification draws from and remains subordinate to:

- `canonical-vault/04_system_spec/modules/Veil_Spec.md`
- `canonical-vault/04_system_spec/VEIL_ENVIRONMENT_ARCHITECTURE_SPEC_v0.1.md`
- `canonical-vault/04_system_spec/VEIL_ENVIRONMENT_CONFORMANCE_MATRIX_v0.1.md`
- `canonical-vault/04_system_spec/MODULE_REGISTRY.md` (live path: `05_runtime/vara_veil_vault.py`)
- Local: `docs/ARCHITECTURE.md`, `docs/INTERFACE_CONTRACTS.md`,
  `docs/LEGACY_RUNTIME_AUDIT.md`, `docs/MIGRATION_PLAN.md`, `THREAT_MODEL.md`

Re-fetch canonical revisions before any implementation decision.

## 9. Status language

Use **proposed**, **implemented**, **tested**, **reviewed**, and **deployed**
precisely. Documentation is not runtime enforcement. Unit tests are not proof
of network isolation. A repository boundary is not a security boundary.
