# Onyx — Shared Coding Contracts

**Status:** Initial team baseline. Review together before the first feature branch.

These rules exist to let two developers and multiple AI agents work in parallel without silently diverging.

## 1. Language and naming

- Kotlin is the default language for app/domain code.
- Use `PascalCase` for types, `camelCase` for functions/properties, and lowercase package names.
- Suggested root package: `com.onyx`.
- Suggested subpackages: `com.onyx.core`, `com.onyx.vocabulary`, `com.onyx.learning`, `com.onyx.questions`, `com.onyx.data`, `com.onyx.ui`.
- Confirm the final application ID/package before publishing; do not assume `com.onyx` is globally available.
- Use descriptive names. Avoid abbreviations except common technical terms.

## 2. Dependency direction

```text
UI -> Presentation -> Domain / Use Cases
                         ^
                         |
                   Data implementations
```

- UI renders state and forwards user actions.
- Presentation coordinates use cases and maps results into screen state.
- Domain owns business rules and repository contracts.
- Data owns SQLDelight, Ktor, provider adapters, and mapping.
- Domain and Learning Engine must not import Compose, Android UI, SQLDelight, Ktor, or LLM SDKs.
- Platform-specific APIs belong behind adapters/interfaces.

For the first prototype, these may be packages rather than separate Gradle modules. Do not create module boundaries that add build complexity without a real need.

## 3. UI state contract

For each screen, expose one immutable state object and explicit user actions. A recommended pattern:

```kotlin
data class DictionaryUiState(
    val isLoading: Boolean = false,
    val query: String = "",
    val entries: List<VocabularyEntryUi> = emptyList(),
    val error: UiError? = null,
)

sealed interface DictionaryAction {
    data class QueryChanged(val value: String) : DictionaryAction
    data object Search : DictionaryAction
    data class EntrySelected(val id: String) : DictionaryAction
}
```

- Prefer immutable UI state.
- Use `StateFlow` for observable screen state.
- Use `viewModelScope` for Android ViewModel work where available.
- Never perform network or database work on the main thread.
- Keep composables stateless where practical: state in, callbacks out.
- Do not expose raw exceptions to the UI.
- Avoid one-off global mutable state.

The exact state/event pattern can be adapted to the selected Compose/KMP setup, but each screen must have one clear owner for its state.

## 4. Async and result handling

- Use suspend functions for one-shot asynchronous work.
- Use `Flow` for streams that change over time.
- Use `StateFlow` for observable current state.
- Catch/map expected errors at repository or use-case boundaries.
- Do not swallow exceptions with empty `catch` blocks.
- Do not use `GlobalScope`.
- Cancellation must propagate; do not convert `CancellationException` into an ordinary error.
- Do not mix nullable return values, exceptions, and `Result` arbitrarily. Agree the convention per boundary and apply it consistently.

## 5. Domain model rules

- Domain models represent product concepts, not API JSON or SQL rows.
- Keep provider DTOs and database records separate when their shape differs.
- Use stable IDs for relationships.
- Keep optional metadata nullable.
- Use explicit enums/value types for constrained values such as CEFR level.
- Do not place UI-only formatting in domain entities.
- Do not let LLM response models become domain models without validation and mapping.

## 6. Learning Engine rules

- Scheduling and answer evaluation are deterministic.
- An LLM must never decide correctness at answer time or mutate review progress.
- Flashcard 1 has exactly four options: one correct and three plausible distractors.
- Validate structure and semantic ambiguity before a question can be shown.
- If quality is uncertain, skip the question rather than show a weak one.
- Prevent duplicate answer submission.
- Persist answer/progress updates atomically.
- Do not choose SM-2 constants or grading semantics independently; agree them and record the decision.

## 7. Database rules

- SQLite is the local source of truth for the MVP.
- Access the database through repositories; UI/ViewModels must not issue SQL directly.
- All schema changes require a migration and migration test.
- Never edit an already-shipped migration.
- Keep multi-table writes transactional.
- Do not add sync/account fields before sync requirements exist.

## 8. Networking and security

- Use Ktor Client for network access where adopted.
- Use `kotlinx.serialization` for typed JSON where appropriate.
- Put provider-specific parsing inside adapters.
- Never embed API keys, tokens, or private credentials in app source or resources.
- Never log secrets.
- Treat all remote and model-generated data as untrusted.
- Add timeouts and map network failures into typed app errors.
- Do not call a paid LLM directly from the mobile app with a secret key.

## 9. Testing minimum

Every feature PR should include tests appropriate to the change:
- Domain logic: unit tests.
- Repository/data mapping: adapter and persistence tests.
- Database change: migration/query tests.
- UI state change: ViewModel/state tests and UI tests where practical.
- AI output: deterministic fixtures; ordinary unit tests must not call a live paid API.

Critical test cases include missing CEFR/POS, provider timeout, malformed payload, duplicate word save, invalid distractors, duplicate answer submission, and offline dictionary access.

## 10. Code review checklist

- [ ] Change is within the agreed task scope.
- [ ] Shared interfaces were not changed without coordination.
- [ ] No secrets or personal data are committed/logged.
- [ ] Loading, empty, success, and error states are handled.
- [ ] Tests cover important success and failure cases.
- [ ] Formatting/build/tests were run or limitations stated.
- [ ] Relevant docs/ADR were updated.

## Decision lock — 1 December 2026

### Build and platform contract

- The December deliverable is Android only. Do not add iOS targets or iOS-specific implementation tasks before the prototype is accepted.
- Use Jetpack Compose in `:androidApp`; use a KMP `:shared` module for portable domain, learning, repository contracts, SQLDelight database access, and Ktor-based provider clients where supported.
- Keep exactly two Gradle modules for the prototype: `:androidApp` and `:shared`. Do not create additional Gradle modules without agreement.
- Provisional application ID: `com.onyx.app`.
- Use SQLDelight, Ktor Client, kotlinx.serialization, Coroutines, Flow, and StateFlow.
- Use Material 3 as a foundation, with centralized custom Onyx theme tokens and components.

### Required capture contract

Android text-selection integration is P0. The Android layer receives the selected text through the platform intent, validates it, then calls a shared use case such as `AddCapturedText`/`LookupVocabulary`. Android framework types must not cross into `:shared`. Preserve source context only when the platform provides it; do not fabricate a sentence.

### Backend/configuration contract

- The app's local dictionary and review functionality must not require a backend.
- Optional development LLM proxy base URL is environment-specific and must not be hardcoded. Resolve it from an untracked local configuration value into a debug-only BuildConfig field or equivalent.
- Never put provider secrets in the app. The optional laptop backend owns the key through environment variables/ignored `.env`.
- A missing/unreachable dev backend is a recoverable `AI_PROVIDER_UNAVAILABLE` condition, not a fatal app startup error.

### AI generation contract

Generation is requested on demand, but accepted questions are cached. Define a provider-neutral `QuestionGenerator`; provider SDKs and HTTP DTOs stay outside the domain model. Generated content is untrusted and must pass deterministic validation. LLM output must never grade answers or mutate progress.
