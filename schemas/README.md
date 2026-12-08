# Veil Schemas v0.1

Versioned JSON Schema contracts for the Veil environment.

| File | Purpose |
|---|---|
| `observation.schema.json` | Ingress observation envelope |
| `signal.schema.json` | Working-state weak-signal record |
| `evaluation.schema.json` | Local evaluation / disposition result |
| `transition_proposal.schema.json` | Proposal submitted to Canonical Vault |
| `audit_event.schema.json` | Audit / lineage event |

**Rules**

- Schema version is currently locked to `"0.1"`.
- Unknown required fields and unknown schema versions fail closed.
- Schema validity is **not** authorization.
- These schemas describe intended contracts. The bootstrap Python models in
  `src/veil/models.py` implement a subset for local working state only.

Changes to schemas require an explicit version bump and Operator review before
any implementation that claims conformance.
