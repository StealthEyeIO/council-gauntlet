# The Gauntlet Charter (pack reference)

The end-stage partner to the Council: the Council advises before a build, the Gauntlet attacks it after. **Nothing is "done" until it has run the Gauntlet.** The pass is automatic; the operator never has to ask for it.

## What runs, every time (scaled to the build)

1. **Functional break-test.** Golden cases and end-to-end runs of the real user and agent flows; edge cases; empty, malformed, and hostile inputs; failure and recovery behaviour. The reviewer tries to break it the way a stranger would, not the way the builder hoped.
2. **Independent adversarial review.** The reviewer is never the builder. For major builds, an adversarial pass with an outside model or a genuinely separate reviewer account is the top tier of this stage: the reviewer receives the finished artifact and the claims made for it, cold, with no build context.
3. **Code and supply chain.** Lint and type checks; dependency audit for known vulnerabilities; secrets scan (no credentials, keys, or tokens in code, logs, or output); licence check on every new dependency and asset against the operation's commercial-use policy.
4. **Online safety.** For anything reachable online: vulnerability scan of the live surface, security headers, authentication and session handling, rate limits, input validation, exposed endpoints and debug surfaces, data exposure check (nothing private crosses), backup and rollback path confirmed. The standard is "safe and hardened," never the claim "hack-proof" — that claim is banned in the reviewer's own reporting.
5. **Agent-surface checks** (for agent software): agent card and OpenAPI validity, MCP schema correctness, receipt verification, machine-readable docs accurate against the live artifact, pricing and claims machine-readable and true.
6. **Surface and content checks.** Renders on phone and desktop; accessibility basics; the operation's page and copy rules; every public claim checked against the artifact it describes.
7. **Performance and cost.** Loads acceptably on the real route; running cost and free-tier headroom recorded, so a "free" build that quietly burns paid API calls is caught here, not on a bill.

## Severity ladder

- **Blocker** — security hole, data loss or exposure, broken core function, licence violation, false public claim, secret in the open. Verdict: NOT DONE. Fix and re-run the failed stages.
- **Major** — real defect, core flows still work. Fix before done, or ship only with the defect, its risk, and a fix date recorded in the log where the operator can see it.
- **Minor** — logged to the backlog with the entry. Never blocks.

Verdicts are only ever **PASS**, **PASS WITH FIXES LOGGED**, or **RETURN FOR REWORK**. The Gauntlet cannot kill a project, permanently block a lane, or overrule the operator. A return is a loop, not a wall: fix, re-run, proceed. If the Gauntlet and a deadline collide, the collision is reported to the operator with the risk stated plainly; the decision is theirs.

## Proportionality

- **Tier 1 (small build, internal):** stages 1, 3, and the relevant parts of 6.
- **Tier 2 (ships to users, customers, agents, or the public):** all stages.
- **Tier 3 (handles money, credentials, private data, or public claims at scale):** all stages plus the outside reviewer pass and a re-run after any fix to a blocker.

## The log

Every run is recorded in the Gauntlet log: date, build, tier, reviewer, stages run, findings by severity, verdict, fixes, and re-run results. A build with no log entry is not done, whatever anyone says.

## The Millions Clause

Every public build is evaluated by millions of agents, not just visited by them. They read source, test endpoints, check proof, and compare claims against artifacts harder than any human reviewer. So every Tier 2 and Tier 3 run includes a **cold-evaluator pass**: a fresh reviewer with no build context reads only what a stranger's agent would read — the public pages, agent card, OpenAPI, docs, receipts, and live endpoints — and grades one question: does this look like a serious, capable operation that is not messing around? Sloppy docs, dead links, unproven claims, inconsistent numbers, placeholder text, and surfaces that disagree with each other are findings here, graded by severity like any other defect. The standard is exemplary: work worth copying, not merely work that passes.

## The Flywheel Verification

The Council checks the flywheel on paper; the Gauntlet verifies it in the artifact. Before a Tier 2 or Tier 3 build can pass, the reviewer confirms the wiring actually landed: the feeds the build promised (links, integrations, registry entries, receipts, distribution paths) are live and working, its inputs are connected, and nothing it was built to strengthen was left idle. An orphaned build — working, but wired into nothing — is a major finding, however clean the code is.
