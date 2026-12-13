# Log Templates (pack reference)

Copy these shapes into the operation's own log files. One entry per pass, appended at the time the pass runs.

## Council log entry

```
## YYYY-MM-DD — <build or idea>
- **Panel:** <members seated, with the domain each covers>
- **Advice:** <each seated member's material advice in brief, in their playbook, with the one thing they would refuse>
- **Blind spots noted:** <any seated member's blind spot that bears on this question>
- **Flywheel check:** <what it feeds, what feeds it, what it strengthens, what would sit idle unwired>
- **Adopted:** <what changed because of the pass>
- **Declined:** <advice not adopted, and why>
- **Metric / kill criterion:** <the metric that proves it worked, and the kill or review criterion>
```

An entry that ends without a decision, actions, a metric, and a kill or review criterion is commentary, not a Council pass.

## Gauntlet log entry

```
## YYYY-MM-DD — <build>
- **Tier:** <1, 2, or 3, with the reason>
- **Reviewer:** <who reviewed, confirming they did not build it>
- **Stages run:** <stages run, scaled to the tier>
- **Findings:** <blockers, majors, and minors, each with its evidence>
- **Fixes:** <what was fixed in the pass, and the re-run result for each fixed stage>
- **Flywheel verification:** <the promised wiring checked in the artifact, and what was found>
- **Verdict:** <PASS, PASS WITH FIXES LOGGED, or RETURN FOR REWORK>
```

A build with no Gauntlet log entry is not done.
