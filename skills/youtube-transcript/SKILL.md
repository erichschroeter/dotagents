---
name: youtube-transcript
description: Extract transcripts from YouTube videos. Use when the user asks for a transcript, subtitles, or captions of a YouTube video and provides a YouTube URL (youtube.com/watch?v=, youtu.be/, or similar). Supports output with or without timestamps.
---

# YouTube Transcript

Extract YouTube captions using youtube-transcript-api, or transcribe downloaded audio with Whisper when captions cannot be downloaded.

## Usage

Run the script with a YouTube URL or video ID:

```bash
uv run scripts/get_transcript.py "VIDEO_URL_OR_ID"
```

With timestamps:

```bash
uv run scripts/get_transcript.py "VIDEO_URL_OR_ID" --timestamps
```

### Fallback: captions unavailable or download refused

If caption retrieval fails (for example, captions are disabled, missing, or blocked), download the audio with `yt-dlp` and transcribe it locally with Whisper. Do not retry caption retrieval indefinitely.

Requires `uv` and `ffmpeg` on `PATH`. Whisper downloads the `turbo` model on first use; transcription can take substantial time and memory, especially on CPU.

Replace `VIDEO_URL` with the full YouTube URL (construct it from the video ID if needed):

```bash
work_dir="$(mktemp -d)"
uvx yt-dlp "VIDEO_URL" -x --audio-format wav -o "$work_dir/audio.%(ext)s"
uvx --from openai-whisper whisper "$work_dir/audio.wav" --model turbo --output_format srt --output_dir "$work_dir"
```

- Run Whisper only after the audio download succeeds. If downloading or transcription fails, report the error; do not claim a transcript was retrieved.
- Read `$work_dir/audio.srt`. For plain text, remove SRT cue numbers and time ranges, then join the spoken text into paragraphs. For timestamps, use each cue's start time in the existing `[MM:SS]` or `[HH:MM:SS]` format.
- Preserve the transcribed words; do not summarize, correct, or invent speech. Identify the result as a Whisper-generated transcript, not downloaded captions.
- Save the final transcript using the output rules below. After verifying it was saved, remove only the temporary files created by this fallback.

## Defaults

- **Without timestamps** (default): Plain text, one line per caption segment
- **With timestamps**: `[MM:SS] text` format (or `[HH:MM:SS]` for longer videos)

## Supported URL Formats

- `https://www.youtube.com/watch?v=VIDEO_ID`
- `https://youtu.be/VIDEO_ID`
- `https://youtube.com/embed/VIDEO_ID`
- Raw video ID (11 characters)

## Output

- CRITICAL: YOU MUST NEVER MODIFY THE RETURNED TRANSCRIPT
- If the transcript is without timestamps, you SHOULD clean it up so that it is arranged by complete paragraphs and the lines don't cut in the middle of sentences.
- If you were asked to save the transcript to a specific file, save it to the requested file.
- If no output file was specified, use the YouTube video ID with a `-transcript.txt` suffix.

## Notes

- Fetches auto-generated or manually added captions (whichever is available)
- Falls back to auto-generated captions if manual ones aren't available
- Uses local Whisper transcription when captions cannot be downloaded; the audio must still be downloadable
