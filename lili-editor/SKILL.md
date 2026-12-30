---
name: lili-editor
description: Edit talking videos from raw clips with the video-use skill - cut fillers, pauses, mistakes and repeated takes, match colour, even the sound, add bold short subtitles, no animations. Use when the user says "lili editor" or "/lili-editor", or attaches video clips or a folder of clips and asks to edit them into a video.
---

# Lili Editor

Edit the user's clips with the video-use skill: https://github.com/browser-use/video-use

"lili editor" means this skill, not the separate `lili` skill.

## My video

Take these from the user's message. Use the default for anything missing, and state the defaults in the plan instead of asking about each one.

| Setting | Default |
| --- | --- |
| Clips | The attached files, or the videos in the folder the user names. Ask if there are none. |
| Type | YouTube talking video |
| Length | About 120 seconds |
| Shape | Same as the clips: wide 16:9 or vertical 9:16 |
| Must keep | You decide, and list the moments in the plan |

## Setup

1. If video-use isn't installed (`~/Developer/video-use`, linked at `~/.claude/skills/video-use`), follow its `install.md` first. Then read its `SKILL.md` and helper scripts.
2. Check for a saved ElevenLabs API key without printing it: `ELEVENLABS_API_KEY` in the environment, in `~/Developer/video-use/.env`, or in `.env` in the clips folder.
3. If there is no key, offer both choices: open the `.env` file so the user can add the key themselves, or transcribe on this Mac with Whisper (no key needed). Never ask for the key in chat.

## Cutting

Remove filler words, long pauses, mistakes and repeated takes. Keep the best take of each part. Never cut in the middle of a word, and keep the pace natural.

## Colour

Fix brightness, contrast and colour so all clips match. Keep skin tones natural. If a clip has a phone or screen recording beside the camera, grade only the camera side.

## Sound

Keep the volume even through the whole video. Add tiny fades (30 ms) at each cut so there are no clicks.

## Subtitles

Add bold, short subtitles in the language the user speaks, matched to their words. Keep them easy to read on a phone, away from the bottom edge, and off faces and screen recordings.

## No animations

Skip the animation part of video-use. Don't add animated titles, moving graphics or overlays, and don't install HyperFrames, Remotion or Manim.

## Memory

Save the plan, choices and unfinished work in `edit/project.md`, inside the clips folder. If that file already exists, read it first and tell the user where you stopped.

## How to work

1. Look at the clips, then show a short, simple plan.
2. Wait for the user's OK before cutting.
3. Make `edit/preview.mp4` and check every cut, the sound and the subtitles.
4. Fix any problems, then show the user the preview.
5. Make `edit/final.mp4` only after the user approves the preview.

Never change or delete the original clips.

## Learned from earlier edits

- **Local Whisper:** use `mlx-whisper` in `~/.venvs/video-edit`, saving Scribe-shaped JSON in `edit/transcripts/` so the video-use helpers can read it. Whisper hides "um"s and its word times can be off by up to 0.5 s. Set cut points from the waveform or spectrogram, then transcribe the cut audio again to confirm that no words were clipped or lost. Time subtitles to the real speech too.
- **Misheard words:** compare uncertain words with what the screen shows at that moment, and correct product names in the subtitles.
- **Subtitles without libass:** if `ffmpeg -filters` lists no `subtitles` filter, video-use's subtitle step fails. Draw plain text images with PIL and overlay them last.
- **Sync over many cuts:** build the soundtrack as one uncompressed file cut on exact frames, then join it to the video. Joining separately encoded AAC pieces can drift.
- **Subtitle breaks:** split lines by meaning, and join any that show for less than about 0.45 s.
- **Loudness:** aim for about -14 LUFS with peaks below -1 dB. You can measure sound but not hear it, so ask the user to listen, and give the times of the busiest cuts.
- **Claims:** point out facts said in the video that you haven't checked, so the user can confirm them before publishing.
- **Working example:** if the user has a finished edit, its `edit/scripts/` folder is a good starting point. Those scripts contain that video's clip names, cut times and layout, so adapt copies and leave the originals alone.
