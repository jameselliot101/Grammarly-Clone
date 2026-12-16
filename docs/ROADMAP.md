# Development Roadmap

## Phase 0 — Product foundation
- [x] Identify product vision and two primary clients.
- [x] Record Grammarly-class feature catalogue.
- [x] Record initial technology recommendations.
- [x] Create initial UI concept SVG.
- [ ] Confirm final product name and visual identity.
- [ ] Finalise MVP acceptance criteria and supported editor matrix.

## Phase 1 — Shared intelligence engine
- [ ] Create repository application structure and development instructions.
- [ ] Define versioned issue and rewrite schemas.
- [ ] Create FastAPI service and health endpoint.
- [ ] Add deterministic spelling/grammar adapter and evaluate licensing.
- [ ] Add Claude provider adapter and structured output validation.
- [ ] Implement analyse, rewrite and explain endpoints.
- [ ] Add unit tests, fixtures and latency/cost instrumentation.

## Phase 2 — Chrome MVP
- [ ] Create Manifest V3 extension.
- [ ] Detect textarea and input fields.
- [ ] Add contenteditable adapter.
- [ ] Implement debounced analysis and cancellation.
- [ ] Render inline underlines without corrupting page layout.
- [ ] Build premium suggestion popover.
- [ ] Implement apply, dismiss and alternatives.
- [ ] Preserve cursor, selection, input events and undo where supported.
- [ ] Test on a defined set of real websites and editor frameworks.

## Phase 3 — Chrome hardening
- [ ] Add keyboard navigation and accessibility.
- [ ] Add per-site controls and sensitive-field exclusions.
- [ ] Add rich-text editor adapters.
- [ ] Add document-level feedback and writing overview.
- [ ] Add regression and browser automation suites.
- [ ] Complete permissions and privacy review.

## Phase 4 — macOS workspace
- [ ] Create Tauri 2 + React application.
- [ ] Integrate shared API client and suggestion components.
- [ ] Build dashboard and writing assistant.
- [ ] Build Rewrite Studio and vocabulary experience.
- [ ] Add local preferences and personal dictionary.
- [ ] Add secure credential storage and settings.
- [ ] Package and test macOS builds.

## Phase 5 — System-wide macOS assistance
- [ ] Research Accessibility API capabilities and permission model.
- [ ] Prototype selected-text reading and replacement.
- [ ] Define supported application compatibility matrix.
- [ ] Build safe floating suggestion panel.
- [ ] Test cursor restoration, undo and app-specific behaviour.
- [ ] Add exclusions for sensitive fields and unsupported apps.

## Phase 6 — Accounts and commercialisation
- [ ] Implement BYOK configuration.
- [ ] Design platform-funded credits and subscription metering.
- [ ] Add account and sync services if required.
- [ ] Add user-controlled writing profiles.
- [ ] Add optional history with clear retention controls.
- [ ] Research specialist plagiarism provider integrations.
- [ ] Conduct security, privacy and commercial readiness reviews.

## Release gates

Do not mark a phase complete until its acceptance tests pass. Keep a changelog of verified implementation, and distinguish shipped functionality from prototypes, research and proposals.
