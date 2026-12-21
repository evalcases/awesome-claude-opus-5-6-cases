# Opus 5.6 + Blender: Bicycle Under Frozen Wave

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/explorax-opus-5-6-blender-bicycle-wave

exploraX_ used Opus 5.6 with Blender Python to build a man riding a bicycle on a cliff path under a frozen breaking wave, then rendered in Cycles.

| | |
|---|---|
| Model | [Claude Opus 5.6](../README.md) |
| Category | [Animation & video](https://www.evalcases.com/categories/animation-music) |
| Tags | Blender |
| Author | [@exploraX_](https://x.com/exploraX_) |
| Original post | 20k views · 108 likes · 7 reposts · 62 bookmarks · 16 replies (as of 2026-12-21) |

## Prompt

```text
Build a man riding a bicycle, entirely from Python inside Blender. You're connected to Blender through the Blender MCP. Use no downloaded models, textures, HDRIs or sounds. Everything comes from code.

THE SCENE
A man rides a mountain bike along a wet path at the foot of a cliff made of hexagonal basalt columns, at sunset. A huge wave of turquoise ice curls over the path, frozen in the moment it breaks. For the first half of the ride, the path runs through a tunnel under the wave. Then it comes out into the open along the causeway, with the sea on the open side.

THE SHOT
One continuous FPV drone shot. No cuts. 30 s at 24 fps, 1920x1080.
- Start low behind the rider inside the ice tunnel.
- Rise and pull back as the arch opens up.
- Drop down behind the rear wheel as the ride leaves the arch.
- End on a slow, wide pull-back along the causeway.
Keep the whole rider and bike in frame the whole time.

THE BIKE
A real hardtail mountain bike, not primitives. It needs:
- frame tubes, a seatpost and saddle
- a fork, stem, bar, grips and levers
- spoked wheels with knobby tyres, disc rotors and calipers
- a chainring, cassette, chain and derailleur
- cranks and pedals
The wheels, cranks and pedals turn exactly with the distance travelled (32/14 gearing), so nothing slides. The bike leans into the curves from the path's own curvature, and the bars steer into them.

THE RIDER
A properly built man, not stacked shapes: lofted, tailored body geometry. He wears a helmet, an orange jacket, trousers, gloves, shoes and a backpack. His hands stay on the grips, and his feet stay locked to the pedals through every stroke (IK). Add a little body sway with the pedal strokes.

THE LOOK
- Ice: translucent and glassy, with flow streaks, a ragged peeled end, and icicles under the lip and the ceiling.
- Basalt: individual bevelled hexagonal columns of varied heights, with rubble and some grass.
- Path: wet, so it reflects the sky.
- Sea: Blender's ocean modifier, with a few sea stacks.
- Sky: a warm low sun and cool shadows.
- Render: Cycles at 48 samples, AgX Punchy, motion blur with a 180-degree shutter.

HOW TO WORK
- Build it in stages, each one a script: terrain, sea and sky, ice wave, bike, rider, animation, render setup. One build script runs them all, so the whole scene rebuilds from code.
- Before the full render, show me test frames.
- Render every 4th frame first, as a 6 fps cut, to check the motion. Then fill in the rest.
- Make the render resumable. Run it in chunks of about 30 frames, each in a fresh Blender process, because one long animation render leaks memory.

THE SOUND
Synthesise a sound design in Python from the scene's own motion data. No samples, no music.
- tyre hum at the wheels' real knob rate
- chain whir at the real pedal rate
- wind that follows the camera's speed and height
- a whoosh when the camera skims the rock
- drips, creaks, groans and cracks only while the ice is overhead, through a long ice-cave reverb
- sea wash on the open side
Pan every sound to where its source sits in the frame. Master it to -16 LUFS.

DELIVERY
Play the 720 frames at 36 fps (1.5x pace, 20 s), with the sound re-timed to match. Export as H.264 MP4 with AAC.
```

## Output

[![Opus 5.6 + Blender: Bicycle Under Frozen Wave — watch on EvalCases](https://files.evalcases.com/cases/explorax-opus-5-6-blender-bicycle-wave/x-image-6d8fb343a4d3.jpg)](https://www.evalcases.com/cases/explorax-opus-5-6-blender-bicycle-wave)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/explorax-opus-5-6-blender-bicycle-wave)

---
[Original post](https://x.com/exploraX_/status/2130214793344594311) by @exploraX_ · added to EvalCases on 2026-12-08 · [View on evalcases.com](https://www.evalcases.com/cases/explorax-opus-5-6-blender-bicycle-wave)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-claude-opus-5-6-cases/issues/new)._
