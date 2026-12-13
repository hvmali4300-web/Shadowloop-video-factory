# ShadowLoop Video Factory

ShadowLoop is a zero-cost prototype for producing vertical animated shorts with 2D and 3D scenes, English narration, captions, and MP4 export.

## Current prototype

- Remotion animates original SVG scenes with orbit, rise, squash-and-stretch, drift, and sparkle motions.
- Blender creates one low-poly 3D mascot shot with a camera arc on the GitHub Actions CPU runner; FFmpeg encodes its PNG frames.
- eSpeak NG creates offline English narration, and FFmpeg mixes it into the video.
- An offline, rule-based story planner turns a short brief into scene captions, motions, durations, and subtitles. It does not use an AI service.
- The workflow exports an MP4 and scene-timed SRT as the **shadowloop-short** artifact.

[Latest successful render: run #14](https://github.com/hvmali4300-web/Shadowloop-video-factory/actions/runs/49149639935). Download the **shadowloop-short** artifact from the run page. Artifacts expire after GitHub’s retention period.

## Change the story and render

1. Download the starter archive from this repository.
2. Extract it and edit `input/story-brief.txt` inside the `shadowloop-video-factory` folder. Put one short beat on each line. An optional first line beginning with `# ` sets the title. Lines beginning with `//` are comments.
3. To include the 3D mascot shot, add `[3D]` to one beat. The planner removes the tag from the caption and assigns that beat to the Blender clip. The current template supports at most one 3D beat.
4. Replace the repository’s `shadowloop-video-factory-starter.zip` with the updated archive, keeping the top-level `shadowloop-video-factory/` folder inside the ZIP.
5. Open **Actions → Render ShadowLoop Short → Run workflow**. When it succeeds, open the run and download the **shadowloop-short** artifact.

The planner accepts 1–10 beats and up to 42 words per beat. It assigns motion from simple keywords and estimates each scene at 4–15 seconds; the timing is approximate. Locally, run `npm run plan-story` to preview generated scenes and `npm run validate-story` to check the result before rendering.

## Technical notes

The Actions workflow manually installs Blender, FFmpeg, and eSpeak NG on a GitHub-hosted CPU runner. Remotion renders the 2D composition and subtitles; FFmpeg combines it with the Blender clip and narration. No paid API or secret key is required.
