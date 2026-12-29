---
id: SGR-5
title: READY asks for a plain outcome line above the acceptance criteria
feature: none
source: other (maintainer request)
depends_on: []
---
## Plain summary
A story now says its outcome in one or two plain sentences. READY checks that line. Reviewers can see what the criteria are meant to prove. Stories that are already on the base branch do not change.

## Story (word for word from the source)
The READY check (deterministic) requires a plain outcome line as the first non-empty line under the '## Acceptance criteria' heading in story.md: 'Outcome: <one or two plain sentences>' (non-empty, not TODO), then optionally 'Proven by:' and the criteria. The line is not counted or parsed as a criterion. A story whose story.md already exists on the base branch is exempt. Modes behave as for other structural checks. Given/when/then and fail-first proof are not in this piece.

## Acceptance criteria
Outcome: every new story says what will be true for someone before work starts, so a reviewer can judge the examples against it.

Proven by:
- AC-1: READY fails a new story whose outcome line is missing, empty, TODO, hidden or not first, and passes a stated one.
- AC-2: A story whose story.md is on the base branch is not asked for the line.
- AC-3: The outcome and 'Proven by:' lines are not read as criteria.
- AC-4: The story template and the READY docs show the line, and the review question is in the reviewer guidance.

## Dependencies
None

## Risks
None

## Blockers
None
