---
id: SGR-4
title: Each story keeps its own learnings and calibration rows (v0.11.1)
feature: none
source: other (design thread of the ViaDevOps gate, 25 Dec 2026; agreed by the merge coordinator MAIN the same day at 2:50 PM ET)
depends_on: []
---
## Plain summary
Every story adds rows to the end of the same two record files today. So two pull requests that merge one after the other collide there. The second one must take in main, loses its approval and runs its tests again. This change gives each story its own two files in its own folder. The old files stay as they are, and story-gate still reads them. A replay of 48 stories in six rounds shows 42 collisions before and none after.

## Why it matters
vkgate-suite is about to merge around 48 stories. With the shared files, each one waits for the merge before it, and the owner has to approve them one at a time over several days. With this change they can merge in six lists. The people who gain are every team that runs several stories side by side, and the owner who approves them. No check gets weaker and no pass line moves.

## Story (word for word from the source)
MAIN, 25 Dec 2026, 2:50 PM ET, on the design thread's page `record-files-fix.md`: "1 Yes: nothing is moved or weakened, old files still read. 2 Yes: draft PR from a branch cut at v0.11.0 (55d3ab5); get an independent Sonnet CLEAR, send me the sha, push on my word."

The page itself: "1. New lines go to a file with the same name in the story's own folder. 2. Everything that reads the records reads both: the old shared files first, then each story's own. 3. The two old shared files stay as they are, for good. Nobody writes to them any more. 4. Two sentences in PROTOCOL.md say so. The rule 'never delete a line' now names both places. The dashboard reads both places too."

- AC-1: After `learn`, `label` and `score` for story SAT-1, `stories/SAT-1/learnings.jsonl` holds one new row and `stories/SAT-1/calibration.jsonl` holds two. The two shared files have the same bytes as before.
- AC-2: A learnings row of SAT-1 is found in the shared file and in the story's own file alike. With it, the DONE check for learnings passes, the DONE fingerprint and the writing report change, the judge's input holds the row, and `learnings <word>` prints it. With only a row of SAT-2, the DONE check fails and the fingerprint stays the same.
- AC-3: Three stories branch from the same main, and each runs `learn` and `label`. All three `git merge` commands then end with exit code 0, and `record_rows` returns the old row and the three new rows, the old one first.
- AC-4: Each wrong label and each error counts once in the dashboard's `false_alarms` and `defects`, whether its row stands in the shared files, in a story folder or in both. The stories that the dashboard lists, and what it shows for each, stay the same.
- AC-5: `is_record` is true for `stories/SAT-1/learnings.jsonl` and `stories/SAT-1/calibration.jsonl`, and false for the same names in `stories/SAT-1/sub/`.

- Size estimate: 5 acceptance criteria and about 230 changed lines, the version number in 14 files included. The signature files and this folder are not counted.

## Decisions for this story
- "Nobody writes to them any more" holds for story-gate from v0.11.1 on. This story was recorded with the released v0.11.0, so its own rows stand in the shared `learnings.jsonl`.
- A folder that holds only the two record files is no story for the dashboard. A new row doesn't change the date of a story there. Both were so with the shared files.
- Row format: unchanged, byte for byte. Only the place changes.
- Order of reading: the shared file first, then the stories by id. The search still puts the rows with the most matches first.
- The fingerprint of a story with rows only in the shared file stays the same, so old verdicts don't go out of date because of this change alone. The version number is part of a verdict, as in every release.
- An older copy of story-gate writes to the shared files and doesn't see the new ones. The setting `min_runtime_version` already makes an installed copy say so. The release notes ask for it. This story adds no new check.
- Going back means v0.11.2, which would write to the shared files again and still read both places. Going back to v0.11.0 is refused by the signed-copy check, and that stays so.
- The version number, the release notes, the two sentences in PROTOCOL.md and the speed limit are no criteria of their own. Two tests that are there already compare the version in every file. The speed is under "Limits and qualities".
- Out of scope: moving old rows, a guard that no row is ever deleted, other files that several stories change, and the upgrade of any other repository.
- The release is cut from v0.11.0, not from main. Main holds #99, which changes how the judge works and is not released yet. The story number is SGR-4, because main already has SGR-3.
- There is no PRD for this story. No open question is left.

## Limits and qualities
- Speed: reading the learnings of 1,000 stories with four rows each takes under one second. Measured: see validation.md.
- Security: no new network call, permission, secret or dependency. A story id is checked by the same pattern as before it becomes part of a path.
- Systems: Linux, macOS and Windows with Python 3.9 and 3.12, as in the checks of this repository.
- Failure: an unreadable row is skipped and the others are still read, as before. A row that can't be written stops the command with an error.

## Dependencies
None

## Risks
### R1: Someone reads the records with an old copy and finds too few
likelihood: medium
impact: medium
mitigation: Upgrade computers and workflow pins together and set `min_runtime_version` to 0.11.1. The checks on a pull request fail loudly with an old copy: "no learnings entry for this story".
### R2: A row gets lost when a story folder is deleted
likelihood: low
impact: medium
mitigation: PROTOCOL.md forbids deleting rows in both places. A guard is proposed as a story of its own.

## Blockers
None
