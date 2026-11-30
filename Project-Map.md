# Project map & engineering architecture

> OWERVA · Engineering reference · Revision 0.1 · 28 November 2026

## 1. Product and delivery map

OWERVA is one inspection engine with several delivery surfaces. The CLI is the reference implementation. The dashboard, API, CI, and SDK consume the same versioned contracts, not separate audit engines. This document maps the founding blueprint (§§4–9, 19–27, 32–34) to proposed packages and tickets.

| Surface | Responsibility | Milestone | Depends on |
|---|---|---|---|
| CLI | Local execution, configuration, progress, export, gate exit codes | P1 | Core, config, schema, reporters |
| HTML report | Offline evidence and coverage review | P1 | Validated result bundle |
| CI | CLI invocation, thresholds, artifacts | P1 basic; P4 action/SARIF | CLI, policy |
| API | Project resources, jobs, permissions, event feed | P4 | Contracts, storage, queue |
| Dashboard | Guided setup, evidence investigation, comparisons | P4 | API, shared schema, UI system |
| SDK | Auditors, discovery, reports, integrations | Internal P1; public P5 | Stable schema and permissions |
| Managed service/device integrations | Optional remote capacity and collaboration | P5+ | Reviewed platform and economics |

## 2. Architecture: dependency direction

```text
LOCAL EXECUTION (P1–P3)                 SELF-HOSTED (P4+)
┌───────────────────────┐             ┌────────────────────────┐
│ CLI / CI              │             │ Dashboard / API client │
└──────────┬────────────┘             └────────────┬───────────┘
           │                                       ▼
           │                             ┌─────────────────────┐
           │                             │ API / control plane │
           │                             │ Auth · DB · outbox  │
           │                             └──────────┬──────────┘
           │                                        ▼
           │                             ┌─────────────────────┐
           │                             │ Queue + worker host │
           │                             └──────────┬──────────┘
           ▼                                        ▼
┌───────────────────────────────────────────────────────────────┐
│ Core runner: validate → plan → execute → normalize → compare │
│ Shared config · schema · scope · budgets · policy             │
└────────┬───────────────────────┬─────────────────────┬────────┘
         ▼                       ▼                     ▼
   Discovery/HTTP          Browser worker          Security/source
   crawler · links         PW · axe · LH          Approved adapters
         │                       │                     │
         └───────────────────────┴─────────────────────┘
                                 ▼
                    Evidence + normalized observations
                                 ▼
           Local JSON/files (SQLite optional) OR PG + artifact store
                                 ▼
                    Reports · compare · CI · dashboard
```

The arrows represent control/data flow, not unrestricted network access. Browser and external scanners live beyond an execution trust boundary; they receive narrowly scoped inputs. Only the runner/storage service persists results. In server mode an egress enforcement boundary must apply to every scanner process, including redirects and subresources. A queue is coordination, not a security sandbox. The control plane does not open target URLs itself. Local mode shares interfaces, not service dependencies.

## 3. Inspection engines and their coverage

| Engine | Initial capability | Later capability | Required access | Tickets |
|---|---|---|---|---|
| Performance | Lab metrics + Lighthouse diagnostics | Repeats, field data, correlation | L1 / optional field data | T15, T51 |
| Visual | Overflow and screenshot | Clipping, hit testing, visual baselines | L1, L2 for protected views | T14, T22–23 |
| Experience | Known page/navigation observations | Defined journeys and traces | L1 benign, L2 state changes | T13, T21, T32 |
| Access | axe findings, manual checks | Stateful keyboard/modal checks | L1/L2 | T15, T21 |
| Compatibility | Chromium baseline | Firefox/WebKit, support datasets, real-device adapter | L1/L2 | T20, T23, T51 |
| Security A | HTTPS, headers, cookies, mixed content | Optional detailed TLS | L1 low impact / L2 deeper | T14, T31 |
| Security B/C | Not in public MVP | Approved ZAP, role and workflow assertions | L2 | T30–32 |
| Security D | Not in public MVP | Source, dependencies, secrets, curated optional templates | L3 (active network tests also L2) | T33 |
| Reliability | Request failures | Fault simulation, controlled load/soak | L1 passive / L2 controlled | T13, T22, T51 |
| Discoverability | Titles, broken links | Canonical, robots, sitemap, structured data | L1 | T14, T23 |
| Privacy | Observable cookie attributes | Before/after approved consent interactions | L1/L2 as appropriate | T14, T23 |

L1 public = bounded observation; L2 authorized = documented permission and approved scope; L3 source = repository access. L3 does not grant network permission automatically. No automated score represents complete safety, legal compliance, user satisfaction, WCAG conformance or search ranking.

## 4. Repository map (target, not day-one scaffolding)

```text
owerva/
  apps/
    cli/                    # argument parser, terminal, process exit codes
    api/                    # routes, auth middleware, service orchestration
    dashboard/              # Next.js app, evidence-focused screens
  packages/
    schema/                 # runtime schemas, shared TS types, versioning
    config/                 # read/validate/resolve profile and snapshot
    scope/                  # URL policy, permission and budget contracts
    core/                   # lifecycle, planning, orchestration, cancellation
    crawler/                # bounded discovery and route sampling
    browser/                # context and safe browser adapter
    evidence/               # artifact metadata, storage interface, redaction
    findings/               # normalization, fingerprints, diff
    policy/                 # CI gate evaluation, required coverage
    reporters/              # JSON, HTML; later CSV/SARIF/PDF
    storage/                # local bundle/SQLite, PostgreSQL repositories
    plugin-sdk/             # capability-limited extension contracts
    auditors/               # performance, access, responsive, visual,
                            # experience, compatibility, security,
                            # reliability, discoverability, privacy
    adapters/               # lighthouse, axe, zap, semgrep, trivy,
                            # gitleaks, osv, testssl, nuclei, k6
  workers/                  # discovery/browser/security/source worker hosts
  integrations/github-action/
  fixtures/                 # web, visual, accessibility, security, source
  examples/                 # config and approved scenarios
  infrastructure/           # OCI Containerfiles, Compose, deployment notes
  docs/                     # handbook, contracts, ADRs, rule authoring
  .github/workflows/
  README.md  CONTRIBUTING.md  SECURITY.md  LICENSE
```

Added scope/evidence/policy/storage packages make the blueprint's logical boundaries explicit. Start only with schema, config, scope, core, CLI and fixtures. Promote directories to independent packages only when dependencies justify them; circular dependencies are prohibited. Suggested imports: schema has no internal dependencies; config/scope import schema; browser/crawler/auditors import schema + capability interfaces; core composes these via injected adapters; apps import core/services; dashboard imports schema/API client only. Storage implements ports without importing UI. External scanners never import the API.

## 5. Work breakdown and critical path

| ID | Work item | Prerequisite | Output / acceptance | Priority |
|---|---|---|---|---|
| T00 | Web, Git, TS learning | None | Practice PR, typed function | P0 |
| T01 | Toolchain, workspace, CI | T00 (can overlap) | Clean build on fresh clone | P0 |
| T10 | Versioned contracts/config | T01 | Valid/invalid fixture schema tests | P1 |
| T11 | Scope policy + fixtures | T10 | Forbidden destinations denied; bounded fixture | P1 |
| T12 | Runner + CLI vertical slice | T10–11 | JSON bundle; cancel/error semantics | P1 |
| T13 | Crawler/browser | T11–12 | Scope-aware page ledger and screenshot | P1 |
| T14 | Evidence/native rules | T13 | Hashed artifacts, good/bad tests | P1 |
| T15 | Lighthouse/axe | T13–14 | Normalized results and raw provenance | P1 |
| T16 | Reports, diff, policies, release | T12–15 | CLI candidate and CI gate | P1 |
| T20 | Browser matrix | T16 | Multi-engine coverage incl. partial | P2 |
| T21 | Journeys/access state | T20 | Step assertions and traces | P2 |
| T22 | Visual baseline/resilience | T20–21 | Stable masks and network fault checks | P2 |
| T23 | Additional rules/privacy | T20–22 | Coverage and applicability tests | P2 |
| T30 | Authorization/containment | T11, T16 | Reviewed safety controls | P3 |
| T31 | ZAP/TLS adapter | T30 | Approved fixture-only execution | P3 |
| T32 | Role/workflow tests | T21, T30 | Test identity matrix + cleanup | P3 |
| T33 | Source adapters | T30 | Redacted source report, licenses | P3 |
| T40 | Storage/API | T16, T30 | Migration/API/auth contract tests | P4 |
| T41 | Queue/worker | T40, T30 | Idempotence/cancel/recovery tests | P4 |
| T42 | Dashboard | T40–41; mocks earlier | Core screen flows and accessibility | P4 |
| T43 | Team/deploy/CI | T40–42, P3 review | Backup/restore; permissions; integration | P4 |
| T50 | Scale/observability | T43 | Capacity benchmark | P5 |
| T51 | Field metrics/devices/load | T22, T30, T50 | Approved workload and provenance | P5 |
| T52 | SDK/AI/advanced reports | T43, T50 | Versioned plugin tests and consent | P5 |

Critical path to first public CLI: T00 → T01 → T10 → T11 → T12 → T13 → T14 → T15 → T16. Start P3 containment design early; release P3 only with sign-off. UI prototypes can proceed with mocked results after T10, not by coupling UI to unfinished scanner internals. No dates fixed: use effort ranges in Implementation Handbook.

## 6. Runtime lifecycle and ownership

```text
queued → validating → discovering → running → analyzing → completed
           │              │          │           │
           └──────────────┴──────────┴───────────┴──→ partial / failed / cancelled
```

State transitions are validated by core and persisted by the run repository. `completed` = all planned execution finished, not every test passed. `partial` = useful output plus missing/failed coverage. `failed` = no trustworthy result or unrecoverable engine error. `cancelled` = operator cancellation; preserve completed observations. Preflight validation failure records reason and returns invalid config code. Cleanup runs for all terminal paths. Policy outcome is separate (`pass`, `fail`, `inconclusive`, or `not-evaluated`). A failure with missing required coverage may be displayed as inconclusive gate plus known failures, never pass.

| Step | Owner | Output | Failure handling |
|---|---|---|---|
| Resolve profile | config | Canonical config hash | Reject bad input |
| Authorize/validate | scope | Scope snapshot | Deny before execution |
| Discover | crawler | Route ledger | Record skipped/error |
| Plan | core | Planned check IDs + budgets | Explain exclusions |
| Execute | worker/adapters | Test results and artifacts | Timeout/cancel/retry policy |
| Normalize | findings | Observations/fingerprints | Reject malformed output |
| Persist | storage/evidence | Immutable manifest + hashes | Atomic writes, retry safely |
| Compare/gate | findings/policy | Diff, gate and coverage | Incomparable / inconclusive |
| Report/cleanup | reporters/core | HTML/JSON, resource release | Keep partial result, log error |

## 7. Data model and relationship map

```text
Project 1 ── * Target 1 ── * ScopeApproval (versioned/expiring)
Project 1 ── * ScanProfile (versioned)
Project 1 ── * Scenario / Policy / Integration
Target  1 ── * ScanRun (config + scope + versions snapshot)
ScanRun 1 ── * PageResource / CoverageEntry / RunEvent
ScanRun 1 ── * TestResult 1 ── * FindingObservation
Finding 1 ── * FindingObservation (* across multiple scans)
Observation * ── * EvidenceArtifact (through reference table)
Project 1 ── * Baseline ── 1 ScanRun
Finding 1 ── * Suppression (reason + expiry + reviewer)
```

| Entity | Key fields / integrity |
|---|---|
| Project/target | IDs, owner/workspace, origin, environment, timestamps |
| ScopeApproval | Target, permission reference, permitted origins/paths/methods/intensity, expiry, approver |
| ScanRun | ID, project/target, configHash, status, gate, versions, start/end, budget counts |
| PageResource | Run, canonical URL, discovery origin, disposition, response/redirect metadata |
| TestResult | Run, check key, rule/version, environment, outcome, duration, reason |
| CoverageEntry | Run, planned check key, route/browser/viewport, actual disposition and reason |
| Finding | Project, fingerprint (unique per project), category, lifecycle, first/last seen |
| FindingObservation | Run/test/finding, severity, confidence, verification, location, evidence, remediation, reproduction |
| EvidenceArtifact | Run, storage key, hash, bytes, MIME, redaction status, retention, access class |
| Baseline | Approved run, reviewer/time, method identity |
| Policy/Suppression | Versioned rule requirements, thresholds; suppression reason/reviewer/expiry |
| RunEvent | Monotonic per-run seq, type, timestamp, sanitized payload |

A test result can pass with zero observations; a skipped test has no passing evidence. An observation is immutable until authorized retention deletion; the finding lifecycle is mutable with history. Expired suppression never removes evidence. Index server tables on project/run/status, fingerprint, event sequence and artifact keys; enforce foreign keys and per-project authorization. Use UTC timestamps and stable IDs. Do not put binary screenshot/trace bodies in PostgreSQL. Local bundle portability is primary; storage abstractions preserve schema semantics across SQLite and PostgreSQL rather than sharing SQL migrations.

### Example result bundle and configuration (proposed)

```text
runs/<run-id>/
  manifest.json        # versions, config hash, start/end, status
  config.resolved.json # redacted reproducible configuration
  results.json         # tests, observations, coverage, artifacts metadata
  events.ndjson        # sanitized structured progress
  artifacts/<id>       # local file keys, content type in manifest
  report.html          # escaped offline report
```

```yaml
version: 1
project: { name: fixture-storefront }
target: { baseUrl: 'http://127.0.0.1:4173' }
scope:
  allowedOrigins: ['http://127.0.0.1:4173']
  maxPages: 1
  maxDepth: 0
profile: quick
browsers: [chromium]
viewports: [{width: 375, height: 812}, {width: 1440, height: 900}]
auditors: { performance: true, accessibility: true, visual: true }
evidence: { screenshots: on-failure, traces: off }
reports: { formats: [html, json] }
```

This example is for an explicitly approved local fixture, not a hosted URL. Local fixture mode must be independently enabled by the operator, not trusted solely because the config mentions a private origin. Validate unknown fields and normalize YAML scalars explicitly (quote enum values if parser requires). Do not store credentials in config or results.

## 8. API and asynchronous job map (P4 proposed)

| Method/path | Contract |
|---|---|
| GET /v1/projects | List only authorized projects; cursor pagination |
| POST /v1/projects | Create validated project |
| GET /v1/projects/:id/targets | List environments and scope status |
| POST /v1/projects/:id/scans | Validate config/approval; idempotency key; 202 + run ID |
| GET /v1/scans/:id | Status, progress, budgets, coverage, gate |
| GET /v1/scans/:id/events | Authorized SSE; sequence/resume, polling fallback |
| POST /v1/scans/:id/cancel | Authorized, idempotent cancellation |
| GET /v1/scans/:id/findings | Filters, cursor, sort and totals |
| GET /v1/findings/:id | Finding history and observations |
| GET /v1/artifacts/:id | Authorize project + artifact, bounded scoped download |
| POST /v1/projects/:id/comparisons | Validate two runs; return comparable/incomparable diff |
| PUT /v1/projects/:id/policies/:policyId | Role check; versioned policy update |

All endpoint names are design proposals. Define OpenAPI schemas, error envelope (`code`, `message`, `requestId`, safe details), authorization and request limits. Use no secrets in event payloads or URLs. A worker receives run ID, scope snapshot, capability-limited credentials and deadline, not general database access. Queue retry must not duplicate observations, evidence or application mutations. Use unique job/attempt keys and reconcile persisted job state with queue state.

## 9. Project governance and issue board

Recommended board columns: Backlog → Ready → In progress → Review → Verification → Done. Separate blocked status or label. Labels `phase:P1`, `engine:visual`, `type:bug`, `risk:security`, `good-first-issue`, `needs-design`, `blocked`. Milestones correspond to exit gates, not UI completion percentages. Every issue includes ID, goal, prerequisites, files, user behavior, acceptance, negative tests, resources, owner and reviewer. Every ADR records context, alternatives, decision, consequences and revisit trigger.

| Risk / decision | Owner role | Gate |
|---|---|---|
| SSRF/worker containment | Security reviewer + platform engineer | Before remote scans |
| Scanner false positives/coverage | Auditor maintainer + QA | Each release |
| Evidence data/privacy | Security reviewer + UI lead | Before authenticated artifacts |
| Plugin and dependency licenses | Maintainer | Before distributing binaries/images |
| UI accessibility | UI lead + QA | P4 screen acceptance |
| Brand name/package availability | Project owner | Before public release |

## 10. Traceability and decisions

Founding source sections: §§4–9 (levels, architecture, lifecycle), §§10–18 (engines), §§19–26 (profiles, UX, findings, plugins/config/model), §27 (threats), §§31–34 (benchmarks, roadmap, repository, CI), §§35–43 (governance and limits). The two supplied files agree materially on these fundamentals. Ticket IDs, data cardinalities, API paths, status definitions, extra packages and board labels are proposed, not implemented or user-approved. Local JSON-first and P1 basic comparison/CI are deliberate simplifications/ordering choices. Auth selection, exact queue versions, worker network boundary, retention/legal policy and brand clearance remain open. See Stack Guide for selection and Handbook for acceptance tests.
