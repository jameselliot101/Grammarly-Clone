# WriteWise — Deep Product, Market and Technical Research

**Research date:** 16 December 2026  
**Status:** Research synthesis; recommendations are proposed decisions, not implemented functionality.

## Executive conclusion

WriteWise is technically feasible, but product quality will be determined by editor integration reliability, low-latency correction, false-positive control, text-range integrity, privacy and workflow design—not by the model alone.

Recommended direction:
1. Chrome-first delivery, followed by the macOS writing workspace and then system-wide macOS integration.
2. Deterministic language checking for fast, repeatable spelling and grammar signals.
3. Claude for contextual corrections, explanations, tone, vocabulary and rewriting.
4. One strict, versioned suggestion schema shared by both clients.
5. Editor-specific adapters with explicit user approval, stale-range validation and undo.
6. Platform-funded usage initially; defer browser BYOK until key storage is defensible.

Do not promise that every web editor or every macOS application will work identically. Establish a tested compatibility matrix.

## 1. Market and competitor analysis

### Grammarly — breadth and workflow benchmark

Grammarly's official product information describes assistance across browsers and desktop applications, plus a web editor. Its catalogue includes spelling and grammar, tone, sentence rewrites, fluency, inclusive language, citation consistency, AI prompts, plagiarism checks and AI-generated-text detection. Its enterprise offering includes style guides, brand voice, jargon/knowledge assistance, controls and security capabilities.

The retrieved official plans page displays Free and Pro, with Pro shown at USD $12 on the page. It describes 100 AI prompts/month for Free and 2,000 prompts/member/month for Pro. Pricing and entitlements can vary by region, billing period and eligibility; treat this as a dated reference.

Implications:
- Grammar correction alone is not enough.
- Real-time presence across writing surfaces is central to the user expectation.
- Document rewrite, tone and fluency are important paid-value features.
- Team style guides, brand voice, citations and enterprise governance are later expansion areas.
- Plagiarism and AI detection are specialist capabilities, not features to simulate with a general LLM.

Sources:
- https://www.grammarly.com/features
- https://www.grammarly.com/plans

### LanguageTool — deterministic checker candidate

LanguageTool offers spelling, grammar and style checking, API access and self-hosting options. Its public HTTP API explicitly says automated production use should use a self-hosted instance or Enterprise account. The public endpoint has request and character limits and no performance guarantees.

Implications:
- Do not build production around the free public endpoint.
- Evaluate self-hosting, commercial API terms, language coverage, latency, memory footprint, licence implications and custom rules.
- Keep the checker behind an adapter so it can be replaced.
- Treat it as a candidate engine, not the sole source of truth for editorial decisions.

Sources:
- https://dev.languagetool.org/public-http-api
- https://help.languagetool.org/hc/en-us/articles/39254488835095-Does-LanguageTool-offer-an-API

### DeepL Write — vocabulary, style and multilingual benchmark

DeepL Write documents grammar, spelling, punctuation, alternative words, phrasing, style and tone. Its help documentation describes styles including Simple, Business, Academic and Casual, and tones including Enthusiastic, Friendly, Confident and Diplomatic. Supported languages and features vary by language and platform.

Implications:
- Alternative words must be contextual, not merely dictionary synonyms.
- Separate writing style from emotional tone.
- Offer locale preferences such as English (UK), English (US) and Australian English.
- Provide side-by-side alternatives and a clear undo/reset path.
- Label language capabilities honestly; do not imply every language receives equivalent depth.

Sources:
- https://www.deepl.com/en/features/write
- https://support.deepl.com/hc/en-us/articles/9710730337820-Customize-your-text-with-DeepL-Write
- https://support.deepl.com/hc/en-us/articles/6318834492700-About-DeepL-Write

### QuillBot — paraphrasing and browser utility benchmark

QuillBot's Chrome extension documentation describes Grammar Checker and Paraphraser functionality, including spelling, grammar, punctuation and rephrasing. It names integrations such as Gmail, Google Docs, LinkedIn, Slack, Notion and Outlook, while acknowledging that some websites may not be supported.

Implications:
- A browser extension is a product in its own right, not merely a thin desktop wrapper.
- Build editor adapters and test real websites.
- Make selected-text rewriting and tone changes immediately accessible.
- Publish a clear compatibility list.

Source:
- https://quillbot.com/app/chrome-extension

### Competitive positioning

Do not position WriteWise as another generic AI paraphraser. The strongest coherent proposition is:

**A quiet, always-available writing layer that catches mistakes, explains improvements and lets users apply the exact change without leaving the place where they are writing.**

Potential differentiators to validate:
- Mac + Chrome from one account and one suggestion model.
- Low-intrusion hover/focus bubbles with one-click apply.
- User-controlled writing profile and terminology.
- UK/Australian English and locale-aware preferences.
- BYOK for technically sophisticated customers.
- Transparent privacy controls and optional local checking.
- Reliable text replacement and undo, prioritised over flashy generation.

These are hypotheses, not proven market demand.

## 2. Feature taxonomy

### Correctness
Spelling, contextual misspellings, grammar, agreement, punctuation, capitalisation, commonly confused words, articles, prepositions, tense, locale-specific rules, personal dictionary and ignored terms.

### Style and clarity
Conciseness, ambiguity, repetition, redundancy, sentence structure and variety, readability, passive-voice suggestions and configurable inclusive-language guidance.

### Tone and audience
Professional, friendly, casual, confident, diplomatic, persuasive, empathetic and academic; formality, audience, intent, brand voice and custom style rules.

### Vocabulary and fluency
Contextual synonyms, alternative phrases, stronger/weaker wording, simplification, naturalness, fluency and repetition reduction without meaning drift.

### Generative editing
Rewrite selection/sentence/paragraph/document; shorten, expand, simplify, clarify, change tone, continue drafting, instruction-driven generation and a separate translation workflow.

### Document intelligence
Writing overview, issue counts by category, recurring patterns, tone profile, consistency, style-guide compliance, reading time, word count and later citation/plagiarism integrations.

### Personalisation
Preferred locale, formality, tone, preferred vocabulary, words to avoid, domain terminology, personal dictionary, explicit feedback and reset/export/deletion controls.

## 3. Chrome extension engineering

### Manifest V3 and content scripts

Chrome content scripts run in an isolated JavaScript world by default. This separates the extension's JavaScript environment from the page's JavaScript environment, but content scripts still interact with a page DOM and must treat it as untrusted. The scripting API uses the scripting permission plus host permissions or activeTab.

Recommendations:
- Use Manifest V3 and isolated-world content scripts by default.
- Avoid MAIN-world execution unless a specific editor integration proves it necessary.
- Prefer optional host permissions or activeTab where the UX allows.
- Do not request blanket access to every site without a clear user-facing justification.
- Separate service worker, content script, side panel and UI responsibilities.
- Do not load executable remote code.
- Use HTTPS and validate messages crossing extension/page boundaries.

Sources:
- https://developer.chrome.com/docs/extensions/reference/manifest/content-scripts
- https://developer.chrome.com/docs/extensions/reference/api/scripting
- https://developer.chrome.com/docs/extensions/develop/security-privacy/user-privacy
- https://developer.chrome.com/docs/extensions/develop/security-privacy/stay-secure

### Highlighting rich-text ranges

The CSS Custom Highlight API creates Range-based highlights and styles them with CSS without rewriting the underlying DOM. Chrome's current guidance identifies spelling/grammar markers as a suitable use case and recommends not relying on colour alone.

Recommendations:
- Use CSS Custom Highlight API for supported text-node ranges in contenteditable/rich-text surfaces.
- Maintain a range-to-source mapping because editor DOM nodes can be replaced during React/ProseMirror/Slate/Tiptap updates.
- Recompute ranges after mutations and discard stale ranges.
- Use an adapter fallback for unsupported browsers/editors.
- Never use broad innerHTML replacement to insert underlines.

Sources:
- https://developer.mozilla.org/en-US/docs/Web/API/CSS_Custom_Highlight_API
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/highlight-text-ranges

### Inputs and textareas

Input and textarea values are not ordinary DOM text nodes, so the Custom Highlight API cannot directly underline arbitrary ranges inside their displayed value. A mirrored overlay can reproduce typography, wrapping, scroll position and dimensions, then draw issue markers. This is a high-risk precision surface: line-height, font metrics, zoom, RTL, scroll, selection, resize, placeholder, padding and browser differences matter.

Recommendations:
- Build a dedicated mirror-overlay renderer for standard inputs and textareas.
- Test it as an independent subsystem.
- If alignment is unreliable, fall back to an issue indicator and anchored suggestion panel rather than incorrect underlines.
- Test zoom, device pixel ratio, long wrapped lines, RTL and field resizing.

### Editor adapter strategy

Do not make one generic DOM integration responsible for all rich-text products.

Initial tiers:
1. Standard input/textarea.
2. Generic contenteditable.
3. Google Docs and Gmail integration spike.
4. Microsoft Word/Outlook web integration spike.
5. Notion, Slack and LinkedIn adapters.
6. Additional editors based on usage and reliability evidence.

Each adapter must detect support, read a stable snapshot, map source offsets, render/clear markers, anchor the popover, validate source before applying, use editor-supported replacement pathways, preserve selection/caret, trigger expected input/change events, support undo where possible and recover from re-renders.

Do not assume dispatching a synthetic input event is sufficient for every controlled editor. Test actual application state after correction, not just visible DOM.

### Popover and side panel

Use a Shadow DOM root for injected UI to reduce CSS collisions. Keep the bubble anchored to the target range, reposition on scroll/resize and dismiss predictably. Use Chrome Side Panel for persistent document overview/settings; keep the hover bubble compact.

Sources:
- https://developer.chrome.com/docs/extensions/reference/api/sidePanel
- https://developer.chrome.com/blog/extension-side-panel-launch

### Latency pipeline

Never call Claude on every keystroke.

1. Capture local edits and increment a document revision.
2. Run cheap local checks quickly.
3. Debounce contextual analysis after a short pause.
4. Send the changed sentence/paragraph plus sufficient context.
5. Cancel or ignore stale responses when the revision changes.
6. Batch nearby issues.
7. Cache safe repeated analysis where appropriate.
8. Offer explicit full-document review for deeper analysis.

Proposed targets to validate:
- Local spelling feedback: perceived immediate, target under 100 ms.
- First contextual suggestions: target under 1.5 seconds at p95 on a healthy network.
- No typing lag attributable to analysis.
These are proposed targets, not measured performance.

## 4. macOS engineering

### Native checking

Apple's NSSpellChecker supports spelling checks, grammar checks, unified text checking, word guesses and correction suggestions. NSTextView supports checking and validated replacement in ranges.

Use native language facilities for local spelling/grammar where appropriate, but do not assume native checks match Grammarly's editorial depth. Keep native checking and Claude as separate layers.

Sources:
- https://developer.apple.com/documentation/appkit/nsspellchecker
- https://developer.apple.com/documentation/appkit/nstextview

### System-wide integration

Apple Accessibility APIs expose system-wide accessibility elements and can read/set attributes when the target app implements them. Selected-text interfaces exist, but applications differ in supported and settable attributes.

Recommendations:
- Tauri is suitable for desktop shell/shared React UI.
- Build a small native Swift/AppKit helper for Accessibility APIs, permissions, native menus/popovers and application integration.
- Inspect focused elements and test attribute availability before read/write.
- Check whether value and selected-text/range attributes are supported and settable.
- Maintain a compatibility matrix by application/version.
- Start with selected-text + explicit keyboard shortcut, then investigate contextual live monitoring.
- Treat unsupported applications as graceful fallback.
- Do not promise universal system-wide underlining before validation.

Sources:
- https://developer.apple.com/documentation/applicationservices/axuielement_h
- https://developer.apple.com/documentation/applicationservices/1460434-axuielementsetattributevalue
- https://developer.apple.com/documentation/appkit/nsaccessibilityprotocol

### macOS delivery strategy

Build two layers:
- Layer 1: standalone writing workspace, document editor, rewrite studio, settings and menu-bar quick actions.
- Layer 2: system-wide assistance using Accessibility APIs with explicit permissions and tested app support.

This reduces schedule risk and provides value even when third-party apps do not expose editable text reliably.

## 5. Claude and language-engine architecture

Use a model abstraction, not a model name hard-coded across clients.

- Fast/low-cost model: classification, grouping, short contextual checks and routing.
- Balanced model: contextual grammar/style corrections, explanations and alternatives.
- High-capability model: complex rewrites and document-level editorial analysis.
- Deterministic checker: spelling, grammar, punctuation and locale rules where available.

Choose exact models using a benchmark suite and live pricing.

### API price snapshot

Anthropic's pricing page retrieved on 16 December 2026 lists:
- Claude Sonnet 5.5: USD $2/MTok input and $10/MTok output.
- Claude Haiku 5.5: USD $0.10/MTok input and $0.50/MTok output.
- Claude Opus 5.5: USD $4/MTok input and $20/MTok output.

The page also describes prompt caching with different write/read multipliers. Pricing, model availability and tokenisation must be rechecked before implementation/release.

Illustrative token-only costs, excluding hosting, retries, other API features, tax and payment fees:
- 1,000 requests at 2,000 input + 250 output tokens using Sonnet 5.5: approximately USD $6.50.
- Same workload using Haiku 5.5: approximately USD $0.325.
- 10,000 requests of that shape: approximately USD $65 Sonnet or USD $3.25 Haiku.

This demonstrates why cheap checks should be local or routed to smaller models, reserving stronger models for requests where they add measurable value.

Source:
- https://platform.claude.com/docs/en/about-claude/pricing

### Structured output and offsets

Use a strict, versioned JSON schema for issues and rewrites. Validate model responses server-side. Do not trust model-provided offsets blindly; validate that the exact source substring still exists in the current revision.

Define a shared UTF-16 offset convention or tested conversions at boundaries. JavaScript string indices and native NSString/NSRange use UTF-16 conventions. Test emoji, combining marks, surrogate pairs, non-Latin scripts and mixed-direction text.

### Avoid over-correction

Distinguish definite error, likely error, optional style improvement and context-dependent recommendation. Never silently change meaning, facts, names, dates, numbers, URLs, product terminology or quoted material. Show reasons for style suggestions. Support ignore, never-suggest-again and personal dictionary controls.

## 6. API key, privacy and security

### BYOK is not automatically safer

Chrome documentation explicitly says extension storage is not encrypted. Do not put a raw Anthropic API key in chrome.storage.local and call it secure.

Recommended:
- Initial release: platform-managed backend credentials with usage limits, metering and transparent data handling.
- macOS BYOK: store the key in macOS Keychain and call Anthropic through a native app/backend boundary.
- Browser BYOK: defer until a defensible design exists; consider a companion native service/native messaging host or a clearly documented local-risk mode.
- Hybrid billing: add after cost controls, usage accounting and abuse prevention are operational.

### Chrome Web Store policy

The extension needs an accurate privacy policy and clear disclosures covering what text is read, where it is sent, why it is sent and which processors receive it. User consent must be affirmative and informed. Data use must stay within the disclosed single purpose; permissions must be minimal.

Implementation requirements:
- No page-content collection while disabled.
- No background browsing-history collection.
- Site exclusions and pause controls.
- Sensitive-field exclusions where identifiable.
- Explicit disclosure before remote AI processing.
- HTTPS only.
- No human review of user writing except narrow policy-permitted cases with required consent.
- No raw content retention by default.
- Deletion controls for saved history/profile data.
- Document all third-party processors.
- Never use writing content for advertising.

Sources:
- https://developer.chrome.com/docs/webstore/program-policies/policies
- https://developer.chrome.com/docs/webstore/program-policies/limited-use
- https://developer.chrome.com/docs/extensions/develop/security-privacy/user-privacy
- https://developer.chrome.com/docs/extensions/develop/security-privacy/stay-secure

### Prompt injection

Document text is untrusted data and may contain instructions intended to change model behaviour. Separate system instructions from document content, treat text as quoted data, and never let content being checked change tools, policies or application state. The proofreading path should not have browser-control or filesystem tools.

### Data architecture

Keep content ephemeral by default:
- Send minimum context needed.
- Do not store complete documents by default.
- Store preferences separately from document content.
- Make history opt-in.
- Define retention/deletion before account sync.
- Redact text from telemetry and crash reports.
- Do not log API keys, full prompts or full outputs by default.

## 7. Product experience

The product should be available without constantly demanding attention:
- Subtle category-specific underlines.
- Popovers on hover, keyboard focus or deliberate selection—not every keystroke.
- Small indicator for available suggestions.
- User-controlled check categories.
- No modal interruptions while composing.
- Obvious apply and undo.
- Respect dismissals and avoid repeating ignored suggestions.

Suggestion bubble hierarchy:
1. Category and severity.
2. Recommended replacement.
3. Original text when useful.
4. One-sentence explanation.
5. Alternative words/phrases.
6. Apply and Dismiss.
7. Optional Rewrite or Explain.

Keep obvious spelling corrections compact; allow nuanced style suggestions to expand.

Distinct modes:
- Proofread: correctness first.
- Improve: clarity, concision and vocabulary.
- Tone: adapt for audience and intention.
- Rewrite: instruction-driven transformation.
- Translate: separate translation workflow with locale/terminology controls.
- Custom: user-defined rules.

Use the Chrome side panel for document overview, grouped issues, tone/clarity overview, writing profile, settings, bulk review and manual rewriting.

## 8. Recommended MVP

The MVP must prove the core loop:
1. Chrome Manifest V3 extension.
2. Standard input and textarea support.
3. Generic contenteditable support.
4. Deterministic spelling/grammar checks.
5. Claude contextual correction and explanation.
6. Inline underlines or a reliable issue marker.
7. Hover/focus suggestion bubble.
8. Alternatives and one-click apply.
9. Dismiss and ignore.
10. Cursor/selection preservation and stale-range rejection.
11. Pause, site exclusions and privacy disclosure.
12. Settings for language, tone and check categories.

Defer:
- Universal macOS app support.
- Plagiarism and AI-text detection.
- Enterprise SSO, DLP, audit logs and team administration.
- Full document storage and cross-device sync.
- Broad multilingual parity.
- Large library of site-specific integrations before generic adapters are stable.
- Billing complexity beyond the initial model.

Acceptance gates:
- Short/long text, paragraphs and rapid typing.
- Unicode, emoji, apostrophes, smart quotes and mixed scripts.
- Cursor/selection preservation.
- Undo behaviour.
- Stale suggestions cannot overwrite newer text.
- React re-render and DOM mutation recovery.
- Multiple editors per page.
- Scroll, zoom, resize and device scale.
- Keyboard navigation and accessible labels.
- No text sent when paused/excluded.
- No content in logs.
- Latency and failure measurements.
- Regression suite for each supported adapter.

## 9. Research gaps requiring prototypes

1. Reliability of mirrored highlighting across Gmail, LinkedIn, Slack and common forms.
2. Robust Google Docs integration without brittle internal DOM dependencies.
3. Microsoft 365 text/selection API compatibility.
4. Which macOS applications expose settable accessibility text attributes.
5. Whether Swift helper + Tauri shell provides a smooth permissions/update experience.
6. Economically viable LanguageTool deployment/licensing.
7. False-positive rate of Claude style checks on real business and casual writing.
8. BYOK versus subscription-credit preference.
9. Best local/small-model/strong-model routing.
10. Real p50/p95 latency and per-active-user costs.

Build a benchmark corpus with representative writing, labelled errors, locale variants, acceptable alternatives and adversarial cases. Score precision, recall, false-positive rate, semantic preservation, range correctness, latency and cost.

## 10. Source register

Primary vendor/platform sources reviewed 16 December 2026:

| Area | Source |
|---|---|
| Grammarly features | https://www.grammarly.com/features |
| Grammarly pricing | https://www.grammarly.com/plans |
| LanguageTool API | https://dev.languagetool.org/public-http-api |
| LanguageTool commercial API | https://help.languagetool.org/hc/en-us/articles/39254488835095-Does-LanguageTool-offer-an-API |
| DeepL Write | https://www.deepl.com/en/features/write |
| DeepL styles and tones | https://support.deepl.com/hc/en-us/articles/9710730337820-Customize-your-text-with-DeepL-Write |
| QuillBot Chrome extension | https://quillbot.com/app/chrome-extension |
| Claude API pricing | https://platform.claude.com/docs/en/about-claude/pricing |
| Chrome content scripts | https://developer.chrome.com/docs/extensions/reference/manifest/content-scripts |
| Chrome scripting | https://developer.chrome.com/docs/extensions/reference/api/scripting |
| Chrome side panel | https://developer.chrome.com/docs/extensions/reference/api/sidePanel |
| Chrome user privacy | https://developer.chrome.com/docs/extensions/develop/security-privacy/user-privacy |
| Chrome Web Store policies | https://developer.chrome.com/docs/webstore/program-policies/policies |
| Chrome Custom Highlight guidance | https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/highlight-text-ranges |
| CSS Custom Highlight API | https://developer.mozilla.org/en-US/docs/Web/API/CSS_Custom_Highlight_API |
| Apple NSSpellChecker | https://developer.apple.com/documentation/appkit/nsspellchecker |
| Apple NSTextView | https://developer.apple.com/documentation/appkit/nstextview |
| Apple AXUIElement | https://developer.apple.com/documentation/applicationservices/axuielement_h |
| Apple AX attribute setting | https://developer.apple.com/documentation/applicationservices/1460434-axuielementsetattributevalue |
| Apple selected text accessibility | https://developer.apple.com/documentation/appkit/nsaccessibilityprotocol |

### Evidence quality

Official vendor/platform documentation supports documented capabilities, policies and published prices. Vendor feature descriptions are not independent accuracy benchmarks. Cost calculations are illustrative token arithmetic, not measured operating costs. Positioning and architecture recommendations require prototype and customer validation.
