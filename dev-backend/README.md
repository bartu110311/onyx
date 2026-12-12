# Development-only backend

This directory is reserved for an optional laptop-hosted LLM proxy. It is not a Gradle module and is not required to build or run the Android app. Do not add provider credentials here. When implemented, read secrets from environment variables or a local ignored `.env` file, bind only for trusted LAN development, and document emulator/physical-device base URLs.
