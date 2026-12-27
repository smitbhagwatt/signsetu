# SignSetu release roadmap

The first milestone is a short, editable message that the signer can review before anyone hears it. These are proposed milestones, starting with the smallest usable demo.

| Version | Question | Evidence to include |
| --- | --- | --- |
| v0.1.0 · Demo | Can someone build and correct a short message? | Five reviewed isolated signs in one language, unknown and no-hand states, editable English text, optional English speech, a clean install and an initial evaluation with explicit limits. |
| v0.1.1 · Fixes | Can a second person reproduce a reported problem? | A regression test, a short fix and release notes. |
| v0.2.0 · Reliability | Does the model work better for new signers? | Compare against the baseline on a fixed protocol. Report per-sign errors, accidental predictions and latency. |
| v0.3.0 · Accessibility | Can the user correct suggestions and control speech comfortably? | Signer feedback, keyboard navigation, legible contrast, optional voice and speed settings, and a silent mode. |
| v0.4.0 · Motion | Which additional signs can the system tell apart? | Review the proposed signs, collect consented clips and compare sequence models with the static baseline. Add two-hand or body cues where needed. |

## Expanding worldwide

The proposed first pilot uses ASL. Confirm it with fluent reviewers before collecting samples. For a second input language, add a language selector, a reviewed vocabulary, a compatible model and a separate evaluation report. Keep the English interface, editor and speech controls shared. List only validated languages in the app.

Continuous recognition and translation need a separate scope, suitable language data and evaluation with fluent signers. Keep cursor control outside the core communication workflow.

## v0.1.0 release checklist

- [ ] Document the use case, language, reviewed variants, unsupported signs and known failure conditions.
- [ ] Provide tested setup, run and evaluation commands with exact dependencies and asset sources.
- [ ] Include a camera-free example that exercises the message editor without private training data. Clearly identify simulated predictions.
- [ ] Provide a permitted model or a reproducible local training route for live use. Review its data and license terms.
- [ ] Pass the [interaction tests](docs/EVALUATION.md). Publish the observed metrics and evaluation limits.
- [ ] Confirm the camera starts only on request, stops cleanly and saves no footage by default.
- [ ] Have another person run the documented path from a fresh clone. Record their OS and any fixes.
- [ ] Publish a captioned example, tag the version and credit contributors who opt in. Include known issues and the next two ways to help.
