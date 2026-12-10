# AI Operation Guide

[中文说明](ai-operation-guide.zh-CN.md) · [AI-first Vibe Coding Skill](../README.md)

> A calm, evidence-led way to let an AI coding assistant move quickly without
> quietly expanding the task.

> **Loading note:** This is optional companion documentation. It does not
> replace or alter `SKILL.md`, is not a second Skill, and is not auto-loaded by
> an agent host. The host entry remains the repository's `SKILL.md`; read this
> guide when you want the operating rationale and practical checklists.

This is a provider-neutral operating guide distilled from a real engineering
workflow and rewritten for public collaboration. It is deliberately generic:
there are no local paths, credentials, internal addresses, customer records or
host-specific defaults here. Adapt the examples to your repository and keep
project-level rules above this guide.

Architecture and harness evolution use the canonical
[architecture optimization method](../references/architecture-optimization.md).
Context reuse, durable records and necessary goal clarification are owned by
[context and intent](../references/workspace-records.md); links are navigation,
not evidence that their bodies have loaded.

## Start here

Use the smallest path that matches the request:

| Request shape | Start with | Do not assume |
| --- | --- | --- |
| Explain, compare or investigate | Read-only inspection and a factual report | That an explanation authorizes a code or data change |
| Implement or refactor locally | A baseline, bounded write set and tests | That a local green build proves runtime or business readiness |
| Commit, publish, deploy or change data | An explicit side-effect boundary and rollback path | That a previous approval covers a new external target |

## Scope before action

1. State the outcome in one sentence and name the repository, branch and
   environment that are in scope.
2. Check the current tree, recent history and existing user changes before
   editing. Preserve dirty worktrees; never use reset or cleanup as a shortcut.
3. Separate local edits from external effects. A commit, push, pull request,
   tag, release, deployment, database write, restart or cleanup is its own
   operation and should be performed only when the request authorizes it.
4. If facts are missing, keep the item `PENDING` instead of silently filling
   the gap with a plausible assumption.

When a user or organization has an explicit commit-message convention, record
it as `commitConvention` in the task baseline and apply it before the public
default. Derive the title and body from the actual diff, cover each related
change and its verification, and split unrelated goals.

Classify every document before `git add` using the
[document/Git boundary](../references/document-git-boundary.md): local process
records stay local by default; delivery, team-sync and project-source-of-truth
documents enter Git only when the task authorization and project policy allow
it. If the classification is uncertain, keep it `PENDING` and do not use
`git add .` as a shortcut.

## Evidence before claims

Keep these evidence streams distinct:

- **Source:** files, diff, branch and reachable history;
- **Build/test:** compiler, unit/integration tests and static checks;
- **Runtime:** process, container, endpoint, logs and UI behavior;
- **Business/data:** real state transitions, records and downstream effects;
- **Release/deployment/cutover:** reviewed commit, artifact, environment and
  traffic-switch evidence.

A passing test, build, HTTP 200 or running container proves only the narrow
claim it actually exercises. Report `RUNNING`, `PENDING`, `RECOVERING` and
`COMPLETED` separately, and say exactly what remains unobserved. If the host,
browser, service or data source is unavailable, downgrade the evidence level
instead of converting documentation into runtime proof.

## Summary-first delivery

Every final or handoff response starts with one or two sentences stating the
outcome, whether the user can proceed, and the most important blocker or
boundary. Follow with 3–5 key outcomes or decisions, then provide paths,
commands, evidence levels, limitations and detailed audit material. The
summary must not inflate the evidence level or make the user reconstruct the
answer from a tool log or file list; keep L0/L1 responses to the smallest
risk-relevant version.

End the response with a short **Skills/plugins used** note. List every Skill or plugin whose `SKILL.md` or scripts/methods were actually read and applied in this task, with its brief role; omit capabilities that were available but unused, and do not mix in always-on baseline rule files such as global preference or `AGENTS.md` files. When the AI collaboration distillation and evolution scan yields no new improvement suggestion, render `AI 协作沉淀及进化建议` using the structured **micro-footer template** in [skill-promotion-and-feedback.md](../references/skill-promotion-and-feedback.md) (mandating two separate bullets and forbidding single-line `|` joins whenever ≥1 Skill was used, and banning boilerplate Skill-edit or cross-chat buck-passing disclaimers rather than answering whether concrete suggestions emerged).

## Project and module AI guidance

Reading an existing `AGENTS.md` is not the final check. For L2/L3 work, record
whether the project guidance is `PRESENT_VALIDATED`, `NEEDS_UPDATE`,
`CREATE_PROJECT_GUIDE`, `CREATE_MODULE_GUIDE`, or `NOT_NEEDED`; use the
[guidance coverage decision](../references/project-ai-guidance.md) rather than
creating a guide for every folder.

Create a project-level guide when local commands, delivery rules, privileged
boundaries, ownership or cross-module contracts are not safely discoverable.
Create a module guide only when that module has a distinct command, external
contract, data/security boundary, lifecycle or dependency direction. Keep it
short, link it from the project guide, and retain the actual facts in the
project—not in this public Skill.

## AI collaboration distillation and evolution suggestions

For L1+ (`STANDARD` / `COMPLEX`) work, at task start, closure, iteration waves, handoff, user correction, and repeated failure (with `LITE` / `FAST` handling actual corrections or failures, and pure intermediate Q&A turns not repeating `none`), proactively scan the whole collaboration system across four concrete dimensions rather than narrowly checking only whether to create or modify a public Skill: (1) user collaboration habits, preferences, and corrections, (2) workflow or toolchain/Agent-host friction, reproducible failures, or three or more reusable manual steps in one task, (3) drift in project guidance (`PROJECT_GUIDANCE`), organization policy, user preferences, or public Skills, and (4) actual execution experience of Skills used in the current task (especially user-maintained Skills) for `optimize`, `fix`, or `harden` suggestions without sweeping unused Skills by default. Pair this scan with dual proactive in-workflow sensitivity triggers: (a) proactively abstract reusable workflows, repetitive operations, or recurring work standards into capability-matched candidates (Skill, rule, script, or template), and (b) when the user repeatedly enters similar long workflow prompts, proactively propose encapsulating concise workflow-prompt shortcut Skill commands supporting full vs subset scopes (such as `/<prefix>:<workflow>:all` and `/<prefix>:<workflow>:<subset>`). Never substitute "scanned the preferences file", "no generic new Skill needed", or process/buck-passing disclaimers ("no Skill was added or modified in this turn", "follow existing conventions", "defer rule iteration to another chat") for real 4-dimension improvement conclusions—the footer asks whether concrete improvement suggestions surfaced, not whether Skill files were edited in this conversation.

Maintain project-specific evolution candidates in `collabEvolutionCandidates` inside the task record, and route cross-project habits, workflow/toolchain improvements, user-level preferences, or used-Skill execution candidates to the user's configured cross-session candidate list (writing only when a candidate is added or changes state). Surface a bounded proposal at a natural checkpoint and mark it `PROPOSED_TO_USER` (moving to `PROMOTE_PENDING_AUTH` when awaiting upper-layer owner approval; valid states: `OBSERVED_CANDIDATE`, `REPEATED_CANDIDATE`, `PROPOSED_TO_USER`, `PROMOTE_PENDING_AUTH`, `PROMOTED`, `DEFERRED`, `REJECTED`). Use the [AI collaboration distillation and evolution loop](../references/skill-promotion-and-feedback.md) to record evidence, owner, destination, optional `kind` (`optimize`/`fix`/`harden`), status, validation, and next review in persisted `collabEvolutionSummary` (legacy alias `skillUpdateSummary`). Keep project facts project-owned, cross-project rules in authorized private organization policy, and promote only sanitized reusable methods into the public Skill. In persisted task/handoff records, write `collabEvolutionSummary: none` with concrete dimension coverage and reasons; in user-facing chat replies, follow the user-facing templates in [AI collaboration distillation and evolution loop](../references/skill-promotion-and-feedback.md)—present substantive candidates as a scannable bullet card or compact table, and when no suggestion exists render used Skills plus `AI 协作沉淀及进化建议` as separate micro-footer bullets (mandating two separate bullets and forbidding single-line `|` joins whenever ≥1 Skill was used, and banning run-on italic paragraphs, top-level headings, or raw machine field names `collabEvolutionSummary` / `skillUpdateSummary`).

## A safe implementation loop

For a single local, reversible change with a focused check, use the
[Lite delivery card](../templates/lite-task-card.md): goal, allowed effects,
and verification. It is not a shortcut around authorization. Preserve the
card and upgrade when work starts touching data, permissions, another
repository, a restart, deployment, release, or an untestable boundary.

1. Inspect and map the user path, dependencies and failure boundaries.
2. Write a compact baseline: goal, non-goals, acceptance cases and smallest
   safe write set.
3. Implement the smallest change that can satisfy one case.
4. Run the verification command that proves that case; add a regression test
   when the original behavior could regress.
5. Review the diff and generated artifacts for unintended files, secrets,
   path changes and permission expansion.
6. Record changed, verified, unknown and next-step items in one ledger.

## Measure the method, not the presentation

Use the three-variant [comparison template](../evals/comparative-trials.template.json)
only when you can give all variants the same task and success criteria. Run
`python scripts/check_comparative_trials.py --results <file>` after a real
host or human observation. `PLANNED` is a valid planning record, but it is not
an effect claim, user study, or adoption metric.

## Parallel work without overload

Multiple Agents are useful only when the work is genuinely independent. A
practical starting rule is one worker; add another only when the write sets do
not overlap and there is spare capacity.

At each wave boundary, recalculate:

```text
effective concurrency = min(
  independent tasks,
  safe workspace slots,
  available agents across other conversations,
  model/tool/rate budget
)
```

Use short waves, one owner per write set and an independent reviewer for
high-risk changes. Pause or merge a wave when conflicts, capacity pressure or
uncertain requirements appear. A delegated `DONE` is a handoff signal, not an
acceptance result.

## Tool choice and graceful fallback

- Prefer repository-native scripts, tests and documented commands.
- Use a browser for visible UI and user-flow evidence; use CLI/API/database
  tools for machine-readable facts when authorized.
- Detect available capabilities at runtime; do not hard-code one provider,
  plugin or IDE as a universal dependency.
- If a tool cannot attach or a host is unavailable, report the downgrade and
  continue with the strongest safe evidence available.

## Privacy and public collaboration

Before sharing a guide, issue or patch:

- replace user-specific paths with `<repo>` and credentials with
  `[REDACTED_SECRET]`;
- remove internal hostnames, private IPs, customer identifiers, real data and
  organization-only rules;
- scan both the current tree and reachable history when provenance matters;
- keep private runbooks and public operating principles in separate files.

This guide is a starting point, not a universal law. Suggestions, examples and
counterexamples are welcome through issues, discussions or pull requests. A
project maintainer still decides which rules fit the repository, risk profile
and contributors.

## Copyable handoff checklist

```text
[ ] Outcome, repository, branch and environment are explicit
[ ] User changes and current history were inspected
[ ] Write set, non-goals and side effects are bounded
[ ] Independent work has a named owner and a capacity check
[ ] Verification proves the stated claim, not a wider one
[ ] Unknowns and downgraded evidence are recorded
[ ] Secrets, private paths, internal addresses and real data are absent
[ ] Commit/push/release/deploy/data-write actions are separately authorized
```
