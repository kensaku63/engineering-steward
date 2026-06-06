---
name: tdd-slice
description: 新機能や修正を、public behavior を検証する red-green-refactor の縦切り slice に整える skill。Use when planning implementation with tests, converting a PRD into test-first work, or preventing horizontal test/code batches.
---

# TDD Slice

実装 agent に、まとめてテストを書かせず、1 behavior ずつ red-green-refactor で進める brief を渡す。

## References

- `knowledge/feedback-loop-policy.md`
- `knowledge/domain-doc-policy.md`
- `knowledge/issue-readiness-rubric.md`
- relevant project test conventions

## Principles

- Tests verify behavior through public interfaces.
- Tests should survive internal refactors.
- One test should prove one behavior.
- Do not test private implementation details unless no public seam exists and that risk is explicit.
- Never refactor while red.

## Process

### 1. Identify public behavior

Extract:

- user-visible capability;
- public interface or highest useful seam;
- behaviors worth testing;
- behaviors explicitly out of scope.

Ask a human only when the public behavior or priority is a product/design decision.

### 2. Define vertical cycles

For each cycle:

```md
Cycle N:
- Behavior:
- RED: failing test to write:
- GREEN: minimal behavior expected:
- Refactor check:
- Verification command:
```

Each cycle should produce a demonstrable improvement.

### 3. Guard against horizontal slicing

Do not create a plan like:

- write all tests;
- implement all backend;
- implement all frontend;
- refactor at the end.

Instead, make the first tracer bullet prove the path end-to-end.

### 4. Add test quality notes

Name:

- similar tests in the project;
- dependencies that should not be mocked unless necessary;
- external systems that need fakes or fixtures;
- likely flaky areas.

## Output

```md
## TDD Implementation Brief

### Target behavior

### Public seam

### Test cycles

### Acceptance criteria

### Verification

### Out of scope

### Risks
```
