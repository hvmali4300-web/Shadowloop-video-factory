# ShadowLoop Video Factory

ShadowLoop is a zero-cost prototype for producing vertical animated shorts with 2D and 3D scenes, English narration, captions, and MP4 export.

## Current prototype

- Remotion animates original SVG scenes with distinct orbit, rise, squash-and-stretch, drift, and sparkle motions.
- Blender creates one low-poly 3D mascot shot with a camera arc on the GitHub Actions CPU runner; FFmpeg encodes its PNG frames.
- eSpeak NG creates offline English narration, and FFmpeg mixes it into the video.
- The workflow exports an MP4 and scene-timed SRT as the **shadowloop-short** artifact.

[The latest successful render is run #13](https://github.com/hvmali4300-web/Shadowloop-video-factory/actions/runs/49146700732). Download its **shadowloop-short** artifact from the run page. Artifacts expire after the workflow retention period.

## Edit and render a story

Edit **shadowloop-video-factory/src/story.json** in the starter archive to change the title, captions, order, duration, motion, and scene asset. Run **npm run validate-story** to check it. Each scene duration must be 1–15 whole seconds. The Actions workflow generates and checks the Blender clip before rendering the short.

Open **Actions → Render ShadowLoop Short → Run workflow** to render. The repository is public; no paid API or secret key is needed. See the detailed setup guide in [shadowloop-video-factory-starter.zip](./shadowloop-video-factory-starter.zip).

## Limits and next work

This is an early sample, not a complete story-to-animation system. It has one scripted 3D shot and simple 2D motion; it does not generate AI images, create full 3D character rigs, clone voices, or upload to YouTube. The voice is synthetic, and subtitles use scene-level timing. CPU rendering is suitable for this short sample; more detailed scenes may take longer.

Next: map story beats into scenes automatically and create more reusable 3D shot templates.
