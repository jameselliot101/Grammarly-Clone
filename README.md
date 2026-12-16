# WriteWise — Claude-Powered Writing Assistant

> Working product name: **WriteWise** (name is provisional).
>
> A Grammarly-class writing assistant for macOS and Chrome, powered by Claude and a shared writing-intelligence engine.

## Product vision

Build a complete writing assistant that checks spelling, grammar, punctuation, clarity, conciseness, tone, fluency, engagement and vocabulary. Users can accept corrections inline, explore alternative wording, rewrite text and improve entire documents.

The product has two primary clients sharing one intelligence platform:

1. **macOS desktop app** — a polished, native-feeling writing workspace and system-wide assistant.
2. **Chrome extension** — inline detection, underlines, hover/focus suggestion bubbles and one-click corrections in supported web editors.

The goal is broad functional parity with Grammarly's core writing-assistance experience, implemented with an original product identity, interface, codebase and visual design. Do not copy Grammarly branding, proprietary assets or source code.

## Start here

- [Full project notes](docs/PROJECT_NOTES.md)
- [Product interface concept](assets/writewise-concept.svg)
- [Technical architecture](docs/ARCHITECTURE.md)
- [Development roadmap](docs/ROADMAP.md)

## Initial product principles

- Suggestions appear in context, where the user is writing.
- Corrections are transparent, reversible and user-approved.
- Fast deterministic checks handle straightforward errors; Claude handles contextual reasoning and rewriting.
- A shared issue/suggestion contract powers both clients.
- Keep user content private and minimise retention.
- Support customer-provided API keys (BYOK) and leave room for platform-funded credits.
- Build the Chrome experience first, then the macOS client on the same engine.

## Current status

**Planning and repository foundation.** No production application, extension, backend, API integration or macOS accessibility integration is claimed as complete yet.
