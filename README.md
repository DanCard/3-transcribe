# Meeting Transcription Pipeline

Whisper large-v3 (transcription) + Pyannote diarization-3.1 (speaker identification), both running on GPU (AMD Strix Halo gfx1151).

## Scripts

| Script | Location | Purpose |
|--------|----------|---------|
| `transcribe.py` | `~/bin/transcribe.py` | Transcribe + diarize an audio file → `.txt` + `.json` |
| `summarize.sh` | `~/bin/summarize.sh` | Generate detailed meeting notes from a transcript via local llama-server |
| `signal-record.sh` | `~/bin/signal-record.sh` | Record Signal calls (isolates audio via PipeWire virtual sink) |
| `batch-transcribe.sh` | `~/projects/dtu/audio-record/batch-transcribe.sh` | Batch-run transcribe.py on all pending recordings |

## Usage

```bash
# Transcribe a recording
transcribe.py meeting.m4a --output-dir ./output

# Summarize the transcript (requires llama-server running)
summarize.sh output/meeting.m4a.txt meeting-notes.md

# Record a Signal call
signal-record.sh exec-call-friday    # produces exec-call-friday-YYYYMMDD-HHMMSS.m4a
```

## Output files

For each input `meeting.m4a`, transcribe.py produces:
- `meeting.m4a.txt` — human-readable transcript with timestamps and speaker labels
- `meeting.m4a.json` — structured JSON with start/end/speaker/text per segment
- `meeting.m4a.tmp.wav.whisper.json` — cached Whisper segments (reused on rerun)
- `meeting.m4a.tmp.wav.diarize.json` — cached diarization (reused on rerun)

## Performance (60s audio)

| Stage | Time |
|-------|------|
| Whisper transcription | ~37s |
| Pyannote diarization | ~5s |
| Total | ~42s |

Longer recordings scale roughly linearly. A 2h meeting takes ~1h to process.

## ROCm / GPU Setup

PyTorch nightly (2.11.0.dev20260103+rocm7.1) bundles its own MIOpen library which **lacks gfx11xx (RDNA 3.5) support entirely**. The system's `amdrocm` 7.11 packages provide a MIOpen with gfx1151 kernels.

The script handles this transparently via self-re-exec:

1. Before importing torch, it sets `LD_PRELOAD=/opt/rocm/core-7.11/lib/libMIOpen.so.1.0` plus supporting env vars (`LD_LIBRARY_PATH`, `MIOPEN_SYSTEM_DB_PATH`, `CPATH`)
2. Calls `os.execvp()` to restart itself with the preloaded library
3. On second invocation, the LD_PRELOAD check passes and normal execution continues
4. Uses `os._exit(0)` at the end to avoid "corrupted fastbins" crash from mixed ROCm library versions

### Required environment

| Variable | Value | Set by |
|----------|-------|--------|
| `HF_TOKEN` | Hugging Face token (pyannote model access) | `~/.bashrc` |
| `HSA_OVERRIDE_GFX_VERSION` | `11.5.1` | script (auto) |
| `TORCH_ROCM_AOTRITON_ENABLE_EXPERIMENTAL` | `1` | script (auto) |
| `LD_PRELOAD` | `/opt/rocm/core-7.11/lib/libMIOpen.so.1.0` | script (auto) |

### Pinned package versions

These exact versions are known to work together. Upgrading torch nightly can break torchcodec ABI compatibility.

```
torch==2.11.0.dev20260103+rocm7.1
torchvision==0.25.0.dev20260104+rocm7.1
torchaudio==2.10.0.dev20260104+rocm7.1
torchcodec==0.10.0
openai-whisper
pyannote.audio
```

Install from PyTorch nightly ROCm index:
```bash
pip3 install --break-system-packages \
  "torch==2.11.0.dev20260103+rocm7.1" \
  "torchvision==0.25.0.dev20260104+rocm7.1" \
  "torchaudio==2.10.0.dev20260104+rocm7.1" \
  --index-url https://download.pytorch.org/whl/nightly/rocm7.1

pip3 install --break-system-packages torchcodec openai-whisper pyannote.audio
```

## Recording status

See `~/projects/dtu/audio-record/STATUS.md` for tracking which recordings have been transcribed/summarized.
