# AI-first Vibe Coding Skill

![BOOMKALAKASHA watermark](assets/brand/watermark-auto.svg)

[中文说明](README.zh-CN.md) · [Quick start](docs/quick-start.md) · [AI operation guide](docs/ai-operation-guide.md) · [Brand](docs/brand.md) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Security](SECURITY.md)

> **让 AI 自主分工，把交付交给证据验收。**
>
> **Let AI divide the work; let evidence earn the release.**

Within clear boundaries, this Skill helps Codex or another coding agent break down the goal, assign bounded work, implement it, review it independently, and iterate until evidence supports the delivery decision. It is built for refactors, cross-repository delivery, and long-running engineering work—not just code generation.

Vibe coding is excellent at creating momentum. This skill keeps that momentum while adding the pieces that production work needs: repository boundaries, fact chains, testable specifications, honest evidence levels, safe Git delivery, multi-agent contracts, and iterative P0/P1 closure.

Vibe Coding applies to Web, backend services, CLI tools, desktop applications, automation and data tasks. Use the [first-value guide](references/vibe-coding.md) and [task contract](templates/vibe-task-contract.md) for a new result path; select evidence for the actual interface and keep small fixes small.

For architecture and harness evolution, use the [architecture optimization method](references/architecture-optimization.md): keep one owner per fact, navigate with references, reuse trustworthy context, and progress from a golden path to integrated acceptance of the entire approved scope. The engineering harness is the observable workspace and its checks; domain behavior stays in its project.

<!-- icarus-release-fact: dynamic -->
Public GitHub Releases and downloadable artifacts are available from the
[latest GitHub Release](https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases/latest)
and the [complete release history](https://github.com/boomkalakasha/ai-first-vibe-coding-skill/releases).
Use immutable tag assets for reproducible installation; a tag alone is not proof
that its Release gate passed.

## At a glance

| If you need to... | This Skill helps you... | You leave with... |
| --- | --- | --- |
| Make one safe local change | Start with a three-field Lite card, then escalate only if risk or scope grows | A goal, exact allowed effects, and focused verification instead of process overhead |
| Turn a fuzzy goal into an executable plan | Map the outcome, boundaries, contracts, cases and decision points before coding | A task baseline, Spec and traceable acceptance cases |
| Improve the architecture and agent workspace | Reuse canonical contracts and maps, select scoped host guides, and verify incremental enablement | Reachable context, durable task records and integrated scope evidence |
| Split a long task across agents | Give each agent a bounded write set, role and stop condition; resize concurrency from live capacity signals | A shared execution ledger instead of scattered “done” messages |
| Know whether a change is really ready | Separate source, build, runtime, business, release and cutover evidence | A release decision with explicit `P0/P1` gates and honest unknowns |
| Ship across GitHub, GitLab or Jenkins | Select the repository's delivery profile and keep commits, reviews, tags and deployment proof separate | A reviewable branch/MR/PR path with rollback and evidence boundaries |
| Keep a long handoff readable | Lead with the conclusion and 3–5 key outcomes, then show evidence and limits; finish with the Skills/plugins actually used | A decision a reviewer can understand without replaying tool logs |
| Turn repeated feedback into durable guidance | Classify reusable habits, workflows, rules and Skill improvements across user, project, organization, public or local scopes and validate the evolution | A `collabEvolutionSummary` with an owner, evidence and next review |

It is especially useful for service refactors, cross-repository changes, production-bound data flows and any task where “the tests passed” is only one part of the answer.

## 60-second path

1. Install or point your agent host at this repository's `SKILL.md`; the [AI operation guide](docs/ai-operation-guide.md) explains the smallest safe operating loop.
2. For one safe local change, start with the [Lite task card](templates/lite-task-card.md): goal, allowed effects, and verification. For anything larger, ask for a baseline, user path, acceptance cases and the smallest safe write set.
3. For nontrivial work, reuse a durable task record; use the [execution ledger](templates/execution-ledger.md) and [task baseline](templates/task-baseline.md) only for missing context. Re-anchor affected facts after compression, source changes or a scope switch; re-check capacity when delegating.
4. Run the bilingual [install, upgrade, rollback, and uninstall guide](docs/quick-start.md) and the local validation commands below. Host discovery or runtime behavior remains `DOCUMENTED_ONLY` unless observed in that host.

If the work is a one-line translation or a purely informational question, skip the full workflow and use the smallest tool that answers it. If it is a local code/doc fix with a focused check, use [Lite delivery](references/lite-delivery.md) rather than a full ledger.

For shared documentation and Git decisions, use the [document/Git boundary](references/document-git-boundary.md). For reusable collaboration learning, workflow improvements, and user feedback, use the [AI collaboration distillation and evolution loop](references/skill-promotion-and-feedback.md); project facts and private preferences stay with their owners.

### Measure whether the Skill helps

Do not infer usefulness from package downloads or a polished release process. To
compare this Skill with a short prompt or no Skill, copy
[`comparative-trials.template.json`](evals/comparative-trials.template.json),
run the same task and success criteria in all three variants, then validate the
record:

```powershell
python scripts/check_comparative_trials.py --results path/to/results.json
```

The template is intentionally `PLANNED`. It becomes evidence only after a
human or real host records the observed status, elapsed time, rework count, and
the same verified criteria for all three variants. It does not measure user
adoption or establish a statistically significant result.

## What you get

**Illustrative outcome — this is a format example, not a runtime or release
claim for your repository:**

| Ledger field | Example result |
| --- | --- |
| Goal | Preserve the existing API while splitting one service |
| Work packages | Contract, implementation, independent review, runtime check |
| Evidence | 42 tests passed; runtime identity still `NOT_RUN` |
| Gate | `P0: 0 open`; `P1: 0 open`; release remains `STATIC_PASS_PENDING_RUNTIME` |

The value is the decision trail: a reviewer can see what changed, which facts
were observed, what remains unknown, and why the candidate is or is not ready.

## What makes it useful

- Scales from a one-file fix to cross-repository delivery without forcing heavyweight ceremony on small tasks.
- Separates source, build, runtime, business, release, deployment, and cutover evidence.
- Verifies guidance against current facts, reuses trustworthy context, and waits for necessary goal clarification while carrying on independent work.
- Assesses module documentation separately from module AGENTS: canonical specs, decisions, code symbols and cases form a reference-based map; host entrypoints stay thin and scoped.
- Proves a golden path, enables further entrypoints incrementally, and integrates the entire approved scope; a single slice does not close a P0 plus P1 task.
- Preserves dirty worktrees and treats every external side effect as a distinct permission.
- Connects requirement → contract → case → implementation → evidence → release gate.
- Supports controller/implementer/reviewer agent teams without trusting delegated completion claims.
- Includes an opt-in GitHub OSS release profile while respecting project-defined GitLab, Jenkins, and private downstream rules.
- Works with any coding agent that can read Markdown instructions; compatibility claims remain explicit and evidence-based.

## Companion projects

- [Icarus Harness Java Scaffold](https://github.com/boomkalakasha/Icarus-harness-java-scaffold) — the Java scaffold companion for an engineering harness; executable capabilities and verification status are owned by that repository.
- [Icarus Open-source Governance](https://github.com/boomkalakasha/icarus-open-source-governance-skill) — scan provenance and privacy risks, then package the documentation and release evidence when the project is ready to go public.

## Installation

### Codex

Clone the repository into your Codex skills directory:

```powershell
git clone --depth 1 https://github.com/boomkalakasha/ai-first-vibe-coding-skill.git "$env:USERPROFILE\.codex\skills\ai-first-vibe-coding"
```

This is the shortest supported install path. Restart or reload your Codex
session, then invoke `$ai-first-vibe-coding` or describe a matching repository
task. For other hosts, point the host's instruction loader at `SKILL.md` and
use the [AI operation guide](docs/ai-operation-guide.md) as the provider-neutral
baseline.

For a packaged 1.4.1 candidate, use `pwsh -NoProfile -File scripts/package.ps1 -Version 1.4.1`, inspect `dist/manifest.json` and `dist/SHA256SUMS.txt`, then follow your host's documented installation path. Do not treat archive creation as proof that Codex or another host installed it or that 1.4.1 has been publicly released.

### Other agents

Point the agent's skill/instruction loader at this repository's `SKILL.md`. Some hosts use a different folder layout or metadata subset; see [compatibility](compatibility.md) and verify behavior in your own host before relying on it for release decisions.

## Example requests

- “Refactor this service, preserve current behavior, and prove the affected data path still works.”
- “Audit whether this feature branch can replace the current runtime 1:1; separate source and runtime evidence.”
- “Use multiple agents for implementation and independent review, and keep one P0/P1 ledger.”
- “Prepare this project for an open-source GitHub release without leaking internal GitLab/Jenkins details.”
- “复盘这次跨模块改造，补齐测试、运行态证据和发布门禁。”

## Repository layout

```text
SKILL.md                    Core routing and execution protocol
references/                 Detailed workflows and delivery profiles
templates/                  Copyable baselines, ledgers, and traceability
evals/                      Behavioral and trigger scenarios
scripts/validate.py         Dependency-free repository validation
scripts/package.ps1         Repeatable distributable archive with SHA-256
.github/                    Public contribution, CI, security, and release automation
```

## Quick validation

```powershell
python scripts/validate.py
python scripts/run_evals.py
pwsh -NoProfile -File scripts/package.ps1 -Version 1.4.1
```

The validator checks frontmatter, JSON, relative Markdown links, BOMs, repository-specific private patterns, and required project files. It is a safety net, not a substitute for manual legal/privacy review or a full secret-history scan.

The package stages one source tree and produces `.zip`, `.skill`, `manifest.json`, and `SHA256SUMS.txt`. Its manifest labels a Git checkout `clean` or `dirty`, or records `unavailable` with `sourceCommit=UNAVAILABLE` when run from an installed snapshot. Only a clean exact-tag package can enter release review; release packaging requires a Git worktree.

## Delivery profiles

The public core does not force one hosting platform or carry a private policy:

`Public core → organization policy → project guidance → machine preferences`

This is an ownership flow, not an override order. Project guidance and explicit
authorization take precedence over organization, machine and public defaults.
See the [legacy public-history boundary](references/legacy-public-history.md)
for the already-published migration provenance.

- `project-defined`: follow the closest repository rules.
- `github-open-source`: protected `main`, PR checks, SemVer tags, GitHub Releases, checksums and optional provenance, fork-safe CI.
- `organization-supplied`: follow the private policy explicitly selected by the project; its branch, CI and customer-delivery details stay outside this public package.

Public release and production deployment are deliberately separate proof states.

For a full public-repository readiness program, use the optional `icarus-open-source-governance` companion when the host makes it available. This is a routing name, not a claimed host installation; a GitHub Release does not prove that repository settings or production deployment were verified.

## Optional brand example

The optional BOOMKALAKASHA watermark and avatar copies are local documentation assets. Optional BOOMKALAKASHA use never asserts project ownership, support, or permission to change a personal GitHub profile. See [brand guidance](docs/brand.md).

## Status and limitations

The repository's automated checks validate structure and deterministic assertions. They do not prove that every coding-agent host follows the instructions identically. See [compatibility](compatibility.md) for the current evidence matrix and [evals](evals/README.md) for the public evaluation boundary.

## License

Apache License 2.0. By contributing, you confirm that you have the right to submit the material under this license and that it contains no confidential or customer-specific information.
