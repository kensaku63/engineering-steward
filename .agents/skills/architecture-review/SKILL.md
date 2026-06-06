---
name: architecture-review
description: codebase の設計摩擦を読み、deep module、seam、locality、testability の観点で改善候補を出す skill。Use when a user asks for architecture review, refactoring direction, zooming out, or making work more testable and agent-navigable.
---

# Architecture Review

設計相談を、実装前に検討できる改善候補へ整える。

## References

- `knowledge/architecture-review-policy.md`
- `knowledge/domain-doc-policy.md`
- `knowledge/adr-lifecycle.md`
- project `CONTEXT.md` / `CONTEXT-MAP.md`
- relevant ADRs

## Process

### 1. Read domain and decisions first

Read shared language and ADRs before judging structure.

Use domain terms from `CONTEXT.md`, and architecture terms from `knowledge/architecture-review-policy.md`.

### 2. Explore friction

Look for:

- shallow modules;
- missing seams;
- tests coupled to implementation;
- changes scattered across many callers;
- ADR conflicts or stale proposed decisions.

Apply the deletion test before calling something shallow.

### 3. Present candidates, not final designs

For each candidate:

```md
## Candidate: {name}

- Files/modules:
- Current friction:
- Deeper shape:
- Benefit:
  - Leverage:
  - Locality:
  - Testability:
- ADR interaction:
- Confidence: strong | worth exploring | speculative
```

End with one top recommendation.

### 4. Grill chosen candidate

When the user selects a candidate, switch to clarification:

- constraints;
- module name and public interface;
- what sits behind the seam;
- tests that should survive refactors;
- ADR or domain doc updates needed.

Do not write an ADR unless the ADR lifecycle criteria are met.

## Stop conditions

Stop and ask when:

- accepted ADRs conflict with the proposed direction;
- domain terms are unclear;
- the recommendation depends on product or ownership decisions;
- code access is insufficient.
