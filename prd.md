# Onyx — Product Requirements Document

**Document status:** Draft baseline for MVP planning  
**Product codename:** Onyx  
**Product category:** English vocabulary-learning application  
**Initial delivery target:** First working prototype in approximately one month  
**Initial platform priority:** Android-first; architecture should preserve a practical iOS path

---

## 1. Product vision

Onyx helps people learn English vocabulary encountered during everyday reading. A learner should be able to select an unfamiliar word in another application, save it to Onyx, and later review it through focused practice.

The central promise is:

> **Save words while reading. Learn them later through deliberate, contextual practice.**

Onyx is not intended to interrupt reading with a tutor or force the learner into a long lesson. It is a modular vocabulary system built around a personal dictionary and a Learning Engine.

## 2. Problem statement

When learners encounter unfamiliar English words, the usual workflow is fragmented:

1. Stop reading.
2. Open a dictionary or browser.
3. Search for the word.
4. Try to remember where and how it appeared.
5. Lose the word among browser tabs, notes, or screenshots.
6. Have no consistent review schedule.

Onyx should reduce this friction by combining word capture, useful lexical information, preserved context, and repeatable review.

## 3. Target users and use cases

### Primary user

A person learning English who reads content in English across browsers, e-books, articles, documents, or other applications and wants to build vocabulary over time.

### Core use cases

- Save a selected word from another app.
- Search for a word manually.
- View an English definition and useful examples.
- See a CEFR level when reliable data is available.
- Preserve the sentence or context in which the word was encountered.
- Review saved words using flashcards.
- Track whether a word is new, being learned, or due for review.

## 4. Product principles

1. **Low-friction capture:** word saving should require as few steps as platform APIs allow.
2. **Context preservation:** retain the original sentence or supplied context where available.
3. **English-first content:** definitions, examples, and practice content should be in English.
4. **Useful lexical quality:** avoid presenting weak or misleading definitions as authoritative.
5. **Learning logic independent of AI:** AI output must never directly control scheduling or review state.
6. **Offline-first core:** saved vocabulary and the core review loop should work locally.
7. **Modular growth:** additional exercise types and platform integrations should not require rewriting the core.

## 5. MVP scope

The MVP should validate the fundamental loop:

**Capture/search → save → inspect → practice → schedule next review.**

### 5.1 Required MVP capabilities

| Capability | MVP requirement |
|---|---|
| Personal dictionary | Store and display saved words |
| Manual word search | Allow a learner to look up a word inside Onyx |
| Vocabulary data | Retrieve English definitions and, where available, CEFR level and examples from a vocabulary source/API |
| Context | Store the sentence/context supplied during capture |
| Flashcard 1 | Four-choice multiple-choice vocabulary question |
| Learning Engine | Select due/new items, evaluate an answer, and update review state |
| Local persistence | Retain words, question items, and progress on device |
| Basic navigation | Dictionary/list, word details, and review flow |
| Error handling | Explain network, lookup, empty-state, and invalid-content failures |

### 5.2 Flashcard 1: four-choice question

The first exercise type is a four-option question. The learner is shown a target word and selects the best matching meaning (or the reverse direction if the team explicitly adds that variant).

Requirements:

- Exactly one correct answer.
- Three plausible distractors.
- Distractors must be sufficiently challenging, not obviously unrelated.
- Distractors should be filtered using available lexical metadata such as part of speech (POS), CEFR level, and semantic compatibility.
- Do not create a question if a safe, defensible set of distractors cannot be found.
- The learner's answer is evaluated by deterministic application logic.
- The result is passed to the Learning Engine for scheduling.

**Quality rule:** a question with three absurdly unrelated options is worse than skipping the question. Question validity takes priority over filling every review slot.

### 5.3 Learning Engine

The Learning Engine owns the learning workflow:

- Select eligible new or due vocabulary.
- Choose an available question for a word.
- Present a question to the UI.
- Receive the learner's answer.
- Determine correctness.
- Update learning progress and next-review time.
- Expose observable state to the UI.

A deterministic SM-2-style spaced-repetition algorithm is the current direction. The exact SM-2 variant, grading scale, initial intervals, ease-factor bounds, and lapse policy are **not yet finalized** and must be documented before implementation is treated as stable.

The Learning Engine must be independent of any AI provider. Replacing or disabling AI must not break review scheduling.

## 6. AI and question-generation requirements

### 6.1 Intended role

Onyx is **not an AI tutor**. An external LLM may assist with producing reusable learning material, especially structured multiple-choice questions and plausible distractors.

The intended division of responsibility is:

| Component | Responsibility |
|---|---|
| Vocabulary API/provider | Source definitions, CEFR metadata, and examples where available |
| Question specification | Define the target word, question format, constraints, and required fields |
| LLM provider | Propose a structured question and distractors |
| Validator | Check schema, answer key, lexical plausibility, duplicates, and safety/quality rules |
| Question bank | Store approved reusable questions |
| Learning Engine | Select, deliver, score, and schedule practice |

### 6.2 Generation strategy

The preferred direction is a **hybrid shared question bank**:

- Generate questions on the backend when needed.
- Validate generated items before making them available.
- Reuse approved questions for other learners where licensing and product policy permit.
- Use limited on-demand generation as a fallback, rather than generating a fresh LLM response for every review.
- Cache reusable output to control latency and cost.

### 6.3 AI integration constraints

- API keys and provider credentials must never be embedded in the mobile application.
- Provider calls should be made through a backend service.
- Define a provider abstraction so the team can compare or replace providers.
- Use typed, structured JSON output and validate it before persistence.
- Treat all model output as untrusted input.
- Handle timeouts, rate limits, malformed JSON, and provider outages.
- Cache accepted results.
- Provide a non-AI fallback or skip the question when generation is unavailable.
- Never let an LLM assign review intervals, alter user progress, or make hidden grading decisions.

A fast, cost-efficient hosted model (Gemini Flash was considered for an initial prototype, with an OpenAI comparison) is a candidate, not a locked provider decision.

## 7. Word capture and platform integration

The product concept includes saving selected text from other applications through operating-system selection/share/context-menu mechanisms.

- Android capture integration is a target for the product, but the exact MVP implementation should be chosen after a small platform feasibility spike.
- Preserve source text/context when the platform supplies it.
- Normalize the selected text before lookup; handle punctuation and multi-word selections deliberately.
- Do not assume every application exposes selected text in the same way.
- iOS share/selection integration is deferred until the Android prototype and platform strategy are validated.

If cross-app capture threatens the one-month prototype, manual in-app search is the fallback that keeps the core product testable.

## 8. UX requirements

- The app should make the personal dictionary easy to reach.
- Word details should prioritize the word, definition, CEFR information (if available), examples, and saved context.
- The review flow should minimize distraction and make answer feedback clear.
- Loading, empty, offline, and error states must be designed rather than left blank.
- Avoid unnecessary screens or features in the first prototype.
- The UI is custom-designed; do not blindly rely on platform-default visual styling.

## 9. Data requirements

At minimum, the local model will need concepts equivalent to:

- Vocabulary entry
- Definition / sense
- Example sentence
- CEFR level (nullable when unavailable or uncertain)
- Saved context
- Source/provider metadata
- Question
- Question option / answer key
- Learning progress / review state
- Creation and update timestamps

This is a conceptual list, not a finalized SQL schema. See `architecture.md`.

## 10. Non-functional requirements

### Reliability
- Local dictionary and saved progress must survive application restarts.
- A failed lookup must not corrupt an existing entry.
- Invalid generated questions must not reach the review UI.

### Performance
- Local navigation and review interactions should feel immediate.
- Network work must not block the main thread.
- Long-running work must expose loading and failure states.

### Privacy and security
- Do not log secrets, provider keys, or unnecessary personal context.
- Minimize the context sent to external services.
- Explain network-dependent features in product privacy documentation before public release.

### Maintainability
- Keep business logic outside UI composables.
- Use typed models and explicit repository/service boundaries.
- Test the Learning Engine and question validator independently.

## 11. MVP acceptance criteria

The prototype is considered functionally demonstrable when:

1. A user can search for a word and save it.
2. The saved word remains available after restarting the app.
3. Word details display the available English lexical information and any saved context.
4. The Learning Engine can select a word for practice.
5. A valid four-option question can be displayed and answered.
6. The app can identify the correct answer without relying on an LLM at answer time.
7. The result updates local learning progress and a next-review value.
8. Invalid or low-quality questions are rejected or skipped.
9. Network failures produce a recoverable UI state.
10. The core flow can be demonstrated end-to-end on Android.

Cross-app capture is a high-value product goal. If it cannot be completed reliably within the prototype schedule, document the feasibility result and demonstrate the manual-search fallback rather than silently claiming it is supported.

## 12. Explicit non-goals for the first MVP

- A conversational AI tutor.
- Full grammar courses.
- Listening and speaking modules.
- Advanced analytics and statistics.
- Full cloud synchronization.
- Production-grade account and social systems.
- Complete iOS release and App Store distribution.
- A large catalogue of flashcard formats.
- LLM-generated content on every answer/review interaction.

## 13. Delivery plan: one-month prototype

A suggested milestone sequence; adjust to actual team size and availability.

| Period | Goal | Deliverable |
|---|---|---|
| Week 1 | Align contracts and foundation | UI skeleton, project structure, local schema draft, API/provider spike, Learning Engine specification |
| Week 2 | Complete core data flow | Search/lookup, save/list/detail, local persistence |
| Week 3 | Complete review loop | Flashcard 1, distractor rules, Learning Engine, progress persistence |
| Week 4 | Integrate and stabilize | End-to-end testing, error/empty states, bug fixes, demo build |

Do not build speculative backend infrastructure before the local product loop is working. Parallelize only where module contracts are clear.

## 14. Open product decisions

The following are intentionally unresolved:

- Which vocabulary API/provider offers acceptable coverage, licensing, and cost?
- What is the final normalized local schema?
- Which exact SM-2 variant and grading policy will be used?
- What are the minimum distractor-quality rules and test cases?
- Which Android capture mechanism is feasible for the target apps?
- What are the final design tokens and component specifications?
- Which hosted LLM provider and model will be used in the first backend prototype?
- Which hosting, authentication, and synchronization services are justified after the local MVP?
- What is the final question-bank reuse and moderation policy?

When resolving an item, update this document and record consequential technical choices in an ADR (Architecture Decision Record).

## Decision lock — 1 December 2026

This section records the team's explicit answers and supersedes any conflicting tentative wording above.

### December 31 acceptance target

The target is a **functional Android prototype**. The following are mandatory:

1. Select a word in another Android application and invoke an Onyx text-selection action to add it.
2. Receive the selected text in Onyx and normalize/validate it.
3. Retrieve an English definition, CEFR level when available, and example sentences when available.
4. Let the user inspect and save the entry locally.
5. Display saved vocabulary in a list and a detail screen.
6. Run four-option multiple-choice practice.
7. Validate the answer deterministically and persist learning progress.

Manual in-app word search is also required as a fallback and testing path. Android Share integration is desirable only after the text-selection action is working. AI question generation is a stretch feature for the December deadline; the core review loop must work with deterministic/fixture questions even when AI is unavailable.

### Platform and portability

- Android is the only delivery platform before December 31.
- iOS is a later port, not a parallel deliverable.
- Keep the shared domain and data contracts portable, and isolate Android-specific text-selection integration in the Android application layer.

### Development backend

The app must remain usable without a backend for its local dictionary and core review loop. During development, an optional backend running on a developer's laptop may proxy LLM requests and hold provider credentials. The Android app must use a configurable backend base URL (for example, a developer-specific LAN IP and port), not a hardcoded address. See the development-backend section in `architecture.md`.

### Deferred

Production hosting, accounts, cloud synchronization, iOS implementation, advanced analytics, and Share-menu capture are not required for the first prototype. A backend may be added as a development aid without making the app dependent on it.
