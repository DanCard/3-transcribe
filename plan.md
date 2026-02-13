# Plan: Meeting Audio Transcription

## Approach
Copy and adapt the **proven working script** from `transcribe/test-gemini/transcribe_diarize.py` (Whisper large-v3 + Pyannote diarization-3.1). No venv — use system Python directly.

## What needs to happen

### 1. Install `openai-whisper` system-wide
- It's the only missing dependency. PyTorch+ROCm, pyannote, ffmpeg are all already installed.
- `pip3 install openai-whisper`

### 2. Copy and clean up the script
- Copy `transcribe/test-gemini/transcribe_diarize.py` → `3-transcribe/transcribe.py`
- Remove the hardcoded HF_TOKEN (line 13 has it in plaintext — use env var only)
- Keep all the good parts: caching, ROCm env setup, preprocessing, merge logic
- No other changes needed — the script is solid

### 3. Test
- Run on a short audio clip to verify whisper + pyannote + ROCm all work together with system Python
- `HSA_OVERRIDE_GFX_VERSION=11.5.1 python3 transcribe.py <audio_file> --output-dir ./output`

## Key files
- **Source**: `/home/dcar/projects/dtu/transcribe/test-gemini/transcribe_diarize.py` (272 lines, proven working)
- **Target**: `/home/dcar/projects/dtu/3-transcribe/transcribe.py`

## How it works (for reference)
1. FFmpeg converts input audio → 16kHz mono WAV
2. Whisper large-v3 transcribes with word-level timestamps (~60s for 3min audio)
3. Pyannote diarizes speakers (~14s for 3min audio)
4. Merge step assigns speaker labels to each transcript segment by overlap
5. Outputs `.txt` (human-readable) and `.json` (structured)
6. Intermediate results are cached so reruns skip completed steps

## Environment requirements
- `HSA_OVERRIDE_GFX_VERSION=11.5.1` (script sets this automatically)
- `TORCH_ROCM_AOTRITON_ENABLE_EXPERIMENTAL=1` (script sets this automatically)
- `HF_TOKEN` env var for pyannote model access

## Verification
1. `pip3 install openai-whisper` succeeds
2. `python3 -c "import whisper; print('ok')"` works
3. Run on a short test audio file and confirm `.txt` + `.json` output with speaker labels
