# WriteWise — Claude-Powered Writing Assistant

> Working product name: **WriteWise** (provisional).

A Grammarly-class writing assistant for macOS and Chrome, powered by Claude and a shared writing-intelligence engine.

## Start here
- [Full project notes](docs/PROJECT_NOTES.md)
- [Deep product, market and technical research](docs/RESEARCH_REPORT.md)
- [Architecture decision records](docs/DECISIONS.md)
- [Technical architecture](docs/ARCHITECTURE.md)
- [Development roadmap](docs/ROADMAP.md)
- [Original interface concept](assets/writewise-concept.svg)

## Current research recommendations
- Chrome-first development, followed by macOS workspace and then native system-wide integration.
- Hybrid deterministic language checking + Claude contextual intelligence.
- Shared versioned issue schema and editor-specific adapters.
- CSS Custom Highlight API for suitable rich-text editors; separate overlay rendering for input/textarea.
- Native Swift/AppKit helper for macOS Accessibility integration.
- No raw API keys in Chrome extension storage.
- Privacy-by-default, explicit disclosure and no full-document retention by default.

## Product vision
Build a writing assistant that checks spelling, grammar, punctuation, clarity, conciseness, tone, fluency, engagement and vocabulary. Users can accept corrections inline, explore alternatives, rewrite text and improve documents.

Two primary clients share one intelligence platform:
1. **macOS desktop app** — a polished writing workspace and phased system-wide assistant.
2. **Chrome extension** — inline detection, underlines, hover/focus suggestion bubbles and one-click corrections in supported web editors.

The goal is broad functional parity with Grammarly's core writing-assistance experience, implemented with an original product identity, interface and codebase. Do not copy Grammarly branding, proprietary assets or source code.

## Current status
**Planning and research foundation.** No production application, extension, backend, API integration or macOS accessibility integration is claimed as complete. See the roadmap for delivery gates.
