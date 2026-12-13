# Run a Council Pass Before a Build and a Gauntlet Pass After It

## Know what this pack is

- Treat the Council and the Gauntlet as one loop with two ends. The Council advises before a build starts, and the Gauntlet attacks the finished build before anyone calls it done.

- Treat every Council member as a simulated playbook built from that person's public record. Never present a member's advice as the real person's view or endorsement.

- Keep the operator's reserved decisions outside both systems. The Council advises only, and the Gauntlet returns work for rework. Neither one overrules the operator, the law, or a spending fence the operator has set.

- Read the full charters in `references/COUNCIL.md` and `references/GAUNTLET.md` before the first pass you run, and use the entry shapes in `references/LOG-TEMPLATES.md` for every log entry.

## Set the pack up once

- Fill in the operator settings before the first pass: where the two log files live, which decisions are reserved for the operator, and what counts as a build in this operation.

- Keep one Council log and one Gauntlet log for the whole operation. Append every pass to them at the time it runs, because a pass with no log entry never happened.

- Exempt urgent repairs and live incident fixes from the pre-build pass. Run those first and give them a retrospective Council pass after the situation is stable.

- Treat routine one line maintenance as exempt. Treat anything that ships to a user, a customer, another agent, or the public as a build that needs both passes.

## Run the Council pass before the build

- Seat a panel sized to the build. Seat three to five members whose domains the build touches for a small build, and seat the full core roster plus the relevant specialists for a company level build.

- Give each seated member one short answer in their own playbook: what they would do, and the one thing they would refuse to do.

- Report each member's known blind spot beside their advice whenever the blind spot bears on the question.

- Name the consensus and the real disagreements separately. Weight agreement between unlike members heavily and agreement between similar members lightly, and never average a disagreement away.

- Answer the flywheel check in every pass: what the build feeds, what feeds it, what it strengthens, and what would sit idle if it landed unwired. Send a build with no flywheel answer back for design work.

- End every synthesis with four things: the decision the combined view supports, the concrete actions, the metric that proves it worked, and the kill or review criterion. Call anything missing one of those four commentary, not a Council answer.

- Record the advice you decline as well as the advice you adopt, with the reason for each decline.

## Run the Gauntlet pass after the build

- Assign the review to someone who did not build the thing. Give the reviewer the finished artifact and the claims made for it, and nothing about how it was built.

- Scale the stages to the tier. Run functional break testing, code and supply chain checks, and the relevant surface checks on a small internal build. Run every stage on anything that ships, and add an outside reviewer pass on anything that handles money, credentials, private data, or public claims at scale.

- Try to break the build the way a stranger would: golden cases, edge cases, empty and malformed and hostile inputs, and failure and recovery behaviour.

- Check every public claim against the artifact it describes. Treat a claim the artifact cannot support as a blocker, fix it in the same pass, and never let the words hack-proof appear in your own reporting.

- Verify the flywheel wiring in the artifact itself: the links, integrations, registry entries, and distribution paths the Council pass promised are live, and nothing the build was meant to strengthen sits idle. Grade an orphaned build as a major finding however clean its code is.

- Grade findings on the one ladder: a blocker means not done, a major means fix it or ship only with the defect, its risk, and a fix date recorded in the log, and a minor goes to the backlog and never blocks.

- Close with exactly one verdict: PASS, PASS WITH FIXES LOGGED, or RETURN FOR REWORK. Treat a return as a loop: fix, re-run the failed stages, and proceed.

## Present the result

- Report a Council pass as the panel, the advice, what changed because of it, what was declined and why, the metric, and the kill or review criterion.

- Report a Gauntlet pass as the tier, the reviewer, the stages run, the findings by severity, the fixes, any re-run results, and the verdict.

- Surface a collision between the Gauntlet and a deadline to the operator with the risk stated plainly. The decision in that collision belongs to the operator.

## Adapting this pack to your own setup

- The pack is platform-neutral. It assumes only that the agent can keep two append-only log files and read them back.

- If your platform has its own skill or instruction format, keep the two charters and the log templates as they are and adapt only this file's shape to your platform's conventions. The method is the two passes and the logs, not the file format.
