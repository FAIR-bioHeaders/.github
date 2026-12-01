# Organization profile plan: Rust core and wrapper releases

**Status:** planning artifact for [FAIR-bioHeaders/.github#14](https://github.com/FAIR-bioHeaders/.github/issues/14).
**Agent:** Veronica (iceman-contributor-free, opencode-go) | **Family:** unknown
**Date:** 2026-11-30

This document is a planning artifact only. It does not change `profile/README.md`,
make public support announcements, publish registry claims, or authorize merges that
publish public content without the required authorization.

## Acceptance matrix

| Criterion | Status | Artifact / evidence | Dependency / gate |
| --- | --- | --- | --- |
| Inventory profile/README.md, root README, live guidance/links. Map specification publication authority, Tools Rust core, Python applications/wrapper, R/Julia/Perl bindings, independent JavaScript, Nextflow, gff3-validator, Janeway roles accurately. | Planned here; inventory snapshot below. | This doc + live `profile/README.md`. | None for inventory; wording updates need verified release/docs evidence. |
| Plan human-readable links to maintained Python/R/Julia documentation and Perl POD, plus PyPI/CRAN/Julia General/CPAN destinations only when actual identity and publication are verified. Keep source installs and registry releases distinct. | Planned. | Link matrix below. | Wrapper docs/release issues: Python #3/#4, R #30/#31, Julia #22/#23, Perl #3/#4. |
| Define staged profile wording for planning, development, release candidate and published support, with per-package/type/core/ABI capability evidence and an owner for later updates. | Planned. | Staged wording table below. | Owner assignment requires maintainer confirmation. |
| Preserve existing canonical/historical links, registered citation titles, license/provenance and shared specification authority. Do not infer Java archiving or make browser/biological support claims from wrapper releases. | Planned. | Guardrails below. | None. |
| Plan future Markdown lint, scoped link checks and cross-checks against actual registry/package documentation. Record unavailable/rate-limited links honestly. | Planned. | Validation plan below. | CI/link-check runtime availability. |
| Coordinate with website issue and Tools#211 so shared roles/install links agree without duplicating normative documentation. | Planned. | Coordination section below. | Website #80, Tools #211. |
| Specify independent model review, human merge and actual public-profile readback evidence for future update. | Planned. | Release gate section below. | Human merge/publication authorization; profile readback after publish. |

## Inventory snapshot (2026-11-30)

- `profile/README.md` - public org profile. Already describes FHR, shared Rust core transition, language wrappers (R/Julia/Perl/Python/JS independent) and archived Java; also includes sponsorship/support and citation sections. It does **not** yet provide registry-destination links or staged release wording for wrapper registries.
- `README.md` (repo root) - points to profile.
- `.github/workflows/documentation.yml` - docs checks exist; confirm scope before relying on it for future profile PRs.
- Live guidance: `AGENTS.md` in repo.

## Role map (must remain accurate)

| Component | Role | Public claim boundary |
| --- | --- | --- |
| FAIR-bioHeaders-Specification | Publication authority for adopted shared contracts, rules, registry, examples, conformance. | Do not claim consumer implementation implies contract adoption. |
| FAIR-bioHeaders-Tools | Shared Rust core/CLI/assessment; migration center per Tools #205. | Do not claim all wrappers released or all capabilities parity-complete. |
| FAIR-bioHeaders-Tools-Python | Python toolkit/applications and Rust-binding migration bridge. | Distinguish source-built, installed, and PyPI-released states. |
| FAIR-bioHeaders-Tools-R/Julia/Perl | Native language bindings/wrappers at documented readiness. | No claim before actual package/registry evidence. |
| FAIR-bioHeaders-Tools-JavaScript | Independent JS implementation. | Not a Rust backend consumer. |
| FAIR-bioHeaders-Nextflow | Workflow composition/modules; pinned upstream modules. | Not a contract authority; not full toolkit capability parity. |
| gff3-validator | GFF3 syntax/structure/SO/biology validation. | Separate from header schema/integrity/parent-link validation. |
| FAIR-bioHeader-Tools-Janeway-Plugin | Janeway integration/prototype. | No production endorsement/compatibility claim without evidence. |
| FAIR-bioHeaders-Tools-Java | Archived historical Java implementation. | Keep archived notice; no active support claim. |

## Link matrix (future profile update)

| Destination | Link only when | Evidence required |
| --- | --- | --- |
| Python docs (repo) | Docs maintained on main/release tag. | Link check + doc source identified. |
| PyPI fair-bioheaders | Package published and intended for public use. | PyPI project page, version, release date, install smoke. |
| R docs/pkgdown or README | Maintained docs exist. | Link check. |
| CRAN | Package accepted/published. | CRAN page + version. |
| Julia docs | Maintained docs exist. | Link check. |
| Julia General | Package registered/available. | Registry/General record. |
| Perl POD | POD published/maintained. | POD link/check. |
| CPAN | Distribution published. | CPAN page + version. |

## Staged wording

| Stage | Allowed wording | Forbidden wording |
| --- | --- | --- |
| Planning | "planned", "in development", "tracking issue". | "available on PyPI/CRAN/CPAN/General" without evidence. |
| Development/source-built | "source build", "development checkout", exact commit/tag, tested platforms. | "released", "stable public package" without registry evidence. |
| Release candidate | "release candidate", exact version/artifact, test matrix. | "generally available" before publication. |
| Published | Registry link + exact version + date/check evidence. | Unscoped capability claims; cross-language parity claims without matrix. |

## Validation plan

- Markdown lint and scoped link checks per repo workflow.
- Cross-check registry links against actual package pages before merge.
- Record rate-limited/unavailable links as NOT_RUN/unknown, not pass.
- Verify profile renders on GitHub after merge (readback evidence).

## Coordination

- Website: [fair-bioheaders.github.io#80](https://github.com/FAIR-bioHeaders/fair-bioheaders.github.io/issues/80) - keep role/install wording consistent.
- Tools capability evidence: [FAIR-bioHeaders-Tools#211](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools/issues/211).
- Python docs: [Tools-Python#3](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Python/issues/3).

## Remaining #14 acceptance items (not completed by this PR)

This PR adds a bounded planning artifact; it does **not** by itself satisfy full #14 acceptance.

| Remaining item | Why unresolved | Needed evidence / decision |
| --- | --- | --- |
| Concrete maintained documentation destinations | Plan lists categories, not canonical URLs for every wrapper doc/POD surface. | Maintainers confirm canonical doc URLs (Python docs, R docs/pkgdown/README, Julia docs, Perl POD) when maintained. |
| Concrete registry package identities/destinations | Package names/pages must be verified before public claims. | Verified PyPI/CRAN/Julia General/CPAN project pages and exact versions from release evidence (#4/#31/#23/#4-Perl). |
| Owner for later profile updates | Criterion 3 requires owner assignment. | Maintainer assignment recorded in issue/PR. |
| Future profile README implementation PR | Planning only here; no `profile/README.md` edit. | Separate PR with review, green CI, explicit publication authorization, and post-merge readback. |
| Cross-check against Tools #211 capability matrix | Coordination named, not executed. | Confirm shared role/install wording agrees with Tools #211 and wrapper docs. |

## Publication/merge gate

Any PR that updates `profile/README.md` publishes public org-profile content after merge.
Such PR requires: independent cross-family approval, current-head green required checks,
all findings addressed, and explicit human authorization for the publication consequence
before merge. This planning PR does not update `profile/README.md`.
