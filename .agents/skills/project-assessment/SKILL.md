---
name: project-assessment
description: Assess an existing project, compare development strategies with its owner and plan the next steps.
disable-model-invocation: true
---

# Project assessment

Run only on an explicit `$project-assessment [quick|full|reassess] [project path]` request.
Use the selected project root, even in a multi-project repository. Resolve scope from context
and ask only if multiple targets remain plausible. Follow applicable instructions, especially
before reading domain documents or tickets. Use the project's reporting language or, absent
a rule, the user's language. Preserve canonical domain terms.

## Set up the run

- `full` (default) covers the audit through the owner's final decision.
- `quick` follows the short investigation below and ends at checkpoint 1.
- `reassess` follows the full flow against the last completed assessment for this project.
  Compare revisions, evidence, risks, decisions and roadmap progress. Distinguish changes
  from gaps in prior coverage. Without a baseline, explain and proceed with a fresh full run.

Find prior assessments first. Mention reassessment when a baseline exists. Respect an
explicit mode. Even in a fresh audit, summarize material changes since the previous run.
Use the project's report location or `docs/assessments/YYYY-MM-DD/` inside the project.
Allocate a unique suffix for a new run on the same day. Preserve older runs.

On explicit continuation, reopen the requested unfinished run. In `assessment.md`, track
mode, scope, revision and local changes, completed checks, pending questions, owner answers
and next step. Update at phase boundaries and before pausing. Revalidate stale evidence
after changes and resume at the first unresolved step. Never infer consent from a draft.

Limit persistent writes to this run's reports. Keep code, dependencies, user data and
external services unchanged. No fixes, commits, tracker writes or publication. If reports
cannot be written, return their contents and continuation state in chat. Omit sensitive
data from reports, searches and delegated prompts.

## Investigate before interviewing

For every mode, inspect scripts before execution. Use a disposable environment with
isolated data, ports and services. Preserve pinned versions. Stop only processes you
started. Skip unsafe or unavailable checks, diagnose blockers and distinguish environment
failures from product defects.

**Quick only.** Read the overview, entry point and build configuration. Trace one main
user journey and check build and test status using a focused smoke test or available CI
evidence. Write a brief `assessment.md` with purpose, current state, supporting evidence,
top risks and coverage limits. Go directly to checkpoint 1.

**Full and reassess.** Read small projects throughout. For large ones map the system,
then sample high-impact, frequently changed and failure-prone paths. When useful, delegate
independent read-only investigations in parallel and reconcile conflicts against sources.
Use available companion skills within these boundaries. Follow the inline procedures
when skills or tools are missing and disclose lost coverage.

1. Reconstruct the problem, intended users, delivered features, evidence of current demand
   and unfinished work. Trace representative behavior through code and tests. Check docs,
   glossary, ADRs, Git history, Issues and PRs for rationale, repeated failures and where
   work stopped. Treat present owner priorities as hypotheses until confirmed.
2. Assess maintainability, test gaps, coupling and technical debt. Apply the principles
   of `codebase-design` and `improve-codebase-architecture` without launching their workflows.
   Identify where one typical change spreads across modules, which interfaces hide
   complexity well and where a clearer boundary would reduce that cost.
3. Attempt the documented build, startup, smoke check and test suite.
4. Use the primary-source approach of `research` for current support windows, dependencies,
   published advisories affecting installed versions, ecosystem health and alternatives.
   Cite dated official sources and explain practical impact. Mark offline claims unverified.
   Keep research notes in this run.

Write `assessment.md` covering purpose, features, architecture, stack, reproducibility,
strengths, weaknesses, debt, risks and unexamined areas. Link material findings to paths,
revisions, commands and outcomes or sources. Separate observation, inference and unknown.
For complex full or repeat audits, add a self-contained interactive `report.html` with a
system map and expandable evidence. Keep Markdown authoritative. Verify local navigation
and interactions when possible. Record any verification limits.

**Checkpoint 1.** Present findings and invite corrections. End quick mode here.
Otherwise wait for the owner's response, reconcile corrections and update the report.

## Decide with the owner

Use `grilling` or interview in rounds. Ask independent unresolved questions together,
recommend an answer to each, then wait. Establish whether the problem still matters,
desired outcomes, learning goals, preserved behavior and data, constraints, available
effort and comparison priorities. Resolve factual questions yourself. Confirm the
decision criteria with the owner before ranking strategies.

Write a draft `strategy.md`. Screen continued development, targeted refactoring,
partial replacement, incremental migration, rewrite, adoption of an existing solution,
freezing and retirement. Explain exclusions. Research viable languages, frameworks
and architectures against specific needs, including options the owner did not suggest.
Test whether a smaller change meets the same goals. Learning can justify a rewrite.

Compare viable options in one table using the agreed priorities. Cover goal fit, effort
ranges and assumptions, upkeep, technical and migration risks, feature preservation,
future growth, ease of agent-assisted development and relevant educational value.
Recommend one option with project evidence. Challenge unsupported preferences and
state confidence, unknowns and what could reverse the ranking.

Before presenting, ask an independent read-only subagent when available to challenge
the recommendation and argue for the strongest alternative. Otherwise perform a separate
self-critique and label it. Record objections and their disposition. For decisive unknowns
propose a bounded `prototype` with a representative scenario and pass criteria.
Wait for separate authorization before any experiment. Revisit the ranking with results
or retain explicit uncertainty. Update the HTML comparison if present.

**Checkpoint 2.** Present trade-offs and recommendation. Wait for the owner to choose
a strategy. Record their choice and rationale separately from your recommendation.
If undecided, resolve the remaining question before planning.

Draft `roadmap.md` for the chosen outcome. Give each stage dependencies, risks, an
observable exit condition and the first actionable step. Include preservation or
retirement steps where applicable. Update the HTML roadmap if present.

**Checkpoint 3.** Present the decision and roadmap together. Wait for explicit confirmation.
Revise affected drafts when priorities change. Only then mark the decision final, update
the run status and link the reports. Offer `domain-modeling` for significant architectural
decisions, including alternatives and consequences. Writing an ADR needs separate consent.

Recommend the next appropriate action and stop. Suggest `improve-codebase-architecture`
for refactoring, `prototype` for experiments, `wayfinder` for large transitions,
`to-spec` for requirements, `to-tickets` for an agreed specification or `handoff` for
another session. Leave follow-up workflows to the owner's explicit choice.
