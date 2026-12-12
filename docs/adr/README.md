# Onyx — Architecture Decision Records

ADRs capture consequential technical decisions and why they were made.

## When to write one
Use an ADR for decisions that materially affect technology, module boundaries, persistence, API contracts, synchronization, security, provider integration, or Learning Engine compatibility. Minor implementation details do not need an ADR.

## Naming
Use sequential zero-padded filenames: `0001-short-decision-title.md`, `0002-another-decision.md`.

Never reuse numbers or renumber accepted records. Supersede an old decision with a new ADR.

## Status
- **Proposed** — under discussion; not binding.
- **Accepted** — agreed and current.
- **Rejected** — considered and not selected.
- **Superseded** — replaced by a later ADR; link it.

## Workflow
1. Describe context and constraints.
2. List realistic options and trade-offs.
3. State the decision and consequences.
4. Get agreement from the responsible team members.
5. Mark Accepted only after agreement.
6. Update related docs and code.
7. If it changes, create a new ADR that supersedes the old one.

Copy [0000-template.md](0000-template.md) and use the next available number.


## Accepted decisions

- [0001 — Android-first app with a portable shared core](0001-android-first-shared-core.md)
- [0002 — Optional laptop-hosted development LLM proxy](0002-development-llm-proxy.md)
