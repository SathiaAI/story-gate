# Traceability: SGR-5

| AC | Criterion | Planned cases | Automated tests (test_refs) | In current test files | Result |
|---|---|---|---|---|---|
| AC-1 | READY requires the outcome line in a new story. | 4 | test_new_story_needs_an_outcome_first | 1/1 | GREEN |
| AC-2 | A story.md on the base branch is exempt. | 4 | test_story_already_on_the_base_branch_is_exempt, test_new_story_needs_an_outcome_first | 2/2 | GREEN |
| AC-3 | The outcome and label lines are not criteria. | 4 | test_outcome_and_label_are_not_criteria | 1/1 | GREEN |
| AC-4 | Template and docs show the line and the review question. | 4 | test_new_story_needs_an_outcome_first | 1/1 | GREEN |
