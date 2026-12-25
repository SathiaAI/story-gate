# Validation: SGR-4

## Result
The story is done. Each story now keeps its learnings and calibration rows in its own folder, so two pull requests no longer collide there. story-gate no longer writes to the old shared files and still reads them. No check of the gate got weaker.

## Acceptance criteria
- AC-1: met. `learn`, `label` and `score` write to the story's own files. The shared files keep every byte. Test: `test_new_rows_go_to_the_story_and_the_shared_files_stay_as_they_are`, and the first scenario.
- AC-2: met. The search, the DONE check, the judge's input, the writing check and the DONE fingerprint read both places. A row of another story doesn't count. Test: `test_every_reader_reads_both_places`.
- AC-3: met. Three stories from the same main merge one after the other without a conflict, and all rows are found. Test: `test_two_stories_merge_one_after_the_other`, and the second scenario. The released v0.11.0 fails the same scenario with "Merge conflict in .story-gate/learnings.jsonl".
- AC-4: met. The dashboard counts both places and every story folder, and a row that stands in both counts once. Rows alone make no story and move no date. Without the shared files it reports nothing as skipped. Test: `test_rows_count_from_every_folder_and_make_no_story`.
- AC-5: met. Only the two exact names directly in a story's folder are records. Test: `test_the_storys_own_rows_are_records_not_work`.

## Scenarios run
- A scratch project with one old row in each shared file: `learn` and `label` leave both files untouched, and the search shows the old and the new row.
- A scratch project with three story branches: all three merge without a conflict. The same steps on v0.11.0 stop at the second merge.
- Speed: story-gate reads 4,000 rows from 1,000 story folders in 90 milliseconds. The limit in the story is one second.
- A replay of the 48 waiting stories in six rounds: 42 collisions with v0.11.0, none with this change.
- 21 deliberate faults were put into the final version, one at a time. The new tests caught 20. The last one asks for a shared file that isn't there, and that changes nothing any more.
- The dashboard with 160 stories and 60 branches takes 22 seconds. v0.11.0 takes 15 seconds for the same rows.

## Bugs found and fixed
An independent read of the first version found three in the dashboard. All three are mended, and one new test fails on the first version:
- It reported the two shared files as skipped in a repository that never had them.
- It lost the rows of folders whose name isn't a story id.
- A folder with rows alone showed up as a story, and a new row made an old story look worked on.

A second independent read found two in `gate.py`. Both are mended, and the new tests fail without the mend:
- A label note with a line separator (U+2028), as pasted text can hold, was written in another form and then couldn't be read back. The row is written exactly as before now.
- The judge no longer got rows of other stories that name this one. It gets them again.

The full test run found one more: nine new test functions had no docstring. They have one now.

Two around the change:
- The merge test failed when you work on a story in the same copy, because your own marker file was copied into the test project. The test now leaves it out.
- The story first had the number SGR-3, which main already uses. It is SGR-4 now.

## Lessons learnt
A record file that every story adds to at the end always collides, because git sees two changes on the same line. Give each writer a file of its own and let the reader put them together.

## Known limits
- The code owners must approve: runtime files changed.
- An old copy of story-gate doesn't see the new rows. The upgrade of a repository must set `min_runtime_version`.
- This pull request deletes the signature of v0.11.0. Checks that need a signed copy stay red until the maintainer signs v0.11.1.

## Demo
Not demo-able: this is an internal change of where rows are stored. To see it, run `python3 -m unittest tests.test_gate.TestRecordPerStory`.
