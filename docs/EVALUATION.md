# How to test a release

The first benchmark should answer two questions. Can a new signer get the intended suggestion? Does the app stay quiet when the user is doing something else?

Report results separately for each supported input language and vocabulary version. Test English rendering and speech independently of recognition. If a local English voice is unavailable, keep the editable text visible and explain why audio is unavailable.

## 1. Separate the data before training

1. Give each signer, session and attempt a distinct ID. Assign whole signers to training, validation and final test sets. Keep all frames and augmentations from an attempt together.
2. Check that no signer appears across partitions and that each intended sign is represented. If only one signer is available, hold out a later session and report a **single-signer pilot**. Generalization to other people remains untested.
3. Fit preprocessing and the classifier on training data. Use validation data to select parameters, the recognition distance cutoff and stability timing. Include unrelated movements.
4. Freeze the choices and run the held-out test for a release. Preserve the split and dataset versions. Repeated tuning against test results compromises the comparison. Reserve fresh test data when necessary.

For background, the [AUTSL study](https://arxiv.org/abs/2008.00932) compares random and user-independent splits. Its results concern a different language and dataset.

## 2. Allow the model to abstain

Separate **No hand** from **Unknown**. Missing tracking clears the preview. A detected pose too far from the training examples should also leave the message unchanged. For a one-neighbor KNN baseline, the winning vote is always one out of one. Use validation distances and negative examples to tune a rejection rule. Test the rule on unfamiliar poses and across signers.

Choose one prediction per independent attempt using the same predefined time window and stability rule in every run. Count missing or rejected predictions on supported signs as misses. Record model results before the user corrects them.

## 3. Test the interaction without a webcam

A and B below are fictional labels. Start with an empty message and a fake speech engine that records calls.

| Given | Action | Expected result |
| --- | --- | --- |
| No detected hand | Choose Add | Empty preview, no message change, no speech |
| Unfamiliar hand pose | Wait, then choose Add | Unknown, no message change, no speech |
| A held for five seconds | Wait without confirming | A appears as a suggestion only |
| A is visible | Press Add once and keep the key down | Exactly one A, no speech |
| Message A, preview A | Release and deliberately press Add again | Message A A |
| Message A, preview B | Move out of view, then choose Add | Message stays A, no stale B |
| Message A B | Undo, then press Speak | Message A, one speech request for A |
| Message A | Clear, then press Speak | Empty message, no speech request |
| Device locale changed | Reopen SignSetu | The selected input language stays unchanged and the interface remains in English |
| Multiple sign languages available in a future release | Switch input language with a pending suggestion | Clear the old suggestion, preserve confirmed text and load the selected vocabulary |
| Speech engine unavailable | Add A and try Speak | Text stays visible, accessible error, no crash |
| Camera access denied | Start camera | Clear recovery instructions, no crash |
| Mirrored preview toggled | Compare identical inputs in capture and inference | Identical model inputs for the same original frame |

## 4. Publish a short report

Use one row per version. Include the evaluation command, exact dependency versions, hardware and known limitations. Add a confusion table with unknown and missing predictions. If a measure was skipped, write “not measured”.

| Measure | How to report it |
| --- | --- |
| Coverage | Number of signs, signers, sessions and attempts in each partition, plus negative attempts. |
| Correct suggestions | Correct top suggestions divided by all supported attempts. Show the numerator and denominator for each sign. |
| False accepts | Unsupported hand movements assigned a known sign divided by all unsupported hand-movement attempts. Report no-hand failures separately. |
| Stability | Duplicate additions and unintended speech requests in scripted tests. Give counts and number of trials. |
| Responsiveness | Median and 95th percentile time from onset of the held pose to stable preview, plus camera FPS on named hardware. |
| Provenance | Code commit, feature version, data version, split identifier, model settings and rejection threshold. |

A release can document a weak result. An unmeasured score should remain unmeasured until there is a reproducible experiment.
