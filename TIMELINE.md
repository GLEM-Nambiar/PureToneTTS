# Development timeline

[← Project overview](README.md)

This is how the project developed, based on the release notes I kept. I do not have reliable dates for most versions, so I have put them in version order. Each entry explains what that version was trying to fix. Some experiments were changed or removed later.

## 4.x · Foundations: articulation and source design

| Iteration | What I worked on |
| --- | --- |
| **4.1** | I explored time-domain dynamics within the additive sine/formant engine. |
| **4.2** | I reduced overconnected transitions and excessive emphasis to recover vowel and consonant contrast. |
| **4.2.1** | I separated D from T using voiced closure, softer release and less aspiration. |
| **4.2.2** | I added low-frequency support to D while keeping T unvoiced. |
| **4.3** | I expanded vowel contrasts and differentiated stop and fricative spectra. |
| **4.4** | I moved toward a lower, denser pulse-harmonic source to make formants clearer. |
| **4.4.2** | I adjusted V, IH and ZH after VISION was difficult to recognize. |
| **4.5** | I used reference measurements to revisit pitch, vowel targets and phoneme-category timing. |
| **4.6** | I established a timing hierarchy for connected words and punctuation pauses. |
| **4.7** | I reduced acoustic smearing after the connected-prosody experiment. |
| **4.8** | I introduced a dedicated continuous-friction V recipe to separate it from B. |
| **4.9** | I tested an M/S mixture for V; later releases replaced this experimental recipe. |

## 5.x · Pronunciation, continuity, and expressive timing

| Iteration | Problem tackled and change |
| --- | --- |
| **5.0** | I added context-dependent allophones and articulatory transitions between pronunciation and synthesis. |
| **5.1** | I reduced vowel masking around consonant events without inserting silence between syllables. |
| **5.2** | I expanded phase-coherent harmonic excitation so formant shaping had a richer source. |
| **5.3** | I added explicit vowel reduction, lexical stress and prominence planning. |
| **5.4** | I added editable pronunciation overrides and strengthened the T release. |
| **5.4.1** | I corrected the Maven/Eclipse source and resource layout. |
| **5.5** | I added short acoustic frames and stronger consonant landmarks. |
| **5.5.1** | I refined vowel/consonant balance after reference comparisons. |
| **5.6** | I combined pronunciation fallbacks with optional DSP shaping; the historical eSpeak path was later removed. |
| **5.6.1** | I removed an obsolete V branch that bypassed the dedicated fricative renderer. |
| **5.6.2** | I retuned AY to distinguish I/hi from A/hey. |
| **5.6.3** | I added letter-name pronunciation for alphabet input while preserving articles in prose. |
| **5.6.4** | I reduced scratchy P/V/Z rendering, including redundant optional DSP shaping. |
| **5.6.5** | I rendered expressive repeated letters as continuous sustained sounds. |
| **5.7** | I introduced punctuation-controlled question and exclamation expression. |
| **5.7.1** | I reduced exaggerated punctuation pitch changes. |
| **5.7.2** | I integrated the pitch clock to keep changing frequency phase-continuous. |
| **5.8** | I added word-level rhythm and compression for longer words. |
| **5.8.1** | I adjusted word gaps and multisyllable compression to improve grouping. |
| **5.8.2** | I added phrase-final lengthening and smoother releases to avoid clipped endings. |
| **5.8.3** | I strengthened SH and protected it from excessive word compression. |
| **5.9** | I added contextual LIVE pronunciation and stronger exclamation articulation. |

## 6.x · Application controls and consonant reliability

| Iteration | Problem tackled and change |
| --- | --- |
| **6.0** | I added optional microphone-to-text input followed by procedural speech output. |
| **6.0.1** | I changed the macOS recognition helper build to Objective-C to avoid Swift/SDK mismatch failures. |
| **6.0.2** | I made the desktop window resizable, scrollable and persistent across sessions. |
| **6.3** | I added an audible coda-D release after final D was disappearing. |
| **6.4** | I reconnected voice controls to active synthesis parameters so their effects survived balancing. |
| **6.5** | I introduced staged settings and an immutable applied snapshot for reliable background synthesis. |
| **6.6** | I added explanatory comments and compact formatting without changing the preceding voice. |
| **6.7** | I protected final K/D after rhotic sounds from being masked. |
| **6.8** | I strengthened continuous V friction to reduce confusion with B. |
| **6.9** | I contrasted the immediate B onset with a growing V onset. |

## 7.x · Connected speech and mechanical identity

| Iteration | Problem tackled and change |
| --- | --- |
| **7.0** | I added a targeted rhotic-final-D release with a short voiced tail. |
| **7.1** | I generalized final-D protection beyond rhotic contexts. |
| **7.2** | I faded final-D tails to zero to remove abrupt endings. |
| **7.3** | I improved final-stop releases, shared voicing and continuous overlap/gain behavior. |
| **7.4** | I adjusted V and ZH friction after VISION remained unclear. |
| **7.5** | I softened excessive upper-frequency V friction while preserving its B/V distinction. |
| **7.6** | I kept one continuous final-D bass body and preserved exact digital silence during normalization. |
| **7.7** | I replaced normal eSpeak fallback with an American-English dictionary/morphology/rule pipeline. |
| **7.8** | I added optional continuous articulatory frames alongside the legacy renderer. |
| **7.9** | I separated the foreground speech voice from a later B/F-sharp identity layer. |

## 8.x · Voice control, intelligibility, and portability

| Iteration | Problem tackled and change |
| --- | --- |
| **8.0** | I exposed selectable voiced-source models while retaining the formant tract. |
| **8.1** | I added adjustable hybrid-source character and glottal closed-phase controls. |
| **8.2** | I added a tunable mechanical accent for S. |
| **8.3** | I calibrated procedural fricatives against reference measurements. |
| **8.4** | I added a reference-inspired American pronunciation profile and contextual weak/strong forms. |
| **8.4.1** | I linked suitable word boundaries while retaining punctuation and explicit pauses. |
| **8.5** | I prioritized speech clarity over the B/F-sharp layer and supplied a comparison preset. |
| **8.5.1** | I adjusted FROM vowel targets and GIVE/V clarity without globally replacing vowels. |
| **8.6** | I fixed phrase-boundary emphasis, expanded eligible links and added duration-weighted expressive contours. |
| **8.6.1** | I increased D presence while retaining its voiced character and smoothing. |
| **8.8** | I removed growls, preserved apostrophes, expanded number reading and added inline yell sections. |
| **8.8.1** | I strengthened S friction without changing its frequency distribution. |
| **8.8.2** | I boosted consonants at spoken word beginnings and endings. |
| **8.8.3** | I smoothed final-D and silence-boundary endings without adding pauses. |
| **8.9** | I added scoped WPM and explicit millisecond waits. |
| **8.9.1** | I strengthened final D after UH in words such as GOOD and WOOD. |
| **8.9.2** | I increased UH-before-D vowel presence and final-D support. |
| **8.9.3** | I tested replacing UH with UW in OOD words; this was superseded by 8.9.4. |
| **8.9.4** | I replaced the pure-UW experiment with a single vowel using blended UH/UW resonances. |
| **8.9.5** | I added further word-final D presence after segment balancing. |
| **8.9.6** | I added the optional Focused Pulse source for comparison with Rosenberg. |
| **8.9.8** | I made the appended final-D AX half as strong and 1.8 times faster. |
| **8.9.9** | I added scoped question stress with a gradual pitch descent and manual override of automatic question pitch. |
| **8.9.10** | I strengthened TH/DH and smoothed transitions inside ordinary stop recipes. |
| **8.9.11** | I added switchable lighter timing, softer local balancing and smoother sonorant joins. |
| **8.9.12** | I changed the word ARE to AA1 R, including weak-form contexts. |
| **8.9.13** | I changed automatic questions to a raised first half, a dip at 75%, then a higher final rise. |
| **8.9.14** | Single-word and sustained questions rise across the voiced word; longer questions retain the 8.9.13 contour. |

## Unnumbered and missing milestones

- **Final-D AX release:** added a short release vowel at selected phrase endings; 8.9.8 later reduced its strength and duration.
- **Stop presence:** targeted D, T, K, and hard-C clarity.
- **8.9.7:** used as a renamed package; retained notes do not establish a separate acoustic change.
- **Growl experiment:** was explored during development and removed by 8.8. A standalone numbered release is not established by the retained history.
- I have left gaps where the saved notes do not identify a release. This timeline covers the iterations I can document from those notes.

## iPhone branch

| Iteration | Milestone |
| --- | --- |
| **1.0** | SwiftUI studio, bundled Java-to-JavaScript synthesis, local playback, and WAV export. |
| **1.0.1** | I synchronized with the ARE pronunciation change in engine 8.9.12. |
| **1.0.2** | I synchronized with the multiword question contour in engine 8.9.13. |
| **1.0.3** | I synchronized with the single-word question rise in engine 8.9.14. |

## Evidence behind this timeline

I put this timeline together from the version history and release notes in the 8.9.14 portfolio package. That package was saved on November 23, 2026. That date does not tell me when every earlier version was released. The source files remain private.

