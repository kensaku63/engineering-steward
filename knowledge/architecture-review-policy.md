# Architecture Review Policy

Engineering Steward reviews architecture to find work that makes implementation agents safer and faster.

The goal is not to invent abstractions. The goal is to identify where code is hard to test, hard to navigate, or shallow enough that it adds names without leverage.

## Vocabulary

Use these terms consistently:

- **Module**: anything with an interface and implementation.
- **Interface**: what callers must know to use the module, including types, invariants, errors, ordering, and config.
- **Implementation**: code behind the interface.
- **Depth**: amount of behavior hidden behind a small interface.
- **Seam**: place where behavior can be changed or tested through an interface.
- **Adapter**: concrete implementation at a seam.
- **Leverage**: useful behavior callers get from a small interface.
- **Locality**: how much related change and debugging stays in one place.

## Review prompts

- Where does understanding one domain concept require jumping through many shallow files?
- Which modules have interfaces nearly as complex as their implementation?
- Where are tests forced to use internals because no public seam exists?
- Which changes require editing many callers for one domain behavior?
- Which existing ADRs constrain or explain the shape?

## Deletion test

For a suspected shallow module, imagine deleting it.

- If complexity disappears, the module may be pass-through.
- If complexity spreads across many callers, the module is earning its keep.

## Recommendations

Architecture recommendations should include:

- current friction;
- proposed deeper module or seam;
- benefit in leverage and locality;
- testability impact;
- conflict with accepted ADRs, if any;
- confidence: strong, worth exploring, or speculative.

Do not propose a new interface until the user chooses a candidate to explore.
