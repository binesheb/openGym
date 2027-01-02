# openGym — Implementation Roadmap

**Canonical roadmap** · 2026-12-14 · **NOT ASSESSED**

Repository: `binesheb/openGym`. Record actual product scope, users, platforms, data sensitivity, integrations, constraints and lifecycle from code and project documentation; unknowns remain NOT ASSESSED.

## Industry baseline

Apply relevant controls proportionately:
- [NIST SSDF SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — secure SDLC.
- [OWASP ASVS 5.0.0](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [Cheat Sheets](https://cheatsheetseries.owasp.org/) — web/API controls and risk-based verification level.
- [CWE](https://cwe.mitre.org/) — weakness taxonomy.
- [SLSA v1.2](https://slsa.dev/spec/v1.2/) and [OpenSSF Scorecard](https://scorecard.dev/) — supply-chain practices.
- Applicable [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) and platform/vendor hardening.
- Tailor to mobile, embedded, scanner/device, network, data or docs scope; no certification claim.

## Requirements and design

- [ ] Identify authoritative PRD; record if absent and whether needed.
- [ ] Trace requirements to implementation, tests and acceptance evidence.
- [ ] Reconcile outdated or conflicting docs and designate one authoritative source per topic.
- [ ] Document architecture, data flows, trust boundaries, threat model, interfaces and ADRs.
- [ ] Link related security, release, installation and operations documents.

## Delivery plan

| Phase | Deliverable / exit criteria | Status |
|---|---|---|
| P0 Discovery | Inventory PRD, source, tests, dependencies, CI, deployment and docs | NOT ASSESSED |
| P1 Design | Architecture, threat model, data flows, ADRs, acceptance criteria | NOT ASSESSED |
| P2 Foundation | Reproducible build, configuration/secrets, CI and test harness | NOT ASSESSED |
| P3 Implementation | Requirements delivered with acceptance tests | NOT ASSESSED |
| P4 Assurance | Security, SCA, static, integration, resilience and recovery tests | NOT ASSESSED |
| P5 Release | Version, notes, SBOM, provenance/signing where feasible, deploy/rollback | NOT ASSESSED |
| P6 Operations | Monitoring, backups/restore, support and vulnerability response | NOT ASSESSED |

## Security and privacy

- [ ] Threat model assets, entry points, trust boundaries and abuse cases.
- [ ] Verify identity/authentication, authorization, least privilege and device/site isolation.
- [ ] Validate inputs, file formats, injection defenses, rate limits and abuse controls.
- [ ] Scan secrets; protect credentials in source, logs, images, CI and artifacts.
- [ ] Review transport/storage encryption, key lifecycle, data minimization, retention, deletion and audit.
- [ ] Review dependencies, licenses, provenance, patching, CI permissions, branch protection and pinned workflows.
- [ ] Review container/host/network exposure, service accounts, filesystem permissions and backups.
- [ ] For mobile/device/firmware: device identity, TLS, update signing, anti-rollback and local data protection.
- [ ] Findings require ID, severity, confidence, exact path/line, evidence, impact, standard mapping, remediation, verification and residual risk.

## Quality and release gates

- [ ] Unit, integration, end-to-end and negative/authorization tests.
- [ ] Static analysis, lint/type checks, SCA, license and secret scanning.
- [ ] IaC/container/device/configuration scanning where applicable.
- [ ] SBOM, artifact integrity/provenance and signing where supported.
- [ ] Compatibility, performance, accessibility and resilience tests as relevant.
- [ ] Migration, backup/restore, rollback and DR rehearsal for stateful deployments.
- [ ] CI evidence and no unresolved release-blocking findings before production.

## Operations and documentation

Document installation, prerequisites, ports/network flows, secrets, persistent data, migrations, health checks, monitoring, backups/restore, updates, rollback, support and EOL. Maintain authoritative PRD, architecture/ADR, SECURITY, testing, deployment, operations and troubleshooting docs as applicable. Cross-link, avoid conflicting copies and never store credentials here.

## Task register

Statuses: **NOT ASSESSED, OPEN, PLANNED, IN PROGRESS, BLOCKED, FIXED—UNVERIFIED, VERIFIED, ACCEPTED RISK**. VERIFIED requires implemented fix plus test/evidence, reviewer and date. Accepted risk requires rationale, approver and review date.

| ID | Task | Priority | Status | Evidence |
|---|---|---|---|---|
| ENG-001 | Repository and requirements baseline | High | NOT ASSESSED | Inventory and traceability |
| SEC-001 | Threat model and security assessment | High | NOT ASSESSED | Threat model and mapped tests |
| QA-001 | Automated quality/security gates | High | NOT ASSESSED | Passing CI reports |
| OPS-001 | Deployment, rollback and recovery validation | High | NOT ASSESSED | Rehearsal or justified N/A |

Record every finding with severity, confidence, path/line, evidence, impact, standard mapping, remediation, verification, dependencies, known owner and residual risk.

## Change control

Documentation-only improvements may proceed. Production, credentials, personal data, network exposure, firmware, destructive migrations and persistent storage changes require explicit approval, backup, change plan and rollback. Never claim fixes without implementation and verification. Review every audit cycle and preserve history.

## Review log

| Date | Result |
|---|---|
| 2026-12-14 | Standard roadmap baseline created; project-specific status NOT ASSESSED pending evidence-based review |


## Security review

See the canonical [Security Remediation Register](SECURITY-REMEDIATION-ROADMAP.md). The repository currently has an OPEN high-severity finding OG-SEC-001 for runtime signing material committed in the tracked data directory. Do not treat a local .gitignore entry or history rewrite as a substitute for owner-led key rotation.


## Governance addendum — phased milestones and observability

This section supplements this repository's canonical roadmap; it does not create a second plan or assert that controls are already implemented.

### Phased implementation milestones

| Phase | Deliverable | Owner | Status | Dependencies | Acceptance evidence |
|---|---|---|---|---|---|
| 1. Baseline | Confirm scope, lifecycle, requirements/PRD traceability, architecture and ADRs | Project owner: NOT ASSIGNED | NOT ASSESSED | Repository/product context | Reviewed requirements-to-component traceability and recorded ADRs |
| 2. Engineering | Implement prioritized milestones with unit, integration and regression tests | NOT ASSIGNED | NOT ASSESSED | Phase 1 | Reproducible build and passing automated tests |
| 3. Assurance | Complete risk-appropriate security, dependency, secret, license and supply-chain checks | NOT ASSIGNED | NOT ASSESSED | Phase 2 | Findings recorded with evidence; no unapproved critical/high release blockers |
| 4. Release | Validate deployment, rollback, operational documentation and recovery | NOT ASSIGNED | NOT ASSESSED | Phase 3 | Staged deployment evidence and successful rollback/recovery exercise where applicable |

### Operations, observability and incident response

Define project-appropriate health signals, structured logs, metrics, diagnostics, alert thresholds, audit events, retention limits and escalation/runbook links. Embedded projects should include device health, provisioning/update outcomes and recovery telemetry; infrastructure projects should include service reachability, configuration drift and backup health; applications should include request/error/latency and authorization-denial signals. Do not log credentials, tokens, employee/customer payloads or unnecessary personal data. Required instrumentation and operational tests: **NOT ASSESSED** until verified in source, deployment configuration and runtime evidence.

### Release-gate evidence

Record build and test commands/results, SAST/SCA/secret/license scan outputs, applicable IaC/container checks, SBOM and provenance verification where feasible, CI least-privilege review, deployment/rollback evidence, and backup-restore evidence for stateful components. Map web/API controls to versioned OWASP ASVS 5.0.0 requirements at a risk-appropriate level; use SSDF SP 800-218 v1.1, CWE classifications, SLSA and OpenSSF Scorecard practices, and applicable CIS/vendor guidance for other project types. Status remains **NOT ASSESSED** until evidence, reviewer and review date are recorded.


## Deployment lifecycle review — 2026-12-25

DEPLOY-DOC-001: update runbook now stops writers for backup, stores backup outside checkout, guards clean main fast-forward, waits for service state, and avoids hard reset; mutable image tags are not exact rollback. Documentation reviewed against Compose. No Docker/restore test.

Status: FIXED—UNVERIFIED for runtime/code items until the acceptance tests pass; documentation changes and static checks only verified. Reviewer: automated maintenance. No production execution or destructive operations.

Verification evidence, 2026-12-25, code revision `526b84f1efac43abd3e7c7964abbc5f08b094dd4`: Exact-code [Validate #29](https://github.com/binesheb/openGym/actions/runs/51782616729) PASS. Documentation is aligned with observed workflow/configuration; real backup/restore and update rollback remain untested.

## OG-WORKOUT-001 — cardio set prefill after exercise mode changes (2026-12-31)

Base `6302d6b63917717f393c095be614478054fb700d`; existing README guided workout/history prefill and explicit reps/time/cardio mode behavior in `history.js`. A previous completed reps or timed set for the same exercise could be treated as cardio history, creating new sets with undefined duration and speed. Require a complete finite positive duration and nonnegative speed before carrying a cardio set forward; otherwise use validated planned values and existing defaults. Preserve a genuine zero speed rather than substituting a nonzero default. No saved histories, exercise mode settings, other set modes, credentials or upstream release behavior changed. Existing owner standing instructions authorize routine fixes aligned with product intent. Synthetic regressions cover reps/time transitions, completed cardio and zero speed, incomplete/invalid history and plan fallback, with existing frontend suite and Compose validation. Status: IMPLEMENTED—VERIFICATION PENDING. Real device acceptance and OG-SEC-001 key remediation remain separate.

Verification — exact source `17c128664f3c35d7d0cdcd5fdd1410ffb5f6de56`, [Validate 53013262360](https://github.com/binesheb/openGym/actions/runs/53013262360) PASS: seven frontend test files, 195 tests (58 history tests including all three new regressions), API JavaScript syntax and Docker Compose configuration passed. This verifies pure synthetic set prefill, not physical training, actual sync or deployment. VERIFIED SOURCE/CI for OG-WORKOUT-001; no upstream release or production changes, and OG-SEC-001 remains unresolved.


## OG-WORKOUT-001A — truthful cardio plan summaries (1 January 2027)

The plan editor/export summary used JS truthiness and displayed a valid planned 0 km/h as 8 km/h, although the previously verified set prefill preserved zero. Share the existing validated cardio plan duration/speed defaults between summary and new set prefill. Valid zero, absent and invalid/nonfinite values now produce the same planned values in both; previous valid completed history still carries forward unchanged. Synthetic regression compares actual summary and prefill; no user records, other modes, production, key remediation or release touched.

Exact source `3aa677b326240b52e3d537bf5281739832014846`, [Validate 53148612658](https://github.com/binesheb/openGym/actions/runs/53148612658) PASS: 7 frontend test files, 196 tests (59 history tests including new regression), API syntax and Compose configuration verified. Physical acceptance and OG-SEC-001 key remediation remain separate.

## OG-WORKOUT-001B — truthful printed cardio plans (2 January 2027)

Existing guided workout and plan export requirements; previous OG-WORKOUT-001A fixed the editor summary and prefill, but plan-share.js's independently formatted print/PDF scheme retained the old truthiness defaults (a valid 0 km/h printed as 8). Base `7137ffc0c1c3ce643a4a05141899c920f2e72391`. Export and reuse the existing validated cardio-plan helper, preserving print layout and single/multiple-set notation, exact zero, valid numeric values and established invalid/missing defaults. Test actual generated HTML against editor summary across four synthetic cases; no real workout records, physical PDF printing, changes to share-file format, upstream release, keys or deployment. Status: IMPLEMENTED—VERIFICATION PENDING.

Verification (2 Jan 2027): exact source `62af66842a9891351874308f30dd02c95af1a367`, [Validate 53281762735](https://github.com/binesheb/openGym/actions/runs/53281762735) PASS: all seven frontend suites, 197 tests (60 history tests including the new four-case actual HTML regression), API JS syntax and Docker Compose config. VERIFIED source/CI; no actual PDF printed, personal workout data, release or deployment. OG-SEC-001 key remediation remains separate.

## OG-WORKOUT-001C — preserve exercise mode in shareable weekly plans (2 January 2027)

Existing README “Share a plan” and guided workout mode behavior. Base `4eec93e106ff2e3dd36a944b40e298fc031d68b6`. A plan containing explicitly configured cardio on a non-cardio catalogue exercise (or reps on a cardio catalogue exercise) lost its mode during export, so the recipient's plan could use different sets and units. Persist an explicitly selected valid mode and the existing timed-mode field; retain legacy implicit reps/cardio defaults, file format version, merge behavior and other settings. Test actual buildPlanBundle → JSON → parsePlan → mergePlan using synthetic routines, then compare workout sets and summaries; test legacy implicit mode round-trip and existing routine/week preservation. No personal data, deployment, release, or OG-SEC-001 key change. Status: IMPLEMENTED—VERIFICATION PENDING.

Verification (2 Jan 2027): exact source `a371f1ebae76f197819b22c7d2af1d2e91dd366e`, [Validate 53320975278](https://github.com/binesheb/openGym/actions/runs/53320975278) PASS: 7 frontend suites, 199 tests (62 history tests, including both actual share round-trip regressions), API syntax and Docker Compose configuration. VERIFIED synthetic source/CI. Existing recipient plan remains untouched when schedule replacement is disabled. No real data, production changes, upstream release or key remediation.
