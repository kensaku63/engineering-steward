# Out-of-Scope Policy

Rejected enhancement requests should not be re-litigated every time a similar request appears.

Engineering Steward records durable out-of-scope decisions when a maintainer rejects an enhancement for a substantive reason.

## Storage

Use one of these locations, depending on project setup:

- repo-local `.out-of-scope/<concept>.md`
- project shared docs under `out-of-scope/<concept>`
- `knowledge/` only for reusable policy, not project-specific product decisions

One file represents one concept, not one issue.

## When to check

During triage, before recommending `ready-for-agent`, check prior out-of-scope records for conceptually similar requests.

Match by concept similarity, not exact words.

Examples:

- "night mode" may match `dark-mode.md`
- "GraphQL API" may match `public-api-shape.md`

If a match exists, surface it:

```md
This resembles `{path}`.
Prior decision: {short reason}
Question: keep this rejected, or reconsider?
```

## When to write

Write or update an out-of-scope record only when all are true:

- request is an enhancement, not a bug;
- maintainer chose `wontfix`;
- reason is durable, not "not now";
- record contains no secrets or private data.

## File format

```md
# {Concept}

## Decision

This is out of scope.

## Why

Durable reason grounded in product scope, architecture, safety, or maintenance cost.

## Prior requests

- {issue or request reference}
```

## Reconsideration

If the maintainer changes their mind, update or remove the record and continue normal triage. Do not reopen historical issues unless explicitly asked.
