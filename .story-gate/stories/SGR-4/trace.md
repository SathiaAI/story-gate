# Traceability: SGR-4

| AC | Criterion | Planned cases | Automated tests (test_refs) | In current test files | Result |
|---|---|---|---|---|---|
| AC-1 | After `learn`, `label` and `score` for story SAT-1, `stories | 4 | test_new_rows_go_to_the_story_and_the_shared_files_stay_as_they_are | 1/1 | GREEN |
| AC-2 | A learnings row of SAT-1 is found in the shared file and in  | 5 | test_every_reader_reads_both_places | 1/1 | GREEN |
| AC-3 | Three stories branch from the same main, and each runs `lear | 4 | test_two_stories_merge_one_after_the_other | 1/1 | GREEN |
| AC-4 | Each wrong label and each error counts once in the dashboard | 9 | test_rows_count_from_every_folder_and_make_no_story | 1/1 | GREEN |
| AC-5 | `is_record` is true for `stories/SAT-1/learnings.jsonl` and  | 4 | test_the_storys_own_rows_are_records_not_work, test_every_file_the_gate_writes_is_a_record | 2/2 | GREEN |
