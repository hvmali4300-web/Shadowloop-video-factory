# ShadowLoop Video Factory

ShadowLoop is a small, zero-cost prototype for producing vertical animated shorts with 2D and 3D scenes, English narration, captions, and an MP4 export.

## Current prototype

- Remotion animates original SVG scenes and assembles the video.
- One scene is rendered as an original low-poly 3D mascot by Blender on the GitHub Actions CPU runner. FFmpeg converts its PNG frames to MP4.
- eSpeak NG generates offline English narration; FFmpeg mixes the narration into the final video.
- The workflow exports an MP4 and scene-timed SRT subtitles as the **shadowloop-short** artifact.

[The latest successful render is run #11](https://github.com/hvmali4300-web/Shadowloop-video-factory/actions/runs/49144411334). Download its **shadowloop-short** artifact from the run page. Artifacts expire after the workflow retention period.

## Run it

Open **Actions → Render ShadowLoop Short → Run workflow**. The repository is public; no paid API or secret key is needed. See the detailed setup guide in [shadowloop-video-factory-starter.zip](./shadowloop-video-factory-starter.zip).

## Limits and next work

This is an early sample, not a complete story-to-animation system. It has one scripted 3D shot and simple 2D motion; it does not generate AI images, create full 3D character rigs, clone voices, or upload videos to YouTube. The voice is synthetic, and subtitle timing is scene-level. CPU rendering is suitable for this short sample; larger or more detailed 3D scenes may take much longer.

Next: improve reusable 2D/3D animation templates, accept validated story input, and measure render time as scenes grow.
