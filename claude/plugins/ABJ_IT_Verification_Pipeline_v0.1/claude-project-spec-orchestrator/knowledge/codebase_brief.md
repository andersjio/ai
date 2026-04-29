# Codebase Brief

Last updated: [YYYY-MM-DD] by [name or "codebase-brief skill"]

> **This is a template.** Fill in each section for your codebase. Keep
> it specific: name real modules, real files, real recent PRs. Avoid
> generic language. Two pages of real signal beat ten pages of hedging.
>
> If you prefer to generate this automatically from your repo, use the
> `codebase-brief` skill in the `verification-pipeline` plugin and then
> upload the generated file here.

## What This System Does

[2–3 sentences at the level a new team member would need. Focus on what
users *do* with the system, not the tech stack.]

_Example: A Danish property listings marketplace. Users browse, filter,
and save property listings. Listings are ingested from broker feeds
nightly._

## Architecture Overview

[Module map with one-line descriptions. Top-level units only.]

_Example:_
- `listings_search/` — queries listings based on user-applied filters
- `saved_searches/` — persist filter combinations and notify on match
- `broker_feed/` — nightly ingestion from broker partners
- `users/` — accounts, auth, permissions
- `notifications/` — email and push delivery

## Module Details

### [module name]

What it does: [one paragraph, concrete]

Key files: [3–8 files new engineers should read first]

Touches: [other modules this one calls or integrates with]

Risk level: LOW / MEDIUM / HIGH

[Optional: a one-line caveat future agents should know about this module.]

---

### [module name]

What it does: ...

Key files: ...

Touches: ...

Risk level: ...

---

_Repeat for each top-level module. Keep each section under ~10 lines._

## Conventions and Patterns

[Real conventions from the code, not aspirational ones from the
CONTRIBUTING.md. Cover naming, error handling, testing approach,
async/concurrency, validation, observability.]

_Example:_
- Naming: snake_case for files and Python identifiers, camelCase in JS
- Tests: `pytest`-based, mirror source tree in `tests/`, one
  `test_<module>.py` per module, shared fixtures in `tests/conftest.py`
- Errors: raise typed exceptions (`AppError` subclasses), never bare
  `Exception`; API boundary translates to HTTP codes in middleware
- Validation: Pydantic models for request bodies, validated at route
  handler entry; raw DB objects never leak past the service layer
- Logging: `structlog`, always with a `request_id` and `user_id` key

## High Risk Areas

[3–6 specific zones where a change deserves extra care. For each, say
why it is risky and what the typical failure mode looks like.]

_Example:_
- `listings_search/query.py`: most complex query-building in the
  codebase, known performance issues on combined filters (issue #412).
  Typical failure: added filter causes unindexed scan on large tables.
- `broker_feed/normalize.py`: partners periodically change feed schemas.
  Typical failure: new field is silently dropped and data becomes
  inconsistent.
- `users/permissions.py`: role logic used across most modules. Typical
  failure: a change here inadvertently grants or revokes access in an
  unrelated feature.

## Recent Significant Changes

[Last ~20 PRs or commits to main that materially changed behavior.
Newest first. Include PR number, date, and one-line summary with any
important caveats.]

_Example:_
- 2026-03-14 PR #789: added "energy rating" filter to listings_search.
- 2026-02-28 PR #771: migrated saved_searches from JSON blobs to
  structured columns. Historical data migrated; some edge rows still
  carry `legacy_format=true`.
- 2026-02-10 PR #754: introduced Redis cache in listings_search with
  5-minute TTL. Watch for stale-read issues on broker_feed updates.

## Accumulated Learnings

[Human-curated notes from incidents, bug post-mortems, and production
discoveries. This section is **never rewritten** on refresh, only
appended to. Format: date + 1–3 sentence observation.]

- [None yet — append as learnings accumulate.]
