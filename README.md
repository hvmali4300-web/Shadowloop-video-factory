# ShadowLoop Video Factory

Zero-cost prototype for producing vertical animated shorts with 2D and 3D scenes, English narration, captions, and optional background music.

## Current prototype

- Remotion animates original SVG scenes with five layered storybook backdrops and orbit, rise, squash-and-stretch, drift, and sparkle motions.
- Blender renders two low-poly mascot actions on a GitHub Actions CPU runner: a floating orbit and a bouncing hop.
- eSpeak NG creates offline English narration. FFmpeg can mix it with an original synthesized ambient music bed.
- An offline, rule-based planner turns a short brief into scene captions, motions, durations, and subtitles. It does not use an AI service.
- The workflow exports an MP4 and scene-timed SRT as the **shadowloop-short** artifact.

[Latest successful render: run #17](https://github.com/hvmali4300-web/Shadowloop-video-factory/actions/runs/50366069276) produced a 2.78 MB artifact in 2m40s. Open the run and download **shadowloop-short**. Artifacts expire according to GitHub’s retention setting.

## Change the story and render

1. Download [the starter archive](./shadowloop-video-factory-starter.zip) and extract it.
2. Edit input/story-brief.txt inside the shadowloop-video-factory folder. Put one short beat on each line. An optional first line beginning with # sets the title; lines beginning with // are comments.
3. To include a 3D mascot shot, prefix one beat with [3D] or [3D:orbit] for the orbit action, or [3D:hop] for the bounce. Only one 3D beat is supported.
4. Recreate the ZIP with the top-level shadowloop-video-factory/ folder included. Upload it to the repository root and commit the replacement of shadowloop-video-factory-starter.zip.
5. Open [Actions](https://github.com/hvmali4300-web/Shadowloop-video-factory/actions/workflows/render.yml), choose **Render ShadowLoop Short → Run workflow**, and leave **ambient_music** checked for background music. Uncheck it for narration only. Download **shadowloop-short** from the successful run.

The planner accepts 1–10 beats and up to 42 words per beat. It assigns motion using simple keywords, cycles through five scene compositions (center, left, close, right, and wide), and estimates scene durations at 4–15 seconds, so timings are approximate. Override a beat's framing by adding [view:center], [view:left], [view:close], [view:right], or [view:wide] to its text. Composition variety helps the scenes feel less repetitive, but it does not replace original scripts and artwork or guarantee YouTube monetization; see [YouTube's channel monetization policies](https://support.google.com/youtube/answer/1311392). Run npm run plan-story to generate scenes and npm run validate-story to check them.

## Technical notes

GitHub Actions installs Blender, FFmpeg, and eSpeak NG on a hosted CPU runner. Both 3D templates are rendered each time so either one can be selected by the story brief. The ambient bed is generated from sine waves with FFmpeg and uses no downloaded recording or extra package. No paid API or secret key is required.
