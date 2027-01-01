# Four Browser Games Made in One Week with Opus 5.6

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/four-browser-games-opus

A montage of four browser games made with Opus 5.6 in Claude Code, including a snowy first-person scene. The author shared the starting prompt and follow-up prompts in the thread.

| | |
|---|---|
| Model | [Claude Opus 5.6](../README.md) |
| Category | [Games](https://www.evalcases.com/categories/game) |
| Tags | Three.js |
| Author | [@MrAndy](https://x.com/MrAndy) |
| Original post | 12k views · 170 likes · 10 reposts · 153 bookmarks · 21 replies (as of 2027-01-01) |

## Prompt

```text
Make me a game I can play in my browser.

THE GAME: First person sniper on a frozen mountain ridge at sunrise. One target in a small camp 600 metres away. Bullet drop, wind and flight time are real, and I hold my breath to steady the scope. I get one shot.

Use three.js and vite. I start it with "npm install" and "npm start". Work only in this folder, and only stop processes you started yourself. Don't ask me questions, make the choices yourself and tell me afterwards.

1. ONE MOMENT. Decide the one moment that has to feel real and write it at the top of a notes file. One place, one way to move, one thing to do. If you have to choose between more stuff and a better moment, pick the moment.

2. LIGHT FIRST. Before any gameplay, build a small piece of the place and get the light right: low sun, real shadows, sky and fog that match, everything the correct size in metres. Get textures and sky from Poly Haven (CC0, they have a free API, send a User-Agent header). Save them in the folder, 2k or smaller, and list them in a credits file. The game must work offline.

3. RULES APART FROM THE PICTURE. All game rules go in a file without three.js in it: 60 fixed steps a second and seeded random. The drawing only reads from it. Put the game on window.__game so you can jump to any moment when you test.

4. SOUND. Every sound comes from the same event as the picture. Make them with WebAudio in several layers, never one single beep.

5. PLAY IT YOURSELF. This is the part that makes it good. Drive the real page with playwright-core and my installed Chrome (if there is none: npx playwright install chromium). Click Start, move, look around, do the one moment. Fake the pointer lock in the test so you don't grab my mouse. Save full size screenshots as shots/001.jpg, shots/002.jpg and so on, never overwrite one, then open them and LOOK. Write down the 10 things that look most fake or broken, worst first, and fix them. Then play again. Do at least 4 rounds.

6. DONE means: it starts with a real click, no errors in the console, I can win and I can lose, restart works, it holds 60 fps, "npm test" checks the rules, and you have looked at the last screenshots yourself.

At the end tell me in five lines: how to start it, the controls, what is still weakest, and the next three things you would improve.
```

## Output

[![Four Browser Games Made in One Week with Opus 5.6 — watch on EvalCases](https://files.evalcases.com/cases/four-browser-games-opus/x-poster-40c3abf9589e.jpg)](https://www.evalcases.com/cases/four-browser-games-opus)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/four-browser-games-opus)

**Note:** Via @MrAndy on X. Opus 5.6 in Claude Code was used to make four browser games shown in one video. The author says they were not made from one prompt.

---
[Original post](https://x.com/MrAndy/status/2137659898636972070) by @MrAndy · added to EvalCases on 2026-12-28 · [View on evalcases.com](https://www.evalcases.com/cases/four-browser-games-opus)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-claude-opus-5-6-cases/issues/new)._
