# Handoff: SGR-4

## What changed
- `.story-gate/gate.py`: two small functions, `record_rows` (reads both places) and `add_record` (writes to the story's own file, always on a new line, never through a link; it reads only the file's last byte). `jsonl` splits at line ends only. `learn`, `label` and `score` write through `add_record`. The five readers of the learnings go through `record_rows`. The two file names join `STORY_RECORDS`. A new learning's id gets a random ending, `L-SAT-1-123456789-1a2b3c4d`; old ids stay. `sdir` refuses a name that opens another story's folder, as `sat-1` does for `SAT-1` on a disk that ignores capitals.
- `.story-gate/sg_dashboard.py`: the dashboard reads the two files of each story folder beside the shared ones, also when the folder's name is no story id. It leaves out names that story-gate itself refuses. Rows alone make no story and move no date. It splits rows at line ends only and tells rows apart by their whole id. A record file over 1 MB counts in the note "Not shown".
- `.story-gate/PROTOCOL.md`: two sentences name both places. The rule "never delete a row" now covers the calibration rows too.
- Version 0.11.1 in 14 files, and a section "New in v0.11.1" in `README.md`.
- `release.json` and `release.json.sig` are gone, as `RELEASING.md` asks after a change to a runtime file. The maintainer signs again.
- `tests/test_gate.py`: eleven new tests.
- `docs/decisions/2026-10-22-story-folder-files.md`: the two names join the list of records.

## Interfaces and contracts
- New files: `.story-gate/stories/<ID>/learnings.jsonl` and `.story-gate/stories/<ID>/calibration.jsonl`. The rows are written exactly as before.
- `record_rows(shared)` gives the shared rows first, then the rows of each story, by story id. It is called with `LEARNINGS` or `CALIB`.
- v0.11.1 reads the shared files for good and never writes to them. This pull request itself adds rows for SGR-4 to the shared `learnings.jsonl`, because the released v0.11.0 recorded this story.

## How to verify
Run `python3 -m unittest tests.test_gate.TestRecordPerStory tests.test_gate.TestDashboard tests.test_gate.TestStoryFolderFiles`.

## Known limits
- An older copy writes to the shared files and doesn't see the new ones. Set `min_runtime_version` to `0.11.1` in each repository when you upgrade it.
- Nothing yet stops a pull request that deletes rows. PROTOCOL.md forbids it, as before.
- Other files that several stories change can still collide.
- The dashboard reads more files, so it is slower with many branches: 22 seconds instead of 15 with 160 stories and 60 branches.
- A link is refused before the write. A program that swaps a folder for a link in the same instant is not caught: it already controls the computer. The other files in a story folder (`done.json`, `decisions.jsonl`, `checkpoints.jsonl`) are still written through a link, as in v0.11.0.
- The dashboard still leaves out a record file over 1 MB, and says so now. It reads the last 20,000 rows of a file.
- A hard link to a record file is not caught. Someone has to make it on this computer first.
- `publish` still splits the local event file at line separators, as in v0.11.0. An event whose text holds one is sent in two parts. The records are not touched by it.

## Downstream consumers
`viaknox/vkgate-suite` first: a pull request of its own brings the signed v0.11.1, the pins in three workflow files and `min_runtime_version`. Open stories run `score` again after that, because the version is part of a verdict.

## Release and rollback
Ships as the signed release v0.11.1, cut from v0.11.0. It doesn't hold #99, which is on main and not released. Main needs this change too, before the next release is cut from it: a small pull request of its own, with conflicts in `gate.py`, `PROTOCOL.md` and `learnings.jsonl`. To go back, release v0.11.2 that writes to the shared files again and still reads both places: `add_record` then uses `path = shared`. Don't go back to v0.11.0: the signed-copy check refuses an older release, and that copy doesn't see the new rows.

## Drift decisions
None.
