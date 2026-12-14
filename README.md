# research-interview-transcript-minutes

A reusable Codex skill for high-accuracy Chinese research interview transcription, human-in-the-loop review, timestamp calibration, and transcript-to-minutes workflows.

中文研究访谈与讲座录音转写工作流：本地转写、质量闸门、存疑原音复核、润色稿与结构化纪要。

## Why this exists

Chinese academic interviews and lectures are hard to transcribe well with a single pass:

- A voice-activity detector can silently miss most of the speech on some recordings, producing a transcript that looks "finished" but covers only a fraction of the audio.
- Homophones, proper names, numbers, and negations are exactly the errors that change meaning in research material — and exactly the errors ASR makes most.
- A raw transcript is not yet usable research material. Researchers need a polished transcript, structured minutes, and an explicit list of passages that still need a human ear.

This skill encodes a workflow that treats transcription as a quality-controlled pipeline, not a one-shot conversion.

## Workflow

1. **Prepare audio.** Convert to 16 kHz mono WAV. Verify the WAV header actually reports frames (`nframes > 0`); recorders sometimes leave zero-length headers that make tools output empty transcripts while `ffprobe` still reports a duration.
2. **Transcribe locally.** Default engine: sherpa-onnx Paraformer (int8) with silero VAD segmentation — fully local, no audio uploaded to third-party services. On a 2-core CPU this runs at roughly 15x realtime (a 2.5-hour lecture in about 10 minutes).
3. **Quality gate: output size.** Check transcript size against audio length (roughly 1 KB of Chinese text per minute of speech). If the output is far smaller — or the reported speed is implausibly high — VAD has likely failed silently. Re-run with fixed-window decoding (25-second windows, no VAD) instead of trusting the first pass.
4. **Human-in-the-loop review.** Never deliver raw ASR as final. Check, in order: negations （不/没/无）, numbers and dates, proper names and institutions, and quoted claims. Mark anything uncertain rather than guessing.
5. **Uncertain-passage clips.** For passages that cannot be resolved from context, clip 45–60 seconds of original audio around each one, named with its timestamp, so a human can verify by ear in minutes instead of re-listening to hours.
6. **Deliverables.** Produce (a) a polished transcript that preserves the speaker's formal language and terminology, (b) structured minutes that open with an overall framework and lead each section with its main claim, and (c) an explicit list of unresolved passages. Digressions go to an appendix, flagged, not silently deleted.

## Repository contents

- `SKILL.md` — the Codex skill itself: instructions an agent follows to run this workflow.
- `templates/review-checklist.md` — the human review checklist (negations, numbers, names, quotes).
- `templates/minutes-template.md` — structure for transcript-to-minutes conversion.
- `examples/workflow-example.md` — a worked example of the quality gate catching a silent VAD failure.

## Principles

- **Local first.** Interview audio is sensitive research material; transcription runs on the user's own machine.
- **Fail loudly.** Every stage has a check that can reject its output (frame count, output size, review checklist). A short transcript is a bug report, not a result.
- **Uncertainty is data.** Unresolved passages are listed and clipped, never smoothed over.
- **The speaker's words stay the speaker's.** Polishing fixes transcription errors; it does not rewrite arguments into the editor's voice.

## License

MIT. See `LICENSE`.
