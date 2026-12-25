# Butterfly's-Eye Flight Through 4.5 Billion Years of Earth's History

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/earth-4-5-billion-year-history-threejs-opus-5-6

A 45-second one-take three.js short film seen from a butterfly's first-person view, flying from lava rivers 4.5 billion years ago through fern forests, dinosaurs, ice fields and a neon city to ruins covered in wildflowers.

| | |
|---|---|
| Model | [Claude Opus 5.6](../README.md) |
| Category | [Animation & video](https://www.evalcases.com/categories/animation-music) |
| Tags | Three.js |
| Author | [@aura_uniiiii](https://x.com/aura_uniiiii) |
| Original post | 10k views · 114 likes · 8 reposts · 29 bookmarks · 45 replies (as of 2026-12-25) |

## Prompt

```text
用 three.js 做一支 45 秒短片《梦蝶》：蝴蝶的第一人称视角，一镜到底飞过地球从诞生到未来。1920×1080，60 fps，首尾相接能无限循环。模型、贴图、声音全部用代码生成，不用外部素材，画风写实。

【镜头】
第一帧就在全速飞行，一路向前，有时空穿越的感觉。整条路线先算好再做平滑，像稳定器一样稳，不加上下起伏，不穿模。全程看不到蝴蝶，只在结尾出现一次影子。

【场景】
0-3.5s 45 亿年前：贴着岩浆河穿峡谷，天上一轮很近的月亮
3.5-6.7s 38 亿年前：暴风海、石柱、闪电
6.7-8.6s 扎进水下：叠层石、光柱
8.6-14.6s 3.1 亿年前：巨型蕨类森林，穿过空心树干
14.6-21.6s 6600 万年前：从雷龙肚子底下飞过，陨石撞击
21.6-26.6s 65 万年前：冰洞、雪原、猛犸
26.6-30.6s 40 万年前：星空下的篝火和人
30.6-34.3s 今天：雨夜霓虹街道
34.3-38.6s 300 年后：高楼峡谷，穿过巨型全息花，全城灯灭
38.6-45s 日出，废墟长满野花，蝴蝶影子落在花瓣上，镜头钻进花心，花蕊化成开头的岩浆

【转场】
不硬切，前后两幕要有因果。比如雨浇灭岩浆，穿过蒸汽就是海；穿过篝火的火星，就是城市霓虹。

【画质】
离线逐帧渲染，每帧叠加 40 次以上，每次错开快门时刻、像素、镜头和光源位置，得到真实的动态模糊、景深和软阴影。加体积光、大气和电影调色。左下角用小号斜体英文标年代，最后一段只写 ?

【声音】
用 Python 合成环境声，跟画面对齐，不加音乐。

【检查】
先出每个场景的静帧给我看，再渲低清全片。关掉动态模糊检查模型有没有断层和穿模，量一遍镜头抖动，逐个检查转场和循环接口，没问题再渲正片。
```

## Output

[![Butterfly's-Eye Flight Through 4.5 Billion Years of Earth's History — watch on EvalCases](https://files.evalcases.com/cases/earth-4-5-billion-year-history-threejs-opus-5-6/x-poster-b79893edfb4b.jpg)](https://www.evalcases.com/cases/earth-4-5-billion-year-history-threejs-opus-5-6)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/earth-4-5-billion-year-history-threejs-opus-5-6)

**Note:** Via @aura_uniiiii on X. Made during the Opus 5.6 gray test (灰测); all scenes built with three.js, with ambient sound synthesized in Python. The author says in a reply that some adjustments were made (做了一些微调的).

---
[Original post](https://x.com/aura_uniiiii/status/2133515465884660165) by @aura_uniiiii · added to EvalCases on 2026-12-17 · [View on evalcases.com](https://www.evalcases.com/cases/earth-4-5-billion-year-history-threejs-opus-5-6)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-claude-opus-5-6-cases/issues/new)._
