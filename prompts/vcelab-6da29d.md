# Santa and elves dancing in a station hall, rendered in C++

A GPT-6.3 Astra motion design video by [@vcelab](https://x.com/vcelab). [Original post](https://x.com/vcelab/status/2131565754323706076) · [Watch on MotionVideo](https://motionvideo.xyz/videos/vcelab-6da29d?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

[![Santa and elves dancing in a station hall, rendered in C++](https://assets.motionvideo.xyz/motion/vcelab-6da29d/poster-c55e5b484a.jpg)](https://motionvideo.xyz/videos/vcelab-6da29d?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

- **Creator:** [@vcelab](https://x.com/vcelab)
- **Model:** GPT-6.3 Astra
- **Stack:** C++17 (standard library only)
- **Rounds:** One-shot
- **Categories:** Characters and illustration
- **Posted:** 2026-12-12

## Prompt

```text
Recreate the video ref/reference.mp4 as a 3D scene rendered entirely by C++ code that you write. Work only inside this folder. One shot: nobody is available to answer questions, so make the decisions yourself.

The reference is our own published clip (fictional characters, no real people): 13.0 s, 24 fps, 312 frames, 1080x1920, one continuous take. Santa and two elves strike poses and dance in a vaulted station hall at Christmas while the camera pulls back and moves around them. Study the whole clip first: camera path, floor pattern, vault, garland column, signs, crowd, light, and the pose of each of the three dancers over time.

What the result should be
- Same camera move, same composition, same timing of every pose, same colours and light as the reference at the same frame. Match silhouettes first, then materials and light, then small detail.
- The three dancers matter most: believable bodies, faces, beards, cloth, hats, belts and boots, two arms and two legs each, feet planted on the floor. After that the hall.
- Motion blur and depth of field only if they are in the reference.

Hard rules
- The renderer is C++17 with the standard library only, in src/, built by http://build.sh with clang++ (threads are fine, 18 cores). No Blender, no game engine, no graphics library, no GPU API, no downloaded models, textures, fonts or code. No image generation of any kind.
- The renderer must never open the reference or any image, video or mesh file, and you must not embed pixels, textures or traced image data taken from the reference in the source. Geometry, materials, camera and motion keys have to be code and hand-sized parameters. Procedural textures are fine. We will rebuild src/ in an empty folder with the reference blocked and compare the frames.
- You may use Python and ffmpeg to look at and measure the reference, to compare, and to encode frames your renderer wrote. They must not touch the picture itself. A Python with numpy and OpenCV is already installed (use it as is, install nothing).

Render modes (same scene, same camera, same frames)
  ./render --mode final|clay|wire|blueprint --start N --end N --width W --height H --out DIR   (writes DIR/%04d.ppm)
  final = full look. clay = grey sculpt shading. wire = the dancers as shaded mesh with grid lines, set in full look. blueprint = dark navy hall with thin light-blue construction lines, dancers in white clay.

Deliver
1. final.mp4: 1080x1920, 24 fps, 312 frames, no audio, mode final.
2. showcase.mp4: the same 312 frames, where an animated wipe moves across the picture and shows the build: final 0-2.5 s, clay 2.5-4.5 s, final 4.5-6.5 s, blueprint 6.5-9 s, final 9-10.5 s, wire 10.5-11.8 s, final to the end. Do the wipes in C++ too.
3. src/, http://build.sh, and NOTES.md: how the scene is built, how you recovered the camera and the poses, what does not match, and how long one frame takes to render.

Working order
Usage is limited, and the session will be cut off without warning when the budget is spent. So get a complete, rough final.mp4 for all 312 frames early (low resolution is fine), then improve it in passes and overwrite it each time it gets better. Keep src/ in a state that builds. Compare with contact sheets (reference next to render at the same frames, about 12 moments per sheet) instead of looking at single frames. Keep tool output short. Keep the final render of all frames under about 20 minutes on this machine.
```

More GPT-6.3 Astra motion design: [motionvideo.xyz/model/gpt-6-3-astra](https://motionvideo.xyz/model/gpt-6-3-astra?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)
