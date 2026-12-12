# Onyx — Technical Architecture

**Status:** Proposed architecture baseline. The Android-first MVP should remain smaller than the eventual platform architecture.  
**Primary direction:** Kotlin-first, offline-first, modular application.

---

## 1. Architecture goals

- Deliver a working Android prototype quickly.
- Keep core learning logic independent from UI and network providers.
- Make local vocabulary and review state durable.
- Preserve a reasonable path to iOS through Kotlin Multiplatform and isolated platform-specific integrations.
- Keep external API and LLM credentials off-device.
- Make network-dependent features replaceable and testable.

## 2. Technology direction

| Concern | Current direction | Status |
|---|---|---|
| Main language | Kotlin | Preferred |
| Shared-code strategy | Kotlin Multiplatform (KMP) | Preferred direction; validate MVP setup |
| UI | Compose Multiplatform / custom Compose UI | Preferred |
| Networking | Ktor Client | Selected direction |
| Serialization | `kotlinx.serialization` | Selected direction |
| Async/reactive state | Coroutines + Flow | Selected direction |
| Local database | SQLite via SQLDelight | Preferred |
| Backend | Kotlin + Ktor Server | Future option |
| Authentication | Firebase Auth or equivalent | Deferred |
| Cloud runtime | Cloud Run or equivalent | Deferred |
| Cloud database | PostgreSQL / Cloud SQL | Deferred |
| Object storage | Cloud Storage or equivalent | Deferred |
| Push notifications | FCM or equivalent | Deferred |

Do not add every future service to the MVP. The local application loop comes first.

## 3. High-level system

```text
┌─────────────────────────────────────────────────────┐
│                    Onyx Mobile App                   │
│                                                     │
│  UI (Compose)                                       │
│    │                                                │
│  ViewModels / Presentation State                    │
│    │                                                │
│  Use Cases / Application Services                   │
│    ├───────────────┬───────────────────┐             │
│    │               │                   │             │
│  Learning       Vocabulary          Repositories    │
│  Engine         Services                │             │
│    │               │                   │             │
│    └───────────────┴───────────┬───────┘             │
│                                │                     │
│                       Local Data (SQLite)            │
│                         SQLDelight                   │
│                                                     │
│  Platform adapters: text/share capture, lifecycle  │
└───────────────────────────┬─────────────────────────┘
                            │ HTTPS (when required)
                            ▼
                 ┌──────────────────────┐
                 │ Future Onyx Backend  │
                 │ Ktor Server          │
                 ├──────────────────────┤
                 │ Auth / Sync API      │
                 │ Vocabulary proxy    │
                 │ AI orchestration    │
                 │ Question validation │
                 │ Shared question bank │
                 └──────────┬───────────┘
                            │
              ┌─────────────┴──────────────┐
              ▼                            ▼
      Vocabulary provider             LLM provider(s)
```

The backend portion is a future boundary, not a requirement to deploy before the first local prototype.

## 4. Suggested module boundaries

A simple multi-module layout can evolve as the codebase grows. Avoid creating empty modules solely for architectural appearance.

```text
onyx/
├── README.md
├── prd.md
├── design-system.md
├── architecture.md
├── agents.md
├── settings.gradle.kts
├── build.gradle.kts
├── gradle/
├── composeApp/                 # Compose application entry point and UI
├── shared/                     # KMP shared application logic (if enabled)
│   ├── domain/                 # Entities, value objects, repository contracts
│   ├── data/                   # Repository implementations and data mapping
│   ├── learning/               # Learning Engine and scheduling
│   ├── vocabulary/             # Lookup, normalization, vocabulary models
│   └── questions/              # Question models, validation, selection
├── androidApp/                 # Android-specific entry point/adapters, if separated
├── iosApp/                     # Later; platform-specific iOS integration
└── backend/                    # Later Ktor service; not required for local MVP
```

The exact Gradle module layout should follow the actual KMP template and team experience. A package-based structure inside one application module is acceptable for the earliest prototype if it preserves dependency direction.

## 5. Dependency rules

Use a one-directional dependency flow:

- UI depends on application/domain interfaces.
- Application/use cases coordinate domain operations.
- Domain and Learning Engine do not depend on Compose, Android UI, SQLDelight, Ktor, or an LLM SDK.
- Data implementations satisfy repository interfaces.
- Platform-specific code is isolated behind interfaces or `expect`/`actual` only where KMP requires it.
- AI provider integrations are isolated behind a backend/provider abstraction.

Do not put business rules in composables or ViewModels.

## 6. Core domain concepts

These are conceptual entities; they are not a finalized database schema.

### VocabularyEntry
- Stable local identifier.
- Headword / normalized lookup key.
- Optional part of speech.
- One or more definitions/senses.
- Optional CEFR level.
- Example sentences.
- Source/provider metadata.
- User-captured context.
- Created/updated timestamps.

### Question
- Stable identifier.
- Target vocabulary entry.
- Question type and prompt.
- Four options for Flashcard 1.
- Correct option identifier.
- Source (curated, generated, or other).
- Validation status/version.
- Creation timestamp.

### LearningProgress
- Vocabulary entry identifier.
- Learning status.
- Review count / lapse count as required by the chosen algorithm.
- Ease/difficulty data as required by the chosen algorithm.
- Last-reviewed timestamp.
- Next-review timestamp.
- Algorithm version.

Persist the algorithm version so future scheduling changes can be migrated or interpreted safely.

## 7. Local data and offline-first behavior

SQLite is the source of truth for the local MVP.

- Save vocabulary locally after successful lookup and user confirmation.
- Read dictionary lists and review queues from local storage.
- Store accepted question content locally.
- Persist progress transactionally with answer evaluation.
- Do not require a successful network call to open the dictionary or review already-cached content.
- Distinguish “not found” from “could not reach provider”.
- Keep remote source metadata so content can be refreshed or traced.

SQLDelight is the preferred SQLite integration because it supports typed queries and KMP-oriented use. Confirm compatibility with the chosen KMP/Compose setup before locking versions.

## 8. Vocabulary lookup flow

```text
User enters/selects word
        │
        ▼
Normalize input
        │
        ▼
Check local vocabulary/cache
        │
        ├── usable local data ──► show result
        │
        ▼
Call vocabulary repository/provider
        │
        ├── success ──► map + validate response
        │                  │
        │                  ▼
        │              show details
        │                  │
        │             user saves
        │                  │
        │                  ▼
        │             persist locally
        │
        └── failure ──► recoverable error / retry
```

Normalization must not destroy meaningful multi-word expressions. Define behavior for punctuation, casing, whitespace, inflections, and phrases.

Vocabulary provider selection remains open. Evaluate coverage, quality, CEFR availability, licensing, rate limits, and cost before choosing.

## 9. Learning Engine flow

```text
Review requested
      │
      ▼
Load new/due vocabulary from local DB
      │
      ▼
Find valid question for selected entry
      │
      ├── valid question ──► present to UI
      │
      └── no valid question ──► skip / request generation
                                  │
                                  ▼
                         validate generated item
                                  │
                         accepted? ── yes ──► store/use
                                  │
                                  no
                                  ▼
                                skip
      │
      ▼
User answers
      │
      ▼
Deterministic answer evaluation
      │
      ▼
Update LearningProgress + next review time
      │
      ▼
Persist transactionally
```

The exact selection policy and SM-2 parameters must be specified and tested before the engine is considered complete.

### Learning Engine invariants

- Review scheduling is deterministic for the same state and input.
- LLM output cannot directly modify progress.
- A question's answer key is fixed before it is presented.
- A question with invalid or ambiguous options is never shown.
- Progress updates are atomic.
- A duplicate submission must not apply the same review twice.

## 10. Distractor generation and validation

For Flashcard 1, three distractors must be plausible but incorrect.

Candidate filters may include:

- Same part of speech where applicable.
- Similar CEFR level or difficulty.
- Semantic relationship/compatibility.
- No duplicate or near-duplicate options.
- No option that is also a valid meaning of the target in the displayed context.
- No accidental clue from option length, formatting, or grammatical mismatch.

A validator should reject malformed, ambiguous, duplicate, or semantically defensible-as-correct distractors. Start with conservative rules and a test set of representative words. Do not assume an LLM's confidence statement proves correctness.

## 11. AI service boundary

The mobile app should not call a paid LLM provider directly with a secret key.

Future backend responsibilities:

1. Accept a constrained question-generation request.
2. Validate input and enforce quotas.
3. Select a configured LLM provider through an interface.
4. Request structured output.
5. Parse and validate the response.
6. Persist accepted questions in a reusable question bank.
7. Return a typed result or a recoverable failure.

Example conceptual interface:

```kotlin
interface QuestionGenerator {
    suspend fun generate(request: QuestionGenerationRequest): Result<GeneratedQuestion>
}
```

The exact DTO fields and API contract must be defined before implementation. Do not treat this illustrative interface as a finalized contract.

### Provider strategy

- Keep provider selection configurable on the backend.
- Gemini Flash was discussed as an initial low-latency/cost candidate.
- OpenAI was discussed as a comparison candidate.
- No provider is locked by this document.
- Measure output validity, latency, cost, and question quality on a fixed evaluation set.

## 12. Future synchronization architecture

Cloud sync is deferred until the local experience is validated.

The previously discussed direction for a future sync system is:

- Backend-managed identity/authentication.
- PostgreSQL as the canonical server-side relational store.
- Local writes recorded through an outbox.
- Client synchronization using cursors/versions.
- Explicit conflict resolution.
- Server-managed AI keys and question-bank content.

Do not implement a complex sync engine without defined product requirements. Before sync work begins, specify deletion semantics, conflict policy, device identity, retry behavior, and migration/version rules.

## 13. Error handling and observability

Use typed domain/data errors rather than exposing raw provider exceptions to UI.

At minimum distinguish:

- Invalid input.
- Word not found.
- Provider/network unavailable.
- Rate limited.
- Malformed provider response.
- Local persistence failure.
- No valid question available.
- AI generation unavailable.
- Generated question rejected.

Logs should be useful for debugging but must not contain API keys or unnecessary user-captured text. Add structured diagnostics when backend work begins.

## 14. Testing strategy

### Unit tests
- Input normalization.
- Vocabulary response mapping.
- Distractor filtering and validation.
- Question schema validation.
- Learning Engine selection and scheduling.
- Answer evaluation.
- Duplicate-answer protection.

### Data tests
- SQLDelight queries and migrations.
- Repository behavior for cache hit/miss.
- Transactional progress updates.
- Persistence across restart.

### Integration tests
- Vocabulary provider adapter with mocked HTTP responses.
- LLM adapter and malformed-output handling.
- End-to-end review loop using deterministic fixtures.

### UI tests
- Dictionary empty/content/error states.
- Word detail with missing optional metadata.
- Four-option review and answer feedback.
- Offline behavior.

## 15. Security and configuration

- Never commit API keys, access tokens, signing credentials, or private endpoints.
- Use local untracked configuration or environment-based secrets for development.
- The mobile app must not contain an LLM provider secret.
- Restrict backend generation endpoints with authentication/quotas when deployed.
- Validate all external data before storage or display.
- Keep dependencies minimal and update them deliberately.

## 16. Deferred architecture decisions

- Final KMP module topology and Gradle plugin versions.
- Vocabulary API and licensing.
- Final SQL schema and migration strategy.
- Exact Learning Engine algorithm and grading model.
- Android text-selection/share integration.
- AI provider, model, hosting, and generation API contract.
- Authentication and account model.
- Sync conflict resolution and deletion behavior.
- Analytics, crash reporting, and operational monitoring.

## Decision lock — 1 December 2026

The following decisions are approved for the December prototype and supersede earlier tentative alternatives in this document.

### Selected implementation shape

| Concern | Decision |
|---|---|
| Delivery | Android only by Dec 31 |
| Android UI | Jetpack Compose; Material 3 primitives with custom Onyx theme/components |
| Shared code | Kotlin Multiplatform shared-core module, Android target first; no iOS target required for this milestone |
| Gradle modules | `:androidApp` and `:shared` only; keep `:shared` package-organized rather than splitting it further |
| Local database | SQLite through SQLDelight, with schema/query code kept in shared core where supported |
| HTTP | Ktor Client |
| JSON | kotlinx.serialization |
| Async | Coroutines, Flow, StateFlow |
| App package/application ID | Provisional `com.onyx.app` |
| License | Undecided; do not create a LICENSE file yet |

Jetpack Compose is chosen over Compose Multiplatform for the December UI because Android is the only target and the team prioritizes delivery speed. The shared core—not the UI—is the portability boundary. Do not put business logic in Android-only classes.

### Proposed repository layout

```text
onyx/
├── androidApp/                 # Android entry point, Compose UI, Android adapters
│   └── src/main/java/com/onyx/app/
│       ├── capture/            # ACTION_PROCESS_TEXT / selection integration
│       ├── navigation/
│       ├── ui/                 # screens, components, theme
│       └── di/                 # lightweight dependency wiring
├── shared/                     # KMP shared core; Android target first
│   └── src/commonMain/kotlin/com/onyx/
│       ├── domain/              # entities, value objects, repository contracts
│       ├── vocabulary/          # lookup use cases and provider abstractions
│       ├── learning/            # deterministic review/scheduling logic
│       ├── questions/           # question models and validators
│       ├── data/                # repositories, mappings, provider adapters
│       └── config/              # portable configuration contracts
│   └── src/commonTest/          # portable unit tests
├── dev-backend/                 # optional local-only LLM proxy; separate runtime
├── docs/
├── gradle/
└── ...
```

Keep the project to these two Gradle modules initially. `dev-backend/` is not an Android/Gradle module and must not be required to build or run the local app.

### Required text-selection capture

Implement Android's text-processing integration (normally an `ACTION_PROCESS_TEXT` activity/intent filter) so that selecting text in a compatible Android app exposes an Onyx action. The receiving activity must validate the incoming text, handle missing/oversized/multi-word selections safely, and route the user into the add/lookup flow. This integration is P0 and must be tested on a physical Android device because app support and chooser behavior vary. Do not promise that every Android app exposes the same selection actions.

Android Share integration is P1. Manual in-app search is retained as a fallback.

### Optional laptop development backend

- The Android app's local dictionary and review loop must work with the backend stopped.
- A separate development backend may expose a small versioned endpoint for question generation, e.g. `POST /dev/v1/questions/generate` (final request/response schema must be agreed before implementation).
- The backend runs on the developer laptop and binds to `0.0.0.0` for LAN testing; the phone and laptop must be on the same trusted Wi-Fi/LAN. The developer must allow the chosen port through the laptop firewall on private networks only.
- The app's development base URL is configured per machine/device (e.g. via an untracked `local.properties` value mapped to a BuildConfig field). Never commit a personal LAN IP, API key, or `.env` file.
- The backend reads provider keys from environment variables or an ignored local `.env` file. The mobile app never receives the LLM provider key.
- Emulator networking and physical-device networking differ. Document separate local URLs in setup instructions; do not assume `localhost` on the phone means the laptop.
- This is a development convenience, not production security architecture. Do not expose the service to the public internet.

A lightweight Python FastAPI service is the recommended development backend because it is quick to stand up and keeps LLM SDK/provider choices outside the mobile app. It is optional and must remain independently runnable. If time is insufficient, disable AI generation rather than block the app.

### Dictionary and AI policy

- Start with free/no-cost vocabulary sources; provider choice remains open pending a quick coverage/licensing/rate-limit check.
- Keep `VocabularyProvider` behind a replaceable interface. CEFR and examples are nullable/availability-aware; never invent missing lexical data.
- Generate questions on demand when review needs one (the team's selected behavior), but cache accepted questions locally by entry + generation/prompt version to avoid repeat cost and latency.
- LLM output is a candidate only. Validate structure, four unique options, correct-option membership, and distractor quality before storage/display.
- The app grades answers and updates progress deterministically. LLM availability is not required for review; use existing cached or fixture questions and otherwise skip unavailable items.
- Keep a provider-neutral `QuestionGenerator` contract. Select an actual LLM provider only after checking current free-tier limits, structured-output support, and pricing.
