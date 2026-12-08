# Veil

**Veil (Ω-10), Liminal Boundary Regulator** is the independently versioned mediation environment between Vara observations, governed Lattice processes, and explicitly permitted external systems.

Veil is responsible for isolation, weak-signal incubation, evidence evaluation, and packaging proposals for governed transitions. It is not a canonical store and does not grant itself authority to mutate canonical state.

## Current status

**Bootstrap / design stage.** This repository contains the foundation documentation package, architecture and migration plans, and a minimal local working-state ledger. The runtime has not yet been extracted from `canonical-vault`, runtime isolation is not established by this repository's existence, and no production-readiness claim is made.

## Responsibility boundaries

- **Vara:** observation, harvesting, normalization, clustering, drift detection, source provenance.
- **Veil:** mediation, isolation, incubation, evaluation, hold/reject/defer dispositions, evidence and proposal packaging.
- **Canonical Vault:** canonical records and revisions, authority/constraint enforcement, governed transitions, lineage and audit.

## Non-negotiable invariants (summary)

1. No direct canonical writes from Veil.
2. Recurrence is evidence, never authority or automatic promotion.
3. Corrupt, stale, ambiguous, or unverifiable state fails closed.
4. Rejected, expired, deferred, and superseded signals retain auditable history.
5. Network egress and credentials are explicitly scoped.
6. Every proposed transition carries provenance, policy version, expected Vault revision, idempotency key, and reversibility information.
7. A schema-valid proposal is not necessarily an authorized proposal.

Full binding set: [docs/INVARIANTS.md](docs/INVARIANTS.md).

## Foundation package

| Document | Purpose |
|---|---|
| [docs/SPEC.md](docs/SPEC.md) | Consolidated role, trust zones, lifecycle, integration model |
| [docs/INVARIANTS.md](docs/INVARIANTS.md) | Non-negotiable binding rules any implementation must satisfy |
| [docs/PROTOCOLS.md](docs/PROTOCOLS.md) | Observation, evaluation, proposal, audit, and failure protocols |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Environment architecture baseline |
| [docs/INTERFACE_CONTRACTS.md](docs/INTERFACE_CONTRACTS.md) | Field-level interface contracts |
| [docs/MIGRATION_PLAN.md](docs/MIGRATION_PLAN.md) | Extraction and cut-over work packages |
| [docs/LEGACY_RUNTIME_AUDIT.md](docs/LEGACY_RUNTIME_AUDIT.md) | Audit of the current live path in canonical-vault |
| [THREAT_MODEL.md](THREAT_MODEL.md) | Initial threat model |
| [schemas/](schemas/) | Versioned JSON Schema contracts (Observation, Signal, Evaluation, TransitionProposal, AuditEvent) |

All foundation material is **proposed / non-canonical**. It grants no runtime authority.

## Current implementation source

The existing legacy runtime is in [canonical-vault/05_runtime/vara_veil_vault.py](https://github.com/kushkillerjsixx66/canonical-vault/blob/main/05_runtime/vara_veil_vault.py). The older [05_runtime/veil.py](https://github.com/kushkillerjsixx66/canonical-vault/blob/main/05_runtime/veil.py) is a legacy primitive, not the live environment.

The bootstrap package in this repository (`src/veil/`) provides a transactional local ledger and typed models. It intentionally has no Canonical Vault write client.

The legacy runtime is not yet conformant with the target boundary. Do not treat it as a production implementation or enable write-capable integration until the migration gates are satisfied.

## Status language

Use **proposed**, **implemented**, **tested**, **reviewed**, and **deployed** precisely. Documentation is not runtime enforcement; unit tests are not proof of network isolation; a repository boundary is not a security boundary.
