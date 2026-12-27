# Vocabulary and data guide

## Choose signs with the people who use them

Start with one everyday interaction. Invite fluent Deaf signers to select the vocabulary and test the correction flow. Agree on how to credit people. Keep private records of consent and review separate from the repository.

Use this table for each proposed entry. The row is a template.

| Sign ID | Language and variant | English display text | Hands, motion, location and facial cues | Reference or review | Scope decision |
| --- | --- | --- | --- | --- | --- |
| S01 | To confirm | To confirm | Describe distinguishing cues | Pending review | Pending |

A spoken-language label alone cannot specify a sign. Test whether a still pose can distinguish each candidate. If movement, a second hand, location or expression is essential, preserve that information or defer the sign. Avoid silently reducing a complex sign to one pose.

### Language-specific records

Keep the input sign language separate from English text and audio. Use a stable key such as `asl/S01` for a pilot entry and store its English label separately. The identifier is an example, pending review. A sign from another language needs its own record even if it has the same English label. Never infer the input language from location or interface settings.

For each vocabulary, document who reviewed it with their permission, the data source, permitted uses, variant coverage and test results. Confirm permission for model training and distribution before including external resources. [NIDCD explains the differences between ASL, BSL and English](https://www.nidcd.nih.gov/health/american-sign-language).

## Keep consent and storage separate from the app

- During normal use, process frames locally in memory. Show when the camera is active and provide Stop. Save no video, landmarks, messages or audio by default.
- Use a distinct, opt-in collection mode. Before recording, explain what is captured, why, who can access it, where it is stored, how long it is retained and how to request deletion. Explain any limits on withdrawing data once artifacts are distributed.
- Record permissions separately for recording, training, evaluation, model distribution, public data sharing and demo footage. Declining publication must leave a way to participate in design.
- Store approved examples in a restricted location outside Git. Use random signer IDs. Keep the identity key separate. Treat landmarks and model artifacts as potentially sensitive. A fitted KNN model can retain training examples.
- Check access, retention and permission before sharing any artifact. A code license does not by itself grant rights to release other materials. Keep public issue reports free of raw data.

## Collect independent examples

One attempt is one independently performed sign. Create a new attempt after the signer returns to rest. Adjacent frames from one attempt are related observations. Group them together for evaluation.

For a small pilot, try five signs with ten separate attempts per sign in each of two sessions per consenting signer. This yields 100 attempts per signer before negative examples. This is a starting point for debugging. Decide whether more data is needed from the observed failures.

Record varied camera distances, lighting and backgrounds. Include unrelated gestures and ordinary movement. Label neutral motion separately from failed tracking.

| Field | Purpose |
| --- | --- |
| sample_id, signer_id, session_id, attempt_id | Keep related examples together without putting names in the dataset. |
| sign_id, language, variant, review_status | Connect the example to a reviewed sign or a negative example. |
| input_type, hand_count, mirrored, feature_version | Document how the input became a feature vector or sequence. |
| data_version, split | Reproduce a reported experiment. |

Publish the schema and aggregate counts. For public tests, prefer fictional labels and synthetic points. Keep identities, consent documents and private manifests out of Git.
