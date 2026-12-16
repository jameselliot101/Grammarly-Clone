# WriteWise — Architecture Decision Records

**Date:** 16 December 2026  
**Status:** Proposed decisions pending prototype validation.

## ADR-001 — Chrome-first delivery
Prioritise the Chrome extension's end-to-end correction loop before macOS system-wide integration. The extension is the clearest demonstration of the product promise and provides a constrained environment for validating ranges, overlays, suggestions, apply/undo and latency. macOS system-wide integration depends on third-party accessibility support and requires separate feasibility work.

## ADR-002 — Hybrid deterministic + Claude engine
Use deterministic language checking for fast spelling/grammar signals and Claude for contextual corrections, explanations, tone, alternatives and rewriting. LLM-only checking is unnecessarily expensive and can be inconsistent for mechanical errors; rules-only checking cannot provide nuanced editorial assistance.

## ADR-003 — Shared versioned suggestion contract
Both clients consume one versioned JSON issue/rewrite contract. All source offsets must use a documented UTF-16 convention or explicit tested conversion at boundaries.

## ADR-004 — Range-safe editor adapters
Use separate editor adapters; use CSS Custom Highlight API for supported rich-text ranges and a separate mirror-overlay strategy for input/textarea. Input/textarea values are not normal DOM text nodes. Editor frameworks also mutate DOM and selection state. Avoid generic innerHTML-based insertion.

## ADR-005 — Native Swift bridge for macOS system-wide assistance
Keep Tauri/React as the desktop shell, but implement system-wide accessibility operations in a small native Swift/AppKit component. Apple provides native Accessibility and text-checking APIs, but attribute support differs by application.

## ADR-006 — No raw API keys in extension storage
Do not store Anthropic API keys in chrome.storage.local and describe that as secure. Chrome documentation explicitly notes extension storage is not encrypted. Start with platform-managed usage or design a companion native credential bridge before browser BYOK.

## ADR-007 — Privacy by default
Do not retain full document content by default. Make remote processing explicit, minimise context, avoid content logging and disclose all processors. Chrome Web Store policies require transparency, informed consent and purpose-limited handling.

## ADR-008 — No fake parity claims
Treat plagiarism detection, AI-text detection, citation verification, enterprise DLP and universal application support as later integrations/workstreams. These require dedicated data, providers, validation and operational controls.

## ADR-009 — Product identity is provisional
Use WriteWise as the working name only. Trademark, domain, app-store and brand clearance have not been performed.
