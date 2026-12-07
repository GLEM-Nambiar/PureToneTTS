# How I developed PureToneTTS

[← Project overview](README.md)

## What I wanted the voice to do

I wanted the voice to sound mechanical, but I still wanted people to understand what it was saying. The B and F-sharp tone is part of that sound. The problem is that too much of it can cover up the speech, especially the consonants.

A lot of the work came from listening to a word, noticing what sounded wrong, and then checking why. Sometimes a consonant was too weak. Sometimes the words did not connect well. Other times, a change made the voice clearer but added clicks.

I used Ralph as a listening reference and looked at waveforms to compare timing, pitch, and sound balance. PureToneTTS generates its own audio. It does not contain Apple's speech engine or use Ralph recordings to produce speech.

## What I worked on

| Part | What I wanted to improve |
| --- | --- |
| Pronunciation | Read words, numbers, and apostrophes correctly, with overrides for words that needed attention. |
| Voice | Keep the mechanical character while making vowels and consonants easier to recognize. |
| Transitions | Connect sounds smoothly without losing the beginning or ending of a word. |
| Expression | Control pacing, pauses, yelling, question stress, and the way questions change pitch. |
| Desktop interface | Make the settings predictable and provide pronunciation inspection, playback, and export. |
| iPhone prototype | Reuse the Java engine through TeaVM and JavaScriptCore inside a SwiftUI app. |

## Changes that needed more than one attempt

### Making D audible without adding clicks

The D at the end of some words was barely audible. Increasing its strength helped, but an abrupt ending could create a click. Later versions kept the voiced part continuous and faded the ending more smoothly.

This was one of the things I had to keep checking: making one sound stronger could create a different problem where it joined the next sound or silence.

### Keeping the mechanical sound without muffling the words

The sound source and the vowel resonances have separate controls. This lets me change the mechanical character while keeping the parts of the sound that help distinguish one vowel from another.

The speech needs to stay in the foreground. The B and F-sharp layer should support that voice instead of covering it.

### Making local speech rate behave like the main control

If I set a section to a different words-per-minute value, I want it to behave like the main speech-rate control for that section. An inserted wait is different: if I ask for 2,000 milliseconds, that pause should stay exactly that long.

The project keeps those instructions separate and includes checks for their timing.

### Applying settings consistently

The desktop interface uses an applied copy of the settings when generating speech in the background. That keeps the current render consistent if a slider changes while it is running.

### Correcting the OOD vowel experiment

Words such as "good" and "wood" needed more vowel presence. I tried replacing UH with UW, but that was not the sound I wanted. The next version combined UH and UW resonances into one vowel instead.

I kept both changes in the timeline because they show what I tried and why the following version changed direction.

## What still needs testing

The saved release notes and diagnostic results document the work, but some older measurements have not been repeated for the latest version. The [validation page](EVALUATION.md) explains what was checked in the 8.9.14 package.

My main goal is still for people to understand the speech without captions. To measure that properly, unfamiliar listeners would need to hear sentences without seeing the text and write down what they heard. That would help identify which words and sounds still cause confusion.

The iPhone prototype also needs a native build and testing on a physical device. It is not ready to be presented as an App Store release.

