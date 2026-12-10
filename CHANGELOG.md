# Changelog

## [1.4.1] - 2026-12-10

### Changed

- Scope the fourth collaboration-evolution scan dimension to actual execution
  experience of Skills used in the current task (including user-maintained
  Skills) for `optimize`/`fix`/`harden` suggestions, avoiding unprompted audits
  of unrelated unused Skills.
- Upgrade the user-facing label and micro-footer framing to
  `AI 协作沉淀及进化建议` so endings answer whether actionable improvement
  suggestions emerged rather than whether Skill files were edited in the
  current chat; mandate two separate bullets whenever one or more Skills were
  used (forbidding single-line `|` joins), and ban process/buck-passing
  boilerplate disclaimers such as `本轮未新增或修改 Skill`, `沿用既有规范`, or
  `交由其他对话跟进`.
- Clarify generic browser reuse and one-off tab cleanup guidance in
  `references/skill-routing.md` (inspect open reusable browser windows,
  managed tab groups, and single shared daemon state before launching; clean up
  agent-opened tabs on one-off completion without closing user daily or bound
  tabs).
- Strengthen the `skill-review-low-noise-and-self-maintained-audit` evaluation
  scenario and rubric, and bump `1.4.1` packaging examples and release contract
  tests.
- Add dual proactive in-workflow sensitivity triggers (abstracting reusable
  workflows, repetitive operations, or recurring work standards by capability,
  and encapsulating repeated similar long prompts into scoped workflow-prompt
  shortcut Skills supporting `/<prefix>:<workflow>:all` and
  `/<prefix>:<workflow>:<subset>`), backed by the new
  `prompt-shortcut-and-workflow-sensitivity` evaluation scenario.

## [1.4.0] - 2026-12-09

### Changed

- Add a domain-neutral architecture optimization reference for observable
  engineering harnesses, canonical document ownership, reference-based maps,
  thin host entrypoints and complete approved-scope integration.
- Strengthen necessary context, trustworthy reuse, re-anchoring and durable
  minimal records; separate goal semantics from action authority and retain
  unresolved-answer dependencies through handoff.
- Separate module documentation coverage from per-module AI guides, and route
  substantial reports proportionally.
- Reframe learning and feedback into a holistic AI collaboration distillation
  and evolution loop (`AI 协作沉淀及进化` / `collabEvolutionSummary` /
  `collabEvolutionCandidates` with legacy `skillUpdateSummary` compatibility):
  scan four concrete dimensions across collaboration habits, workflow/toolchain
  friction, rule/guidance drift, and user-maintained Skill audits
  (`optimize`/`fix`/`harden`).
- Add readable user-facing proposal cards/tables and structured 1–2 short-bullet
  micro-footer templates for empty scans (replacing dense run-on paragraphs and
  excluding always-on baseline rule files from the used Skills list), plus a
  discriminating behavioral evaluation scenario.
- Update bilingual README/quick-start packaging examples and release contract
  tests for v1.4.0 without fabricating host runtime adoption or release state.

## [1.3.3] - 2026-09-15

- Include dot-directory members in manifest.json on every packaging host and
  verify that the manifest lists exactly the members of both archives.
- Carry forward the Vibe Coding scope and compatibility corrections below.
- v1.3.2 remains a tagged, unpublished candidate: its Linux-built archive
  contained .github files that were absent from the per-file checksum manifest.
  No existing tag or published artifact was overwritten.

## [1.3.2] - Unreleased (tagged candidate)

- Correct the first-value workflow to Vibe Coding across Web, backend, CLI,
  desktop, automation and data tasks; choose evidence for the actual entrypoint.
- Move the canonical first-value guide to references/vibe-coding.md and its
  template to templates/vibe-task-contract.md. Keep the former paths as short
  compatibility entries so existing links still resolve.
- Add a non-Web CLI evaluation scenario and align both README entrypoints.
- Correct the v1.3.1 release date against the published GitHub Release.
- This is an instruction and documentation correction, not new tool capability
  or a measured claim of improved agent quality or performance.

## [1.3.1] - 2026-09-11

- Restore summary-first handoffs and the end-of-task list of Skills/plugins used.
- Enforce user- or organization-supplied commit-message conventions before the
  public default, including concrete Chinese titles, body coverage and split
  rules.
- Add a document/Git boundary and a validated feedback-promotion loop with
  owner routing and explicit no-candidate reporting.
- Add bilingual README guidance and evaluations for document classification,
  feedback promotion and truthful release packaging from installed snapshots.
- Pin the public release documentation gate to the reviewed
  icarus-open-source-governance commit used for this candidate.

## [1.3.0] - 2026-09-01

- Separate public workflow defaults from organization-supplied policy,
  project-owned guidance and machine-local preferences.
- Remove internal branch/customer-delivery formats and domain-specific business
  examples from the public runtime package.
- Add deterministic boundary checks and align the candidate package/document
  version without claiming a public release.
- Record already-public legacy policy examples without rewriting immutable
  tags, and fail CI when a new history change leaves those markers present.
- Add a Lite path for bounded local work and a three-variant comparison-record
  validator; both label unobserved host/adoption evidence as planned rather
  than treating documentation as a result.
- Add an explicit project/module AI-guidance coverage decision, a baseline
  record and a documented evaluation case so agents create project-owned guides
  only for distinct, verifiable boundaries.

All notable changes are documented here. The project follows Semantic Versioning.

## [1.2.5] - 2026-09-01

### Changed

- Added a provider-neutral project-guidance drift check that distinguishes stale
  documentation, implementation drift, old runtime, uncertain version identity,
  and unclear intended behavior.
- Required independent judgment and explicit clarification when missing evidence
  would materially change business, data, permission, or release decisions.
- Removed Java, Vue, JRebel, PostgreSQL, and Snowflake-specific operating notes
  from the generic Skill so project-specific rules remain in each repository.

### Fixed

- Staged release files in an isolated temporary directory and removed legacy
  `dist/stage` output so an installed repository exposes only one discoverable Skill.
- Kept the generic credential boundary explicit after project-specific operating
  notes moved back to their owning repositories.

### Evals

- Added a discriminating project-guidance drift and evidence-gap scenario.

## [1.2.4] - 2026-08-28

### Fixed

- Made draft identity independent of the differing GitHub CLI and REST URL
  representations by enforcing zero pre-existing drafts and exactly one new
  `draft=true` release for the expected tag.
- Added bounded retries for GitHub's post-create consistency window until the
  expected draft and all four reviewed assets are visible, then compare their
  exact names.
- Reissued the complete package after the `v1.2.3` workflow correctly created
  its draft but failed closed while matching the draft by URL.

## [1.2.3] - 2026-08-28

> The tag exists and its workflow created a private draft with all four custom
> assets, but the post-create guard failed because GitHub CLI and REST expose
> different URL forms for the same draft. No `v1.2.3` Release was published;
> use `v1.2.4`.

### Fixed

- Kept the exact-draft verification command inside valid GitHub Actions YAML
  while preserving the fail-closed draft, tag and asset checks.
- Added a regression test for the release step's block-scalar indentation so a
  workflow parse failure is caught before another tag is created.
- Prepared the complete packaged assets after the `v1.2.2` YAML failure; the
  later URL-identity mismatch prevented them from becoming a public
  `v1.2.3` Release.

## [1.2.2] - 2026-08-28

> The tag exists, but GitHub rejected the Release workflow before execution
> because the embedded Python command escaped the YAML block indentation. No
> `v1.2.2` GitHub Release was published; use `v1.2.4`.

### Fixed

- Added a fail-closed post-create check for the exact four draft Release assets.
- Captured the CI-created `untagged-*` draft URL directly, verified that exact
  draft and its assets through the GitHub API, and exposed the URL in the
  workflow summary so a maintainer does not accidentally publish a second,
  empty Release form for the same tag.
- Prepared a reissue of the packaged assets missing from the immutable
  `v1.2.1` Release; the workflow parse failure prevented that reissue from
  becoming a `v1.2.2` Release.

## [1.2.1] - 2026-08-28

> The source release is public. Its custom packaged assets were not retained
> when a second empty Release form was published for the same tag; use
> `v1.2.4` for the complete downloadable package and checksums.

### Changed

- Reframed the bilingual first-glance description around autonomous goal
  decomposition, bounded agent work, implementation, independent review and
  repeated evidence-led acceptance.
- Replaced hard-coded latest-version claims with dynamic GitHub Release facts
  and added an illustrative execution-ledger outcome before the detailed guide.
- Added deterministic documentation checks for the user-facing outcome example
  and current packaging instructions.
- Added the reusable Governance release-documentation gate, pinned to the
  reviewed `main` commit SHA, before release packaging.
- Aligned the public Release workflow with that gate by accepting stable
  `vMAJOR.MINOR.PATCH` tags only; local candidate packaging may still use a
  prerelease version without publishing it through this workflow.

## [1.2.0] - 2026-08-26

> Released on 2026-08-26; its tag and public GitHub Release were reverified
> while preparing the 1.3.0 candidate.

### Added

- Added a capability-based multi-model orchestration reference with Controller,
  Implementer, evidence, review and release-audit roles.
- Added a single execution-ledger lifecycle, context re-anchoring, staged
  concurrency control and explicit P0/P1 stop gates.
- Added reusable handoff, iteration, business-write-path and branch-policy
  templates, plus red/green evidence for tiered-model closure and dynamic
  multi-window concurrency.
- Reworked both READMEs around a first-glance feature table, user scenarios and
  a four-step first-task path so a new maintainer can choose a safe starting point.
- Added a sanitized bilingual AI operation guide covering scope, evidence,
  safe parallel work, tool fallbacks, privacy and community discussion.

### Fixed

- Clarified that a delegated `DONE`, a green build or a published Release is
  not by itself proof of runtime or business completion.

## [1.1.3] - 2026-08-26

### Added

- Added a first-glance bilingual value proposition that explains autonomous agent delegation, independent review, iterative acceptance, and release evidence.
- Added companion links and short usage scenarios for Icarus Scaffold and Icarus Open-source Governance.

## [1.1.2] - 2026-08-26

### Fixed

- Added a theme-compatible BOOMKALAKASHA watermark with explicit light/dark fallbacks, and documented the asset choice for current `main` users.

## [1.1.1] - 2026-08-26

### Added

- Canonical staged-tree `.zip` and `.skill` package artifacts with manifest and SHA-256 checksums.
- Bilingual install/upgrade/rollback/uninstall guidance with explicit host-runtime limits.
- Runnable documented-only eval rubric, optional brand documentation, and a governed OSS handoff route.

### Fixed

- Restricted GitHub Release uploads to the four reviewed files so the local `dist/stage` directory cannot break publication.
- Added dynamic cross-window sub-agent concurrency governance and evidence-led controller/reviewer handoff guidance.

`v1.1.0` is retained as the immutable tag that exposed the failed release-upload contract; no GitHub Release was published for that tag.

## [1.0.0] - 2026-08-24

### Added

- General evidence-led AI software delivery workflow.
- L0-L3 task routing and explicit side-effect boundaries.
- Fact-chain, traceability, runtime, business, and release evidence model.
- Multi-agent controller/implementer/reviewer protocol with context re-anchoring.
- Optional GitHub open-source iteration and release profile.
- Bilingual documentation, public governance files, validation, packaging, and CI.

[1.4.1]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/compare/v1.3.3...v1.4.0
[1.3.3]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/compare/v1.3.1...v1.3.3
[1.3.2]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.3.1
[1.3.0]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.3.0
[1.2.5]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.2.5
[1.2.4]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.2.4
[1.2.3]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.2.3
[1.2.2]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.2.2
[1.2.1]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.2.1
[1.2.0]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.2.0
[1.1.3]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.1.3
[1.1.2]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.1.2
[1.1.1]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.1.1
[1.0.0]: https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/tag/v1.0.0
