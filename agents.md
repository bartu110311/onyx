# Onyx — Instructions for AI Coding Agents

These instructions apply to AI coding agents working in this repository. Follow them before editing files.

## 1. Project identity and source of truth

- The project codename is **Onyx**.
- Onyx is an English vocabulary-learning application.
- Read `README.md`, `prd.md`, `design-system.md`, and `architecture.md` before making architectural or product-level changes.
- Treat these documents as the current project baseline.
- If code and documentation disagree, do not silently choose one. Identify the discrepancy and ask for clarification or propose a documented resolution.
- Do not import requirements from unrelated projects.

## 2. Product boundaries

Onyx is a vocabulary-learning app, not a general-purpose AI tutor.

The product loop is:

**Capture/search a word → save it with useful lexical data/context → practice → update deterministic review progress.**

AI may assist with generating reusable questions or learning content. It must not own the Learning Engine, answer evaluation, or spaced-repetition scheduling.

MVP priorities:
1. Personal dictionary and word details.
2. Vocabulary lookup and local persistence.
3. Flashcard 1 (four-choice questions).
4. Deterministic Learning Engine and review progress.
5. Reliable error, loading, and empty states.

Do not expand scope without approval. iOS release, full cloud sync, advanced analytics, grammar/listening modules, and a conversational tutor are outside the initial MVP.

## 3. Before coding

1. Inspect the repository structure and existing implementation.
2. Read the relevant documentation sections.
3. Identify the smallest complete change that satisfies the task.
4. Check existing naming, package, dependency-injection, and state-management conventions.
5. Identify affected interfaces and tests before editing.
6. If a requirement is ambiguous or a contract is missing, ask one focused question or state a conservative assumption before proceeding.

Do not overwrite existing project decisions or files merely to match a preferred template.

## 4. Kotlin and implementation standards

- Prefer Kotlin for application and domain logic.
- Keep code compatible with the repository's actual Kotlin/KMP configuration.
- Use Coroutines and Flow for asynchronous operations and observable streams where appropriate.
- Use Ktor Client for network access where the project has adopted it.
- Use `kotlinx.serialization` for typed serialization where applicable.
- Use SQLDelight/SQLite for local persistence if configured.
- Do not add a library for a task that can be solved cleanly with the standard library or an existing dependency.
- Do not introduce a new architectural framework without explaining why it is needed.
- Avoid unnecessary abstraction, speculative modules, and premature backend infrastructure.

## 5. Architecture rules

- UI code must not contain business rules or direct SQL/network implementation.
- Composables render state and emit user actions.
- ViewModels/presentation logic coordinate UI state and application use cases.
- Domain and Learning Engine logic must not depend on Compose, Android UI, SQLDelight, Ktor, or LLM SDKs.
- Repository interfaces belong at an appropriate domain/application boundary; concrete data adapters implement them.
- Keep platform-specific APIs behind platform adapters.
- Keep vocabulary providers and AI providers replaceable.
- Do not let LLM output mutate learning progress or scheduling state.

Respect existing architecture if it is already more mature than the proposed structure in `architecture.md`.

## 6. Learning Engine invariants

These are hard constraints:

- Scheduling and answer evaluation are deterministic application logic.
- The Learning Engine must work without an LLM.
- A question must have exactly one defensible correct answer.
- Flashcard 1 has four options: one correct answer and three plausible distractors.
- Distractors should be filtered using available metadata such as POS, CEFR level, and semantic compatibility.
- Reject or skip a question if its quality cannot be established; do not fill the option list with obviously unrelated words.
- Prevent duplicate submission from applying progress twice.
- Persist progress changes atomically.
- Do not invent final SM-2 parameters. Check the current implementation/specification or ask before changing the algorithm.

## 7. AI and external services

- Never place API keys or provider secrets in source code, mobile resources, committed configuration, tests, or logs.
- Mobile clients must not call paid LLM APIs using embedded provider credentials.
- Route hosted LLM requests through a backend when that service exists.
- Treat model output as untrusted.
- Require structured output, parse it into typed models, and validate every field.
- Handle timeouts, rate limits, malformed output, and provider outages.
- Cache accepted reusable questions where appropriate.
- Provide a non-AI fallback or skip invalid/unavailable questions.
- Do not claim a generated definition, CEFR level, or example is authoritative unless its source supports that claim.

## 8. UI and design rules

- Follow `design-system.md`.
- Onyx uses a custom UI; do not blindly substitute default platform styling.
- Centralize colors, typography, spacing, shapes, and other design tokens.
- Do not scatter magic styling values across screens.
- Every data-driven screen must handle loading, content, empty, and error states; add offline/stale states where relevant.
- Make selected, correct, and incorrect answer states distinguishable without color alone.
- Support text scaling and accessible semantics.
- Do not add decorative animation that delays the learning flow.

If a visual token is not specified, use a temporary centralized token and clearly label it as provisional. Do not present a guessed value as an approved design decision.

## 9. Code quality and scope

- Make the smallest complete change that solves the requested problem.
- Prefer complete, production-style implementations over pseudocode.
- Do not leave TODOs, placeholders, fake implementations, or unimplemented branches unless explicitly requested.
- Do not silently remove existing functionality.
- Validate external/user input and handle expected failures.
- Use meaningful names and keep functions focused.
- Avoid duplicate sources of truth.
- Do not add unrelated refactors to a feature task.
- Do not hardcode secrets, user data, or environment-specific values.

## 10. Testing requirements

For every behavior change:

- Add or update unit tests for domain logic.
- Test edge cases and failure paths, not only the happy path.
- Test Learning Engine scheduling and question validation independently from UI.
- Add repository/database tests for persistence or query changes.
- Add UI tests when user-visible state or interaction changes.
- Use deterministic fixtures for LLM/provider responses.
- Never require a live paid API in ordinary unit tests.

Run the relevant formatter, compiler, and tests when available. If a command cannot be run, say exactly what was not verified and why. Never claim tests passed unless they were executed successfully.

## 11. Dependency and build changes

Before adding or upgrading a dependency:

1. Check whether an existing dependency already solves the need.
2. Check compatibility with the project's Kotlin, Gradle, Android, and KMP versions.
3. Explain the benefit and maintenance cost.
4. Keep versions centralized according to the repository's existing convention.
5. Do not upgrade unrelated dependencies.

Do not invent Gradle plugin versions or assume a module exists. Inspect the repository first.

## 12. Shared contracts and team coordination

When changing a shared contract (DTO, database model, repository interface, navigation route, event, or API endpoint):

- Search for all consumers and producers.
- Update all affected implementations and tests in the same change where practical.
- Document the contract and any migration implications.
- Do not independently rename shared fields or change semantics.
- If work is split among teammates/agents, agree on the contract before parallel implementation.

Prefer additive, backward-compatible changes when practical.

## 13. Documentation and decision records

Update documentation when a change affects:

- Product scope or acceptance criteria.
- Architecture or module boundaries.
- Data models or API contracts.
- Learning Engine behavior.
- Design tokens or interaction patterns.
- Build/setup instructions.

For consequential decisions, create an Architecture Decision Record under `docs/adr/` using a numbered filename such as `0001-local-persistence.md`. Include context, decision, alternatives, and consequences.

Do not mark an open decision as settled merely because an implementation temporarily needs a value.

## 14. Agent task workflow

For each task, report:

1. **Understanding:** what behavior is being implemented.
2. **Plan:** files/modules likely to change.
3. **Implementation:** what changed and why.
4. **Validation:** exact build/test commands run and their outcomes.
5. **Limitations:** anything not verified, deferred, or dependent on an unresolved decision.

When asked to implement directly, do the work rather than returning only a tutorial. Keep the final summary concise but specific.

## 15. Git and repository hygiene

- Do not commit, push, publish releases, or modify remote repository settings unless explicitly instructed.
- Do not rewrite Git history.
- Do not commit secrets, local databases, build outputs, IDE state, or generated credentials.
- Keep changes scoped to the requested task.
- Before suggesting a commit, summarize the changed files and validation status.

## 16. Conflict resolution

If instructions conflict, use this order:

1. Explicit user instruction in the current task.
2. Existing project behavior and agreed shared contracts.
3. `prd.md` for product scope.
4. `architecture.md` for technical boundaries.
5. `design-system.md` for visual and interaction rules.
6. This file for agent workflow and coding conventions.

If the conflict affects product behavior, security, data loss, or architecture, stop and ask rather than guessing.

## Confirmed implementation decisions

- December 31 target: functional Android prototype.
- Android only before the deadline; no iOS implementation work in this milestone.
- Android UI: Jetpack Compose + Material 3 foundation with custom theme/components.
- Gradle modules: `:androidApp` and `:shared` only. `:shared` is KMP-oriented and contains portable domain/data/learning contracts; Android is the only required target now.
- Database: SQLDelight/SQLite. Networking: Ktor Client. JSON: kotlinx.serialization. Async: Coroutines/Flow/StateFlow.
- Provisional application ID: `com.onyx.app`.
- Android text-selection action to add selected text is mandatory P0; Share integration is optional P1.
- Manual in-app search is a fallback and test path.
- Free vocabulary providers only for now; provider remains replaceable and may omit CEFR/examples.
- LLM generation is on demand, with accepted questions cached. The provider is not selected yet. Never embed provider keys in the mobile app.
- Optional local laptop backend may proxy LLM requests. It is not required for app startup or local review.
- Repository is private and no license is selected; do not add a LICENSE file.

When in doubt, follow `architecture.md`, `docs/coding-contracts.md`, and the latest ADRs. Do not treat optional backend/AI work as a reason to delay the required local-first feature loop.
