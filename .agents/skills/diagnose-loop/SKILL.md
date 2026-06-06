---
name: diagnose-loop
description: バグや performance regression を、reproduce、hypothesise、instrument、fix brief、regression-test へ分解する skill。Use when preparing a difficult bug for an implementation agent or when a report needs a disciplined debugging plan.
---

# Diagnose Loop

実装 agent が勘で直さないよう、bug brief に検証可能な feedback loop と仮説を持たせる。

## References

- `knowledge/feedback-loop-policy.md`
- `knowledge/issue-readiness-rubric.md`
- `knowledge/domain-doc-policy.md`
- project setup artifacts, if present

## Process

### 1. Build or request a feedback loop

Prefer an agent-runnable pass/fail signal:

1. failing test;
2. CLI / HTTP / browser repro;
3. fixture or trace replay;
4. throwaway harness;
5. precise missing-artifact request.

If no loop can be built, stop and ask for the smallest artifact that would unblock reproduction.

### 2. Confirm the symptom

Separate:

- user-reported symptom;
- reproduced symptom;
- expected behavior;
- actual behavior;
- frequency or determinism.

Do not diagnose a nearby but different failure.

### 3. Produce ranked hypotheses

List 3-5 falsifiable hypotheses.

Each hypothesis must include:

- why it is plausible;
- prediction;
- probe that would confirm or falsify it.

### 4. Shape implementation brief

Do not prescribe the final code change unless proven. Give the implementation agent:

- feedback loop to run;
- hypotheses to test in order;
- instrumentation guidance;
- cleanup requirements;
- regression-test seam.

### 5. Escalate architecture findings

If the bug cannot be locked down because no good test seam exists, mark that as an architecture risk and recommend a follow-up architecture review.

## Output

```md
## Diagnosis Brief

### Symptom

### Feedback loop

- Command/check:
- Expected failing signal:
- Reproduction confidence:

### Ranked hypotheses

1. Hypothesis:
   - Prediction:
   - Probe:

### Regression test seam

### Implementation agent instructions

### Missing artifacts or blockers
```
