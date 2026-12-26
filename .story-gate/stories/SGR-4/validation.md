# Validation: SGR-4

## Result
The story is done. Each story now keeps its learnings and calibration rows in its own folder, so two pull requests no longer collide there. story-gate no longer writes to the old shared files and still reads them. No check of the gate got weaker.

## Acceptance criteria
- AC-1: met. `learn`, `label` and `score` write to the story's own files. The shared files keep every byte. A last row without a line end stays readable, and nothing is written through a link. On a disk that ignores capitals, two spellings of a name never become two stories. Tests: `test_new_rows_go_to_the_story_and_the_shared_files_stay_as_they_are`, `test_every_row_that_was_written_counts`, `test_a_row_is_never_written_through_a_link`, `test_a_name_that_differs_in_capitals_never_shares_a_folder`, `test_two_learnings_in_one_moment_get_two_ids`, `test_a_new_row_reads_only_the_end_of_a_long_file`, and the first scenario.
- AC-2: met. The search, the DONE check, the judge's input, the writing check and the DONE fingerprint read both places. A row of another story doesn't count. A text with a line separator is read whole. Tests: `test_every_reader_reads_both_places`, `test_every_row_that_was_written_counts`.
- AC-3: met. Three stories from the same main merge one after the other without a conflict, and all rows are found. Test: `test_two_stories_merge_one_after_the_other`, and the second scenario. The released v0.11.0 fails the same scenario with "Merge conflict in .story-gate/learnings.jsonl".
- AC-4: met. The dashboard counts both places and every story folder, and a row that stands in both counts once. Rows alone make no story and move no date. Without the shared files it reports nothing as skipped. Rows of a story with a long id count one by one. A record file that is too big is counted in the note "Not shown". Tests: `test_rows_count_from_every_folder_and_make_no_story`, `test_every_row_that_was_written_counts`, `test_a_record_file_that_is_too_big_is_named_as_not_shown`.
- AC-5: met. Only the two exact names directly in a story's folder are records. Test: `test_the_storys_own_rows_are_records_not_work`.

## Scenarios run
- A scratch project with one old row in each shared file: `learn` and `label` leave both files untouched, and the search shows the old and the new row.
- A scratch project with three story branches: all three merge without a conflict. The same steps on v0.11.0 stop at the second merge.
- Speed: story-gate reads 4,000 rows from 1,000 story folders in 90 milliseconds. The limit in the story is one second.
- A replay of the 48 waiting stories in six rounds: 42 collisions with v0.11.0, none with this change.
- 21 deliberate faults were put into the first version, one at a time. The new tests caught 20. The last one asks for a shared file that isn't there, and that changes nothing any more.
- Eight more were put into the first four mends for the second reader. The new tests caught all eight.
- Eleven more were put into the next four mends. The new tests catch all eleven, one of them only after a test was made sharper.
- The dashboard with 160 stories and 60 branches takes 22 seconds. v0.11.0 takes 15 seconds for the same rows.

## Bugs found and fixed
An independent read of the first version found three in the dashboard. All three are mended, and one new test fails on the first version:
- It reported the two shared files as skipped in a repository that never had them.
- It lost the rows of folders whose name isn't a story id.
- A folder with rows alone showed up as a story, and a new row made an old story look worked on.

A second independent read found two in `gate.py`. Both are mended, and the new tests fail without the mend:
- A label note with a line separator (U+2028), as pasted text can hold, was written in another form and then couldn't be read back. The row is written exactly as before now.
- The judge no longer got rows of other stories that name this one. It gets them again.

A read by a model of another family found four. v0.11.0 has all four too. Each was tried first and showed the fault, each is mended, and the new tests fail without the mend:
- A new row after a last row without a line end joined it on one line, and both were lost to the readers. The new row now starts on a line of its own.
- A text with a line separator (U+2028, U+2029 or U+0085) split its row, and the readers dropped it. They now split at line ends only.
- The dashboard compared only the first 60 characters of a row's id. A story id of 58 characters fills them, so two rows counted as one. It now compares the whole id.
- `learn`, `label` and `score` wrote a row through a link, even to a place outside the repository. They now stop with a message.

The same reader looked at the mended version again and named four more small ones. Each is mended, and the new tests fail without the mend:
- On a disk that ignores capitals, `sat-1` and `SAT-1` shared one folder. story-gate now refuses the second name and says the right one. The Windows and macOS checks try this on a real disk; on Linux the test uses a stand-in.
- Two learnings of a story in the same millisecond got the same id, and the dashboard showed one. A new id now has a random ending. Old ids stay, so a corrected text still replaces the old one.
- The dashboard's note "Not shown" left out record files over 1 MB. It counts them now. The limit itself stays.
- Before each new row, story-gate loaded the whole file to see its last byte. It now reads one byte.

The story's criteria stay as they were. The eight mends make AC-1, AC-2 and AC-4 hold for unusual files too, and bring the change to about 360 changed lines instead of 230.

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
