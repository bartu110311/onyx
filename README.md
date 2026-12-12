# Onyx

**Onyx** is an offline-first English vocabulary-learning app. It helps learners capture unfamiliar words while reading, build a personal dictionary, and review vocabulary through structured practice without interrupting their reading flow.

> **Project status:** Prototype foundation / implementation-ready decisions. This repository contains project contracts and planning documents; it is not yet a verified, buildable Gradle project.

## Product principles

- **Capture without breaking flow:** make it easy to save a word from another app.
- **Vocabulary first:** reliable definitions, CEFR metadata, examples, and preserved context are the foundation.
- **Practice, not an AI tutor:** AI may help generate reusable practice questions and learning content; it does not own the learning process.
- **Offline-first:** the personal dictionary and core review experience should remain useful without a network connection.
- **Deterministic learning logic:** scheduling, grading, and review state belong to the Learning Engine, not to an LLM.
- **Modular implementation:** keep platform integration, data access, vocabulary services, question generation, and learning logic separable.

## Documentation

| File | Purpose |
|---|---|
| [`prd.md`](prd.md) | Product requirements, MVP scope, user flows, acceptance criteria, and non-goals |
| [`design-system.md`](design-system.md) | UI principles, visual foundations, components, states, and accessibility |
| [`architecture.md`](architecture.md) | Proposed technical architecture, modules, data flow, persistence, and integrations |
| [`agents.md`](agents.md) | Instructions and operating rules for AI coding agents and contributors |
| [`docs/coding-contracts.md`](docs/coding-contracts.md) | Shared Kotlin, package, state, error, and testing conventions |
| [`docs/team-workflow.md`](docs/team-workflow.md) | Two-developer and AI-agent collaboration workflow |
| [`docs/roadmap.md`](docs/roadmap.md) | December 1–31 prototype milestones and acceptance criteria |
| [`docs/api-contracts.md`](docs/api-contracts.md) | Shared code contracts and future API conventions |
| [`docs/database-schema.md`](docs/database-schema.md) | Proposed local SQLite schema and migration guidance |
| [`docs/adr/`](docs/adr/README.md) | Architecture Decision Records and template |

## Current technical direction

- Kotlin-first, with Kotlin Multiplatform as the preferred shared-code direction.
- Jetpack Compose for the Android UI; keep the shared core platform-independent for a later iOS port.
- Ktor Client for networking.
- `kotlinx.serialization` for typed serialization.
- Kotlin Coroutines and Flow for asynchronous work and observable state.
- SQLite through SQLDelight for local persistence, selected for a practical future KMP/iOS path.
- A development-only laptop backend may provide the LLM proxy; the app connects to its configurable LAN address. A hosted backend, accounts, and sync are deferred.

The first milestone is a small, working Android-first prototype. Cross-platform foundations should avoid unnecessary Android-only coupling, but the MVP must not be delayed by implementing iOS prematurely.

## Current status and open decisions

The product and initial architecture decisions are recorded in the decision lock below. Still open: exact free vocabulary provider(s), final database schema details, SM-2 variant/grading policy, distractor-validation thresholds, and visual token values. No production backend, accounts, sync, or iOS target is part of the December deliverable.

See the relevant sections in the documentation before making assumptions. Update the docs when a decision is made.


## Decision lock — 1 December 2026

- **December deliverable:** functional Android prototype, not a static mock-up.
- **Required loop:** Android text selection → Android text-selection action labelled “Add to Onyx” (or equivalent) → lookup → save locally → vocabulary list/detail → four-option review → deterministic grading and persisted progress.
- **Capture:** Android text-selection/context-menu integration is P0. Android Share integration is P1 only if time permits. Manual in-app search remains a fallback and test path.
- **UI:** Jetpack Compose + Material 3 foundation with a custom Onyx visual identity.
- **Portability:** Android ships first. Keep domain, learning logic, repository contracts, networking contracts, and database access KMP-friendly; do not build or ship iOS before the deadline.
- **Persistence:** SQLDelight/SQLite.
- **Networking:** Ktor Client + kotlinx.serialization + Coroutines/Flow.
- **Gradle shape:** one Android app module plus one small KMP shared-core module. Do not split the shared core into multiple Gradle modules during the prototype.
- **Backend:** no required production backend. A separate, optional development-only laptop backend may proxy LLM calls and keep provider keys off the phone. Configure its base URL per developer/device; never hardcode a LAN IP.
- **LLM:** generate on demand when a review question is needed, validate locally/server-side, and cache accepted questions. The LLM never grades answers or changes progress. Provider is replaceable and not selected yet.
- **Dictionary:** free/no-cost providers only for now; isolate providers behind an interface and tolerate missing CEFR/examples.
- **License:** undecided; repository is private for now. Do not add a license file until explicitly decided.
- **Application ID:** provisional `com.onyx.app`; codename only, can change before release.

See `docs/adr/0001-android-first-shared-core.md` and `docs/adr/0002-development-llm-proxy.md`.
