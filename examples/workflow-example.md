# Worked Example: Catching a Silent VAD Failure

A 164-minute lecture recording was transcribed with the default VAD pipeline.

- First pass output: about 24 KB of text.
- Expected size at ~1 KB/minute: roughly 160 KB.
- Reported speed was implausibly high, a second symptom of the same failure.

The size gate rejected the result. Diagnosis: silero VAD detected almost no speech in this recording (recording-device / noise-reduction characteristics differ between sessions; the same setup worked on other lectures).

Fix: re-run with fixed 25-second window decoding, no VAD. Output size returned to the expected range, and the transcript passed the review checklist stage.

Lesson encoded in this skill: **a finished-looking transcript can silently cover a fraction of the audio. Always gate on output size before review.**
