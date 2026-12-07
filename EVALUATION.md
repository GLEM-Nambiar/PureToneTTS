# Validation — 8.9.14

- Desktop application and diagnostic sources compile.
- CheckSingleQuestion verifies single-word classification, continuous rising pitch, the unchanged question endpoint, sustained-sound pitch movement, and valid PCM in both renderers.
- CheckQuestionContour passes for the retained multiword contour.
- CheckQuestionStress passes for manual scopes, nested WPM/wait/yell, pitch endpoints and both-engine rendering.
- The iPhone engine was rebuilt with TeaVM 0.16.0. This environment lacks JDK release-symbol files, so this build used Java 17 source/target flags rather than --release. The distributed Maven configuration remains unchanged apart from its app version.
- Single-word desktop/mobile comparisons pass for Yes, Hmm, HMMMM and Really in both renderers; maximum observed sample difference is 2/32768 with identical durations.

The retained private package includes a mobile regression log. It compares all nine reference phrases with the prior release and checks exact waits, scoped WPM, yell, question stress and input limits.

Native iOS compilation and physical-device playback remain unverified. Audio previews are generated samples, not a perceptual listener study. Optional desktop JSyn/JG2P integrations were not separately tested.

These are recorded checks from the 8.9.14 package, not a new test run performed for this public showcase.

[← Project overview](README.md)
