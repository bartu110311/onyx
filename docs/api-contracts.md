# Onyx — API and Shared Code Contracts

**Status:** Draft baseline. The backend API is not yet finalized.

## 1. Contract principles
1. Agree shared data shapes before parallel implementation.
2. Use typed Kotlin models at module boundaries.
3. Separate transport DTOs from domain entities when their lifecycle or shape differs.
4. Use stable IDs, not display text, for relationships.
5. Represent missing metadata explicitly; never fabricate it.
6. Keep provider-specific formats inside provider adapters.
7. Validate untrusted input at boundaries.
8. Do not expose database rows or third-party response models directly to UI code.
9. Document breaking changes and update producers, consumers, and tests together.

## 2. Naming conventions

| Item | Convention | Example |
|---|---|---|
| Kotlin types | PascalCase | `VocabularyRepository` |
| Functions/properties | camelCase | `findWord()` |
| Packages | lowercase | `com.onyx.vocabulary` |
| Database names | snake_case | `vocabulary_entries` |
| JSON fields | camelCase | `entryId` |
| IDs | opaque strings | UUID text |
| Timestamps | UTC epoch milliseconds internally; ISO-8601 UTC over JSON | `createdAt` |

Follow existing repository conventions if already established.

## 3. Conceptual domain models

These examples are contract proposals, not finalized production declarations.

### Vocabulary

```kotlin
data class VocabularyEntry(
    val id: String,
    val term: String,
    val normalizedTerm: String,
    val partOfSpeech: String?,
    val cefrLevel: CefrLevel?,
    val definitions: List<Definition>,
    val examples: List<ExampleSentence>,
    val savedContexts: List<SavedContext>,
    val createdAt: Long,
    val updatedAt: Long,
)

data class Definition(val id: String, val text: String, val source: String?)
data class ExampleSentence(val id: String, val text: String, val source: String?)
data class SavedContext(
    val id: String,
    val text: String,
    val sourceApp: String?,
    val capturedAt: Long,
)

enum class CefrLevel { A1, A2, B1, B2, C1, C2 }
```

- `term` is the learner-facing display form.
- `normalizedTerm` is used for lookup/deduplication.
- POS and CEFR are nullable because providers may omit them.
- Definitions/examples are separate because a word may have multiple senses.
- `source` records provenance; it does not imply authority.

### Multiple-choice question

```kotlin
data class MultipleChoiceQuestion(
    val id: String,
    val vocabularyEntryId: String,
    val prompt: String,
    val options: List<QuestionOption>,
    val correctOptionId: String,
    val source: QuestionSource,
    val validationVersion: Int,
)

data class QuestionOption(val id: String, val text: String)
enum class QuestionSource { CURATED, GENERATED }
```

For Flashcard 1, validate exactly four options, unique option IDs, a correct ID that refers to one option, and one defensible correct answer. Structural validation does not replace semantic distractor validation.

### Learning progress

```kotlin
data class LearningProgress(
    val vocabularyEntryId: String,
    val status: LearningStatus,
    val repetitionCount: Int,
    val intervalDays: Int,
    val easeFactor: Double?,
    val lastReviewedAt: Long?,
    val nextReviewAt: Long?,
    val algorithmVersion: Int,
)

enum class LearningStatus { NEW, LEARNING, REVIEW, SUSPENDED }
```

This is a proposed minimum shape, not a finalized SM-2 contract. Confirm the algorithm and grading policy before relying on these fields.

## 4. Repository boundaries

Illustrative interfaces only; align signatures with the actual project setup and choose one consistent error strategy.

```kotlin
interface VocabularyRepository {
    fun observeSavedEntries(): Flow<List<VocabularyEntry>>
    suspend fun getEntry(id: String): VocabularyEntry?
    suspend fun findByNormalizedTerm(term: String): VocabularyEntry?
    suspend fun saveEntry(entry: VocabularyEntry)
    suspend fun deleteEntry(id: String)
}

interface VocabularyLookup {
    suspend fun lookup(term: String): Result<VocabularyLookupResult>
}

interface QuestionRepository {
    suspend fun getValidQuestion(entryId: String): MultipleChoiceQuestion?
    suspend fun saveValidatedQuestion(question: MultipleChoiceQuestion)
}
```

## 5. Future remote API conventions

The backend is deferred. When introduced:
- Use HTTPS and version externally consumed endpoints (for example `/v1/...`).
- Use UTF-8 JSON and camelCase fields.
- Return stable machine-readable error codes.
- Validate request size, fields, authentication, and quotas server-side.
- Never accept client-supplied LLM provider credentials.
- Do not trust generated content merely because it came from the backend.

Conceptual error envelope:

```json
{
  "error": {
    "code": "VOCABULARY_PROVIDER_UNAVAILABLE",
    "message": "Vocabulary lookup is temporarily unavailable.",
    "requestId": "opaque-request-id"
  }
}
```

Exact schema and routes remain open. Do not implement endpoints based only on this example.

| Capability | Responsibility | Status |
|---|---|---|
| Vocabulary lookup | Retrieve lexical data | Provider and route open |
| Question generation | Request structured candidates | Backend-only; contract open |
| Question retrieval | Fetch approved reusable questions | Design open |
| Authentication | Identify user/device | Deferred |
| Synchronization | Exchange local changes and versions | Deferred |

## 6. Serialization and errors
- Use `kotlinx.serialization` for Kotlin-owned JSON contracts where appropriate.
- Keep optional fields nullable; avoid fake values such as `"unknown"`.
- Use explicit serialized enum values for long-lived contracts.
- Reject malformed required fields and safely handle unknown optional fields where forward compatibility is needed.
- Map low-level exceptions at the data/service boundary.

Candidate error categories: `INVALID_INPUT`, `WORD_NOT_FOUND`, `VOCABULARY_PROVIDER_UNAVAILABLE`, `RATE_LIMITED`, `MALFORMED_PROVIDER_RESPONSE`, `LOCAL_STORAGE_FAILURE`, `QUESTION_NOT_AVAILABLE`, `QUESTION_VALIDATION_FAILED`, `AI_PROVIDER_UNAVAILABLE`, `UNAUTHORIZED`, `UNKNOWN`.

## 7. Shared-change checklist
- [ ] Identify every producer and consumer.
- [ ] Agree names, types, nullability, and semantics.
- [ ] Update models, DTOs, mappers, persistence, and tests.
- [ ] Consider stored-data and API compatibility.
- [ ] Update this document when a contract becomes stable.
- [ ] Add an ADR for consequential architectural decisions.
