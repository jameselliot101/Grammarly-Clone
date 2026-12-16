# Technical Architecture

## System overview

```mermaid
flowchart TD
  A[Chrome Extension] --> C[Shared WriteWise API]
  B[macOS App] --> C
  C --> D[Request Validation and Policy]
  D --> E[Deterministic Language Checks]
  D --> F[Claude Contextual Analysis]
  E --> G[Suggestion Normaliser]
  F --> G
  G --> H[Versioned Issue JSON]
  H --> A
  H --> B
  I[User Preferences and Dictionary] --> C
  J[Usage Metering and Provider Settings] --> C
```

## Responsibilities

### Chrome extension
- Manifest V3 service worker for lifecycle and background requests.
- Content scripts for supported editor detection and inline decorations.
- Editor adapters for textarea, input, contenteditable and selected rich-text editors.
- Suggestion popover UI isolated from page styles.
- Safe text-range replacement with stale-source validation.
- Keyboard navigation and accessible interaction.

### macOS application
- Tauri 2 shell with React/TypeScript UI.
- Shared API client and suggestion components.
- Local SQLite storage for preferences and optional local history.
- macOS Keychain integration for secrets where appropriate.
- Separate native accessibility integration for system-wide assistance.

### Backend
- FastAPI endpoints for analyse, rewrite, explain, preferences and usage.
- Provider abstraction around Anthropic.
- Deterministic language-check adapter.
- Structured output validation and normalisation.
- Rate limiting, usage accounting, observability and prompt versioning.

## API contract (initial proposal)

- POST /v1/analyse — analyse a text segment/document.
- POST /v1/rewrite — rewrite selected text with an instruction/tone.
- POST /v1/explain — explain a selected issue.
- GET /v1/preferences — retrieve user writing preferences.
- PUT /v1/preferences — update user writing preferences.
- GET /v1/usage — usage and budget information.

All endpoints require versioned schemas, input limits, authentication policy and privacy/retention decisions before implementation.

## Suggestion object

Required fields:
- id
- type
- severity
- confidence
- start
- end
- original
- replacement
- explanation

Optional fields:
- alternatives
- rule_id
- category
- metadata

Define offsets precisely. Validate source text immediately before applying a suggestion. Reject stale replacements rather than overwriting newer user edits.

## Reliability and safety
- Debounce analysis and cancel superseded requests.
- Do not send every keystroke to Claude.
- Use deterministic checks for fast feedback.
- Batch contextual analysis where appropriate.
- Validate model output against a strict schema.
- Treat document text as untrusted data.
- Never execute model-generated code or browser actions.
- Keep credentials out of extension bundles and source control.
- Add telemetry only with clear privacy boundaries and data minimisation.
