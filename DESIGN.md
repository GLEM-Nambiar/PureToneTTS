# Project overview

## Problem and approach

PureToneTTS explores how to build a distinctive robotic voice without losing the cues that make speech understandable. Strong low-frequency energy can mask consonants; heavy smoothing can blur boundaries; abrupt transitions can introduce clicks. Development involved repeated experiments with these competing requirements.

Reference listening and waveform inspection of classic synthetic speech, including Ralph, informed experiments with phonemes, pitch, timing and spectral balance. The current runtime generates its own audio rather than embedding reference recordings or an Apple speech engine.

## Engineering work represented

- Pronunciation: dictionary layers, local overrides, spelling rules, contextual reductions, numbers and apostrophes.
- Signal generation: harmonic excitation, formant targets, procedural consonants and a controllable B–F♯ identity layer.
- Continuity: integrated source phase, shaped releases, local gain trajectories and overlaps.
- Expression: phrase timing, question contours and scoped WPM, waits, yell and question stress.
- Desktop application: Swing controls, applied settings snapshots, pronunciation inspection, playback and export.
- Portability: a SwiftUI prototype sharing Java synthesis logic through TeaVM and JavaScriptCore.

## Decisions worth discussing

**Final D versus clicks.** Increasing D presence addressed weak endings, but abrupt closure/release/tail transitions created artifacts. Later revisions retained continuous voiced support and introduced bounded fades. A local clarity fix needed evaluation at its boundaries too.

**Source versus tract.** Source-model controls are separate from formant targets. This allows mechanical excitation experiments while preserving the resonances that distinguish vowels.

**Local versus global timing.** Scoped WPM should match the main rate control within its section, while a millisecond wait must remain exact. Command metadata and render checks make those different contracts explicit.

**Settings consistency.** Background generation uses applied settings rather than reading mutable Swing controls during rendering.

**Revising an experiment.** The OOD pure-UW replacement was replaced by a blended UH/UW target after feedback. The history records the attempted fix and the subsequent correction.

## Evidence and limits

Private source and diagnostic utilities, together with release notes and listening examples, document the progression. Older notes report development measurements that have not all been reproduced for this edition. EVALUATION.md distinguishes current checks from historical reports.

A successful render and bounded samples do not prove first-listen intelligibility. A next evaluation should ask unfamiliar listeners to transcribe randomized sentences without captions, then measure word errors and recurring phoneme confusions.

The iPhone interface remains a prototype pending an Apple SDK build and device tests. Optional desktop integrations and microphone recognition have separate setup requirements. No exact Ralph match or App Store readiness is claimed.

For a portfolio presentation, demonstrate one phrase, inspect its phonemes, compare a source setting, then show a scoped wait and question contour. Explain one successful change and one experiment that needed revision.

[← Project overview](README.md)

