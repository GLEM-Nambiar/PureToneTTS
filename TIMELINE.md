# Development timeline

[← Project overview](README.md)

This timeline follows the retained release notes in version order. Reliable release dates are not recorded for most iterations, so version numbers—not guessed calendar dates—are used. It documents development intent; older experimental behavior is not necessarily present in the current engine.

## 4.x · Foundations: articulation and source design

| Iteration | Problem tackled and change |
| --- | --- |
| **4.1** | Explored time-domain dynamics within the additive sine/formant engine. |
| **4.2** | Reduced overconnected transitions and excessive emphasis to recover vowel and consonant contrast. |
| **4.2.1** | Separated D from T using voiced closure, softer release and less aspiration. |
| **4.2.2** | Added low-frequency support to D while keeping T unvoiced. |
| **4.3** | Expanded vowel contrasts and differentiated stop and fricative spectra. |
| **4.4** | Moved toward a lower, denser pulse-harmonic source to make formants clearer. |
| **4.4.2** | Adjusted V, IH and ZH after VISION was difficult to recognize. |
| **4.5** | Used reference measurements to revisit pitch, vowel targets and phoneme-category timing. |
| **4.6** | Established a timing hierarchy for connected words and punctuation pauses. |
| **4.7** | Reduced acoustic smearing after the connected-prosody experiment. |
| **4.8** | Introduced a dedicated continuous-friction V recipe to separate it from B. |
| **4.9** | Tested an M/S mixture for V; later releases replaced this experimental recipe. |

## 5.x · Pronunciation, continuity, and expressive timing

| Iteration | Problem tackled and change |
| --- | --- |
| **5.0** | Added context-dependent allophones and articulatory transitions between pronunciation and synthesis. |
| **5.1** | Reduced vowel masking around consonant events without inserting silence between syllables. |
| **5.2** | Expanded phase-coherent harmonic excitation so formant shaping had a richer source. |
| **5.3** | Added explicit vowel reduction, lexical stress and prominence planning. |
| **5.4** | Added editable pronunciation overrides and strengthened the T release. |
| **5.4.1** | Corrected the Maven/Eclipse source and resource layout. |
| **5.5** | Added short acoustic frames and stronger consonant landmarks. |
| **5.5.1** | Refined vowel/consonant balance after reference comparisons. |
| **5.6** | Combined pronunciation fallbacks with optional DSP shaping; the historical eSpeak path was later removed. |
| **5.6.1** | Removed an obsolete V branch that bypassed the dedicated fricative renderer. |
| **5.6.2** | Retuned AY to distinguish I/hi from A/hey. |
| **5.6.3** | Added letter-name pronunciation for alphabet input while preserving articles in prose. |
| **5.6.4** | Reduced scratchy P/V/Z rendering, including redundant optional DSP shaping. |
| **5.6.5** | Rendered expressive repeated letters as continuous sustained sounds. |
| **5.7** | Introduced punctuation-controlled question and exclamation expression. |
| **5.7.1** | Reduced exaggerated punctuation pitch changes. |
| **5.7.2** | Integrated the pitch clock to keep changing frequency phase-continuous. |
| **5.8** | Added word-level rhythm and compression for longer words. |
| **5.8.1** | Adjusted word gaps and multisyllable compression to improve grouping. |
| **5.8.2** | Added phrase-final lengthening and smoother releases to avoid clipped endings. |
| **5.8.3** | Strengthened SH and protected it from excessive word compression. |
| **5.9** | Added contextual LIVE pronunciation and stronger exclamation articulation. |

## 6.x · Application controls and consonant reliability

| Iteration | Problem tackled and change |
| --- | --- |
| **6.0** | Added optional microphone-to-text input followed by procedural speech output. |
| **6.0.1** | Changed the macOS recognition helper build to Objective-C to avoid Swift/SDK mismatch failures. |
| **6.0.2** | Made the desktop window resizable, scrollable and persistent across sessions. |
| **6.3** | Added an audible coda-D release after final D was disappearing. |
| **6.4** | Reconnected voice controls to active synthesis parameters so their effects survived balancing. |
| **6.5** | Introduced staged settings and an immutable applied snapshot for reliable background synthesis. |
| **6.6** | Added explanatory comments and compact formatting without changing the preceding voice. |
| **6.7** | Protected final K/D after rhotic sounds from being masked. |
| **6.8** | Strengthened continuous V friction to reduce confusion with B. |
| **6.9** | Contrasted the immediate B onset with a growing V onset. |

## 7.x · Connected speech and mechanical identity

| Iteration | Problem tackled and change |
| --- | --- |
| **7.0** | Added a targeted rhotic-final-D release with a short voiced tail. |
| **7.1** | Generalized final-D protection beyond rhotic contexts. |
| **7.2** | Faded final-D tails to zero to remove abrupt endings. |
| **7.3** | Improved final-stop releases, shared voicing and continuous overlap/gain behavior. |
| **7.4** | Adjusted V and ZH friction after VISION remained unclear. |
| **7.5** | Softened excessive upper-frequency V friction while preserving its B/V distinction. |
| **7.6** | Kept one continuous final-D bass body and preserved exact digital silence during normalization. |
| **7.7** | Replaced normal eSpeak fallback with an American-English dictionary/morphology/rule pipeline. |
| **7.8** | Added optional continuous articulatory frames alongside the legacy renderer. |
| **7.9** | Separated the foreground speech voice from a later B/F-sharp identity layer. |

## 8.x · Voice control, intelligibility, and portability

| Iteration | Problem tackled and change |
| --- | --- |
| **8.0** | Exposed selectable voiced-source models while retaining the formant tract. |
| **8.1** | Added adjustable hybrid-source character and glottal closed-phase controls. |
| **8.2** | Added a tunable mechanical accent for S. |
| **8.3** | Calibrated procedural fricatives against reference measurements. |
| **8.4** | Added a reference-inspired American pronunciation profile and contextual weak/strong forms. |
| **8.4.1** | Linked suitable word boundaries while retaining punctuation and explicit pauses. |
| **8.5** | Prioritized speech clarity over the B/F-sharp layer and supplied a comparison preset. |
| **8.5.1** | Adjusted FROM vowel targets and GIVE/V clarity without globally replacing vowels. |
| **8.6** | Fixed phrase-boundary emphasis, expanded eligible links and added duration-weighted expressive contours. |
| **8.6.1** | Increased D presence while retaining its voiced character and smoothing. |
| **8.8** | Removed growls, preserved apostrophes, expanded number reading and added inline yell sections. |
| **8.8.1** | Strengthened S friction without changing its frequency distribution. |
| **8.8.2** | Boosted consonants at spoken word beginnings and endings. |
| **8.8.3** | Smoothed final-D and silence-boundary endings without adding pauses. |
| **8.9** | Added scoped WPM and explicit millisecond waits. |
| **8.9.1** | Strengthened final D after UH in words such as GOOD and WOOD. |
| **8.9.2** | Increased UH-before-D vowel presence and final-D support. |
| **8.9.3** | Tested replacing UH with UW in OOD words; this was superseded by 8.9.4. |
| **8.9.4** | Replaced the pure-UW experiment with a single vowel using blended UH/UW resonances. |
| **8.9.5** | Added further word-final D presence after segment balancing. |
| **8.9.6** | Added the optional Focused Pulse source for comparison with Rosenberg. |
| **8.9.8** | Made the appended final-D AX half as strong and 1.8 times faster. |
| **8.9.9** | Added scoped question stress with a gradual pitch descent and manual override of automatic question pitch. |
| **8.9.10** | Strengthened TH/DH and smoothed transitions inside ordinary stop recipes. |
| **8.9.11** | Added switchable lighter timing, softer local balancing and smoother sonorant joins. |
| **8.9.12** | Changed the word ARE to AA1 R, including weak-form contexts. |
| **8.9.13** | Changed automatic questions to a raised first half, a dip at 75%, then a higher final rise. |
| **8.9.14** | Single-word and sustained questions rise across the voiced word; longer questions retain the 8.9.13 contour. |

## Unnumbered and missing milestones

- **Final-D AX release:** added a short release vowel at selected phrase endings; 8.9.8 later reduced its strength and duration.
- **Stop presence:** targeted D, T, K, and hard-C clarity.
- **8.9.7:** used as a renamed package; retained notes do not establish a separate acoustic change.
- **Growl experiment:** was explored during development and removed by 8.8. A standalone numbered release is not established by the retained history.
- Other numbering gaps are left open. This page covers every iteration identified in the retained version history, not an asserted complete archive of every development build.

## iPhone branch

| Iteration | Milestone |
| --- | --- |
| **1.0** | SwiftUI studio, bundled Java-to-JavaScript synthesis, local playback, and WAV export. |
| **1.0.1** | Synchronized with the ARE pronunciation change in engine 8.9.12. |
| **1.0.2** | Synchronized with the multiword question contour in engine 8.9.13. |
| **1.0.3** | Synchronized with the single-word question rise in engine 8.9.14. |

## Evidence behind this timeline

Summarized from the retained VERSION-HISTORY and per-release notes in the 8.9.14 portfolio package. The saved package is dated November 23, 2026; that is an archive date, not proof of the release date of each earlier version. No earlier source snapshots or private implementation files are distributed by this showcase.
