---
name: audio-transcription
description: "Transcribe audio files (MP3, WAV, M4A) to text or SRT subtitles using OpenAI Whisper locally. Use when the user uploads an audio file, asks for transcription, speech-to-text, subtitles, captions, or converting a voice memo to text."
---

# Audio Transcription

## Core Workflow

1. **Verify dependencies**:
   ```bash
   ffmpeg -version && python -c "import whisper; print('Whisper OK')"
   ```
   If missing: `pip install openai-whisper` and install FFmpeg for the platform.
2. **Run transcription**:
   ```bash
   python scripts/transcribe_audio.py audio.mp3
   ```
3. **Generate SRT subtitles** (if requested):
   ```bash
   python scripts/transcribe_audio.py audio.mp3 --output subtitles.srt
   ```
4. **Verify output**: Confirm the output file exists and contains text.
   ```bash
   head -20 audio_transcription.txt
   ```

### Options

| Flag | Description | Default |
|------|-------------|---------|
| `--model` | Whisper model size (`tiny`, `base`, `small`, `medium`, `large`) | `base` |
| `--language` | Language code (e.g., `en`, `es`, `fr`) | auto-detect |
| `--device` | `cpu`, `cuda`, or `auto` | `auto` |

### Expected Output

Plain text:
```
Hello and welcome to the presentation. Today we'll cover three topics...
```

SRT format:
```
1
00:00:00,000 --> 00:00:03,500
Hello and welcome to the presentation.
```

### Troubleshooting

- **FFmpeg not found**: Install via `brew install ffmpeg` (macOS), `apt install ffmpeg` (Linux), or `choco install ffmpeg` (Windows).
- **CUDA out of memory**: Use `--device cpu` or a smaller model (`--model tiny`).
- **Unsupported codec**: Convert first with `ffmpeg -i input.ogg -ar 16000 output.wav`.

## Bundled Resources

- `scripts/transcribe_audio.py`: CLI tool for audio transcription with Whisper.
- `references/whisper_guide.md`: Complete Whisper usage guide.
- `references/audio_formats.md`: Supported formats and preprocessing.
- `references/subtitles_guide.md`: SRT subtitle generation and formatting.
