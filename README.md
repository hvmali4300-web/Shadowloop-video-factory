# ShadowLoop Video Factory

ShadowLoop is being built to create short animated stories in **2D and 3D**, with English narration, captions, and a vertical MP4 export.

## Current working version

The current prototype adds an original, frame-animated 2D SVG character to the existing Remotion scenes. Remotion renders the video; eSpeak NG generates offline English narration; FFmpeg combines audio and video. Captions are also exported as an SRT file.

The GitHub Actions render succeeded in [run #6](https://github.com/hvmali4300-web/Shadowloop-video-factory/actions/runs/49137728652). Download the shadowloop-short artifact there for the MP4 and subtitles. The artifact expires according to GitHub's retention period.

## Zero-cost approach

- Use Remotion for 2D animation and final video assembly.
- Add Blender for simple scripted 3D scenes in a later step. Its CPU render speed must be measured before using it for full videos.
- Keep narration offline with eSpeak NG; no paid API or secret key is needed.
- Render manually through GitHub Actions while the repository remains public.

## Current limits

The 2D character is a prototype, not a full character rig or an automatic story-to-scene system. **3D scene generation is not implemented yet.** The project does not generate AI images, clone voices, or upload to YouTube. Narration quality is synthetic, and SRT timing is at the scene level.

See the detailed setup and editing guide inside [shadowloop-video-factory-starter.zip](https://github.com/hvmali4300-web/Shadowloop-video-factory/blob/main/shadowloop-video-factory-starter.zip).

## Next steps

1. Improve the 2D character and scene animation.
2. Add a minimal Blender scene and measure CPU render time in Actions.
3. Allow a story to mix 2D and 3D scenes through the shared narration and export pipeline.
4. Add script-to-scene input and validation.
