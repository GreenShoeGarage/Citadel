# CITADEL v2.0.2

CITADEL is a local-first browser-based Threat Modeling Instrument for engineering teams. It connects architecture, data flows, trust boundaries, assets, interfaces, threats, mitigations, requirements, verification, evidence, review, baselines, and approvals into one traceable engineering model.

> Architecture becomes attack surface. Assumptions become evidence.

## v2.0 consolidation release

CITADEL v2.0 consolidates the complete v1 development roadmap into a single release surface. It preserves backward compatibility with v1.0–v1.13 projects while moving new projects to schema v3.

Primary workflow:

**DEFINE → MAP → BOUND → IDENTIFY → ANALYZE → MITIGATE → VERIFY → SIGN**

### Major capabilities

- Project context, architecture, data-flow and trust-boundary modeling
- Diagram pan/zoom, multi-select, grouping, routing, undo/redo, alignment and distribution
- Asset and interface registers
- STRIDE-style contextual threat analysis plus custom categories
- Attack paths, abuse cases, threat heatmap and configurable risk matrices
- Safety interaction, privacy, supply-chain and responsibility analysis
- Mitigations, security requirements, verification, evidence and formal findings
- Bidirectional Trace View
- Local evidence attachments with SHA-256 and ZIP packaging
- Workshop Mode, object-level review comments and guided review coverage
- Reusable threat/control libraries, project templates and organization templates
- Immutable baselines, checkpoints, model delta and change-driven re-review
- Large-model tables, bulk edits, saved views/searches and stable-ID navigation
- Professional report builder and dedicated print packages
- Canonical SHA-256, ECDSA P-256 signing, detached signatures and package verification
- JSON/CSV/Mermaid/DOT interoperability with preview and explicit conflict policy
- Easy/Advanced modes, mobile review navigation and accessibility controls
- Autosave recovery, schema migration, diagnostics, reference repair and import sanitization
- v2 Release Audit for engineering-model readiness and implementation coverage

## Run

Open `index.html` in a current browser. No server or account is required. Static hosting also works.

## Local-first security model

CITADEL does not require cloud processing, analytics, or accounts. Project data stays in the browser unless the user explicitly exports or otherwise transfers it. Evidence attachments are stored browser-locally in IndexedDB.

Typed approval, SHA-256 integrity, and ECDSA signatures are intentionally distinct. A valid cryptographic signature demonstrates that the corresponding private key signed a model hash; it does not by itself establish the real-world identity or authority of the key holder.

## Important limitations

CITADEL assists systematic threat modeling. It does not fabricate vulnerabilities, CVEs, exploitability, penetration-test results, or an overall “security score.” It does not replace penetration testing, code review, vulnerability scanning, formal hazard analysis, privacy/compliance assessment, certification activity, or professional security judgment.

## Portability

Use JSON for model interchange. Use the complete CITADEL ZIP package when evidence file bytes, baselines, histories, reports, public verification metadata, and manifest hashes need to travel together.


## v2.0.2 startup recovery fix

- Hardened preference parsing so malformed/legacy UI preferences cannot abort initialization.
- Added automatic one-time UI preference recovery while preserving project data.
- Added visible startup diagnostics instead of a blank workspace if initialization still fails.
- Hardened reduced-motion preference detection against malformed stored JSON.


## v2.0.2 startup parser fix

Renamed the specialized-workspace global helper previously called `top()` to `specializedWorkspaceHeader()`. `top` is a browser-reserved window global (`window.top`), and the old declaration could stop the entire script from parsing with `Identifier 'top' has already been declared`. No project data migration is required.
