# PureToneTTS design

[← Project overview](README.md)

## Voice and synthesis

PureToneTTS combines procedural speech synthesis with a mechanical B and F-sharp tone. Vowels and consonants remain the main voice; the tonal layer is balanced underneath them.

Development uses listening comparisons and waveform inspection to check pronunciation, timing, sound balance, and unwanted clicks. Ralph serves as a listening reference. PureToneTTS generates its own audio and does not contain Apple's speech engine or use Ralph recordings to produce speech.

## Components

| Component | Function |
| --- | --- |
| Pronunciation | Reads words, numbers, and apostrophes, with targeted pronunciation overrides. |
| Voice | Generates vowels and consonants with adjustable source character. |
| Transitions | Connects sounds while retaining word beginnings and endings. |
| Expression | Controls pacing, pauses, yelling, question stress, and question pitch. |
| Desktop interface | Provides voice settings, pronunciation inspection, playback, and export. |
| iPhone prototype | Runs the Java engine through TeaVM and JavaScriptCore inside a SwiftUI app. |

## Consonants and transitions

Final D needs enough voiced energy and release to remain audible. Abrupt releases can introduce clicks, so later versions preserve continuous voicing and fade the ending smoothly. Consonant strength and transitions are checked together.

## Mechanical tone

The sound source and vowel resonances have separate controls. Source changes affect the mechanical character, while the resonances distinguish vowels. The B and F-sharp layer is balanced to avoid masking speech.

## Speech rate and pauses

A local words-per-minute section uses the same rate behavior as the main speech-rate control. Outside that section, the main setting applies.

Explicit waits use a separate duration in milliseconds. A 2,000-millisecond wait remains that length when speech rate changes.

## Applied settings

The desktop interface captures an applied copy of the settings for background synthesis. Moving a slider during a render does not change the settings used by that render.

## OOD vowels

An early adjustment replaced UH with UW in words such as "good" and "wood." Version 8.9.4 replaced that experiment with a single vowel using blended UH and UW resonances.

## Remaining work

Intelligibility needs testing with unfamiliar listeners who hear sentences without seeing the text. Transcription results would help identify words and sounds that remain unclear.

Some historical measurements have not been repeated for the latest version. See [validation](EVALUATION.md) for the recorded 8.9.14 checks.

The iPhone prototype still needs a native build and testing on a physical device.
