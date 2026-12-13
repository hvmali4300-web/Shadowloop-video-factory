# ShadowLoop Video Factory

Zero-cost prototype for producing vertical animated shorts with 2D and 3D scenes, English narration, captions, and MP4 export.

## Current prototype

- Remotion animates original SVG scenes with orbit, rise, squash-and-stretch, drift, and sparkle motions over five layered storybook backdrops.
- Blender renders a low-poly 3D mascot shot with a camera arc on a GitHub Actions CPU runner; FFmpeg encodes its frames.
- eSpeak NG creates offline English narration, mixed into the video with FFmpeg.
- An offline, rule-based planner turns a short brief into scene captions, motions, durations, and subtitles. It does not use an AI service.
- The workflow exports an MP4 and scene-timed SRT as the **shadowloop-short** artifact.

[Latest successful render: run #15](https://github.com/hvmali4300-web/Shadowloop-video-factory/actions/runs/49151567262) produced a 2.48 MB artifact. Open the run and download **shadowloop-short**. Artifacts expire according to GitHub’s retention setting.

## Change the story and render

1. Download [the starter archive](./shadowloop-video-factory-starter.zip) and extract it.
2. Edit `input/story-brief.txt` inside the `shadowloop-video-factory` folder. Put one short beat on each line. An optional first line beginning with `# ` sets the title; lines beginning with `//` are comments.
3. To include the 3D mascot shot, prefix one beat with `[3D]`. Only one 3D beat is supported.
4. Recreate the ZIP with the top-level `shadowloop-video-factory/` folder included. Upload it to the repository root and commit the replacement of `shadowloop-video-factory-starter.zip`.
5. Open [Actions](https://github.com/hvmali4300-web/Shadowloop-video-factory/actions/workflows/render.yml), choose **Render ShadowLoop Short → Run workflow**, then download **shadowloop-short** from the successful run.

The planner accepts 1–10 beats and up to 42 words per beat. It assigns motion using simple keywords and estimates scene durations at 4–15 seconds, so timings are approximate. Run `npm run plan-story` to generate scenes and `npm run validate-story` to check them.

## Technical notes

GitHub Actions installs Blender, FFmpeg, and eSpeak NG on a hosted CPU runner. Remotion renders the 2D composition and subtitles; FFmpeg combines that result with the Blender clip and narration. No paid API or secret key is required.
