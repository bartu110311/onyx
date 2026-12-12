# ADR 0002: Optional laptop-hosted development LLM proxy

- **Status:** Accepted for development; production architecture deferred
- **Date:** 2026-12-01

## Context
The team wants to experiment with LLM-generated practice questions but cannot assume a paid production backend or expose provider credentials in the Android app. During development, one developer can run a service on a laptop and connect a physical Android device over the local network.

## Decision
The app remains local-first and must work with the development backend stopped. An optional separate laptop service may proxy LLM calls. The app's debug base URL is configurable per developer/device and is never hardcoded or committed. Provider keys are read only by the backend from environment variables or an ignored local `.env` file. A lightweight Python FastAPI service is the recommended first implementation if/when AI is attempted.

For physical-device testing, the backend binds to the laptop's LAN interface (typically `0.0.0.0`), the phone and laptop use the same trusted network, and the laptop firewall allows the development port only on private networks. Emulator and physical-device base URLs differ. Do not expose this service publicly.

## Alternatives considered
- Put provider keys in the mobile app: rejected; mobile secrets can be extracted.
- Require a hosted backend immediately: rejected; cost and deployment slow the prototype.
- No backend at all: safe fallback, but prevents testing protected LLM calls without embedding keys.

## Consequences
- LLM generation is optional and must fail gracefully.
- Dictionary/local storage/review remain usable offline and without the proxy.
- A production backend, authentication, quotas, and hosting require a separate ADR later.
