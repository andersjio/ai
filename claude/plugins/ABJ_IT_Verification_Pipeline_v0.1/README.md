# ABJ IT — Verification Pipeline v0.1

Built 2026-04-21. This folder contains the first concrete artifact of the
Verification Engineering positioning: a working Spec Orchestrator agent,
plus the codebase-brief companion it depends on, packaged two ways so
you can use it on Brainstore now and ship it to EJD after you have some
real-use iteration under your belt.

## What's in here

| Path | What it is | Who uses it |
|---|---|---|
| `verification-pipeline.plugin` | Installable Cowork/Claude Code plugin | You, on Brainstore. EJD later if they adopt Cowork. |
| `verification-pipeline/` | Unpacked plugin source (same content as the .plugin file, zipped). Edit here when you iterate. | You, for iteration. |
| `claude-project-spec-orchestrator/` | Claude Project variant: custom instructions + knowledge file scaffolds + setup guide | EJD's team, via Claude desktop app. |
| `README.md` | This file | You, for orientation. |

## Your build-consume-deliver flow

**1. Build.** Done. You're holding v0.1.

**2. Consume (on Brainstore).**

- Install `verification-pipeline.plugin` in your Cowork or Claude Code setup.
- Run the `codebase-brief` skill against the Brainstore repo to produce
  `docs/codebase_brief.md`. Commit it.
- Next time a feature idea comes up, invoke `spec-orchestrator` and run
  the probe loop. The filtering-menu worked example in
  `verification-pipeline/skills/spec-orchestrator/examples/` shows what
  a good session looks like.
- Iterate on the SKILL.md content based on what breaks, feels off, or
  gets skipped. This is cheap because you're both the tester and the
  author.

**3. Deliver (to EJD).**

- Once the skill has been through 2–3 real-use iterations on Brainstore
  and the rough edges are the right kind of rough, hand EJD the
  `claude-project-spec-orchestrator/` bundle.
- They follow `SETUP.md` to stand up the Project in their Claude
  desktop app, fill in the knowledge scaffolds, share with the team.
- The codebase-brief generation for EJD's repo happens from your side
  (as part of the pilot scope), using the plugin skill.
- If EJD eventually picks up Cowork, you hand them the plugin file too
  and they upgrade.

## Why the dual packaging

The plugin and the Project variant carry the same agent brain. The
difference is purely in how it reaches users:

- Plugin lives in Cowork/Claude Code — installable, versionable,
  distributable as a file. Good for developer-proximate use and for
  future automation (webhook triggers, CI integration).
- Project lives in Claude desktop — custom instructions + attached
  files. Good for team-wide access without requiring anyone to install
  anything. EJD just started using Claude org-wide, so this is the
  path of least friction for them.

When EJD eventually adopts Cowork (or a team member prefers it), they
swap without losing anything — same instructions, same knowledge
structure.

## Renaming before you deliver

The working name `verification-pipeline` is functional but generic.
Before you publish or ship to EJD for real, consider a name change.
Candidates from our conversation:

- `verification-pipeline` (current — descriptive, matches your tier name)
- `abj-verification` (branded, ties to your firm)
- `inspection-line` (matches the manufacturing analogy from your
  strategy doc — bolder category-staking move)

If you rename, the changes are:

1. `plugin.json` → update `name` field (kebab-case)
2. The enclosing folder name
3. The `.plugin` file name (match `plugin.json` `name`)
4. README references

Rest of the content stays.

## What this does NOT yet do

Deliberately scoped for v0.1:

- **No Agent 1 (ticket reviewer), Agent 3 (coder), or Agent 4
  (feedback/memory).** Those are future skills in this same plugin.
  The structure is ready — just add more skill directories.
- **No Linear webhook wiring.** The skill has an autonomous-mode section
  so it can be invoked headlessly, but the wrapper (Claude Agent SDK
  script, Flask route) is a separate artifact. Build it when you
  actually need to run on Brainstore automation.
- **No feedback loop from production bugs back into the brief.** Agent
  4's write-back behavior per the design doc is not implemented yet.
- **No vector RAG / embedding store.** Deliberate. The codebase brief
  is designed to give ~60% of RAG's value at ~10% of the operational
  complexity. Upgrade to RAG only if the brief demonstrably fails.

## Next steps — suggested sequence

1. **Install and smoke-test.** Install `verification-pipeline.plugin`
   locally, open the Brainstore repo, run the codebase-brief skill,
   read what comes out. Edit SKILL.md if the prompt goes off the rails.
2. **Run one real feature through it.** Pick a concrete Brainstore
   feature idea — ideally one you have actually been thinking about —
   and run it through spec-orchestrator. Capture what the skill got
   right and what it missed.
3. **Iterate the skill.** The highest-leverage edits will be to the
   "Probe" sections in SKILL.md and to the interaction-style rules.
   Adjust based on how it actually behaves on Brainstore.
4. **Produce the before/after.** Once you have a spec output you're
   proud of, capture it next to a hand-written spec from the same
   feature. That's your demo artifact for EJD and for LinkedIn.
5. **Ship the Project bundle to EJD.** Fill in EJD's knowledge files
   (using Mæglerstatistik as the first feature area per the scope doc),
   stand up the Project in their Claude workspace, workshop it with
   their lead.
6. **Rename before public publication.** If you're going to post about
   this publicly or open source it, pick the non-generic name first.

## File paths for quick access

- Plugin file: `verification-pipeline.plugin`
- Core skill: `verification-pipeline/skills/spec-orchestrator/SKILL.md`
- Companion skill: `verification-pipeline/skills/codebase-brief/SKILL.md`
- Worked example: `verification-pipeline/skills/spec-orchestrator/examples/filtering-menu-walkthrough.md`
- Project instructions (for EJD): `claude-project-spec-orchestrator/INSTRUCTIONS.md`
- Project setup guide (for EJD): `claude-project-spec-orchestrator/SETUP.md`

---

*Handoff notes: this was built in one session with an earlier Claude
agent. The skill content is the IP — iterate on it deliberately.
Keep SKILL.md and INSTRUCTIONS.md in sync when you change either.*
