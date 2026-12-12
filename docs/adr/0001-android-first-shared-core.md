# ADR 0001: Android-first app with a portable shared core

- **Status:** Accepted
- **Date:** 2026-12-01

## Context
The team has two human developers and a December 31 deadline. Android is the only required delivery platform, but the code should be portable to iOS later with minimal rewriting.

## Decision
Use Jetpack Compose for the Android UI and keep business/domain logic in a small Kotlin Multiplatform `:shared` module. Keep the Gradle project to `:androidApp` and `:shared`. Use SQLDelight for SQLite persistence, Ktor Client for HTTP, kotlinx.serialization for JSON, and Coroutines/Flow for asynchronous work. Do not implement or ship iOS before the December deadline.

## Alternatives considered
- Compose Multiplatform UI now: more cross-platform work than needed for an Android-only deadline.
- Android-only monolithic module: quickest initially, but creates avoidable porting work for domain/data logic.
- Many small Gradle modules: unnecessary build and coordination overhead for a two-person team.

## Consequences
- Android UI and capture integration remain platform-specific.
- Shared domain, learning, repository contracts, and portable data code can be reused for iOS later.
- Keep the shared module small and package-organized; do not add more modules without evidence.
- `com.onyx.app` is a provisional application ID, not a permanent brand decision.
