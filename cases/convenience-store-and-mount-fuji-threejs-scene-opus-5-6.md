# Convenience Store with Mount Fuji Behind It, Three.js Scene by Opus 5.6

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/convenience-store-and-mount-fuji-threejs-scene-opus-5-6

A photorealistic real-time Three.js scene of a Japanese convenience store with Mount Fuji behind it at dusk after rain, walkable in first person, made by Claude Opus 5.6 (xhigh) in 1 hour 40 minutes.

| | |
|---|---|
| Model | [Claude Opus 5.6](../README.md) |
| Category | [3D worlds](https://www.evalcases.com/categories/world-3d) |
| Tags | Three.js |
| Author | [@norio](https://x.com/norio) |
| Original post | 291k views · 2.4k likes · 209 reposts · 2.6k bookmarks · 41 replies (as of 2026-12-25) |

## Prompt

```text
Three.js を使用し、HDR対応のグローバルイルミネーション（間接光・バウンスライト）を用いて、ブラウザ上でリアルタイムに動作する可能な限りフォトリアリスティックで印象的な3Dシーンを完全なコードで実装してください。

【舞台・モチーフ】
舞台は「背後に雄大な富士山がそびえ立つ日本のコンビニエンスストア」と、その前の駐車場・片側1車線の地方幹線道路にしてください。
コンビニエンスストアは平屋建ての現代的な日本式店舗とし、発光する帯状の看板（ファサードサイン）や自立式のポールサイン、全面ガラス張りのエントランス、店内に並ぶ商品棚・飲料用冷蔵ケース・雑誌コーナー・レジカウンターといった内装の奥行きまで、ガラス越しに視認できるレベルで作り込んでください。
店舗周りには、自動販売機、店頭のゴミ箱、のぼり旗、キャンペーンポスター、室外機、駐輪スペース、駐車場の白線とコンクリートの車止め（パーキングブロック）、ガードレール、横断歩道、道路標識、カーブミラー、そして頭上を横切るコンクリートの電柱と電線など、日本の日常風景ならではの生活感あふれるディテールを徹底的に配置してください。駐車場には停車中の軽自動車や乗用車を1〜2台配置し、ヘッドライトやテールランプを点灯させてください。
店舗の屋根のすぐ背後には、低い家並みや木々を挟んで、雪を冠した富士山が圧倒的なスケール感でそびえ立つ構図にしてください。
空間は均一にせず、駐車場のアスファルトのひび割れやタイヤ痕・摩耗、白線の剥がれ、外壁パネルの目地汚れや雨だれ、側溝の砂埃といったリアルな使用感を表現してください。特に、雨上がりの濡れたアスファルト路面や駐車場の随所にできた水たまりによる強い鏡面反射と、乾きかけた舗装面・コンクリート・塗装パネルなどのマットな質感とのラフネス差によるコントラストを強調し、実写的な説得力を持たせてください。

【ライティングと大気表現】
時間帯は雨上がりの夕暮れ時（ゴールデンアワーからブルーアワーへ移り変わるマジックアワー）としてください。空は夕日に照らされたオレンジ・ピンク・紫から深い青へと滑らかにグラデーションし、澄んだ大気の中で富士山の雪肌が夕日の残照（紅富士・アーベントロート）をわずかに受けて立体的に浮かび上がるように表現してください。山麓には薄い大気遠近法（エアリアルパースペクティブ）とわずかな靄を効かせ、圧倒的な距離感と空気感を演出してください。
冷たく澄んだ夕暮れの空の環境光（アンビエント・スカイライト）と、コンビニの大きなガラス窓から溢れ出す明るく強烈な店内照明、発光する看板、自動販売機の明かり、街灯、車のヘッドライト・テールランプといった人工照明との鮮やかな色温度・輝度コントラストを作り出してください。それらの店舗の光や看板の色、夕暮れの空が、濡れた駐車場のアスファルトと水たまりに長く伸びて映り込む美しいリフレクションとバウンスライトを表現してください。

【カメラと体験設計】
リアルな一人称視点の歩行体験としてプレイできるようにしてください。ボディカメラを装着して道路の反対側や駐車場を歩き回りながら、コンビニと富士山を見上げているような感覚を目指し、適切なアイレベル（目線の高さ）、歩行時の微細な揺れ（ヘッドボブ）、広角レンズ特有のパース感、露出の自動調整（Auto Exposure：明るい店内を見たときと暗い空・富士山を見たときの露出変化）、わずかなレンズ歪みやフィルムグレインなど、生々しく（グリッティで）実写映像に近いカメラワークとポストプロセスを実装してください。

【開発ワークフローと品質基準】

必要な参考画像を積極的に取得し、視覚理解ツールを活用してください。
コードを書くだけで終わらせず、実際にブラウザ上でシーンを起動・歩行し、複数の視点からスクリーンショットを撮影して視覚的に評価してください。富士山のスケール感や遠近感の破綻、店内照明の白飛び・黒つぶれ、オブジェクトの浮き、CG特有の不自然さを検知し、リファレンスに近づくまで反復的に改善（ルックデブ）を行ってください。
サブエージェントは好きなだけ活用し、「レンダリング基盤・HDR/GI・空と大気散乱・遠景の富士山シェーダー」「コンビニの建築シェル・ガラス越しに見える店内レイアウト」「駐車場・道路・電柱・電線・自動販売機・のぼり旗・車両などの細部プロップ」「濡れたアスファルトや看板・商品棚・風化した舗装のオリジナルテクスチャ・ラフネスマップ生成」などを適切に分業・並列化して、圧倒的な情報密度を実現してください。
```

## Output

[![Convenience Store with Mount Fuji Behind It, Three.js Scene by Opus 5.6 — watch on EvalCases](https://files.evalcases.com/cases/convenience-store-and-mount-fuji-threejs-scene-opus-5-6/x-poster-0801f54915fe.jpg)](https://www.evalcases.com/cases/convenience-store-and-mount-fuji-threejs-scene-opus-5-6)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/convenience-store-and-mount-fuji-threejs-scene-opus-5-6)

**Note:** Via @norio on X.

---
[Original post](https://x.com/norio/status/2135423715362140325) by @norio · added to EvalCases on 2026-12-23 · [View on evalcases.com](https://www.evalcases.com/cases/convenience-store-and-mount-fuji-threejs-scene-opus-5-6)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-claude-opus-5-6-cases/issues/new)._
