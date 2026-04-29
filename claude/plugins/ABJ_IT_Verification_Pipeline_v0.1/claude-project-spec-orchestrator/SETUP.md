# Setup — Spec Orchestrator as a Claude Project

This folder contains everything needed to set up a Spec Orchestrator as
a shared Claude Project in the Claude desktop app. A Claude Project is
the right container when a team wants to use the same agent behavior
across members without installing anything locally.

## What is in this folder

- `INSTRUCTIONS.md` — paste this into the Project's **Custom instructions**
  field. These are the instructions that make Claude behave as the
  Spec Orchestrator.
- `knowledge/` — scaffold files to attach to the Project as knowledge.
  Fill each one in for your specific codebase, then upload.
- `SETUP.md` — this file.

## Setup steps

**1. Create a new Project in the Claude desktop app.**

Open the Claude desktop app, go to the Projects section, click
**New project**. Give it a name — something like "Spec Orchestrator"
or "Feature Spec Workspace" works well. Add a short description so team
members know what it's for.

**2. Paste the custom instructions.**

Open `INSTRUCTIONS.md` in this folder. Copy everything from the first
instruction line down to the end of the file. Paste it into the
**Custom instructions** field of the Project.

You can skip the header notes at the top if you prefer — only the actual
instructions need to be in the field, but including the full file is
also fine.

**3. Fill in the knowledge files.**

The scaffold files in `knowledge/` are templates. Fill each one in for
your specific codebase and business context:

- `codebase_brief.md` — the most important one. A structured summary of
  your codebase: what it does, module map, risk areas, conventions,
  recent significant changes. See the template for the exact structure.
  If you have not produced one yet, use the `codebase-brief` skill in
  the `verification-pipeline` plugin to generate a first draft from
  your repo.
- `business_context.md` — what the product does, who the users are,
  what business priorities drive the roadmap.
- `roadmap.md` — near-term direction, in-flight initiatives, recently
  shipped work. This is what lets the Orchestrator catch cross-feature
  collisions.

Keep these short and specific. Claude is better served by two pages of
real signal than ten pages of corporate prose. If a section doesn't
apply, delete it rather than filling it with hedges.

**4. Upload the knowledge files to the Project.**

In the Project, use the **Add content** / **Upload files** option to
attach the three knowledge files. They will be visible to any team
member who opens the Project.

**5. Share the Project with the team.**

Add team members who should have access. Anyone with access to the
Project will get the same Spec Orchestrator behavior when they open a
new conversation inside it.

## How team members use it

Any team member with access opens the Project in the Claude desktop
app and starts a new conversation. They paste or type a loose feature
idea, and Claude — grounded in the project's custom instructions and
the attached knowledge files — will walk them through the probe loop
and produce a structured spec.

No local installation, no CLI, no setup per person.

## Keeping the Project up to date

**Codebase brief.** This is the most perishable piece. Refresh it when:

- Major modules are added or removed.
- A significant refactor lands.
- Risk levels shift (e.g., a module that was stable now has known issues).
- The "Recent Significant Changes" section becomes more than a few months stale.

The `codebase-brief` skill in the verification-pipeline plugin can
regenerate this for you; its "refresh mode" preserves the human-curated
`Accumulated Learnings` section while updating the rest.

**Business context and roadmap.** Refresh quarterly, or when priorities
materially shift.

**Custom instructions.** The instructions themselves rarely change once
the skill is stable. If you tune them based on team feedback, update
both this file and the source SKILL.md in the plugin so they stay in
sync.

## When to move from Projects to the plugin

The Project format is the simplest way to get the team using the
Orchestrator. Move to the plugin format when any of these apply:

- You want to run the Orchestrator from Claude Code (in-repo CLI) in
  addition to Claude desktop.
- You want multiple skills bundled together (e.g. `spec-orchestrator` +
  `codebase-brief` + future Agents 1/3/4).
- You want version-controlled, installable distribution of the skill
  set to multiple teams.
- You want to wire up automated flows (e.g., webhook triggers a headless
  Claude with the skill loaded).

The plugin and Project formats coexist. Teams can stay on Projects
indefinitely; the plugin is a strict upgrade path, not a migration
requirement.

## Troubleshooting

**The agent isn't asking probing questions — it just restates the idea.**

Check that the custom instructions field is fully populated. If it is,
check that the codebase brief is actually attached and readable —
without it, the Orchestrator has nothing to ground its probes in and
falls back to generic questions.

**The agent asks too many questions at once.**

The instructions explicitly ask for one cluster of 3–5 questions per
turn. If this is failing, a team member can ask Claude mid-conversation
to "slow down and ask one cluster at a time" and the behavior will
correct.

**The spec output skipped the out-of-scope section.**

The out-of-scope section is required. If it's missing, the spec is
incomplete — ask Claude to add it before using the spec downstream.

**The knowledge files mention things that have changed.**

Refresh the knowledge files. Out-of-date context produces confidently
wrong probing, which is worse than no probing at all.
