---
name: research-interview-transcript-minutes
description: Transcribe Chinese research interviews and lectures locally with quality gates, human-in-the-loop review of negations/numbers/names, uncertain-passage audio clips, and structured minutes. Use when the user provides interview or lecture audio and wants a transcript, polished transcript, or minutes.
---

# Chinese Research Interview Transcription & Minutes

## Inputs

- Audio file (any format ffmpeg can read) or a share link to one.
- Optional: speaker names, institution names, a glossary, and the user's own notes to align against.

## Pipeline

### 1. Prepare and verify audio

- Convert to 16 kHz mono WAV with ffmpeg.
- Verify with Python's `wave` module that `nframes > 0`. If it is 0, the recorder left a zero-length header: re-mux with ffmpeg (`-c:a pcm_s16le -ar 16000 -ac 1`) and keep the original as backup. Do not trust `ffprobe` duration alone.

### 2. Transcribe locally

- Default: sherpa-onnx Paraformer int8 + silero VAD, chunked with resume support. Fully local; never upload interview audio to a third-party transcription site.
- English audio: use an English ASR model instead of the Chinese pipeline.

### 3. Quality gate (mandatory)

- Compare transcript size to audio length: expect roughly 1 KB of Chinese text per minute of speech.
- If output is far below that, or speed is implausibly high (>100x realtime), assume silent VAD failure. Re-run with fixed 25-second window decoding without VAD, then re-check size.
- Report which path produced the final transcript.

### 4. Human-in-the-loop review

Work through `templates/review-checklist.md`. In priority order:

1. Negations — a flipped 不/没 reverses meaning.
2. Numbers, dates, percentages.
3. Proper names, institutions, book and paper titles.
4. Direct quotes attributed to the speaker.

Resolve from context, the speaker's slides, or the user's notes where possible. Anything still uncertain stays marked; do not guess.

### 5. Uncertain-passage clips

For each unresolved passage, clip 45–60 seconds of original audio centered on it, named with the original timestamp (e.g. `uncertain_00-42-15.wav`), and list it with the surrounding transcript context so the user can verify by ear.

### 6. Deliverables

- **Polished transcript**: speaker's formal language and terminology preserved; transcription errors fixed; unresolved spots marked.
- **Minutes**: open with an overall framework table; each section leads with its main claim, then evidence; written register, minimal colloquialism; representative direct quotes kept and marked as quotes.
- **Unresolved list**: every marked passage with timestamp and clip reference.
- Digressions and Q&A tangents go to an appendix, flagged as such — not deleted, not mixed into the main argument.

## Rules

- Never present raw ASR output as a finished transcript.
- Never silently drop audio that failed to transcribe; the size gate exists to catch exactly that.
- Keep fact, speaker opinion, and editor inference visibly separate in minutes.
