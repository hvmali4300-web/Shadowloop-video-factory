# ShadowLoop Video Factory — Phase 1

A lightweight YouTube Shorts renderer. It turns the captions and illustrated scenes in `src/story.ts` into a vertical MP4 with gentle camera motion, on-screen captions, English narration, and an SRT subtitle file.

## Zero-cost design

- Author and store the project in GitHub.
- Trigger rendering manually with GitHub Actions.
- Generate offline English narration with eSpeak NG, render with Remotion, and mux the audio with FFmpeg on a GitHub-hosted CPU runner.
- Download the MP4 from the workflow's Artifacts section.
- Use Android Chrome for repository editing and workflow control.

Narration is synthesized locally on the runner; no API key or paid service is used. eSpeak NG is compact and reliable, but its voice sounds synthetic. It is GPL-3.0-or-later software; see the [project licence](https://github.com/espeak-ng/espeak-ng/blob/master/COPYING) and assess GPL obligations for your distribution/use. This project does **not** generate AI images, clone voices, or upload to YouTube automatically. Add your own original/appropriately licensed scene images first.

## Repository setup

The project is included in `shadowloop-video-factory-starter.zip` in the ShadowLoop repository. Keep the repository public during this Phase 1 work, as requested; the source and assets are visible to everyone.

Upload the contents of this folder to the repository root, preserving the directory structure.

## Replace the sample scenes

Replace the SVG files in `public/scenes/` with your own vertical or square images. Keep the filenames, or update `src/story.ts` to match your filenames.

Recommended image:
- 9:16 portrait composition, or crop-safe 4:5 / square
- Main character kept near the centre
- No important text near the edges
- Use original artwork or assets whose licence permits your intended use

Edit `src/story.ts` to change scene captions, order, and duration. Each caption is spoken during that scene and is written to `out/shadowloop.srt` using the same scene boundaries. Narration is padded with silence to each scene's duration, so very long captions may be cut off when the next scene starts; keep each caption concise.

## Render from Android

1. Open the repository in Chrome.
2. Select **Actions**.
3. Open **Render ShadowLoop Short**.
4. Tap **Run workflow** → **Run workflow**.
5. Wait for the run to finish.
6. Open the successful run, scroll to **Artifacts**, and download `shadowloop-short`.
7. Extract the ZIP on Android to access `shadowloop.mp4` and `shadowloop.srt`.

The workflow is manual-only so it does not consume runner minutes on every edit.

## Local development

Requires Node.js 22+, FFmpeg, and eSpeak NG. On Ubuntu, install FFmpeg and eSpeak NG with `sudo apt-get install ffmpeg espeak-ng`.

```bash
npm install
npm run preview
npm run render
```

## Current limits

- Image-based motion only (slow zoom/pan and fades); it does not create true frame-by-frame animation.
- No automatic image generation, voice cloning, or YouTube upload.
- eSpeak NG's English voice is clearly intelligible but less natural than neural TTS.
- Subtitles use scene-level timing, not word-by-word timing.
- The GitHub Actions workflow uses CPU rendering. Keep the first videos short and use the included 720×1280 output.
- GitHub's included usage and policies can change. Check your account's Actions/Codespaces usage before relying on it.

## Next development milestones

1. Review the first narrated MP4 and SRT from GitHub Actions.
2. Add optional background music with rights checks.
3. Add word-level subtitle timing and a scene validation step.
4. Add a script-to-scene JSON workflow.
5. Consider YouTube upload only after a manual review gate is working.
