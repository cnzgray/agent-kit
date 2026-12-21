---
name: review-gate
description: >-
  Govern an iterative repository code-review loop. Use this as the front door whenever
  the user asks to review a project, review a large codebase, re-review after fixes,
  or keep reviewing until serious findings are resolved. It automatically delegates
  the actual diff review to matt's code-review skill, then triages findings, applies
  bounded P0/P1 follow-up, and stops before low-value P2/P3 churn becomes an
  infinite loop. Do not use it for a single local code question or a review of one
  already-known finding.
---

# Review Gate

This skill is a thin governance layer over matt's `code-review` skill. Do not
reimplement diff analysis, standards analysis, or spec analysis here.

## Contract

- Delegate the actual review to matt's `code-review` skill first.
- Treat review output as findings to validate and prioritize, not as an automatic
  mandate to change code.
- Default to two review rounds.
- Continue beyond two rounds only while a credible P0/P1 remains and the current
  round makes verifiable net progress.
- Never let P2/P3 findings alone trigger another automatic round.
- Stop automatic remediation at five total rounds.

## Workflow

### 1. Establish the review target

Preserve the user's requested scope and fixed point. If the request names a branch,
commit, tag, PR, or path, pass it through unchanged. If matt's `code-review` skill
requires a missing fixed point or spec source, ask for that input rather than
inventing one.

Do not broaden a re-review: after a fix, review the affected files and their callers
unless the user explicitly asks for a fresh whole-project review.

### 2. Delegate to matt

Invoke the `code-review` skill and let it perform its normal Standards and Spec
review. Keep its two-axis report intact. Do not silently replace it with a custom
review prompt.

### 3. Triage findings

For every P0/P1/P2/P3 finding, classify it as one of:

- `accept`: supported by a contract, test, call path, production evidence, or clear
  security/reliability impact;
- `reject`: speculative, style-only, duplicate, or contradicted by repository
  documentation/tests/callers;
- `defer`: real but outside the requested change or not worth changing now;
- `needs-evidence`: plausible but not yet established.

P0/P1 findings may enter the automatic fix queue when the evidence is sufficient.
P2/P3 findings stay in the report unless the user explicitly asks to fix them or
there is concrete evidence that they are user-visible, security-relevant, or likely
correctness failures.

Do not fix findings merely because they are phrased confidently. Do not add
speculative abstractions, defensive checks without a contract, or style-only
refactors.

### 4. Fix and verify

For accepted P0/P1 findings:

1. Fix the root cause, not only the reported symptom.
2. Run the narrow checks covering the changed behavior and its callers.
3. Record whether the fix passed, failed, or could not be verified.
4. Start the next round only if a credible P0/P1 remains or the fix introduced a
   regression that needs review.

A round has net progress when it removes an accepted P0/P1, resolves its root cause,
or exposes a distinct verified P0/P1 caused by the previous fix. A new wording for
the same unresolved finding is not progress.

### 5. Apply the round budget

Use this policy:

- Rounds 1–2: normal review/fix/review loop.
- Rounds 3–5: allowed only when a credible P0/P1 remains and the previous round
  made verifiable net progress.
- Stop immediately when no credible P0/P1 remains.
- Stop when one round produces no net progress.
- Stop when the same P0/P1 finding recurs for two consecutive rounds; report it as
  blocked on missing evidence, an incorrect fix, or a human decision.
- Stop at five total rounds even if unresolved findings remain; surface them with
  their evidence and required decision.

P2/P3-only output is a stopping condition, not a reason to keep scanning.

## Output

End with a compact gate report:

```text
Review gate: stopped | continued | blocked
Rounds: <n>/5

P0/P1:
- <finding>: accepted/fixed/blocked, evidence and verification

P2/P3:
- <finding>: accepted/rejected/deferred/needs-evidence, one-line reason

Stop reason: <explicit rule above>
Next action: <none | human decision | targeted follow-up>
```

Keep matt's original Standards/Spec findings available below or linked; the gate
report is a decision layer, not a replacement for the underlying review.

## Recursion guard

When this skill invokes matt's `code-review`, do not invoke `review-gate` again for
that delegated review. A re-review is a new gate round only after a code change or
an explicitly requested fresh review.
