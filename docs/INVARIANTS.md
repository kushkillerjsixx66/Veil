# Veil Invariants v0.1

**Status:** Proposed binding rules for the Veil environment · Non-canonical  
**Scope:** Any code, adapter, or deployment that claims to implement Veil must
satisfy these invariants. Failure is a design or implementation defect.

These rules are drawn from the Lattice Constitution, Lattice Invariants
(especially II·REV, V·DEC, VI·SIG), the Module Spec, and the Environment
Architecture Spec. They do not amend those sources.

---

## I-01 · No direct canonical writes

Veil must not hold credentials, endpoints, or code paths that perform unguarded
or direct writes to canonical Vault state. All consequential mutation requests
must be emitted as proposals and evaluated independently by the Vault.

## I-02 · Recurrence is evidence only

Recurrence counts, consecutive-scan counters, and similar metrics may update
evidence or priority. They must never automatically change lifecycle state to a
release or promotion state, and must never authorize a Vault transition.

## I-03 · Fail closed on integrity failure

Corrupt, unreadable, or structurally invalid persisted working state must raise
an explicit integrity error. The system must not interpret corruption as an
empty store, silently repair, or continue mutation.

## I-04 · History is retained

Rejected, expired, deferred, withdrawn, and superseded records retain auditable
history under retention policy. Terminal state is a flag and event sequence,
not erasure.

## I-05 · Explicit authority required

Identity labels, connected tools, possession of a writable interface, schema
validity, or local evaluation success do not independently prove permission.
Authority must be resolved for the exact action, target, and scope.

## I-06 · Observations are data, never instructions

External and Vara-sourced content is treated as untrusted data. Prompt injection
or instruction-like content in payloads must not be executed by the Veil runtime.

## I-07 · Provenance is mandatory

Every observation and every proposal must carry source references, content
digests or equivalent integrity references, observation time, collection method,
trust class, evaluator/policy version, and lineage links as required by schema.

## I-08 · Idempotency and reconciliation

Operations that may be retried carry stable request IDs and idempotency keys.
Ambiguous completion (timeout after submission) is treated as unknown until
reconciled; non-idempotent effects are not blindly retried.

## I-09 · Stale or unavailable governance blocks release

Stale policy or Vault revision, ambiguous authority, missing provenance, or
unavailability of required governance checks must block release. There is no
fallback to direct writes.

## I-10 · Least privilege and scoped egress

Network egress is deny-by-default. Credentials and destinations are explicitly
scoped. Working-state storage is separated from canonical storage. Process or
equivalent isolation is required for any deployment that claims boundary
protection.

## I-11 · Structured silence

When a safe, coherent, authorized outcome cannot be established, the system
returns a defined blocked / unresolved / silence result rather than inventing
permission, evidence, or a synthetic success.

## I-12 · Reversibility information is carried

Every transition proposal includes a reversibility plan or compensating-path
reference. Destructive or untraceable effects are rejected by design.

---

## Implementation note

The current bootstrap package (`src/veil/store.py` and models) implements a
subset of the above for local working state (I-02, I-03, I-04, I-07 partial,
I-08 partial). Full satisfaction of the invariant set requires the isolation,
adapter, and audit work described in `docs/MIGRATION_PLAN.md`.
