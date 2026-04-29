# verification-pipeline

Verification Engineering skills for AI-assisted development teams. Turn
loose feature ideas into dev-ready specifications that a human or AI
developer can execute against, by challenging them the way an experienced
backend engineer would.

Built by [Anders Lykke / ABJ IT](mailto:anders@lykke.it).

## Why this exists

AI coding tools have made implementation nearly instant. The bottleneck
has shifted from *writing* code to *verifying* it: does the code cover
edge cases, does it break existing flows, does it fulfil intended
behavior. AI widens the specification-implementation gap because code is
produced so fluently that it *looks* correct even when it drifts from
intent.

This plugin is the first component of a verification pipeline designed
to close that gap. Version 0.1 delivers the front-of-pipeline agents —
the ones that produce a good specification in the first place, since
everything downstream (tests, code, review) is bounded by spec quality.

## Status

**Version 0.1.3 — early pilot.** Shipped with two skills:

- `spec-orchestrator` — interactive, codebase-aware agent that shapes
  loose feature ideas into dev-ready specs.
- `codebase-brief` — generates or refreshes the structured codebase
  summary (`docs/codebase_brief.md`) that spec-orchestrator consumes.

Future versions will add Agent 1 (ticket reviewer), Agent 3 (coder), and
Agent 4 (feedback/memory) per the four-agent architecture this plugin is
scaffolded for.

## What's in the plugin

```
verification-pipeline/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── spec-orchestrator/
│   │   ├── SKILL.md
│   │   └── examples/
│   │       └── filtering-menu-walkthrough.md
│   └── codebase-brief/
│       └── SKILL.md
└── README.md
```

## Installation

### Cowork (Claude desktop app, Cowork mode)

Install the plugin file (`verification-pipeline.plugin`) when it is
presented in the Cowork conversation, or drop it into the Cowork plugins
folder on your system.

Once installed, the skills trigger on natural-language prompts — you
don't need to remember commands. For example:

> *"We want to build a new filter menu on the listings page. Can you
> help me shape this into something the devs can pick up?"*

will invoke `spec-orchestrator`.

> *"Generate a codebase brief for this repo."*

will invoke `codebase-brief`.

### Claude Code (CLI, in-repo)

Add the plugin to your Claude Code plugins directory. The skills will
appear in any session started in a directory where the plugin is
installed. Same natural-language triggers as above.

### Claude Desktop (Projects, no Cowork)

If your team is on the standard Claude desktop app without Cowork, use
the Project-format variant of this skill instead of the plugin. See
the separate `claude-project-spec-orchestrator/` bundle — it contains:

- Custom instructions to paste into the Project
- A scaffold for the knowledge files to upload
- A setup guide

Same agent brain, different container. The Project variant does not
include `codebase-brief` as a standalone skill, since the codebase brief
in a Project is simply an attached knowledge file. Regenerate that file
using the plugin or by hand.

## How the skills are meant to be used together

**New to a codebase:** invoke `codebase-brief` first to produce
`docs/codebase_brief.md`. That file becomes the grounding layer for all
spec work. Commit it to the repo.

**New feature idea arrives:** invoke `spec-orchestrator`. It will read
the codebase brief automatically, walk you through the probe loop, and
produce a structured spec. The spec goes into the ticket or doc system
your team uses.

**After significant code changes:** re-invoke `codebase-brief` in
refresh mode. It preserves the human-curated `Accumulated Learnings`
section while updating everything else.

## Context files the skills look for

These are all optional. The more of them exist, the sharper the skills
can probe:

- `docs/codebase_brief.md` — the main grounding document
- `docs/knowledge/` or similar — business context, roadmap, feature notes
- `CLAUDE.md` or `AGENTS.md` at repo root — project-level instructions
- Any files the user explicitly attaches to the session

If none of these exist, the skills will say so and probe with shallower
context rather than hallucinate.

## Autonomous / webhook use

The `spec-orchestrator` skill is designed to work interactively, but
includes a section in its instructions for autonomous single-turn use —
for example, when triggered by a Linear webhook on ticket creation with
no human to iterate with. In that mode it emits either a full spec (if
the ticket has enough signal) or a ranked list of follow-up questions
(if it doesn't), and stops.

Wiring a webhook to run the skill headlessly is not included in this
plugin. It requires a small wrapper (e.g. Claude Agent SDK script) that
loads the skill content and provides the ticket body as input. A
reference implementation is planned for a future release.

## License and reuse

This plugin is built as part of Anders Lykke's / ABJ IT's Verification
Engineering offering. It is currently distributed privately to pilot
customers. Contact `anders@lykke.it` for commercial use.

## Changelog

### 0.1.3 — splitting check and ship-small bias

- Added a "Before probing — is this actually one feature?" section
  that runs between orienting and probing. Four user-framed tests
  (standalone value, single outcome, half budget, block test) gate the
  probe loop so big ideas get decomposed before the skill spends time
  probing a spec that can't ship.
- Explicit default bias toward small, shippable slices, with
  guardrails: splitting reasoning must be user/stakeholder-native, not
  architectural. Backend-vs-frontend phasing is the dev team's call,
  not the skill's.
- New failure mode: "Forcing a too-big idea into a single spec."
- Mirrored into the Claude Project `INSTRUCTIONS.md` variant.
- Walkthrough notes updated to point out that Turn 1's UI-vs-logic
  split is this behavior in action.

### 0.1.2 — no-code constraint + visual-mockup handoff

- Hardened the "no code" boundary: added an explicit "You produce
  specifications, not code" section, a new failure mode for drifting
  into implementation, and an interaction-style bullet telling the
  skill to redirect when asked for SQL, migrations, or component code.
- Added a "Visual mockups — when to offer the handoff" section. Fires
  opportunistically during the probe loop (not as a post-emit step)
  when a visual decision is hard to sanity-check in prose. The skill
  does not produce mockups itself — it emits a paste-ready prompt for a
  fresh Claude-in-Chrome session pointed at the live site.
- Mockups are framed explicitly as a spec artifact, not code. Same
  "no implementation" rule applies to the mockup session.
- Mirrored all changes into the Claude Project `INSTRUCTIONS.md`
  variant.
- Planned v0.2: a dedicated `mockup-generator` companion skill that
  automates what the handoff prompt currently asks the user to do
  manually.

### 0.1.1 — non-technical stakeholder alignment

- Reframed Spec Orchestrator to assume a non-technical stakeholder
  (director, operations manager, product owner) as the primary
  interlocutor, translating engineering dimensions into plain-language
  questions during the probe loop.
- Final spec template now includes a "Plain-language summary" section,
  a dedicated "User flow(s)" section with an "Alignment with existing
  flows" subsection, and an "Assumptions made during spec" section so
  developers have a clear sanity-check list for joint review meetings.
- Filtering-menu worked example updated to demonstrate the new sections
  end-to-end.
- Mirrored the same changes into the Claude Project `INSTRUCTIONS.md`
  variant.
- Added a new failure mode: speaking in engineering vocabulary to
  non-technical users.

### 0.1.0 — initial release

- Initial `spec-orchestrator` skill with full probe loop
- Initial `codebase-brief` skill with bootstrap and refresh modes
- Worked example: filtering-menu walkthrough
- Claude Project variant for team-wide distribution without Cowork
