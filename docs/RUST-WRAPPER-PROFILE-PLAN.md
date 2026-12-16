# Profile Plan: Rust Core and Wrapper Registry/Documentation Destinations

Planning artifact for [FAIR-bioHeaders/.github#14](https://github.com/FAIR-bioHeaders/.github/issues/14).
Companion website plan: [fair-bioheaders.github.io#80](https://github.com/FAIR-bioHeaders/fair-bioheaders.github.io/issues/80).
Parent coordination: [FAIR-bioHeaders-Tools#205](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools/issues/205).
Historical consumer inventory (closed, do not reopen): [FAIR-bioHeaders-Tools#211](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools/issues/211).

**Status:** Planning documentation. This file does not change `profile/README.md`, publish packages, deploy, or authorize public support claims.

> **Historical note (2026-12-16):** this planning artifact records the inventory
> and plan as of 2026-12-01. Its independent-JavaScript role statements below are
> superseded: Tools-JavaScript now consumes the shared Rust engine through the
> published `@fair-bioheaders/core` WebAssembly package (spec 001, PR #36 at
> `e5b52cb6`), while its opt-in draft lane, FHGM model reporting and C3 parent-link
> checks remain separately staged in JavaScript; the wrapper package itself is not
> yet published to npm. See the current [organization profile](../profile/README.md)
> and Specification repository context; the dated plan rows are retained as history.

## Settled registry matrix (maintainer direction, 2026-12-01)

| Component | Registry / discovery destination | Status | Notes |
| --- | --- | --- | --- |
| FAIR-bioHeaders-Tools (Rust) | crates.io | Intended; **not yet published** | Supersedes earlier #210 decision 19 deferring crates.io. Workspace crates currently `publish = false` (`fair-bioheaders-tools`, `fair-bioheaders-tools-bundles`, `fair-bioheaders-tools-capi`, `fair-bioheaders-tools-python` in `crates/*/Cargo.toml`, checked 2026-12-01). Public/private crate split, crate names, owners, dependency order, and exact publication evidence required before any published-support claim. |
| Tools-Python | PyPI | Published package exists | `fair-bioheaders` 0.14.0 on PyPI checked 2026-12-01 (`https://pypi.org/project/fair-bioheaders/` returned 200). Existing names/versions/DOI lineages preserved; Rust publication does not rename or republish Python history. |
| Tools-R | CRAN | Intended; **not yet published** | CRAN package `FAIRbioHeadersTools` not found on CRANDB 2026-12-01 (404). `DESCRIPTION` shows Package FAIRbioHeadersTools Version 0.1.0. |
| Tools-Perl | CPAN | Intended; **not yet published** | `Bio-FairHeaders` not found on MetaCPAN 2026-12-01 (404). Perl repo default branch is `licensing-guidance-perl`; packaging identity needs confirmation before publication claims. |
| Tools-Julia | General registry (JuliaPackages discovery) | Intended; **not yet registered** | `FAIRBioHeaders` not found at General registry path `F/FAIRBioHeaders` checked 2026-12-01 (404). `Project.toml` shows name FAIRBioHeaders uuid f3408912-9baf-4073-ad3f-ef1cab950432 version 0.1.0. JuliaPackages discovery follows General registration. |

Sources: [Cargo publishing](https://doc.rust-lang.org/cargo/reference/publishing.html), [Julia package registration](https://pkgdocs.julialang.org/v1/creating-packages/#Registering-packages), #205 registry-routing comment 2026-12-01.

## #14 acceptance matrix

| #14 criterion | Status | Evidence in this plan / repo | Remaining action | Owner / handoff |
| --- | --- | --- | --- | --- |
| Inventory profile/README.md, root README and applicable live guidance/links. Map roles accurately. | **Satisfied for planning** | Role map and inventory below; based on `profile/README.md`, root `README.md`, `.github/workflows/documentation.yml`, `lychee.toml` on current main. | Future implementation PR must recheck live profile before editing. | Profile maintainers (PR author/merger for implementation PR). |
| Plan human-readable links to maintained Python/R/Julia docs and Perl POD, plus registry destinations only when actual identity/publication verified. Keep source/registry distinct. | **Satisfied for planning** | Destination matrix below gives maintained source/doc paths, actual URLs, intended registry links, current availability, and evidence gates. | Before any published-support wording: verify exact package identity, owner, version, and public registry page. | See destination matrix owner column. |
| Define staged profile wording for planning, development, release candidate and published support, with per-package/type/core/ABI capability evidence and owner for later updates. | **Satisfied for planning** | Staged wording table below; owner assignment is explicit as role-based pending maintainer confirmation (no consent invented). | Named maintainer confirmation before implementation PR assigns final editorial owner. | Maintainer confirmation needed (see "Ownership and consent"). |
| Preserve existing canonical/historical links, registered citation titles, license/provenance and shared specification authority. No Java archiving/browser/biological claims from wrapper releases. | **Satisfied for planning** | Constraints section below; no profile/README.md edit in this PR. | Implementation PR must diff-check preserved links/citations. | Implementation PR reviewer. |
| Plan future Markdown lint, scoped link checks and cross-checks against actual registry/package documentation. Record unavailable/rate-limited links honestly. | **Satisfied for planning** | Validation plan below. | Execute checks in implementation PR; record NOT_RUN/rate-limited honestly. | Implementation PR author. |
| Coordinate with website issue and Tools#211 so shared roles/install links agree without duplicating normative documentation. Keep Project14 separate from Project9. | **Satisfied for planning** | Coordination section below; #211 treated as closed historical input, not reopened. | Implementation PRs cross-check wording against website #80 and #205/#211 evidence. | Website/profile implementation authors. |
| Specify independent model review, human merge and actual public-profile readback evidence for future update. No profile source/public support announcements now. | **Satisfied for planning** | Publication/merge/readback gate below. | Execute on future implementation PR. | Human maintainer/authorized merger. |

## Inventory snapshot (current main, rechecked 2026-12-01)

- `profile/README.md`: public organization landing page. Already describes Rust core transition, language wrappers, independent JavaScript, archived Java, and sponsorship. Does **not** yet contain a crates.io destination or full staged registry matrix.
- `README.md`: repository workflow guidance and docs/lint/link-check commands.
- `.github/workflows/documentation.yml`: Markdown lint + Lychee link checks.
- `lychee.toml`: link-check exclusions/config.
- `docs/RUST-WRAPPER-PROFILE-PLAN.md`: this planning artifact.

## Role map (must remain accurate)

| Component | Role | Boundary / must not claim |
| --- | --- | --- |
| FAIR-bioHeaders-Specification | Normative/shared publication authority | Not a tooling implementation; do not fork normative contracts in profile text. |
| FAIR-bioHeaders-Tools | Shared Rust core, CLI/validation engine, migration center | Not evidence of crates.io publication until published. Public/private crates must be distinguished. |
| Tools-Python | Python toolkit/applications and bridge during migration; PyPI distribution | Do not claim Rust crates published because PyPI exists; preserve existing PyPI/DOI lineage. |
| Tools-R | Native R binding | No CRAN claim until verified. |
| Tools-Julia | Native Julia binding | No General registration/JuliaPackages discovery claim until verified. |
| Tools-Perl | Native Perl binding | No CPAN claim until verified. |
| Tools-JavaScript | Independent JavaScript implementation | Not a Rust-backend consumer; no Rust/wrapper parity claim. |
| FAIR-bioHeaders-Nextflow | DSL2 workflow/module composition | Not toolkit parity. |
| gff3-validator | GFF3 syntax/structure/SO/biology validation | Separate from header schema/integrity/parent identity. |
| Janeway plugin | Journal/repository submission handling | No production endorsement/compatibility claim from planning. |
| Tools-Java (archived) | Historical reference only | No active support. |

## Destination matrix

| Component | Maintained documentation/source path | Actual public URL(s) | Intended registry link | Current availability (checked 2026-12-01) | Evidence required before published-support wording | Owner handoff (proposed) |
| --- | --- | --- | --- | --- | --- | --- |
| Rust core (FAIR-bioHeaders-Tools) | `README.md`, `docs/`, `crates/*/Cargo.toml`, `CHANGELOG.md` in [FAIR-bioHeaders-Tools](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools) | <https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools> | `crates.io/crates/fair-bioheaders-tools` (intended; crate name subject to publication decision; not yet published) | **Not verified as published**. Workspace crates `publish = false`. crates.io API check returned 403 (access-limited), not proof of absence/presence. | Public crate name(s), crate owner/publisher, exact version, crates.io page, dependency/publication order, license/provenance, install/`cargo add` smoke evidence, and distinction of public vs private crates. | FAIR-bioHeaders-Tools maintainers; release owner needs maintainer confirmation before publication. |
| Tools-Python | `README.md`, `docs/` in [FAIR-bioHeaders-Tools-Python](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Python) | <https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Python> ; <https://pypi.org/project/fair-bioheaders/> | <https://pypi.org/project/fair-bioheaders/> | **Published**: PyPI reports fair-bioheaders 0.14.0 (HTTP 200, 2026-12-01). | For future claims: exact version/date, release artifact, installed smoke check, capability matrix for claimed scope. Existing 0.14.0 claim must be reverified before reuse in new copy. | Tools-Python maintainers. |
| Tools-R | `README.md`, `man/`, `docs/` in [FAIR-bioHeaders-Tools-R](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-R) | <https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-R> | `cran.r-project.org/package=FAIRbioHeadersTools` (intended; not yet published) | **Not published on CRAN** (CRANDB 404, 2026-12-01). Source repo has DESCRIPTION Package FAIRbioHeadersTools Version 0.1.0. | CRAN acceptance/landing page, exact version, install smoke (`install.packages`/binary as applicable), capability matrix, maintainer/CRAN permissions evidence. | Tools-R maintainers; CRAN submitter needs maintainer confirmation. |
| Tools-Julia | `README.md`, `docs/`, `Project.toml` in [FAIR-bioHeaders-Tools-Julia](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Julia) | <https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Julia> | General registry / JuliaPackages discovery (intended package FAIRBioHeaders) | **Not registered in General** (General path 404, 2026-12-01). Project.toml name FAIRBioHeaders v0.1.0. | General registry merge/availability, exact version, Pkg install smoke, JuliaPackages discovery, capability matrix. | Tools-Julia maintainers; General registrant needs maintainer confirmation. |
| Tools-Perl | `AGENTS.md`, `docs/PLANNING_DOCS.md` in [FAIR-bioHeaders-Tools-Perl](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Perl) (default branch `licensing-guidance-perl`) | <https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Perl> | `metacpan.org/dist/Bio-FairHeaders` (intended; name requires confirmation; not yet published) | **Not published on CPAN** (MetaCPAN 404 for Bio-FairHeaders, 2026-12-01). No root README on default branch; packaging identity not confirmed. | Confirm distribution/module name, CPAN index page, exact version, install smoke, POD/README source docs, release permissions. | Tools-Perl maintainers; CPAN publisher needs maintainer confirmation. |

## Staged wording (concrete)

| Stage | Allowed wording | Required evidence | Forbidden wording |
| --- | --- | --- | --- |
| Planning | "Planned registry destination: crates.io/PyPI/CRAN/CPAN/General (JuliaPackages discovery)." "Source/development documentation in progress." | Issue/plan link; no registry claim. | "Available on crates.io/CRAN/CPAN/General" or unqualified "install with ..." for unpublished package. |
| Development / source-built | "Source build from `<repo>` at `<tag/commit>`; tested on `<platforms>` for `<scope>`." | Repo URL, tag/commit, test command/output summary, scope. | "Released", "stable package", "supported on all platforms". |
| Release candidate | "Release candidate `<version>` for `<registry>`; not yet published as stable." | Candidate artifact/tag, checksums/signatures if used, test matrix, explicit non-publication statement. | "Published", "now available" before registry index/install confirms. |
| Published | "Published `<package>` `<version>` on `<registry>` on `<date>`; install: `<command>`; docs: `<url>`; capability matrix: `<url>`." | Registry page URL, exact version, install smoke, capability matrix, owner confirmation. | Capability claims outside tested matrix; cross-wrapper parity claims without evidence. |

## Ownership and consent

| Action | Proposed owner role | Consent/decision required | Notes |
| --- | --- | --- | --- |
| Update profile plan docs (#14 / this file) | Planning PR author (agent) + reviewer | No external consent; normal review/merge gates apply. | Docs-only planning. |
| Update website plan docs (#80) | Planning PR author (agent) + reviewer | No external consent; normal review/merge gates apply. | Docs-only planning. |
| Future `profile/README.md` implementation PR | Profile maintainer/editor (human maintainer to confirm) | **Maintainer confirmation required** before assigning named permanent owner. | Also requires explicit publication authorization before merge because it changes public org profile. |
| Future website implementation PRs | Website maintainers (human maintainer to confirm) | **Maintainer confirmation required** for final editorial owner; explicit Pages publication authorization before merge. | Separate from planning. |
| crates.io publication | Tools Rust maintainers/release owner | **Maintainer confirmation required** for crate owners, names, publication order, and authorization to publish. | No agent publication. |
| PyPI/CRAN/CPAN/General publication | Respective wrapper maintainers/release owners | **Maintainer confirmation required** per registry account/permissions. | No agent publication. |
| Tools #211 handoff acknowledgement | #205/#211 maintainers; comment only | None; #211 remains closed. | Do not reopen #211. |

If a maintainer decision is still required after this planning PR, record a single concise decision request naming: decision, options, recommended default, owner, and consequence of delay. Do not invent consent.

## Validation plan

- `git diff --check` on planning PR.
- Markdown lint for changed docs if repo workflow covers them; record any NOT_RUN with reason.
- Cross-check registry links: only link published registries with verified evidence; record 403/404/rate-limit as evidence, not pass.
- Future profile implementation: run repo lint/link checks, verify rendered profile/README after merge (readback), and record exact merge commit.
- No source build counts as deployed/public evidence.

## Coordination

- **Website #80**: mirror the same settled registry matrix and staged wording; keep role/install wording consistent.
- **Tools #205**: parent coordination; this plan does not create publication authority.
- **Tools #211**: closed historical inventory; use as evidence input, do not reopen or duplicate.
- **Project 14**: update project item status/comment with this plan evidence. Do not move unrelated cards.
- **Project 9**: no new Project 9 work; keep separation explicit.

## Publication/merge/readback gate (future implementation)

Any PR that updates `profile/README.md` publishes public org-profile content after merge. It requires:

1. Independent cross-family approval at applicable head.
2. Current-head required checks green (or explicitly waived by authorized human maintainer, recorded as waiver).
3. All review findings addressed/dispositioned.
4. Explicit human authorization for the publication consequence before merge.
5. Post-merge readback: verify `https://github.com/FAIR-bioHeaders` profile renders expected content; record commit, timestamp, and evidence.

This planning PR does **not** satisfy the publication gate and does **not** update `profile/README.md`.
