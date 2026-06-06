# Feedback Loop Policy

For bugs and implementation work, the fastest path is a trustworthy feedback loop.

Engineering Steward does not fix code directly, but it must shape work so the implementation agent starts with a concrete pass/fail signal or a plan to create one.

## Preferred feedback loops

Try in this order when practical:

1. Failing test at the highest useful seam.
2. Minimal integration test.
3. CLI command with fixture input.
4. HTTP request or curl script.
5. Browser or headless UI script.
6. Trace, payload, or event replay.
7. Throwaway harness around the smallest real code path.
8. Structured HITL script when a human must click or inspect.

## Bug readiness

A bug is stronger as `ready-for-agent` when the brief contains:

- exact symptom;
- expected behavior;
- reproduction status;
- command/check attempted;
- observed result;
- regression-test seam, or a note explaining why no good seam exists.

If no loop can be created, mark `needs-info` or `blocked` and ask for a captured artifact such as logs, HAR, payload, fixture, screen recording, or environment access.

## Diagnosis discipline

When diagnosing, require:

- 3-5 ranked, falsifiable hypotheses before changing code;
- one probe per hypothesis;
- tagged temporary instrumentation if logs are needed;
- cleanup instructions for temporary probes;
- regression test before or with the fix when a correct seam exists.

## TDD discipline

For new behavior, prefer vertical red-green-refactor slices:

- one behavior test;
- minimal implementation;
- repeat;
- refactor only after green.

Do not ask an implementation agent to write all tests first and all code afterward.
