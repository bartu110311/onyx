# Onyx — Local Database Schema

**Status:** Proposed SQLite baseline; review before treating it as a migration contract.  
**Direction:** SQLite, preferably through SQLDelight.

## 1. Goals
- Persist vocabulary and progress across restarts.
- Support multiple definitions and examples per word.
- Preserve multiple captured contexts.
- Store reusable validated questions.
- Keep learning progress separate from question content.
- Allow missing CEFR/POS/source metadata.
- Support safe schema migrations.

## 2. Relationships

```text
vocabulary_entries
  ├──< definitions
  ├──< examples
  ├──< saved_contexts
  ├──── learning_progress (zero or one)
  └──< questions
          └──< question_options
```

## 3. Proposed SQLite DDL

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE vocabulary_entries (
    id TEXT NOT NULL PRIMARY KEY,
    term TEXT NOT NULL,
    normalized_term TEXT NOT NULL,
    part_of_speech TEXT,
    cefr_level TEXT CHECK (
        cefr_level IS NULL OR cefr_level IN ('A1','A2','B1','B2','C1','C2')
    ),
    lookup_language TEXT NOT NULL DEFAULT 'en',
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL
);

CREATE UNIQUE INDEX idx_vocabulary_normalized
    ON vocabulary_entries(normalized_term, lookup_language);

CREATE TABLE definitions (
    id TEXT NOT NULL PRIMARY KEY,
    vocabulary_entry_id TEXT NOT NULL,
    definition_text TEXT NOT NULL,
    sense_order INTEGER NOT NULL DEFAULT 0,
    source_name TEXT,
    created_at INTEGER NOT NULL,
    FOREIGN KEY (vocabulary_entry_id)
        REFERENCES vocabulary_entries(id) ON DELETE CASCADE
);
CREATE INDEX idx_definitions_entry ON definitions(vocabulary_entry_id, sense_order);

CREATE TABLE examples (
    id TEXT NOT NULL PRIMARY KEY,
    vocabulary_entry_id TEXT NOT NULL,
    example_text TEXT NOT NULL,
    example_order INTEGER NOT NULL DEFAULT 0,
    source_name TEXT,
    FOREIGN KEY (vocabulary_entry_id)
        REFERENCES vocabulary_entries(id) ON DELETE CASCADE
);
CREATE INDEX idx_examples_entry ON examples(vocabulary_entry_id, example_order);

CREATE TABLE saved_contexts (
    id TEXT NOT NULL PRIMARY KEY,
    vocabulary_entry_id TEXT NOT NULL,
    context_text TEXT NOT NULL,
    source_app TEXT,
    source_uri TEXT,
    captured_at INTEGER NOT NULL,
    FOREIGN KEY (vocabulary_entry_id)
        REFERENCES vocabulary_entries(id) ON DELETE CASCADE
);
CREATE INDEX idx_contexts_entry ON saved_contexts(vocabulary_entry_id, captured_at DESC);

CREATE TABLE questions (
    id TEXT NOT NULL PRIMARY KEY,
    vocabulary_entry_id TEXT NOT NULL,
    question_type TEXT NOT NULL,
    prompt TEXT NOT NULL,
    correct_option_id TEXT NOT NULL,
    source_type TEXT NOT NULL CHECK (source_type IN ('CURATED','GENERATED')),
    validation_version INTEGER NOT NULL,
    is_validated INTEGER NOT NULL CHECK (is_validated IN (0,1)),
    created_at INTEGER NOT NULL,
    FOREIGN KEY (vocabulary_entry_id)
        REFERENCES vocabulary_entries(id) ON DELETE CASCADE
);
CREATE INDEX idx_questions_entry_validated
    ON questions(vocabulary_entry_id, is_validated, created_at);

CREATE TABLE question_options (
    id TEXT NOT NULL PRIMARY KEY,
    question_id TEXT NOT NULL,
    option_text TEXT NOT NULL,
    option_order INTEGER NOT NULL,
    FOREIGN KEY (question_id) REFERENCES questions(id) ON DELETE CASCADE,
    UNIQUE(question_id, option_order)
);
CREATE INDEX idx_options_question ON question_options(question_id, option_order);

CREATE TABLE learning_progress (
    vocabulary_entry_id TEXT NOT NULL PRIMARY KEY,
    status TEXT NOT NULL CHECK (status IN ('NEW','LEARNING','REVIEW','SUSPENDED')),
    repetition_count INTEGER NOT NULL DEFAULT 0 CHECK (repetition_count >= 0),
    interval_days INTEGER NOT NULL DEFAULT 0 CHECK (interval_days >= 0),
    ease_factor REAL,
    last_reviewed_at INTEGER,
    next_review_at INTEGER,
    algorithm_version INTEGER NOT NULL DEFAULT 1,
    updated_at INTEGER NOT NULL,
    FOREIGN KEY (vocabulary_entry_id)
        REFERENCES vocabulary_entries(id) ON DELETE CASCADE
);
CREATE INDEX idx_progress_due ON learning_progress(status, next_review_at);
```

## 4. Important integrity rules

The DDL does not enforce every business invariant. The repository/validator must enforce these before a question is eligible for review:
- Flashcard 1 has exactly four options.
- Option IDs are unique.
- `correct_option_id` refers to an option belonging to that question.
- Exactly one option is defensibly correct.
- The question has passed the current validation policy.
- Question and option insertion/validation occurs in one transaction.

Semantic distractor quality cannot be guaranteed by SQL constraints.

A unique normalized term currently means one entry per normalized spelling and language. This may need revision for homographs, dialects, or multiple lexical identities.

## 5. Entity notes
- **vocabulary_entries:** learner-facing headword; preserve display term separately from normalized key.
- **definitions:** multiple senses with stable ordering.
- **examples:** dictionary/provider examples, separate from user-captured context.
- **saved_contexts:** multiple encounters can be retained rather than overwritten.
- **questions/options:** reusable content; only validated questions are eligible for review.
- **learning_progress:** one current scheduling state per entry; exact fields depend on the selected SRS algorithm.

## 6. Transaction requirements

### Save vocabulary
Insert/update the entry and its lexical children atomically. Add a new captured context without deleting earlier contexts.

### Save a question
Insert question and options, validate count/IDs/correct-answer membership and quality policy, then mark it validated. Roll back on failure.

### Submit an answer
Load current progress, prevent duplicate application, evaluate deterministically, calculate the next state, and persist atomically.

A `review_attempts` history table may be needed for robust idempotency and analytics. It is intentionally deferred until the team decides whether MVP needs review history.

## 7. SQLDelight and migration guidance
- Use SQLDelight migrations.
- Never rewrite a migration that may already have shipped.
- Add a new migration for schema changes.
- Test migration from the previous schema version.
- Preserve user vocabulary and progress.
- Use UTC epoch milliseconds consistently.
- Avoid loading unrelated child records for screens that do not need them.

## 8. Open decisions
- Whether homographs need separate entry identities.
- Whether definitions need region/register metadata.
- Whether example attribution/licensing needs richer fields.
- Whether questions are global, per-user, or both.
- Whether validation audit metadata is required.
- Whether review-attempt history belongs in MVP.
- Exact SM-2 fields and migration policy.
- Future sync identifiers and conflict semantics.

Do not add account/sync tables or columns until those requirements are defined.
