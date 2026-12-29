# Is SGR-5 done?

## Result
The code and its tests work. No AI judge key was available, so READY and DONE have no PASS verdict. A person still needs to review.

## Acceptance criteria
- AC-1: met. A new story fails READY without a stated outcome.
- AC-2: met. A story on the base branch is not asked for the line.
- AC-3: met. The criteria reader skips the two opening lines.
- AC-4: met. The template, the docs and the review question are updated.

## Scenarios run
- outcome line required
- base branch story exempt
- outcome is not a criterion

## Bugs found and fixed
The dependency tests wrote their own story without the line. They now include it. The `next` command listed an extra step name. It now uses `story.md`.

## Lessons learnt
A new required check must update every test helper that writes a story.

## Known limits
Given/when/then and fail-first proof are not part of this change. The check reads the line, not its meaning.
The story file and READY run came after the code, not before it.
Seven hook tests fail in the build container, on this branch and on an untouched main.

## Demo
Run `story-gate start <ID>`, then `story-gate score <ID> ready`. The result lists `outcome_stated` as failed until you write the outcome.
