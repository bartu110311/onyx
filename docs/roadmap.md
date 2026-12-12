# Onyx — December 2026 Prototype Roadmap

**Planning date:** 1 December 2026  
**Target date:** 31 December 2026 (latest acceptable target)  
**Team:** 2 developers supported by AI coding agents

## 1. Target definition

The December target is a **demonstrable Android-first prototype**, not a production release. It should prove the core vocabulary-learning loop end to end.

The word “mock-up” should be interpreted by the team before implementation starts:
- **Static mock-up:** screens and visual flow only.
- **Clickable prototype:** navigation and interactions with mock/local fixtures.
- **Functional prototype:** real local persistence and a working review loop.

Recommended target: functional prototype with a polished core path; defer production backend, accounts, sync, and iOS release.

## 2. Milestones

| Dates | Milestone | Deliverable |
|---|---|---|
| Dec 1–3 | Scope and contracts freeze | Confirm MVP, package/build strategy, domain contracts, UI state pattern, database baseline |
| Dec 4–7 | Project foundation | Android app builds, navigation shell, theme tokens, local database initialized |
| Dec 8–13 | Dictionary vertical slice | Search/lookup adapter or fixture, save locally, list and word detail |
| Dec 14–19 | Review foundation | Question model/validator, four-option UI, deterministic answer evaluation |
| Dec 20–24 | Learning Engine | Review selection, progress persistence, next-review calculation |
| Dec 25–28 | Integration and hardening | End-to-end flow, failure/empty/offline states, regression fixes |
| Dec 29–31 | Demo freeze | Final mock-up/prototype, demo script, known limitations, tagged internal build |

Dates are planning targets, not promises. Re-plan at the end of each milestone based on working software.

## 3. Workstream ownership

### Developer A — UI and integration
- App skeleton, navigation, theme/tokens.
- Dictionary list, search, detail, review screens.
- Android capture feasibility spike.
- App-level integration and demo flow.

### Developer B — domain and data
- Domain models and repository contracts.
- Local database and migrations.
- Vocabulary lookup adapter.
- Question validation and Learning Engine.

### Shared
- Contract freeze and ADRs.
- Cross-review.
- End-to-end testing.
- Scope decisions and demo readiness.

AI agents can implement isolated subtasks under the relevant human owner's review.

## 4. Scope priority

### P0 — Must demonstrate
- App launches reliably.
- Manual word search or deterministic fixture-based lookup.
- Save and display a word.
- Word detail with definition and available metadata.
- Local persistence across restart.
- Four-option review question.
- Deterministic correctness evaluation.
- Progress and next-review state persisted.

### P1 — Strongly desired
- Real vocabulary API integration.
- Better distractor selection and validation.
- Saved reading context.
- Robust loading/error/offline states.
- Android cross-app capture proof of concept.

### P2 — Defer unless ahead of schedule
- Hosted LLM generation.
- Backend deployment.
- Accounts and cloud sync.
- iOS application.
- Analytics, notifications, advanced exercise types.

## 5. Weekly exit criteria

**Dec 3:** Shared contracts are stable enough for parallel work.  
**Dec 7:** App builds on both developers' machines; basic navigation works.  
**Dec 13:** A word can be looked up, saved, listed, and reopened.  
**Dec 19:** A valid question can be presented and answered.  
**Dec 24:** Review progress updates and survives restart.  
**Dec 28:** Core flow works end to end with recoverable failures.  
**Dec 31:** Demo build and known-limitations list are ready.

If a milestone slips, cut P2 first, then reduce P1. Protect the P0 learning loop.

## 6. Risk controls

| Risk | Mitigation |
|---|---|
| Too much architecture before a working app | Keep modules/packages minimal; ship a vertical slice early |
| Agents edit overlapping files | Assign file ownership and freeze contracts before parallel tasks |
| Vocabulary API delays | Use deterministic fixtures while adapter is developed |
| Weak distractors | Reject low-quality questions; do not force a review card |
| Android capture is inconsistent | Keep manual search as MVP fallback |
| Backend/LLM integration consumes time | Defer; keep a clean provider interface |
| Integration debt accumulates | Integrate daily and keep `main` buildable |

## 7. Demo acceptance checklist

- [ ] Install and launch on a target Android device/emulator.
- [ ] Navigate dictionary → word detail → review.
- [ ] Search or load a representative word.
- [ ] Save and reopen the word after app restart.
- [ ] Answer a four-option question.
- [ ] Show correct/incorrect feedback.
- [ ] Persist updated learning progress.
- [ ] Demonstrate an unavailable-network or lookup-failure state.
- [ ] Confirm no API secrets are present in the app package or repository.
- [ ] Prepare a short demo script and known-limitations list.

## Decision lock — revised scope

The accepted target is **B: a functional Android prototype** by December 31. The following feature priorities supersede any earlier optional classification in this roadmap:

### P0 — must be demonstrated

1. Android text selection in another compatible app exposes an Onyx action and launches the add flow.
2. Selected text is validated and looked up.
3. English definition, CEFR where available, and examples where available are shown.
4. The user saves the word to local SQLite.
5. Vocabulary list and detail screens read from local storage.
6. Four-option multiple-choice review works.
7. Answer validation and progress updates are deterministic and persisted.
8. Manual search works as a fallback and for testing.

### P1 — only after P0 is safe

- Android Share-menu integration.
- Development-only laptop LLM proxy and on-demand generation with local caching.
- Visual polish beyond the core design system.

### P2 — explicitly deferred

- iOS target/release before Dec 31.
- Production backend, accounts, authentication, cloud sync, and shared question bank.
- Analytics and advanced exercise types.

### Immediate schedule correction

Because text-selection capture is mandatory and has Android compatibility risk, spike it on Dec 1–3 rather than leaving it until late integration. A physical-device test is required early. If the platform action cannot be made available in a specific source app, document that limitation and keep manual search as a fallback; do not silently drop the requirement.

The optional laptop backend must not block P0. The app must start and support dictionary/review flows while the backend is offline. The development backend is a separate process and its base URL is configured per developer/device.
