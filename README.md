# PureToneTTS / VERSE

**An independent, non-neural speech synthesis project by Vivek Nambiar.**

PureToneTTS explores how a distinctive mechanical voice can remain expressive and understandable. The Java engine generates speech procedurally from pronunciation and acoustic rules; VERSE stands for Virtual Electronic Robotic Speech Engine.

This public repository is a portfolio of the project's development, design decisions, and demonstrations. **The synthesis implementation is private.** Source code, engine binaries, and complete project archives are not distributed here.

## Project at a glance

| Area | Work |
| --- | --- |
| Speech | English pronunciation, phoneme synthesis, consonant clarity, and word transitions |
| Expression | Speech rate, timed pauses, yell segments, and question intonation |
| Desktop | Java interface and audio generation |
| Mobile | SwiftUI iPhone prototype using the Java engine compiled through TeaVM |
| Evaluation | Repeatable test sentences, regression checks, and audio comparisons |

## Current documented milestone

Engine **8.9.14** and iPhone prototype **1.0.3** add a gradual pitch rise across single-word questions, building on the earlier multiword question contour.

The iPhone prototype still requires native Apple SDK compilation and device evaluation. Audio demonstrations are examples, not evidence of independently measured intelligibility. This project is presented as independent software development, not as a peer-reviewed publication.

## Explore the work

**[Development timeline →](TIMELINE.md)** · **[Engineering decisions →](DESIGN.md)** · **[Recorded validation →](EVALUATION.md)**

The timeline covers **82 numbered engine iterations**, four iPhone milestones, and unnumbered experiments identified in the retained release history. It records both improvements and ideas that were later replaced.

### Development progression

| Stage | Main question |
| --- | --- |
| **4.x — Foundations** | How can a mechanical source preserve recognizable vowels and consonants? |
| **5.x — Speech structure** | How should pronunciation, lexical stress, word rhythm, and punctuation work together? |
| **6.x — Usable controls** | How can voice settings and desktop interactions remain consistent and reliable? |
| **7.x — Connected speech** | How can transitions become smoother while retaining consonant edges? |
| **8.x — Expression and portability** | How can local timing, question contours, and the iPhone prototype share the same voice behavior? |

## Listen to the work

These are **generated PureToneTTS demonstrations**, not recordings of Apple's Ralph voice. Open a clip to play or download it using GitHub's available media controls. The nine sentence examples preserve **8.9.13**; the short question examples demonstrate **8.9.14**. They are not a controlled before-and-after comparison.

| Speech example | Audio |
| --- | --- |
| Give me the plant. | [Listen](sentence-01.wav) |
| This is what I was looking for. | [Listen](sentence-02.wav) |
| Could you give it to me? | [Listen](sentence-03.wav) |
| The good wood stood beside the door. | [Listen](sentence-04.wav) |
| No, you cannot go back. That is none of your business, sir. | [Listen](sentence-05.wav) |
| So what is the darkest thing YouTube hides from all of its creators? | [Listen](sentence-06.wav) |
| Think through three things. This is their other brother. | [Listen](sentence-07.wav) |
| Dad took the cold card, then kicked the cat. | [Listen](sentence-08.wav) |
| Probe One has returned positive. | [Listen](sentence-09.wav) |

**Single-word question rise:** [Yes?](question-Yes-frames.wav) · [Hmm?](question-Hmm-frames.wav) · [Sustained HMMMM?](question-HMMMM-frames.wav) · [Really?](question-Really-frames.wav)

## Controls demonstrated by the project

- Local speech-rate sections, with the main rate used outside the section.
- Explicit pauses measured in milliseconds.
- Yell segments and stronger emphasis.
- Automatic multiword and single-word question contours.
- Manually scoped question stress.
- Adjustable source character and consonant presence.

## Architecture at a glance

Text passes through normalization and pronunciation, then timing and expression planning, then procedural sound synthesis and playback/export. The desktop interface controls this pipeline. The iPhone prototype reuses the Java engine through TeaVM and JavaScriptCore.

## Portfolio and publication status

**Creator:** Vivek Nambiar. **Focus:** procedural speech synthesis and expressive robotic communication.

This showcase supports a résumé or project portfolio. It is not a peer-reviewed paper. Detailed implementation and build artifacts remain private; visitors can review the documented development and listen to the published outputs.

The public audio and written showcase can be viewed and downloaded. Keeping the engine private protects access to its implementation, not access to these intentionally published examples.

