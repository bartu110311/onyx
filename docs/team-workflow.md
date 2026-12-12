# Onyx — Two-Developer and AI-Agent Workflow

**Team model:** 2 human developers + task-focused AI coding agents  
**Planning window:** 1–31 December 2026

AI agents increase implementation throughput, but they do not replace integration ownership. The two human developers remain responsible for architecture, shared contracts, review, and acceptance.

## 1. Ownership model

Use two stable human roles. Swap roles if skills or availability suggest a better split, but always keep one named owner per shared area.

| Area | Developer A — App & Integration Lead | Developer B — Domain & Data Lead |
|---|---|---|
| Primary ownership | Compose UI, navigation, app integration, Android platform work | Domain models, vocabulary data, repositories, database |
| Secondary ownership | UI tests, accessibility, app packaging | Learning Engine, question validation, data tests |
| Shared decisions | Architecture, contracts, scope, release readiness | Architecture, contracts, scope, release readiness |

Neither developer owns a silo. Both review cross-cutting changes and can fix integration issues.

## 2. Agent roles

Create task-specific agents rather than one agent that edits everything simultaneously.

Suggested roles:

- **UI Agent:** implements a named screen/component using the agreed UI state contract.
- **Domain Agent:** implements pure Kotlin models/use cases and unit tests.
- **Data Agent:** implements SQLDelight queries, repositories, and mapping.
- **QA Agent:** reviews changed code, identifies edge cases, writes/runs tests; should not rewrite architecture unasked.
- **Documentation Agent:** updates docs and ADR drafts after a human-approved decision.

An agent must receive:
1. The relevant product/architecture docs.
2. The exact task and acceptance criteria.
3. The files/modules it may change.
4. Shared contracts it must not change.
5. Required tests and validation commands.

## 3. Parallelization rules

Good parallel tasks have stable boundaries. For example:
- UI screen built against a mocked/frozen interface.
- Domain logic and unit tests.
- Vocabulary API adapter against an agreed DTO.
- Database migration and repository tests.

Do not ask two agents to edit the same file or shared interface concurrently.

Before parallel work begins, agree:
- Model fields and nullability.
- Function signatures.
- Navigation route names/arguments.
- Database ownership and migration changes.
- UI state and action shapes.

If a contract changes, stop dependent work, update the contract, notify both developers/agents, and then resume.

## 4. Branching and pull requests

Recommended simple workflow:

- `main` — always expected to build.
- `feature/<short-name>` — one task or coherent feature.
- `fix/<short-name>` — focused bug fix.

For a two-person team, avoid a complicated Git Flow model.

Rules:
- No direct commits to `main` except an explicitly agreed emergency.
- One human reviews the other developer's PR where practical.
- The author is responsible for tests and clear PR notes.
- AI agents may prepare changes/commits only if explicitly authorized; a human reviews before merge.
- Do not let agents push, merge, or rewrite history autonomously.
- Keep PRs small enough to review.
- Resolve conflicts manually; do not blindly accept an agent's conflict resolution.

## 5. Definition of Ready

A task is ready when it has:
- A clear user-visible or technical outcome.
- Acceptance criteria.
- A named human owner.
- Affected files/modules identified.
- Required shared contracts agreed.
- Dependencies and blockers identified.

## 6. Definition of Done

A task is done when:
- The requested behavior is implemented.
- Relevant tests pass.
- Build/format validation is run where available.
- Error and empty states are handled.
- No secrets or unrelated changes are included.
- Documentation is updated if contracts or decisions changed.
- A human has reviewed and accepted the result.

## 7. Agent task prompt template

Copy and fill this when assigning work:

```text
Project: Onyx

Read first:
- agents.md
- [relevant docs]

Task:
[One specific outcome]

Acceptance criteria:
1. ...
2. ...
3. ...

Allowed files/modules:
- ...

Do not:
- Change shared contracts without asking.
- Modify unrelated files.
- Add dependencies without justification.
- Commit secrets or credentials.
- Claim tests passed unless run.

Required validation:
- [commands/tests]

Before editing:
- Inspect existing implementation.
- Summarize your understanding and plan.
- Identify any missing contract or ambiguity.

After editing, report:
- Files changed.
- Implementation summary.
- Tests/commands run and exact results.
- Remaining limitations.
```

## 8. Integration cadence

- Start each work session by checking `main`, open PRs, and shared contract changes.
- Agree the day's tasks before dispatching agents.
- Integrate at least once per day; avoid week-long unmerged branches.
- Run the full available test/build suite after integrating parallel work.
- Keep a short decision log in ADRs for consequential choices.

## Decision lock — 1 December 2026

### Ownership for two human developers

**Developer A — Android experience and capture**
- Own `androidApp/`: Compose screens, navigation, theme, UI state wiring, text-selection intent integration, Android-specific tests.
- Own end-to-end integration of the capture → lookup → save user journey.

**Developer B — shared core and data/learning**
- Own `shared/`: domain contracts/models, SQLDelight schema/repositories, vocabulary provider adapters, question validation, Learning Engine, progress persistence, shared unit tests.
- Own optional `dev-backend/` only if the LLM proxy is prioritized after the core loop is safe.

Both developers review shared contract changes before implementation. These are ownership defaults, not silos: each developer can fix bugs outside their area after coordinating with the owner.

### How many agents should run at once?

Start with **two active implementation agents total** (one aligned with each developer), plus a review/test agent used in short, separate passes. Increase to three or four active agents only when tasks touch clearly separate files and the team has enough free quota. Do not start five agents simply because the tool permits it: parallel agents consume context/tokens, create review overhead, and often collide on shared contracts.

An agent is a worker, not an additional human decision-maker. One human owns each task and accepts/rejects its output. Assign each agent one bounded deliverable, a file ownership boundary, acceptance criteria, and explicit instructions not to edit shared contracts without approval.

### Parallel work rules

- Freeze shared interfaces/schema before splitting implementation tasks.
- Keep one agent per isolated branch/worktree/task; never let multiple agents concurrently edit the same files.
- UI agent consumes agreed interfaces and must not invent domain models.
- Data/domain agent owns shared contracts and announces changes before UI work depends on them.
- QA/review agent reads and tests; it should not silently rewrite another agent's implementation.
- Integrate at least daily. Build/test on the integration branch after each merge.
- Prefer sequential work over parallelism when tasks have dependencies or overlap.

### First-week priority order

1. Create a buildable two-module Android/KMP skeleton.
2. Implement and test the Android text-selection capture spike immediately; this is a required product feature and a platform risk.
3. Freeze shared vocabulary and repository contracts.
4. Implement local save/list/detail.
5. Add dictionary provider lookup and fallback handling.
6. Implement four-choice review and deterministic progress.
7. Add the optional LLM proxy only after the core review loop works.

### Agent task prompt minimum

Every delegated task must specify: goal, allowed files/directories, prohibited shared files, existing contracts to use, acceptance criteria, required tests/build commands, and the expected summary. If a task requires changing a shared contract, the agent must stop and propose the change first.
