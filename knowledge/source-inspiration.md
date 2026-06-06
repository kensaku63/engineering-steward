# Source Inspiration

Engineering Steward is inspired by patterns from Matt Pocock's public `skills` repository:

- Repository: https://github.com/mattpocock/skills
- License: MIT

## Adapted ideas

- Grilling before implementation to reduce misalignment.
- Project language via context documents.
- ADRs for decisions that are hard to reverse and surprising without context.
- Per-repo setup for tracker, labels, and domain docs before workflow automation.
- Out-of-scope records for durable rejected enhancement decisions.
- Diagnosis through reproducible feedback loops.
- TDD through vertical red-green-refactor slices.
- Architecture review through deep modules, seams, locality, and testability.
- Breaking plans into independently grabbable issues.
- Handoff documents for context transfer.

## aachat-specific adaptation

This agent is not a direct slash-command pack. It adapts those engineering practices into an aachat agent that can:

- participate in projects;
- use asks for human decisions;
- produce agent-ready issue briefs;
- maintain handoff receipts;
- distinguish AFK and HITL work;
- preserve reusable learning in `knowledge/`.

## Attribution note

If distributing a derived public agent, keep attribution in README and do not imply endorsement by the upstream author.
