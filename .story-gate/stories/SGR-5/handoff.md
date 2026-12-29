# Handoff: SGR-5

## What changed
READY has a new structural check, `outcome_stated`. The story template has an `## Acceptance criteria` section. The criteria reader skips the outcome and `Proven by:` lines.

## Interfaces and contracts
The first non-empty line under `## Acceptance criteria` is `Outcome: <text>`. The check is not shown when `story.md` is on the base branch.

## How to verify
Run `python3 -m unittest tests.test_gate.TestOutcomeLine`.

## Known limits
The check does not judge whether the outcome is real. Reviewers do.

## Downstream consumers
Story authors. An unmerged story needs the line before its next READY or CI run.

## Release and rollback
Ships in the next release. Roll back by reverting the commit.

## Drift decisions
None
