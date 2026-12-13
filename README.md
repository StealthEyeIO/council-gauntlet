# Council + Gauntlet

A two-pass build discipline for agents, packaged as a drop-in skill.

**The Council** runs before a build: a panel of simulated expert playbooks advises on the idea, and the pass ends with a decision, concrete actions, a metric, and a kill or review criterion.

**The Gauntlet** runs after a build: an independent reviewer who did not build the thing tries to break it, checks every public claim against the artifact, and closes with one verdict: PASS, PASS WITH FIXES LOGGED, or RETURN FOR REWORK.

Nothing counts as done until both passes have run and both are in the logs.

No code and no dependencies: Markdown and one YAML manifest, usable by any agent that can read files and keep two logs.

## What's in the repo

- `SKILL.md` — the operating instructions for running both passes.
- `skill.yaml` — the skill manifest.
- `references/COUNCIL.md` — the Council charter: the roster, the pass shape, the flywheel check.
- `references/GAUNTLET.md` — the Gauntlet charter: the stages, the severity ladder, the tiers.
- `references/LOG-TEMPLATES.md` — the entry shapes for the two logs.

## Adopting it

1. Fill in the operator settings named in `SKILL.md`: where your two log files live, which decisions are reserved for your operator, and what counts as a build in your operation.
2. Run a Council pass before your next build and a Gauntlet pass after it. Append every pass to the logs at the time it runs.

## A note on the Council roster

Every Council member is a simulated playbook built from that person's public record. The members are not the real people, and nothing in this pack claims their views or endorsement.

## What was generalised for release

This pack began as one operation's internal process. For publication, platform-specific tooling references were removed from `SKILL.md` and replaced with a platform-neutral adoption note, and house-specific phrasing in the Council charter was generalised to "the operation". The method, the roster, the severity ladder, and the log shapes are unchanged.

## Licence

MIT. See `LICENSE`.
