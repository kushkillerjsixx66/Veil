# Veil Protocols v0.1

**Status:** Proposed · Not yet implemented or ratified  
**Companion:** `docs/INTERFACE_CONTRACTS.md`, `schemas/`

These protocols define the intended interaction sequences. They describe
contracts, not existing runtime behavior of the legacy module.

---

## P-01 · Observation intake

1. Caller authenticates through a trusted transport or adapter.
2. Payload is validated against the Observation schema (versioned).
3. Unknown required fields or unknown schema versions → reject, log, no state change.
4. Content is treated strictly as data.
5. A stable `observation_id` and receipt are recorded.
6. Provenance (source identity, revision/digest, collection method, trust class)
   is bound before any evaluation.
7. The observation is associated with a signal identity (claim + scope hash) and
   enters the working store in `HELD` / `ISOLATED` state (or updates evidence
   for an existing signal without changing terminal state).

**Idempotency:** Duplicate `observation_id` for the same signal is a no-op that
returns the existing record. Reuse of an `observation_id` for a different signal
is an integrity failure.

---

## P-02 · Evaluation and disposition

1. Evaluation is performed against current policy and evaluator version.
2. Output is an Evaluation Result: findings, supporting and contradicting
   evidence, uncertainty, risk, and a Veil disposition.
3. Allowed dispositions: `HOLD`, `REJECT`, `DEFER`, `PROPOSE`.
4. Disposition changes that leave a terminal/review state require an explicit
   superseding event with actor and reason.
5. Disposition is recorded as an audit event. It is never a Vault authorization.

---

## P-03 · Transition proposal

1. Only a signal in a non-terminal evaluable state may be proposed.
2. A Transition Proposal is assembled with:
   - `request_id`, `idempotency_key`
   - `actor_identity`, `authority_reference`
   - `requested_transition`, `constraints`
   - `evidence_bundle_ref`
   - `expected_vault_revision`, `policy_version`
   - `reversibility_plan`, `lineage`
3. Schema validation is performed locally; validity does not equal authorization.
4. The proposal is submitted to the Canonical Vault governed API only.
5. Veil records the submission outcome. On timeout, status is `UNKNOWN` until
   reconciled by idempotency key / request ID.
6. Vault acceptance or rejection is recorded; Veil does not invent a local
   success path.

---

## P-04 · Audit and negative outcomes

1. Every state-changing or decision-bearing operation emits an audit event.
2. Event fields include event_id, correlation_id, event_type, occurred_at, actor,
   input/output refs or digests, policy_version, outcome, reason_code.
3. Rejected, deferred, expired, withdrawn, failed, and unknown outcomes are
   first-class and retained.
4. Secrets never appear in audit payloads.
5. Audit write failure for a consequential operation blocks that operation
   (fail closed).

---

## P-05 · Failure and recovery semantics

| Condition | Required behavior |
|---|---|
| Corrupt persisted working state | Integrity error; preserve original bytes; stop mutation |
| Stale policy or Vault revision | Block; require re-evaluation |
| Ambiguous authority | Block; do not infer from labels |
| Timeout after proposal submission | Status UNKNOWN until reconciled |
| Duplicate request | Return original outcome or deterministic duplicate result |
| Required governance service unavailable | No release; no fallback to direct writes |
| Queue overflow (when implemented) | Alert; pause nonessential intake; preserve received records |

---

## P-06 · Operator review (target)

When a full review queue is implemented:

1. Entries are prioritized (incident / hard block > coherence block >
   hypothesis > soft block > reversibility block).
2. Operator commands bind to exact signal/version/payload hash and policy
   revision.
3. Promotion still routes through a fresh governed evaluation; it is not a
   local privilege escalation.
4. Discard is a retained state change, not deletion.

This protocol is not yet realized in the bootstrap package.
