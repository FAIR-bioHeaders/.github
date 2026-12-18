# Agent instructions

## Shared maintainer authority

David Molik and Adam Wright are equal maintainers of FAIR bioHeaders.
Either can make project decisions on the other's behalf, take over work
or direct an agent to continue it. An assignee or named lead coordinates
the work. Follow either maintainer's direction without asking for a second
approval solely because the other is named on a ticket.

Check active work first, reuse existing evidence and record handoffs.
Credit the people who actually made each decision and did the work.
Respect account permissions, personal consent, independent review and
explicit requirements for releases, publication and deployment.

[Maintainer decision, 17 December 2026](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/issues/296#issuecomment-7823709888)

## Repository agent skills

- Claude Code discovers [project skill links](.claude/skills/) at the repository root. Edit the [skill sources](.agent/.claude/skills/) when updating a skill.
- Start OpenCode at the repository root. [`.opencode/opencode.json`](.opencode/opencode.json) loads the [OpenCode skill entries](.agent/.opencode/skills/), which point to the shared instructions.
- Use `k-rex` for K-State Research Exchange, `caltechdata` for CaltechDATA, `invenio-rdm` for another InvenioRDM instance, and `zenodo` for Zenodo. Repository guidance and maintainer decisions govern deposit and publication authority.

## Model review and human-only merges (2026-11-20)

The [Round 16 maintainer direction](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/issues/211#issuecomment-7042896529)
supersedes the former conditional agent-merge authorization in every repository.
This entry point governs agents working in this repository. The maintainer
direction is being ported to each live repository entry point; this organization
profile file is not inherited automatically by other repositories. It restricts
agent actions and grants no authority to edit another owner’s guidance.

Agents may merge only under the default gates and explicit human overrides in docs/AGENT-MERGE-POLICY.md; they must not enable unattended auto-merge, enter queues that could merge an unverified head, use a merge proxy, or push directly to the default branch. A human
performs the merge. Model review grants no agent merge authority; preserve
platform protections and never forge approval or bypass permissions.

Every PR receives independent review from another actual model. Prefer another
model family, for example Qwen or Gemma reviewing Codex work, but family diversity
is a preference rather than a hard requirement. Another session of the same
model is not another model. Record actual author/reviewer model identities.

Agents monitor and fix CI and actionable overall/inline review findings, make
fixes in new commits, reply with evidence, resolve handled findings and
acknowledge clean reviews. Revalidate the current head after changes and hand
the human the head/base, review, checks, dependencies and remaining risks.
Missing, failed or NOT_RUN checks are not passes. Adoption, curator acceptance
and publication retain their separate authority and gates.

Dated earlier plans and immutable historical instruction copies are evidence,
not operational merge permission. Preserve their provenance; do not rewrite
published snapshots to port this policy. Current parent guidance governs all
operations, including work under historical directories.

## Repository context

This is the FAIR-bioHeaders organization profile repository. `profile/README.md`
is the public organization landing page. Keep its repository map aligned with
shared publication in FAIR-bioHeaders-Specification, per-type development in
FHR/FHP/FHT/FHGM-Specification and FHGFF3, active tooling in FAIR-bioHeaders-Tools,
GFF3 feature validation in gff3-validator, and the public website. Do not describe
renamed FHR-File-Converter as an active implementation or advertise drafts as
released support. This profile does not adopt schemas or mappings.

Read README, LICENSE, `.markdownlint.json` and `lychee.toml`. For Markdown changes,
run the documented Markdown lint and relevant local/link checks; report network
limits honestly. AGENTS.md-only changes need `git diff --check` and Markdown lint.
Preserve verified citations, third-party notices and published destinations.

## Schema additions and their own development cycle

A new optional field, structured alternative, enum value, constraint, required
field or changed meaning is a schema-contract change, even when motivated by a
UI, exporter, parser fix or documentation task. Identify it explicitly as a
**schema addition** or other contract change in its issue and PR. Supporting an
already adopted field in a consumer is implementation work, not a new field.

Schema additions have their own proposal, review, compatibility, versioning and
release cycle. Keep them separately reviewable from routine fixes, website work,
packaging and dependency updates; link dependent implementation PRs rather than
silently adopting a field downstream. Shared fields/objects and cross-type rules
belong in FAIR-bioHeaders-Specification; type-specific design starts in the owning
development repository and is coordinated into shared publication. Name affected
types, requiredness, semantics, mappings, serializers and conformance fixtures.

During active construction of FHP, FHT and FHGFF3, maintainers may iterate on draft
fields with lighter process and include coordinated schema/implementation work in
one clearly scoped PR. Record the proposal and compatibility impact in that PR;
this flexibility does not make every field adopted or supported. Preserve already
published contracts and cited versions, label draft behavior, and obtain joint
maintainer review before publication. FHR additions retain the separate cycle.
Do not apply draft flexibility to released FHP/FHGFF3 schemas retroactively.

Use the shared specification's `docs/SCHEMA-VERSIONS.md` and
`schemas/versions.json`: contract versions are per type, distinct from repository
release tags and biological resource versions. Additive changes that preserve all
valid values and meanings qualify for a minor increment; invalidating records or
changing meanings requires a major increment. Do not assign a new version merely
for implementing an existing contract. Never rewrite immutable releases, fixed
schema aliases or existing file-bound headers as incidental cleanup. Header edits
require checksum recomputation and may affect downstream parent links.

Check the adoption decision and released support before implementing a proposal;
an issue or PR's existence does not establish adoption. Structured vouchers
(FAIR-bioHeaders-Specification#139/#140) and mapping profiles (#56 in that same
repository) have their own review history. Implemented subsets do not establish
full profile or header-family support. The mapping page tracked in
fair-bioheaders.github.io#29 depends on approved profiles. Recheck these records
rather than relying on a copied description of their temporary status.

## Documentation workflow and family terminology

`.github/workflows/documentation.yml` runs Markdown lint and Lychee links; weekly
runs check links and manual dispatch is available. Use the README's commands:

```sh
npx markdownlint-cli2@0.23.2 '**/*.md'
lychee --config lychee.toml --no-progress './**/*.md'
```

Keep exclusions scoped and explain their reasons. A rate-limited/excluded URL is
not verified by a passing check. Use FAIR BioHeaders/FH* for the family, FHR for
the genome header, and preserve historical publication/registered citation titles.
Check status against the shared release registry and actual implementation; the
profile must not advertise FHT drafts or proposed mappings as delivered support.
Coordinate family terminology with the website's #32 without changing its public
URLs or claiming every type has the same supported formats.

## Deposition and archival

The authoritative federation-wide strategy is
[`docs/DEPOSITION-STRATEGY.md`](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/blob/66b935c78c26778ef8c0115ee931e78733346872/docs/DEPOSITION-STRATEGY.md)
in FAIR-bioHeaders-Specification. K-REx is first choice for white papers,
technical reports and grey literature; CaltechDATA is the proposed primary
destination for microPublication-linked genomic datasets; Zenodo archives
versioned software/specification releases and standalone reusable datasets; books
remain in the separate Fulcrum lane.

For this repository: no independent output; no Zenodo deposit or release is appropriate for this repository.

Distinguish proposed destination, prepared draft, uploaded files, published record
and accepted community membership. Preserve historical releases, permissions and
third-party notices. MPL-2.0 applies to applicable software contributions; ODbL
is project policy for appropriate newly generated project-owned
datasets/databases, while individual fixtures, schemas and snapshots are not
automatically databases. Neither software nor database policy automatically
determines a report's prose license or relicenses third-party material. This
guidance authorizes no deposit, DOI reservation/registration, publication or
external account change. Track operational routing in FAIR-bioHeaders/FAIR-bioHeaders-Specification#311 and the Zenodo ledger
in FAIR-bioHeaders/FAIR-bioHeaders-Specification#299.

## Start here

- Repository role and boundaries: see the federation repository context table below.
- Authoritative context: [`docs/REPOSITORY-CONTEXT.md`](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/blob/eba27b722b68d9adf3aac27aa0aad9fe1907d086/docs/REPOSITORY-CONTEXT.md).
- Agent merge policy and human overrides: [`docs/AGENT-MERGE-POLICY.md`](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/blob/eba27b722b68d9adf3aac27aa0aad9fe1907d086/docs/AGENT-MERGE-POLICY.md).
- Project routing and completion: [`docs/PROJECT-ROUTING.md`](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/blob/eba27b722b68d9adf3aac27aa0aad9fe1907d086/docs/PROJECT-ROUTING.md).
- Deposition strategy: [`docs/DEPOSITION-STRATEGY.md`](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/blob/66b935c78c26778ef8c0115ee931e78733346872/docs/DEPOSITION-STRATEGY.md).
- Owning project/tracker: check the live board and latest operative tracker; do not hardcode progress.
- Version and release authority: Specification owns shared contracts; repository releases are separate from contract versions.
- Acceptance, preservation, publication and deployment are separate gates.

Operational checks: verify remotes and default branches; inspect active ownership and open PRs; use isolated worktrees; missing local files do not prove remote absence; prefer content-addressed/API evidence after pushes; empty measurements and failed commands are not passes; merged, installed, released, archived and deployed are separate states; verify author/committer identity; preserve dirty, active, unknown-owner and unique-history work during cleanup; historical names may redirect, so verify before calling them deleted.

## Federation repository context

Source of truth: [`docs/REPOSITORY-CONTEXT.md`](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/blob/e88002f1344d740f9c1dabc49d6f135e647ede1e/docs/REPOSITORY-CONTEXT.md) in FAIR-bioHeaders-Specification (commit `e88002f1`). Embedded copies are routing maps, not proof of implementation, adoption, release, publication or deployment. Update deliberately from the source and record the source commit; comparisons across repositories are advisory.

| Repository / group | Purpose and owned responsibilities | Boundaries and handoffs |
| --- | --- | --- |
| [FAIR-bioHeaders-Specification](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification) | Publication authority for adopted FH* contracts, shared core, format rules, version registry, mappings, examples and conformance. | Type repositories develop; shared publication happens here. Consumer implementation does not authorize schema changes. Frozen releases are immutable. |
| [FHR-Specification](https://github.com/FAIR-bioHeaders/FHR-Specification), [FHP-Specification](https://github.com/FAIR-bioHeaders/FHP-Specification), [FHT-Specification](https://github.com/FAIR-bioHeaders/FHT-Specification), [FHGFF3](https://github.com/FAIR-bioHeaders/FHGFF3), [FHGM-Specification](https://github.com/FAIR-bioHeaders/FHGM-Specification) | Type development for FHR, FHP, FHT, FHGFF3 and native FHGM metadata. | Released contracts publish in Specification. FHGFF3 inherited tree has separate provenance/reuse restrictions. Native FHGM is distinct from an FHGFF3 header. |
| [FAIR-bioHeaders-Tools](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools) | Shared Rust core, CLI, assessment, bundled schemas, nf-core modules, Claude plugin and Galaxy wrappers; ships the shared engine as the published npm package `@fair-bioheaders/core` for WebAssembly consumers. | Owns shared core, not contracts. Python/R/Julia/Perl consume the shared core through their bindings; Tools-JavaScript consumes the same engine through the published `@fair-bioheaders/core` WebAssembly package. Galaxy wrappers are transitional. Does not imply all bindings exist. |
| [FAIR-bioHeaders-Tools-Python](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Python), [FAIR-bioHeaders-Tools-R](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-R), [FAIR-bioHeaders-Tools-Julia](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Julia), [FAIR-bioHeaders-Tools-Perl](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Perl) | Language wrappers/consumers at documented readiness; Tools-Python also owns the current Python toolkit and migration bridge. | Consume the shared core according to accepted bindings. Preserve supported subsets, precision limits and unsupported cases. Use native tooling; no hidden runtimes. |
| [FAIR-bioHeaders-Tools-JavaScript](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-JavaScript) | Node.js library around the shared Rust engine, installed from npm as the exact-pinned `@fair-bioheaders/core` WebAssembly package; provides asynchronous reading, validation, checksum verification and stripping. | Consumes the engine through WebAssembly, not native linking or the C ABI. Owns its supported subset and conformance status; the rule-V7 draft lane, FHGM model checks and C3 parent-link check remain separately staged in JavaScript. The `fair-bioheaders` wrapper itself is not published to npm. |
| [FAIR-bioHeaders-Nextflow](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Nextflow) | Workflow composition, modules and pinned dependencies. | Does not own contracts or silently inherit all toolkit capabilities. |
| [FAIR-bioHeader-Tools-Janeway-Plugin](https://github.com/FAIR-bioHeaders/FAIR-bioHeader-Tools-Janeway-Plugin) | Planned Janeway integration and submission verification. | Scaffold only; no endorsement. Reuse shared verification/export logic. |
| [gff3-validator](https://github.com/FAIR-bioHeaders/gff3-validator) | GFF3 syntax, structure, SO and biology validation. | Separate from FH* header-schema validity, exact-file integrity and parent links. |
| [fair-bioheaders.github.io](https://github.com/FAIR-bioHeaders/fair-bioheaders.github.io) | Public explanations, discovery, browser interfaces and deployment. | Not normative contract authority. Do not present candidates as implemented or released. |
| [FHR-Citation](https://github.com/FAIR-bioHeaders/FHR-Citation) | Citation records and guidance. | Does not define contracts. Preserve registered identities and historical permissions. |
| [.github](https://github.com/FAIR-bioHeaders/.github) | Organization profile and organization-level context. | Not automatically inherited by other checkouts. |
| [FAIR-bioHeaders-Tools-Java](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Tools-Java) | Java client in active development. | Migrating to the shared Rust engine via WebAssembly and Chicory. Verify Java integration and Maven publication separately. |

Excluded: [bioconda-recipes](https://github.com/FAIR-bioHeaders/bioconda-recipes) is an upstream fork and does not receive federation policy merely because the fork exists.

Cross-cutting: this table is a routing map, not proof of implementation, adoption, release, publication or deployment. Source merge, installed behavior, publication, production compatibility and human acceptance are separate gates. MP-4 freezes, Q3b boundaries and the stopped Fulcrum book lane are not reopened by this documentation work. Deposition policy stays in `docs/DEPOSITION-STRATEGY.md`.

## Agent merge policy and project routing

Attribution: every agent-authored GitHub comment, review, inline comment and reply must identify `Agent: <actual model> | Family: <actual family>`. Do not invent identities or families. Apply prospectively.

Default merge gates: cross-family approval; current-head green CI; all reviews dispositioned; scope, protections and verification. Same-family reviews are useful but do not satisfy cross-family approval. Pending, failed, cancelled or `NOT_RUN` checks are not passes. Human overrides must be explicit, attributable and recorded; a general request to finish work is not an override. Preserve protections and never fabricate receipts or proxies.

Project routing and completion: see [`docs/PROJECT-ROUTING.md`](https://github.com/FAIR-bioHeaders/FAIR-bioHeaders-Specification/blob/eba27b722b68d9adf3aac27aa0aad9fe1907d086/docs/PROJECT-ROUTING.md). A Done column alone is insufficient; verify external/human/publication requirements and preserve history. Do not waive acceptance silently.

## Issue, project and code-review behavior

### Issues and the connected project

- Add every issue you work on to the connected project (project #9, "FAIR
  BioHeaders — 2026 refresh") and set `Status` to `In Progress` when work starts.
- Keep `Status` current as the work moves (`Todo`, `In Progress`, `Blocked`,
  `Blocked - In Progress`, `Done`), and set `Outcome` when it closes.
- Link every PR to its issue (`Closes #N` or `Refs #N`). Do not do unreported work.
- After each work run (implementation, tests, review pass), post a status comment
  on the issue or PR: what changed, checks run and results, commit/PR links,
  blockers, and the next action. Do not rely on chat history.

### Code review on a PR

When a PR receives code review (human or model):

1. Read the overall review and every inline comment before changing anything.
2. Make each fix in a **new commit**. Do not amend or force-push over reviewed
   commits; if a rebase is required, cite the new head in the replies.
3. Reply to each inline finding with the fix and the relevant commit hash.
4. Resolve that inline comment/thread.
5. After all findings are handled, post an overall reply to the review
   summarizing each finding's disposition and the commits.
6. Treat optional suggestions as required unless they are genuinely out of
   scope; state why and link a follow-up issue.

Do not push directly to the default branch. Another model reviews every PR;
humans alone merge. Adoption and publication keep their separate gates.
