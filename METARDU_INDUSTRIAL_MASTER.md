# MetaRDU Industrial — Master Product and Engineering Specification

**Status:** Living source of truth · **Version:** 1.0 · **Repository:** https://github.com/error302/metardu-industrial

## 1. Authority and agent operating contract
This document supersedes earlier plans where they conflict. Preserve commercial paid features. The existing repository is the implementation baseline, not a disposable prototype. Mining is the first commercial priority; marine and offshore are the second. No claim of readiness is valid without evidence.

At the beginning of EVERY agent session:
1. Read this entire document, repository instructions, README, architecture, roadmap, recent commits, open PRs/issues and `docs/IMPLEMENTATION_STATUS.md` if present. Inspect git status, branch, remotes and worktree; never discard another agent's changes.
2. Record commit SHA, branch, actual feature inventory, failing tests and current phase. Compare implementation with this specification. Do not assume a feature is complete because a dialog or README exists.
3. Run baseline checks using actual package scripts and Cargo manifests. Identify environmental blockers. Choose the earliest unmet release gate, unless the owner explicitly redirects work.
4. Implement a coherent vertical slice on a feature branch. Reuse existing components and IPC contracts. Add regression tests, migration handling and documentation. Never replace working modules simply to match a mockup.
5. Run relevant tests, lint, typecheck and build; report exact commands, exit codes and failures. Inspect actual UI at target sizes. Do not fabricate screenshots, survey results, benchmarks or successful tests.
6. Update `docs/IMPLEMENTATION_STATUS.md` with date, SHA, phase, completed acceptance criteria, changed files, test evidence, unresolved risks, next task and migration notes. Commit only relevant changes; open a reviewable PR when permitted. Never merge, release or deploy without appropriate authorization.
7. Continue from this checkpoint next session. Keep this master file stable; changes to scope or commercial policy require owner approval. Status belongs in the status file, not competing roadmaps.

## 2. Product mission and commercial scope
A desktop-first, offline-capable engineering workstation for mine surveyors, hydrographic surveyors, offshore survey data processors and field crews. Transform raw measurements into traceable, reviewable quantities and deliverables. Compete on workflow speed, transparent numerical methods, data interoperability and affordability, not unsupported claims of superiority or certification.

First sellable workflow: **EOM Auditor Pro** — end-of-month stockpile, excavation and production quantity verification. Second: hydrographic survey QA/QC and dredging quantity verification. Third: offshore online survey and field workflows. Avoid expanding feature count until the first workflow is reliable. Do not position the application as a safety-certified navigation system, mine planning optimizer or autonomous equipment controller.

Personas: field surveyor imports and validates data; processing surveyor builds surfaces and calculates; reviewer approves or rejects; manager reads quantities and exports; site administrator manages licenses and project access. One person may perform multiple roles, but audit records must distinguish actions.

## 3. Existing baseline and discovery
Prior repository inspection found Tauri 2, Rust `crates/metardu-core`, React 19, TypeScript/Vite, OpenLayers, Cesium, Zustand, Tailwind, a large `src/screens/workspace-shell.tsx`, EOM dialogs, layout profiles, many mining/marine IPC commands, license and report-counter modules. README claims are not test evidence. Recheck current HEAD. Earlier GitHub write attempt returned 403; local coding agents should use their authorized checkout. No previous chat patch is assumed installed.

Inspect `src/App.tsx`, `src/screens/workspace-shell.tsx`, `src/components/eom-auditor-dialog.tsx`, `src/components/eom-reconciliation-wizard.tsx`, `src/stores/app-store.ts`, survey/project stores, `src/lib/tauri-ipc.ts`, `src-tauri`, `crates/metardu-core/src/mining/{eom,dem,volume,dxf_import,las,csf,license,report,report_counter}.rs`, marine modules, CI and release workflows. Inspect actual filenames before creating new ones. Existing numerical and commercial APIs must remain compatible or have explicit migrations.

Known audit findings to verify: automatic RANSAC flat baseline; DEM alignment by array indices rather than coordinates; NoData replacement by baseline; possible silent DEM resolution changes; incomplete runtime uncertainty/independent checks. Prior audit documents may be stale. Fix these before commercial release.

## 4. Architecture and boundaries
- Rust is authoritative for file parsing, spatial transforms, numerical processing, validation, licensing, job execution, persistence and report generation. React renders and collects input; never duplicate authoritative calculations in JavaScript.
- Tauri IPC uses typed request/response schemas, versioned DTOs, structured errors with actionable codes, bounded payloads and cancellation. Validate all inputs on Rust side. Do not expose arbitrary filesystem or shell access.
- OpenLayers for 2D; Cesium for 3D where supported; reuse existing point-cloud renderer. Shared selection IDs, layer visibility, camera extent and project CRS. Keep heavy arrays out of Zustand; stream tiles/chunks and retain handles. Do not create duplicate map instances on every state change.
- Project model: project UUID, site, domain, horizontal CRS, vertical reference, units, local-grid transformation, survey epochs, dataset registry, AOIs, surfaces, calculation recipes, QC findings, approvals, reports and job history. Immutable input hashes; derived artifacts reference parents and algorithm versions. Use existing storage if adequate; otherwise migrate to transactional local metadata (SQLite or equivalent) and managed artifact directories. Never embed multi-GB point clouds in JSON.
- Atomic saves, schema versions, migrations, recovery journal, backup/restore, relative portable paths, missing-source relinking, read-only handling, disk-space checks. Preserve original raw files. Export portable project package with manifest and optional raw inputs; validate on import.
- Job lifecycle queued/running/canceling/canceled/failed/succeeded; unique IDs, monotonic progress per stage, elapsed time, warnings, structured logs, result handles. Bounded concurrency, memory budget, cooperative cancellation, atomic output publication; recover interrupted jobs without pretending they succeeded.
- Keep domain modules isolated behind shared spatial, project, job, reporting and licensing services. Avoid premature crate splitting; extract only when boundaries and tests justify it.

## 5. Visual design: Precision Workspace
Desktop-first professional technical workstation, not a website dashboard. Dark graphite/navy surfaces, restrained violet mining accent, marine cyan accent, neutral typography, semantic amber/red/green status plus text/icons. Preserve light theme, colorblind modes, reduced motion and density settings. Use existing design tokens; no arbitrary rainbow cards or oversized headings. Use perceptually appropriate terrain palettes and diverging cut/fill legend centered at zero. Numeric columns tabular, units always visible. No decorative stock imagery in the real viewport.

### 5.1 Shared shell
Top title bar: brand, domain switch, project/site/epoch breadcrumb, save state, license status, settings and native window controls. Compact contextual toolbar: import, select, pan, zoom, measure, section, undo/redo where supported, 2D/3D, view presets. Left explorer: project tree, datasets, surfaces, boundaries, measurements, results; search, visibility, context menu, multi-select, rename and zoom-to. Center viewport takes remaining space. Right inspector: selected object metadata, properties, parameters and QC. Bottom dock: jobs, results, warnings, console, profiles; collapsible. Status bar: coordinates, CRS, vertical reference, units, scale, job state and connection state where relevant. Resizable/collapsible panels, keyboard access, focus mode, saved layout profiles. Map must resize correctly when panels change. Use 1280×720, 1366×768, 1920×1080 and high-DPI checks; narrow widths use drawers rather than overlapping controls. Persist preferences; restore sensible defaults. Avoid modal chains; retain existing dialogs as transitional tools until integrated.

### 5.2 Workspaces and behavior
| Workspace | Central view | Inspector / results | Required workflow |
|---|---|---|---|
| Survey Data Studio | map, point cloud, classification | metadata, extents, density, CRS, file QC | import → inspect → classify → register |
| EOM Auditor Pro | current/reference/difference terrain, swipe or split | six-stage workflow, coverage, cut/fill, approvals | project → import → QC → surfaces → calculate → review/report |
| Stockpile Manager | site inventory polygons and terrain | pile ID, material, base, survey history, density source | define pile → approve base → calculate → inventory schedule |
| Pit & Bench Engineering | pit terrain, design overlays, section | bench bands, deviations, slopes, profiles | select design → validate → compare → export |
| Production Intelligence | site/epoch comparisons and charts | verified quantity history, reconciliation | compare approved runs; no invented KPIs |
| Hydrographic Processing | bathymetry, tracks, soundings | uncertainty, filters, coverage, standards checks | ingest → correct → grid → QC → deliver |
| Offshore Online Survey | tracks, sensor status, time series | fix quality, latency, alarms, offsets | configure → monitor → log → replay |
| Field Survey | map, observations, stakeout | residuals, coordinate tools, connection state | import/control → measure → validate → export |
| Report & Audit Center | report preview and history | provenance, QC, approvals, entitlement | review → approve → export → verify |

EOM UI: stage navigation shows actual completion and blocking errors, never hardcoded green ticks. Keep viewport visible during configuration. Display source names, reference type, CRS/datum, grid resolution, AOI, coverage and warnings. Run button disabled with explanation for invalid inputs. Results include gross cut/fill, signed net, valid area, missing area, method, units, uncertainty status and optional tonnage. Invalidate approval when any input/parameter changes. Preview reports without consuming quota; export obeys existing commercial rules. Empty/loading/error/canceled states must be meaningful. Use real data, not mock metrics.

## 6. Spatial foundation and data interoperability
Explicit horizontal and vertical references; projected metric or documented local engineering grid for volumes. Never treat degrees as meters. Distinguish ellipsoidal heights, orthometric heights, tidal datums, geoid models and local mine datum. Preserve axis order, units, epoch, transform provenance and grid files. Require known compatible references or documented reviewed transformation; no guessed EPSG or silent vertical conversion. Use tested PROJ/GDAL integrations where appropriate and supported; package required resources offline and verify dependency licenses.

Canonical grid geometry: dimensions, affine transform, pixel convention, CRS, vertical datum, units, NoData mask and source hash. Define row orientation and cell-center coordinates explicitly. Validate dimensions with checked multiplication, finite values, bounds, invertible transform and allocation limits. Align reference to target using world coordinates and inverse affine; nearest/bilinear as explicitly selected; no index-ratio stretching. No extrapolation by default. For interpolation, reject invalid neighbors or use documented policy with coverage flags. Support rotated grids or reject clearly until implemented. Distinguish valid zero from NoData. Normalize sentinels without destroying original metadata.

Formats: prioritize LAS/LAZ, GeoTIFF DEM, DXF TIN, CSV XYZ, GeoJSON and project packages. Add SHP/KML, LandXML, E57, PLY and vendor formats only with real fixtures and documented support. Validate headers, encoding, file size, coordinate ranges, classifications and corrupt input. For unsupported proprietary formats, offer documented conversion rather than claiming native compatibility. Export GeoTIFF with correct georeferencing, CSV with units/CRS, DXF with documented conventions, PDF and manifest. Round-trip tests mandatory.

## 7. Mining numerical engine and workflows
### 7.1 Ingest and surfaces
Read LAS metadata, scale/offset, bounds, point count, classification, CRS and return information. Stream large files; explicit sampling strategy and warning when reduced. CSF ground classification is a configurable method, not unquestioned truth: stockpile material may be incorrectly removed. Show original/classified preview, preserve classifications, allow reviewed overrides and compare retained points. Build DSM/DTM/TIN as appropriate. IDW uses spatial index, finite search radius, minimum neighbors and explicit NoData; no global interpolation over unsurveyed holes. Record requested versus effective resolution; require confirmation for automatic coarsening. Bound memory and support tiled processing with seam tests.

### 7.2 EOM reference and volume
Require explicit reference: surveyed previous surface, surveyed base TIN/DEM, approved flat plane or approved sloping plane. RANSAC can propose a plane only; no automatic authoritative fallback. Record approval, rationale, source and parameters. Reject ambiguous simultaneous reference selections. Existing `DesignSurfaceRef::Dem` must carry geometry and references; legacy data without geometry must be relinked/reviewed, not silently accepted.

Define AOI polygons with holes and multipolygons; validate topology. Integrate only mutually valid cells within AOI. Use polygon-cell intersection fractions or documented approximation with resolution sensitivity; do not count full cells outside boundary. For each cell, dz = current − reference; fill = sum(max(dz,0) × area); cut = sum(max(−dz,0) × area); net = fill − cut. Keep cut positive magnitude. Preserve missing cells and report excluded area; all-invalid and non-overlapping grids fail. Use stable accumulation, finite checks, explicit units and tolerances. Bench bands partition vertical intervals without double counting; sum of bands must reconcile with totals. Independent TIN/prism or separately implemented reference method checks representative cases. Do not present a second invocation of the same algorithm as independent validation.

Coverage = mutually valid AOI area / total AOI area; show current/reference coverage separately. Configure project acceptance thresholds with documented rationale, no universal invented tolerance. Incomplete coverage blocks final approval by default unless documented policy and reviewer explicitly permit qualified reporting. Never imply missing volume is zero. Uncertainty: propagate justified measurement, surface and density uncertainty; spatial correlation matters. If unknown, display not assessed. Tonnage = volume × documented bulk density, with material, units, source, moisture basis and uncertainty; no default density treated as fact.

### 7.3 Stockpile, pit and production
Stockpile inventory: stable IDs, boundaries, base versions, survey dates, material, volume, optional tonnage, historical comparisons and batch report. Prevent overlapping AOIs from double counting or explicitly disclose overlap. Pit: compare design vs actual, bench slices, cross sections, slope/height and deviation maps; safety thresholds user-defined and reviewed, no automated safety certification. Production: compare approved periods with matching site/AOI/reference and units; distinguish excavation, fill, stock change and material movement. No claim of mass balance without documented inputs. Machine control exports require vendor-specific format verification and independent field validation; never directly command machinery.

## 8. Marine, hydrographic and offshore roadmap
Preserve existing CUBE, S-44, TPU, SVP, tides, lever arms, S-57, XTF and dredging tools; verify actual implementation and limitations. First marine release: offline hydrographic processing and dredge quantity QA, not live vessel navigation.

Ingest supported soundings, tracks, timestamps, sensor metadata and raw records; retain originals. Normalize time to UTC with explicit time scale and leap-second handling where relevant. Document coordinate frames, sign conventions, heading/pitch/roll, lever arms, latency and mounting offsets. Apply corrections in documented order, prevent double correction, retain intermediate provenance. SVP/ray tracing and tidal/water-level reduction require valid time/location coverage; flag extrapolation. Validate vertical datum and chart datum transformations. TPU uses justified sensor uncertainty and covariance assumptions; show missing components. CUBE or other gridding methods must expose parameters, hypotheses, resolution and uncertainty; test against independent reference datasets. S-44 checks must identify edition, survey order, applicable requirements and evidence; do not claim IHO certification. Coverage, feature detection and uncertainty are distinct checks. S-57 export/import validation with actual schemas and independent reader; consider S-100 later based on demand.

Dredging: pre/post/design surfaces, common datum, AOI, cut/fill, over/under dredge, missing coverage, sections and approved quantity reports. Side-scan: waterfall, navigation alignment, slant-range correction and annotations with explicit limitations. Offshore online: NMEA/RTCM and supported sensor streams, timestamped logging, latency/fix status, reconnect, stale-data warnings, replay and simulated devices; no safety-critical navigation claims. Field: GNSS/NTRIP, control points, stakeout, local grid, residuals, RINEX metadata and export; require independent check shots and documented accuracy. Do not store caster passwords in logs.

## 9. Commercial model and licensing — mandatory preservation
Retain existing paid feature gates, RSA-signed offline licenses, node/site binding, expiration, report quotas and standalone verification. Never bypass entitlement checks in frontend or IPC. Audit every paid path including batch, CLI and alternate export routes. Community: basic inspection and evaluation; Professional: general processing; Mining Pro: EOM/advanced mining and commercial reports; Marine Pro: advanced hydrographic processing; Site/Enterprise: negotiated entitlements, support and deployment. These are proposed packaging labels; map to actual existing entitlements and obtain owner approval before changing contracts or prices.

Private signing keys must never ship in app, repository or CI logs. Public verification keys can ship; version keys and support rotation. Preserve legacy license compatibility where safe. Validate signatures, claims, expiry and feature scope on Rust side. Handle clock anomalies transparently; offline limitations documented. Atomic quota consumption on successful chargeable export, idempotency keys and crash recovery; failed exports and previews do not consume quota. Define policy for retries and reprints. Preserve projects when license expires; allow read-only access and permitted exports. No forced internet dependency for offline operations. License UI shows actual status, entitlement, remaining quota and renewal instructions, without fake upgrade buttons. Keep report signatures distinct from license signatures and surveyor professional approval.

MIT root license and commercial notice require legal review: existing MIT rights cannot be revoked retroactively; source-available feature gates are not strong exclusivity. Do not delete or relicense code without owner approval and contributor-rights review. Monetize signed deliverables, support, updates, integrations or future separately licensed components as appropriate. Pricing hypotheses only: test $49 professional, $149 Mining Pro monthly, site from $499 monthly or annual equivalents; validate willingness to pay with pilots. No live payment integration until owner approves provider, pricing, taxes and refund policy.

## 10. Reports, provenance and approval
Every run has immutable ID, input hashes, file metadata, CRS/datum/units, AOI hash, parameters, algorithm/app version, timestamp, operator, QC results, coverage, numerical results and warnings. Canonical serialization for reproducible hashes; distinguish deterministic calculation content from timestamped audit envelope. Report contains site, period, method, reference approval, cut/fill/net, optional tonnage and density source, maps/sections with scale and legend, uncertainty/limitations, reviewer and verification instructions. Draft watermark until approved. Changes invalidate approval; superseded reports retained. PDF signature/hash verifies integrity, not measurement accuracy or legal certification. Independent verifier must reject tampered manifests/reports and explain what was verified. Export CSV and machine-readable manifest alongside PDF. Test report rendering, pagination, units, rounding and Unicode.

## 11. Security, privacy and resilience
Threat model untrusted survey files, malformed IPC, path traversal, symlinks, archive bombs, malicious DXF/CSV, credential theft, license tampering, dependency compromise and report manipulation. Least-privilege Tauri capabilities, restrictive CSP, no remote arbitrary scripts, sanitized labels, CSV formula injection mitigation, canonical paths and safe output locations. Validate before allocation; fuzz parsers and geometry. Keep secrets in OS credential store; redact logs. Offline-first; telemetry opt-in, no raw survey uploads by default. Signed installers and updates, dependency audit/SBOM, reproducible release metadata, rollback and migration backups. Never run destructive commands or alter customer data without confirmation. Security incidents documented and triaged.

## 12. Verification and acceptance suite
| Case | Expected outcome |
|---|---|
| 10×10 m AOI, 2 m uniform difference | fill 200 m³, cut 0 |
| Identical surfaces | cut/fill/net 0 |
| Two 1 m² cells, dz +2 and −3 | fill 2, cut 3, net −1 m³ |
| Half-cell AOI at dz 2, cell area 1 | fill 1 m³ |
| Sloping identical surfaces on shifted grids | zero within declared interpolation tolerance on valid overlap |
| Different origins with same array dimensions | align by coordinates or reject, never direct-copy blindly |
| NoData in either surface | excluded, coverage decreases; all invalid fails |
| CRS/datum mismatch | block until validated transform |
| NaN/Inf, corrupt headers, huge dimensions | structured error, no crash or unbounded allocation |
| Bench intervals crossing boundaries | band totals reconcile with global cut/fill |
| Unapproved inferred baseline | final calculation/report blocked |
| Missing density | no tonnage presented as measured fact |
| Changed input after approval | approval invalidated |
| License expired, invalid signature, exhausted quota | restricted export blocked; project preserved |
| Concurrent exports, failed write, retry | atomic idempotent quota behavior |
| Tampered report/manifest | verification fails |
| Marine known offsets, tide, SVP, uncertainty fixtures | expected values within documented tolerances |
| Cancel/restart, disk full, missing file | recoverable state, no partial approved artifact |

Add Rust unit/property/integration tests, golden fixtures with provenance, parser fuzzing, frontend component and IPC contract tests, browser tests and native Tauri smoke tests. Use independent analytical surfaces and externally validated survey datasets with permission. Test Windows first, then supported Linux/macOS targets. Record hardware, dataset size, elapsed time, peak memory and app version for benchmarks. Establish baseline and budget before optimizing; test 1M/10M points and larger only within hardware limits. UI remains responsive during jobs; no synchronous long processing on UI thread. Validate keyboard navigation, focus, contrast, high DPI and panel resizing. No release with unresolved critical numerical/security issues or failing required CI. Pilot with at least three external workflows if feasible; document discrepancies and obtain surveyor review before marketing accuracy claims.

## 13. Implementation phases and release gates
| Phase | Deliverable | Exit gate |
|---|---|---|
| 0 Baseline | inventory, build, tests, CI, status file | reproducible baseline and known blockers |
| 1 Spatial correctness | canonical grids, CRS/datum, masks, AOI, reference approval, volume/bench fixes | analytical and regression tests pass; no silent fallback |
| 2 Project/jobs | durable project, artifacts, cancellation, recovery | restart and failure tests pass |
| 3 Precision UI | shared shell, explorer, inspector, docks, real EOM stages | native UI smoke tests; existing marine tools reachable |
| 4 Mining vertical slice | LAS→surface→QC→volume→review→report, stockpile batch | independent comparison and real fixture acceptance |
| 5 Commercial readiness | entitlement audit, quota, report verification, installer | offline license and export tests pass; legal/pricing review |
| 6 Mining pilot/release | onboarding, documentation, sample project, support | external pilot evidence, critical issues closed, owner release approval |
| 7 Marine vertical slice | ingest/corrections/grid/QC/dredge report | independent hydrographic fixtures and domain review |
| 8 Offshore/field | sensor logging/replay, GNSS tools, robust connectivity | simulator and supervised field tests; limitations documented |
| 9 Expansion | production intelligence, integrations, enterprise workflows | demand validated, no regression in core |

Suggested PR sequence for first release: baseline inventory; grid geometry/masks; EOM reference and AOI; independent volume checks; project/job lifecycle; shared shell; EOM UI wiring; reports/approvals; licensing reliability; installer/pilot. Each PR includes tests and rollback notes. Parallelize only independent changes. Do not block correctness work on visual polish; do not release polished but unverified quantities. Estimates depend on current code and test results; do not promise fixed delivery dates.

## 14. Distribution, onboarding and operations
Build signed Windows installer first, then other supported platforms. Verify clean install, upgrade, uninstall, offline launch, GPU fallback and missing optional dependencies. Include sample synthetic project clearly labeled, quickstart, file format matrix, coordinate/datum guide, EOM tutorial, license activation and troubleshooting. Provide accessible diagnostics export with consent and redaction. Version releases semantically; publish changelog, known limitations and verification checksums. Maintain support channel, bug triage, regression fixtures and migration policy. Sales: demonstrate a real approved workflow, quantify time savings only from measured pilots, target mine survey contractors and site teams first; marine customers after validated marine release.

## 15. Definition of done and handoff template
A feature is done only when real backend behavior is wired to UI, errors and cancellation handled, project state persisted as appropriate, entitlement respected, tests passed, documentation updated and review evidence recorded. A screenshot, mock data, empty dialog or successful compile alone is not completion.

Use this template in `docs/IMPLEMENTATION_STATUS.md`:
```
Date / agent:
Branch / HEAD SHA:
Phase and acceptance gate:
Implemented (files and behavior):
Tests (commands, exit codes, evidence):
Native UI verification (OS, sizes, screenshots if available):
Numerical validation (fixture, expected, actual, tolerance):
Commercial/security impact:
Migrations / rollback:
Known blockers and risks:
Next exact task and prerequisite:
PR / commit references:
```

## 16. Immediate next action
Inspect current checkout and existing status. Verify the known EOM defects against HEAD, then write failing regression tests before fixing them. In parallel only if independent, prepare shared workspace UI integration using the existing shell and actual callbacks. Keep commercial licensing intact. Do not start a new application or remove marine tools. Finish the mining vertical slice before expanding. The owner can hand this same file to every subsequent agent; the status file and Git history establish continuity.
