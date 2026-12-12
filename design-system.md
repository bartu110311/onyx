# Onyx — Design System

**Status:** Foundation and interaction principles; exact visual tokens are to be finalized during UI design.  
**Product:** Onyx English vocabulary-learning app

---

## 1. Design direction

Onyx should feel like a focused reading and learning utility: calm, legible, structured, and fast to use. The interface should support repeated short sessions rather than resemble a gamified course or a conversational chatbot.

The product uses a **custom UI**. Do not assume that default Material styling is the final design. Compose components should implement the approved Onyx tokens and interaction patterns.

## 2. Design principles

1. **Content hierarchy first:** the word and its meaning are the primary content.
2. **Low cognitive load:** show the information needed for the current task; avoid decorative clutter.
3. **Consistent interaction:** dictionary, word detail, and review screens should share predictable controls.
4. **Readable by default:** typography, contrast, spacing, and touch targets must support extended use.
5. **Quiet feedback:** correctness and progress should be clear without excessive animation or visual noise.
6. **Honest data presentation:** distinguish unavailable metadata from actual values; never fabricate a CEFR level or definition.
7. **Offline-aware:** cached/local content should remain visually usable when network access is absent.

## 3. Brand and visual foundations

The codename **Onyx** is the project identity. A final logo, color palette, typography family, and light/dark theme have not yet been approved.

Until those are selected:

- Keep visual values centralized as design tokens.
- Avoid scattering literal colors, font sizes, and spacing values across screens.
- Support both light and dark themes in the architecture, even if the first prototype polishes one theme first.
- Use semantic color roles (`primary`, `surface`, `text`, `success`, `error`) rather than naming colors after individual screens.
- Verify contrast rather than relying on hue alone.

### Token categories to define

| Category | Required tokens |
|---|---|
| Color | Background, surface, elevated surface, primary, secondary, text, muted text, border, success, warning, error |
| Typography | Display/word, screen title, section title, body, supporting text, label, button |
| Spacing | Compact, small, medium, large, extra-large |
| Shape | Small, medium, large, card, pill |
| Elevation | Surface levels or shadow policy |
| Motion | Short feedback, screen transition, optional emphasis |
| Layout | Minimum touch target, content width, screen insets |

Do not invent final numeric values in feature code. Add them to the theme/token layer once selected.

## 4. Information architecture

The MVP should keep navigation shallow. Core destinations:

- **Dictionary:** saved words and entry point to manual search.
- **Word detail:** definitions, CEFR level when available, examples, and captured context.
- **Review:** the Learning Engine's current question and answer feedback.

Settings and advanced analytics are not required for the first prototype unless the team identifies a concrete MVP dependency.

## 5. Core screen patterns

### 5.1 Dictionary / saved-word list

Must communicate:

- Which words have been saved.
- A clear way to search or add a word.
- A useful empty state when no words exist.
- A loading or recoverable error state when remote lookup is involved.

Avoid making the list depend on a network request just to display locally saved entries.

### 5.2 Word detail

Recommended content order:

1. Headword and basic lexical metadata.
2. English definition(s).
3. CEFR level, only when available and sufficiently reliable.
4. Example sentence(s).
5. User-captured context/source context.
6. Relevant review status or action.

Clearly distinguish dictionary examples from the user's own saved context.

### 5.3 Flashcard 1 / multiple-choice review

The review screen should include:

- The prompt word or question.
- Four answer options with comfortable touch targets.
- A clear selected state.
- A distinct correct/incorrect result state after submission or selection.
- A predictable next-step action.

Do not use color as the only correctness signal. Use text, iconography, or other redundant cues. Do not reveal the correct option before the learner has answered.

Distractor quality is a content/engine responsibility, but the UI must not imply that a questionable question is authoritative.

## 6. Reusable component inventory

Build reusable components around stable interaction patterns, not around one-off screen layouts.

| Component | Responsibility |
|---|---|
| `OnyxScaffold` | Common screen structure, insets, and background |
| `OnyxTopBar` | Screen title and navigation/actions |
| `WordListItem` | Compact vocabulary summary |
| `WordHeader` | Headword and lexical metadata |
| `DefinitionBlock` | Definition and sense presentation |
| `ExampleSentence` | Clearly attributed example |
| `SavedContextCard` | User-captured sentence/context |
| `CefrBadge` | CEFR level display; omitted when unavailable |
| `AnswerOption` | Accessible multiple-choice option |
| `ReviewFeedback` | Correct/incorrect feedback |
| `LoadingState` | Consistent loading presentation |
| `EmptyState` | Actionable no-content presentation |
| `ErrorState` | Recoverable error and retry action |

These are suggested component names, not mandatory public API names. Keep the component API small and stable.

## 7. Interaction and state requirements

Every data-driven screen should define:

- Initial/loading state.
- Content state.
- Empty state.
- Recoverable error state.
- Offline or stale-data state where applicable.

For asynchronous actions:

- Do not block the UI thread.
- Prevent duplicate submissions where relevant.
- Keep the learner's current answer state deterministic.
- Make retry behavior explicit.
- Avoid losing locally entered or saved data on a transient network failure.

## 8. Accessibility and localization

- Use scalable text and respect system font scaling.
- Provide semantic labels for interactive controls.
- Ensure all controls are reachable and understandable with screen readers.
- Maintain adequate contrast in both themes.
- Do not rely on color alone to communicate state.
- Keep touch targets comfortably large; follow current platform accessibility guidance.
- Design strings so future localization does not require layout rewrites.
- English is the learning-content language; app interface localization is a separate product decision.

## 9. Motion

Motion should be purposeful and brief:

- Use subtle transitions to communicate state changes.
- Avoid animation that delays answering or moving to the next card.
- Respect reduced-motion preferences where supported.
- Never use animation as the only indication of correctness or progress.

## 10. Design QA checklist

- [ ] Word and definition hierarchy is immediately clear.
- [ ] Long words and long definitions do not break layout.
- [ ] Missing CEFR metadata is handled honestly.
- [ ] Example sentences and saved context are visually distinguishable.
- [ ] Four answer options remain readable on narrow screens.
- [ ] Selected, correct, and incorrect states are distinguishable without color alone.
- [ ] Loading, empty, offline, and error states exist.
- [ ] Light and dark surfaces have sufficient contrast.
- [ ] Text scaling and screen-reader semantics are checked.
- [ ] Tokens are centralized; no unexplained one-off styling values remain.

## 11. Decisions still required

- Final logo/wordmark and brand expression.
- Exact color palette and semantic color values.
- Typography family and type scale.
- Spacing, shape, elevation, and motion values.
- Light/dark theme launch requirements.
- Final navigation pattern and screen-level wireframes.
- Whether the app interface itself launches in English only or supports multiple languages.
