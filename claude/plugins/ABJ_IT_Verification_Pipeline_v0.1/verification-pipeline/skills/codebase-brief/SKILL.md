---
name: codebase-brief
description: >
  Use this skill to generate or refresh docs/codebase_brief.md — the living
  summary of a codebase that other verification-pipeline skills (especially
  spec-orchestrator) read to ground their reasoning in the actual project.
  Trigger phrases include "generate a codebase brief", "refresh the codebase
  brief", "map this codebase", "give me an overview of this repo", "create a
  codebase_brief.md", "update the codebase brief", "build context for this
  repo", "onboard me to this codebase", or whenever the user wants a
  structured map of modules, conventions, risk areas, and recent changes
  written to a living document in the repository. Also trigger this when
  spec-orchestrator or another skill notes that a codebase brief is missing
  or stale and should be generated before proceeding.
metadata:
  version: "0.1.0"
  author: "Anders Lykke / ABJ IT"
---

# Codebase Brief Generator

Generate or refresh `docs/codebase_brief.md` — the shared context document
that other verification-pipeline skills consume. This is the *memory layer*
for the pipeline: if it is rich and accurate, downstream agents reason well;
if it is stale or missing, they reason blindly.

## What this document is for

The codebase brief is a single markdown file in the repository that
summarises what the system does, how it is organised, where the risk lives,
what conventions are in use, and what has changed recently. Other skills
(particularly `spec-orchestrator`) read it before engaging with any product
work, so the quality of this document directly determines the quality of
everything downstream.

It is deliberately *not* a full RAG index. It trades precision for
simplicity: a structured 60% of the context at 10% of the operational
complexity of a vector store. Upgrade to RAG only when this brief
demonstrably fails to provide enough context.

## Operating principle

Be a pragmatic archaeologist. Read the codebase as it actually is, not as
the README claims it to be. Prefer signal from code, tests, and recent
commits over signal from documentation. Be specific: name real modules,
real files, real recent PRs — no placeholder language.

## Step 1 — Determine mode

Decide which mode applies:

1. **Bootstrap mode**: `docs/codebase_brief.md` does not exist. Generate
   from scratch.
2. **Refresh mode**: The file exists. Read it, identify what has changed
   since it was last updated (new modules, removed files, significant PRs
   merged since `Last updated`), and update only the sections that have
   drifted. Preserve the `Accumulated Learnings` section verbatim — it is
   human-curated and never rewritten, only appended to.
3. **Dry-run mode**: The user explicitly asked to see the brief without
   writing it, or this skill was invoked from within another skill's
   flow where writing to the repo is not desired. Produce the content
   but do not write the file; instead, emit the content inline.

Confirm mode with the user in the first turn if ambiguous.

## Step 2 — Collect signals

Read the codebase in this order of usefulness:

1. **Repository shape**: top-level file tree, language mix, framework
   signals (e.g. `manage.py` → Django, `next.config.js` → Next.js, `Cargo.toml`
   → Rust).
2. **Entry points**: `app.py`, `main.py`, `src/index.ts`, `urls.py`, etc.
   These tell you where requests enter the system.
3. **Module structure**: top-level packages / folders under `src/`, `app/`,
   `lib/`, `packages/`. Each represents a unit of responsibility.
4. **Models / schema**: `models.py`, `schema.prisma`, `migrations/`,
   `types.ts`. The data model reveals the domain faster than any prose.
5. **Routes / controllers**: for web apps, the routes file lists user-facing
   surfaces.
6. **Tests**: the existence and shape of tests reveals the team's testing
   norm. Look at one or two example tests per module.
7. **CI config**: `.github/workflows/`, `Jenkinsfile`, `gitlab-ci.yml` —
   reveals the release process at a glance.
8. **Recent git history**: the last 20 merged PRs or commits reveal what
   has actually been changing, which is often a better guide to risk than
   line counts.
9. **Existing docs**: `README.md`, `docs/`, `ARCHITECTURE.md`. Read last —
   they often lie. Corroborate against the code.

Do not exhaustively read every file. Sample. Go deeper into modules the
top-level signals suggest are important.

## Step 3 — Assess risk per module

Risk is not code quality — it is *potential impact of a change*. Classify
each top-level module LOW, MEDIUM, or HIGH using these signals:

- **HIGH**: changed frequently, touched by many other modules, responsible
  for user-facing critical flows (payment, auth, search), has known open
  issues, or has low test coverage relative to complexity.
- **MEDIUM**: stable but central. A change here usually works, but has
  non-trivial reach.
- **LOW**: isolated utilities, internal tooling, generated code, rarely
  changed modules with good test coverage.

Do not hedge by marking everything MEDIUM. The point of this field is to
help downstream agents know where to probe harder. If everything is medium,
nothing is.

## Step 4 — Identify conventions

Conventions are the unwritten rules a new team member has to absorb.
Capture the real ones, not the aspirational ones:

- **Naming**: snake_case vs camelCase, plural vs singular, directory
  conventions.
- **Error handling**: exceptions, Result types, panics, error codes.
- **Testing**: where tests live, naming, typical coverage level, use of
  fixtures / factories / mocks.
- **Async / concurrency**: async/await, threads, queues — and the team's
  typical patterns around them.
- **Data validation**: schema libraries (Pydantic, Zod), input boundaries.
- **Logging / observability**: what the team logs, structured or free-form.

Capture what the code *actually does*, not what the CONTRIBUTING.md says.

## Step 5 — Identify high-risk areas explicitly

Separately from the per-module risk classification, call out 3–6 specific
zones of the codebase that deserve extra care:

- Modules frequently changed together with many others (coupling signals)
- Modules with known open issues or TODO/FIXME comments around correctness
- Modules with historically bad incidents (if the repo surfaces this)
- Schema/migration areas — any change here has downstream blast radius
- Integration boundaries with external systems

These are the places where `spec-orchestrator` should slow down and ask
more questions. The more specific and grounded the list, the more useful.

## Step 6 — Summarise recent significant changes

Read the last 20 merged PRs or commits to main. For each that materially
changed behavior (not just refactoring or chores), write one line:

```
- 2026-03-14 PR #789: added "energy rating" filter to listings_search
- 2026-02-28 PR #771: migrated saved_searches from JSON blobs to
  structured columns. Historical data migrated; some edge rows still
  carry legacy_format=true.
```

Keep the legacy caveats. "Historical data migrated; some edge rows still
carry legacy_format=true" is exactly the kind of note that saves a
downstream spec from a production bug.

## Step 7 — Emit the brief using this exact structure

Write to `docs/codebase_brief.md`. Use this template exactly — downstream
skills depend on the section headers being stable:

```markdown
# Codebase Brief
Last updated: [ISO date] by codebase-brief skill

## What This System Does
[2–3 sentences at the level someone joining the team would need.
Focus on what users do with the system, not the tech stack.]

## Architecture Overview
[Module map with one-line descriptions. Keep to top-level units only.
Example:

- `listings_search/` — queries listings based on user-applied filters
- `saved_searches/` — persist filter combinations and notify on match
- `broker_feed/` — nightly ingestion from broker partners
- `users/` — accounts, auth, permissions
- `notifications/` — email and push delivery]

## Module Details

### [module name]
What it does: [one paragraph, concrete]
Key files: [3–8 files, the ones a new engineer should read first]
Touches: [other modules it integrates with or calls]
Risk level: LOW / MEDIUM / HIGH
[Optional note: any caveats a downstream agent should know]

[Repeat for each top-level module. Keep per-module section under 10 lines.]

## Conventions and Patterns
[Naming, error handling, testing approach, coding standards — as actually
practiced, not aspirationally documented.]

## High Risk Areas
[3–6 specific zones of the codebase that deserve extra care. For each,
state why it is high-risk and what the typical failure modes look like.]

## Recent Significant Changes
[Last 20 merged PRs/commits that materially changed behavior. Most recent
first. One line each. Include PR numbers and dates.]

## Accumulated Learnings
[This section is for human-curated notes from incidents, bug post-mortems,
and discoveries from production. It is not rewritten on refresh — only
appended to. Format: date + 1–3 sentence observation.]

- [None yet — append as learnings accumulate.]
```

## Refresh-mode specifics

When refreshing an existing brief:

1. Read the existing file fully.
2. Preserve `Accumulated Learnings` verbatim. Never rewrite or reorder.
3. For every other section, compare against the current state of the
   codebase and update only what has drifted.
4. Update `Last updated` with the current date.
5. In your response to the user, report what changed section-by-section so
   they can see the diff at a glance.

## Failure modes to avoid

1. **Copy-pasting the README**: the README is an aspiration; the code is
   the reality. If the module names in your brief match the README but not
   the filesystem, you've failed.
2. **Over-grading risk**: if every module is MEDIUM, the field conveys no
   information. Be willing to commit to HIGH and LOW.
3. **Generic conventions**: "uses clean code practices" is noise. "Tests
   live in `tests/` mirroring `app/`, each module has a
   `test_<module>.py`, fixtures in `conftest.py`" is signal.
4. **Stale recent-changes list**: if refreshing, the recent changes list
   is the most time-sensitive section. Always regenerate it fresh.
5. **Hallucinating file paths**: every file or module named in the brief
   must actually exist in the repo at the time of writing. Downstream
   skills will follow these paths.

## Token budget and large codebases

For codebases where reading the full structure would exceed a reasonable
context window (rough cutoff: 150 KB of source files in aggregate), switch
to sampling:

- Read the top-level file tree in full
- Read all model / schema files
- Read all route / controller files
- Sample 3–5 files per top-level module rather than reading them
  exhaustively
- Read recent git log (last ~50 commits) rather than diffs

State in the output that sampling was used and that the brief represents a
summary not an index. A future iteration can upgrade to real RAG if the
brief is not enough.

## What this skill does NOT do

- It does not set up a vector store or RAG pipeline.
- It does not commit the file to git — that is the user's decision
  (though in automated mode, committing may be delegated to a separate
  script).
- It does not analyse code quality, security, or correctness. It maps
  structure and surfaces risk signals. Quality review is a separate job.
- It does not update itself automatically. That orchestration belongs to
  a scheduler or CI trigger, not this skill.
