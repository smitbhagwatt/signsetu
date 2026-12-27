<h1 align="center">SignSetu · Signसेतु</h1>
<p align="center"><em>Bridging conversations.</em></p>

SignSetu started as a college project. We're rebuilding it in the open so signers, developers and designers can shape how it works.

Our goal is a desktop app that lets someone sign in front of a webcam, check the English text on screen and choose whether to speak it aloud.

**The first demo is in planning.** This repository contains the roadmap, design decisions and test plan. There is no app to install yet.

[Roadmap](ROADMAP.md) · [Contribute](CONTRIBUTING.md) · [Data guide](docs/DATA.md) · [Test plan](docs/EVALUATION.md) · [MIT license](LICENSE)

## What the first demo should feel like

1. **Start the camera.** The app shows when the camera is active. Frames stay on the device.
2. **Try one sign at a time.** The app previews a suggestion. If it loses sight of a hand or can't recognize the sign, it clears the suggestion.
3. **Build a message.** Press **Add** to accept a suggestion. Holding the same sign should never fill the message with repeated words. The signer can edit, undo or clear the text.
4. **Choose how to share it.** Show the message on screen or press **Speak** to hear it in English. The text stays available if the computer has no suitable voice.

## Which signs will it recognize?

The first target is five isolated signs, chosen and reviewed with fluent signers. American Sign Language (ASL) is the proposed starting point. The vocabulary is still open for discussion.

English is the language of the interface, text and optional speech. [Sign languages differ around the world](https://www.nidcd.nih.gov/health/american-sign-language). Each additional sign language will need its own reviewed examples and evaluation.

A sign's meaning can depend on motion, location, facial expression and body posture. The first demo will cover a limited vocabulary. Continuous conversation and interpreting are outside its scope.

## Help shape the first release

| If you want to help with… | A useful first contribution |
| --- | --- |
| Signing and language | Describe one everyday exchange where a short message would help. Identify the visual cues that distinguish the signs. |
| Design and accessibility | Sketch how a keyboard user could correct a wrong suggestion before it is spoken. |
| Development | Turn a case from the [test plan](docs/EVALUATION.md) into a reproducible example using fictional inputs. |
| Documentation | Read the [contribution guide](CONTRIBUTING.md) and flag a step that would be confusing to a first-time contributor. |

[Open an issue](https://github.com/smitbhagwatt/signsetu/issues/new/choose) or [browse existing issues](https://github.com/smitbhagwatt/signsetu/issues). A written description is enough. Please keep personal footage, raw landmarks and private data out of public posts.

## Technical direction

We plan to use Python, OpenCV and MediaPipe for camera input and hand tracking, with a scikit-learn baseline for recognition. The message editor and speech controls will also accept simulated predictions so contributors can test them without a webcam.

We will publish setup instructions alongside the first runnable code and report results on signers the model has never seen. The [release checklist](ROADMAP.md) explains how we'll test it.

## License

The code is available under the [MIT License](LICENSE). Datasets, recordings and third-party models have their own terms. See the [data guide](docs/DATA.md) before proposing any assets.
