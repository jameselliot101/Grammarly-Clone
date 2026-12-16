# WriteWise — Master Project Notes

**Project:** Grammarly-class AI writing assistant  
**Repository:** https://github.com/jameselliot101/Grammarly-Clone  
**Working name:** WriteWise (provisional; confirm naming before public launch)  
**Status:** Product planning / initial repository documentation  
**Primary AI:** Anthropic Claude  
**Clients:** macOS desktop application + Chrome extension

---

## 1. Product vision

Build a comprehensive AI writing assistant inspired by the breadth and convenience of Grammarly. It should check spelling, grammar, punctuation, clarity, conciseness, tone, fluency, engagement and word choice; explain issues; offer alternative words; rewrite sentences, paragraphs and full documents; and apply approved changes directly in the active editor.

The product should feel like one coherent application across macOS and Chrome, not two unrelated tools. Both clients use a shared writing-intelligence engine and consistent suggestion model.

**Parity objective:** Match the core categories and interaction quality users expect from Grammarly, while creating an original brand, visual system, implementation and product experience. Do not copy Grammarly's proprietary source code, logos, trade dress or assets. Feature parity is a product target, not a claim that every Grammarly feature is already implemented.

## 2. Product components

### A. macOS desktop application

A polished macOS application with a native-feeling shell and shared React-based UI.

Planned areas:
- Dashboard: writing activity, recent documents and writing insights.
- Writing Assistant: paste, type or import text for full-document analysis.
- Live Assistance: system-wide assistance in supported applications, subject to macOS permissions and accessibility APIs.
- Rewrite Studio: rewrite, shorten, expand, simplify and adjust tone.
- Vocabulary: synonyms, alternative words and contextual recommendations.
- Personal Dictionary: custom words, names, specialist terminology and exclusions.
- Writing Profile: user-controlled preferences for tone, spelling conventions and communication style.
- Settings: AI provider, API key, privacy, account, extension and accessibility configuration.

### B. Chrome companion extension

The extension is the first priority because it provides the most recognisable real-time Grammarly-style experience.

Target behaviour:
1. Detect supported editable fields and rich-text editors.
2. Analyse text without disrupting typing.
3. Underline spelling, grammar, punctuation, clarity and style issues.
4. Reveal a polished suggestion bubble on hover, focus or keyboard navigation.
5. Show issue category, explanation, original wording and recommended replacement.
6. Offer multiple alternatives where useful.
7. Provide Apply, Dismiss and optionally Ignore rule actions.
8. Apply accepted corrections to the actual editor while preserving cursor position, selection, undo behaviour and surrounding content.
9. Offer document-level writing feedback and an overall quality overview.
10. Provide settings for enabled checks, tone, language and privacy.

Editor support must be adapter-based. Start with standard inputs and textareas, then implement and test contenteditable and major rich-text editor integrations. Do not assume every website editor behaves identically.

### C. Shared WriteWise Intelligence

One shared service/API provides:
- Issue detection and classification.
- Severity and confidence.
- Exact source offsets and replacement ranges.
- Explanations and recommended corrections.
- Alternative wording.
- Tone and style analysis.
- Sentence/paragraph/document rewriting.
- User preferences and custom dictionary support.
- Consistent response schemas for desktop and browser clients.

## 3. Feature catalogue / Grammarly-class scope

| Capability | Expected behaviour |
|---|---|
| Spelling | Detect misspellings, typos and likely incorrect words |
| Grammar | Syntax, agreement, tense, articles and sentence construction |
| Punctuation | Commas, apostrophes, full stops and punctuation consistency |
| Clarity | Identify confusing, ambiguous or difficult sentences |
| Conciseness | Remove unnecessary words and repetition |
| Tone | Identify and adapt professional, casual, confident, friendly and other tones |
| Vocabulary | Context-aware synonyms and alternative expressions |
| Fluency | Improve sentence flow, structure and naturalness |
| Engagement | Improve readability, variation and word choice |
| Rewriting | Rewrite selected text, paragraphs or entire documents |
| Style guide | Enforce user-defined terms, preferences and writing rules |
| Personal dictionary | Preserve names, product terms and specialist vocabulary |
| Document feedback | Summarise recurring issues and improvement opportunities |
| Plagiarism | Future integration with a dedicated licensed detection provider |
| AI-text detection | Optional research item only; communicate uncertainty and do not present as definitive |
| Writing profile | User-controlled preferences learned from explicit feedback and settings |

Plagiarism detection and AI-text detection are not assumed to be delivered by Claude itself. They require separate research, providers and validation.

## 4. Signature interaction and visual direction

The signature interaction is the inline correction bubble.

### Inline issue treatment
- Underline or otherwise mark the exact problematic text.
- Use consistent issue categories and restrained colour.
- Avoid covering nearby text or obstructing the editor.
- Support hover, keyboard focus and accessible navigation.
- Keep the selected issue visible while the user inspects alternatives.

### Suggestion bubble
- Premium, compact, rounded popover.
- Dark-mode-first visual language with restrained violet/cyan accent options.
- Clear category label, such as WORD CHOICE, GRAMMAR or CLARITY.
- Show original phrase and proposed replacement.
- Include a concise explanation.
- Offer alternative words or rewrites.
- Clear Apply and Dismiss actions.
- Subtle animation; no distracting motion.
- Match the Jimmy Apps design sensibility: clean hierarchy, considered spacing, polished surfaces and practical information density. Reuse design principles, not unrelated Jimmy product branding.

### Desktop design
- Native-feeling macOS window and menu-bar presence.
- Consistent dashboard, editor and settings components.
- Compact floating assistance surfaces where appropriate.
- Keyboard shortcuts and accessibility support.
- Responsive layouts for different Mac window sizes.

### Visual reference image
See [assets/writewise-concept.svg](../assets/writewise-concept.svg). This is an original, editable SVG concept created for this repository. It depicts the intended desktop workspace and inline Chrome suggestion bubble; it is a design direction, not a screenshot of a working application.

## 5. Example suggestion contract

The engine should return structured data rather than free-form text alone. Example:

```json
{
  "id": "issue_001",
  "type": "word_choice",
  "severity": "suggestion",
  "confidence": 0.94,
  "start": 48,
  "end": 68,
  "original": "really amazing",
  "replacement": "exceptional",
  "explanation": "More concise and professional in this context.",
  "alternatives": ["outstanding", "excellent", "remarkable"],
  "rule_id": "style.conciseness"
}
```

Implementation requirements:
- Offsets must have a documented indexing convention and be tested with Unicode, emoji and composed characters.
- Include a stable issue ID and rule identifier.
- Validate that the source substring still matches before applying a change.
- Handle stale suggestions safely when the user edits text after analysis.
- Never silently replace user text without an explicit user action.
- Preserve undo support wherever the host editor permits it.

## 6. Technical direction

| Layer | Initial recommendation |
|---|---|
| macOS shell | Tauri 2 |
| Shared UI | React + TypeScript |
| Chrome extension | Manifest V3 + TypeScript |
| Backend API | Python + FastAPI |
| AI reasoning | Anthropic Claude API |
| Fast checks | Local/deterministic spelling and grammar engine; evaluate LanguageTool-compatible options and licences |
| Local persistence | SQLite |
| Cloud persistence | PostgreSQL when accounts/sync are introduced |
| Authentication | Secure account-based authentication if cloud features require it |
| Shared contracts | Versioned JSON schemas / OpenAPI |
| Testing | Unit, integration, browser automation and macOS acceptance tests |

Claude should be used for contextual reasoning, explanations, nuanced corrections, tone and rewriting. Straightforward spelling and deterministic rules should be handled by a fast local or server-side checker where practical. This hybrid approach controls latency and cost.

## 7. AI provider and billing model

The product should be designed to support:
- **BYOK:** customer supplies their own Anthropic API key.
- **Platform-funded credits:** product provides usage through subscription plans.
- **Hybrid:** users can choose BYOK or platform credits.

Keep provider credentials out of browser extension source, local logs and Git. Store secrets in the operating system's secure credential store or a backend secret-management layer as appropriate. Never commit API keys, tokens, customer text or production credentials.

Model routing, usage metering, budgets, rate limits, retries, prompt versioning and cost visibility should be designed into the backend.

## 8. Privacy and security principles

- Make data collection and retention explicit.
- Minimise content sent to remote models.
- Do not retain document content by default unless a clearly explained feature requires it.
- Provide user controls for history, deletion and diagnostics.
- Protect API keys and authentication tokens.
- Use TLS for network traffic.
- Validate all model output before applying it.
- Treat page content and documents as untrusted input.
- Prevent prompt injection from document text from changing system behaviour.
- Keep extension permissions minimal and explain why each is needed.
- Do not claim end-to-end encryption or local-only processing unless implemented and verified.

## 9. macOS system-wide assistance

System-wide writing assistance is a distinct technical workstream, not automatically provided by the Chrome extension or Tauri.

Investigate:
- macOS Accessibility APIs and required user permissions.
- Text input and selected-text retrieval in supported apps.
- Safe insertion/replacement and cursor restoration.
- App-specific compatibility and exclusions.
- Secure handling of sensitive fields.
- Menu-bar utility and floating panel behaviour.
- Accessibility, keyboard navigation and VoiceOver support.

Build a compatibility matrix and start with a small number of supported apps. Never claim universal application coverage without testing.

## 10. Delivery strategy

Recommended order:
1. Define shared issue schema, API contract and product design system.
2. Build the writing-intelligence backend with deterministic checks and Claude analysis.
3. Build the Chrome extension's detection and inline correction loop.
4. Implement suggestion bubbles, alternatives, keyboard access and safe apply/undo.
5. Expand editor compatibility and reliability testing.
6. Build the macOS desktop workspace using the shared UI and engine.
7. Add macOS accessibility-based system-wide assistance.
8. Add personal dictionary, writing profile, usage controls and account/sync features.
9. Research and integrate specialist plagiarism detection only if commercially and technically justified.

## 11. Quality gates

A feature is not complete merely because the UI renders. Require:
- Correct issue ranges and no false text replacement.
- No lost keystrokes or unexpected cursor jumps.
- Safe behaviour when text changes during analysis.
- Apply, dismiss and undo tests.
- Unicode, emoji, multiline and rich-text tests.
- Performance and latency measurements.
- Keyboard and accessibility checks.
- Security and privacy review.
- Regression coverage across supported editors and macOS apps.

## 12. Explicitly out of scope for the initial MVP

- Claiming full parity with every Grammarly premium or enterprise feature.
- Building a plagiarism database from scratch.
- Treating AI-text detection as reliable ground truth.
- Supporting every website editor and every macOS app on day one.
- Automatically sending or publishing user-authored content.
- Committing generated binaries, secrets or user documents to the repository.

## 13. Current project state

This repository currently contains the initial product brief and planning assets. No working application, Chrome extension, backend, Claude integration, macOS accessibility integration or production deployment is represented as complete.

Update this section as implementation is actually delivered and verified.


---

## 14. Deep research update — 16 December 2026

Dedicated research and architecture decision documents have been added:
- [Deep product, market and technical research](RESEARCH_REPORT.md)
- [Architecture decision records](DECISIONS.md)

Key conclusions:
- Chrome-first is the recommended delivery sequence.
- Use deterministic language checks plus Claude contextual reasoning.
- Use CSS Custom Highlight API for supported rich-text ranges; input/textarea require a separate overlay/mirror strategy.
- Use editor-specific adapters rather than assuming universal DOM compatibility.
- Use a native Swift/AppKit helper for macOS Accessibility integration; Tauri remains the desktop shell.
- Do not store raw API keys in Chrome extension storage.
- LanguageTool's public HTTP API is not permitted for automated production use; evaluate self-hosting or commercial access.
- Privacy disclosure, consent, least-privilege permissions and minimal content retention are core product requirements.
- Plagiarism detection, AI-text detection and universal app coverage must be treated as separate future workstreams.

The research report contains competitor analysis, source register, technical findings, illustrative model-cost arithmetic, proposed MVP scope, quality gates and unresolved prototype questions. These are research findings and recommendations, not implemented features.
