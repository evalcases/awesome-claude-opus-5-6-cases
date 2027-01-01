# First-Person Crossing of a Glacier Crevasse on a Ladder

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/glacier-crevasse-pov-ladder-opus

A first-person Blender film built with Claude Opus 5.6, crossing a ladder over a glacier crevasse toward a snowy mountain ridge.

| | |
|---|---|
| Model | [Claude Opus 5.6](../README.md) |
| Category | [3D worlds](https://www.evalcases.com/categories/world-3d) |
| Tags | Blender |
| Author | [@0xCarnagee](https://x.com/0xCarnagee) |
| Original post | 91k views · 743 likes · 53 reposts · 1.2k bookmarks · 24 replies (as of 2027-01-01) |

## Prompt

```text
<film>
SCENE: [who I am and what happens to me in one take, for example: I cross a ladder over a crevasse and run along the ropes to my team]
LENGTH: [15] seconds
FORMAT: [1920x1080, 60 fps]
REFERENCE: [attach one clip or photo that has the realism you want]
TIME LIMIT: [one night]
</film>

<goal>
Build this as a first person film in Blender, in code, as one single take. No AI video and no AI pictures inside the film. The result is a finished video with sound plus the code that renders it again, so I can change one thing and get a new version. You are the director, 3D artist, animator, lighting artist and editor.
</goal>

<setup>
1. Check what this computer already has: Blender, Python with numpy, scipy and opencv-python, FFmpeg, a GPU. Show me one list of what is missing, with sizes and official sources, and wait for my OK before you install anything.
2. Write the story first: what I see and what my hands and feet do in every second.
3. Make three stills: the start, the most dangerous moment and the end. Wait for my pick before you animate anything.
</setup>

<realism>
RULE 1. LIGHT FIRST. Use one low warm sun from the side and a cooler sky. A light that sits on the camera makes everything flat. Fix the light before you add any detail.
RULE 2. REAL DATA, NOT INVENTED SHAPES. Take surfaces from Poly Haven and ambientCG, people and hands from Blender Studio's human base meshes, mountains from the USGS National Map. Simulate the cloth of gloves and sleeves. Keep a list of every source with its license.
RULE 3. MEASURE, DO NOT GUESS. Read the darkest, middle and brightest tones and the color of the shadows from my reference, then match them in the render. Compare both pictures side by side at full size, never from memory.
RULE 4. THE BODY OBEYS THE WORLD. All motion is a function of time in one file. A foot that stands does not move. A hand that holds something stays locked to it. The left hand moves with the right foot. The camera is a head on a walking body.
RULE 5. CHECK MOTION WITH NUMBERS. Before the long render, compare the position of the hands, arms and legs in every frame with the frames around it. Any jump gets fixed first. A sheet of stills will not show it.
RULE 6. KILL THE FLICKER. After the render, line up the neighbouring frames with optical flow and measure how much the fine texture changes. Do the same on my reference clip. If my film flickers more, average each frame with its 4 aligned neighbours. Add no film grain.
</realism>

<render>
Blender Cycles with real motion blur and the Open Image Denoise denoiser. Render one frame, tell me how long the whole film will take on this computer and wait for my OK. Render every second frame first, so there is a complete 30 fps film early, then the frames in between. Save every frame as a file, so a stopped render continues where it ended.
</render>

<critic>
After every big step a fresh subagent that has not worked on the film gets my reference and your frames at full size. It lists what looks like 3D and what looks like a photo: hands first, then the ground near the camera, then the far background. Fix the worst thing first. Look at the corners too, not only at the hero.
</critic>

<rules>
- One take, no cuts, no text and no logos in the picture.
- The film moves from the very first frame.
- Something new happens every 6 to 8 seconds.
- Stay inside TIME LIMIT. If it is not enough, make the film shorter, not worse.
- At the end tell me what is still weak and what you could not check.
</rules>

---

free sources:
https://t.co/aJy1GoYJfR
https://t.co/N0RDN65qrd
https://t.co/0SvM61ehON
https://t.co/1kRoWa6EY0
```

## Output

[![First-Person Crossing of a Glacier Crevasse on a Ladder — watch on EvalCases](https://files.evalcases.com/cases/glacier-crevasse-pov-ladder-opus/x-poster-4a16db1b4cdb.jpg)](https://www.evalcases.com/cases/glacier-crevasse-pov-ladder-opus)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/glacier-crevasse-pov-ladder-opus)

**Note:** The post says Opus 5.6 built the scene in Blender. The prompt was posted by the author in the thread.

---
[Original post](https://x.com/0xCarnagee/status/2136471271797903472) by @0xCarnagee · added to EvalCases on 2026-12-26 · [View on evalcases.com](https://www.evalcases.com/cases/glacier-crevasse-pov-ladder-opus)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-claude-opus-5-6-cases/issues/new)._
