# Context for SGR-4

## PRD
None: this story comes from the design of the ViaDevOps gate, not from a PRD. Source: `record-files-fix.md` of 25 December 2026, agreed by MAIN.

## TRD
- `.story-gate/gate.py` before this change, `cmd_learn`: `with LEARNINGS.open("a", encoding="utf-8") as f:` and `calib_log`, `cmd_label`: `with CALIB.open("a", encoding="utf-8") as f:`. All stories append to `.story-gate/learnings.jsonl` and `.story-gate/calibration.jsonl`.
- `.story-gate/PROTOCOL.md`, "Rules": "Don't delete `decisions.jsonl` or `learnings.jsonl` lines (append-only)."
- `docs/decisions/2026-10-22-story-folder-files.md`: only the gate's own records in a story folder are left out of the diff and the work fingerprint, by exact name (`STORY_RECORDS`).
- `RELEASING.md`: a change to a runtime file deletes `release.json` and `release.json.sig`; the maintainer signs the release pull request.
- GitHub ignores `merge=union` in `.gitattributes` when it merges a pull request, so git's own "keep both" setting is no way out.

## Upstream handoffs
None: no upstream dependencies

## Prior learnings
None. Searched: merge, record, jsonl, release (run `gate.py learnings merge record`)
