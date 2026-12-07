# What was checked in 8.9.14

[← Project overview](README.md)

These results come from the saved 8.9.14 package. I have included them here to show what was checked at that stage. They are not a new test run for this portfolio update.

## Speech and question controls

- The desktop application and diagnostic code compiled.
- The single-word question checks covered which phrases count as one word, whether pitch rises through the word, and whether the ending reaches the expected pitch.
- Sustained sounds also changed pitch instead of staying at one fixed pitch.
- Both renderers produced valid PCM audio in these checks.
- The longer-question contour checks passed.
- Manual question stress passed checks for pitch endpoints and combinations with local WPM, waits, and yell sections.

## Desktop and mobile comparison

The iPhone engine was rebuilt with TeaVM 0.16.0. For "Yes," "Hmm," "HMMMM," and "Really," the desktop and mobile results had identical durations in both renderers. The largest measured sample difference was **2/32768**.

The build environment was missing the JDK release-symbol files, so that build used Java 17 source and target flags instead of `--release`. The packaged Maven configuration was kept apart from its app-version update.

The private package also contains a regression log for the nine reference sentences. It compares them with the previous release and checks waits, local WPM, yelling, question stress, and input limits.

## What these checks do not tell me yet

These checks help confirm that the engine behaves as expected, but they do not tell me how clearly a new listener understands every sentence.

The native iPhone build and playback on a physical device have not been verified. The optional JSyn and JG2P integrations were not tested separately in this round.

