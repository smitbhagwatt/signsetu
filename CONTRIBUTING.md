# Contributing to SignSetu

Start with one small change. We welcome feedback on language, usability, accessibility, tests and documentation.

## Before you start

Read the [code of conduct](CODE_OF_CONDUCT.md), [roadmap](ROADMAP.md) and [data guide](docs/DATA.md). Use the [Issues tab](https://github.com/smitbhagwatt/signsetu/issues) to describe an idea or comment on an existing task. For a large change, agree on the expected result with a maintainer before investing time.

No sign recordings are required to participate. Describe an issue in text, use a synthetic example, or share a non-identifying diagram.

## A first contribution without code

1. Pick one scenario in the [test plan](docs/EVALUATION.md).
2. Describe what the person sees and what they do next. Point out anything unclear.
3. [Open an improvement issue](https://github.com/smitbhagwatt/signsetu/issues/new/choose) and suggest one way to improve the interaction.

For example, if someone moves their hand away while a suggestion is visible, what should happen when they press **Add**? The expected result is an unchanged message and a cleared suggestion.

## Submit a change

1. Fork the repository to your account. Clone your fork and create a branch with a name like `docs/camera-setup`.
2. Keep the pull request focused on a single issue. Add tests for behavior changes. For documents, check links and read the rendered preview.
3. Review the staged diff for private data and unintended changes. Commit and push the branch to your fork.
4. Open a pull request into the upstream default branch. Link the issue, summarize the change and include the steps you tried and their results. Mark anything untested.
5. Respond to review comments on the same branch. A maintainer reviews and merges accepted changes.

Please include setup and run instructions with the first code changes. A test suite should work with synthetic inputs on a machine without a webcam.

## Model changes

Once a baseline exists, compare against it on the same versioned validation split. Include the confusion counts, performance on unrelated movements, latency and any regressions. A maintainer runs the reserved test set for releases. Keep private examples and model binaries out of the pull request.

## Propose another sign language

Open an Improvement issue. Identify the language and variants, a use case, an approach to review with fluent signers, and a permitted data source. Keep a separate vocabulary, model configuration and evaluation report for each input language. Two signs can share an English label without sharing a gesture or grammar.

## Sign and accessibility feedback

Name the language and regional variant if known. Document the cue that changes the meaning or the step that is hard to use. Distinguish a local variation from an incorrect label. Never require someone to publish their identity or footage to report an issue.

[How to open a pull request from a fork](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork)
