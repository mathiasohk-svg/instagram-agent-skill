---
name: breakdown
description: Breaks down a short-form video (Instagram Reel, TikTok, YouTube Short, or a local file) into its hook, every beat with timestamps, the on-screen text, the spoken lines and the call to action, then says how to remake it for the user's niche. Downloads with yt-dlp, pulls frames with ffmpeg and reads them. Requires: Claude Code on a computer, yt-dlp and ffmpeg. Use for "/breakdown", "break this reel down", "what's the structure of this video", "how did they make this", "steal this format".
argument-hint: "[reel link or video file]"
---

# /breakdown

Turn one video into a written breakdown someone could remake shot for shot: what is on screen, what is said, and when. Describe what you see. Never guess at a frame you didn't look at.

## 1. Check the tools

Run `yt-dlp --version` and `ffmpeg -version`.

- Missing on a Mac: `brew install yt-dlp ffmpeg`. No Homebrew: send them to https://brew.sh first.
- Missing on Windows: `winget install yt-dlp.yt-dlp Gyan.FFmpeg`.
- On claude.ai or a phone there is no terminal. Say this skill needs Claude Code on a computer and stop.

## 2. Get the video

Ask for a link or a file path if they didn't give one.

Make a new folder for it, `breakdowns/<id>/`, where `<id>` is the shortcode from the link or the file name.

For a link:

```
yt-dlp -f "bv*+ba/b" --merge-output-format mp4 --write-info-json -o "breakdowns/<id>/video.%(ext)s" "<link>"
```

- A login or 403 error: update yt-dlp first (`brew upgrade yt-dlp` or `pip install -U yt-dlp`) and try once more. If it still fails, ask them to save the video and give you the file. Don't try other people's cookies or workarounds.
- Private accounts won't download. Say so.

From the `.info.json`, keep the creator, the caption and the upload date. Don't keep anything else about the creator.

## 3. Pull the evidence

Get the length: `ffprobe -v error -show_entries format=duration -of csv=p=0 video.mp4`.

Frames, two per second for videos under a minute, one per second up to three minutes, capped at 60:

```
ffmpeg -i video.mp4 -vf "fps=2,scale=540:-1" breakdowns/<id>/frames/%03d.jpg
```

Frame `n` is at `(n - 1) / fps` seconds. Look at every frame. Fast cuts hide between frames, so if two neighbours look unrelated, pull the frames between them at 6 per second for that second.

Speech: if `whisper` or `whisperx` is installed, transcribe `video.mp4` with word timestamps. If neither is, say the breakdown has no transcript and work from on-screen text. Many reels have no voice at all; that is a finding, not a gap.

## 4. Write the breakdown

Save it to `breakdowns/<id>/breakdown.md` and show it:

```
# <creator> · <length> s

## Hook (0:00–0:0X)
What's on screen, the exact text, the first spoken line, and why it stops the scroll.

## Beats
| Time | On screen | Text | Said |
|------|-----------|------|------|
| 0:02 | ... | ... | ... |

## CTA
The exact ask, where it sits, and what they get (keyword, link, follow).

## Format
Footage, text style and position, transitions, pace (seconds per beat), music and sound.
```

Then a short section, **Remake it**: the same structure filled with the user's own topic. Ask for their niche if you don't know it. Change the words and the items, keep the skeleton.

## Rules

- Quote on-screen text exactly. If a frame is too blurry to read, say "unreadable" and give the time.
- Timestamps come from frame numbers or the transcript, never from estimates.
- Don't reproduce the creator's whole script in the remake. Borrow the structure, not the wording.
- Don't post, repost or share the downloaded video. It is for study only. Delete the `frames/` folder when they're done if they ask.
