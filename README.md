# Kessel Gate

**A border-checkpoint game where every traveler is played by Edge0-35B, a 35-billion-parameter model running on the phone.**

You are the inspector at Kessel Gate. Five travelers come to your booth, one at a time. Each has a passport, an entry permit and a secret. Type any question you like, point at the line on a document that doesn't add up, then stamp APPROVED or DENIED. At the end of the shift you see who they really were and how many secrets you found.

▶ **Play in the browser:** https://lixiaoshu125-lgtm.github.io/kessel-gate/game/ (demo mode, see below)

| | | |
|---|---|---|
| ![Title screen](media/title.png) | ![Real phone recording](media/real_phone.jpg) | ![Tomas comes clean](media/confession.jpg) |
| Title screen | Real phone recording: Edge0-35B answering as Ilse | From the promo film (recreated in the real game) |

Promo film (71 s, vertical): [media/promo_vertical.mp4](media/promo_vertical.mp4)

## Who does what

- **The game code** checks the papers and dates, decides whether a stamp was right, and runs the queue. These rules are fixed in code.
- **Edge0-35B** speaks for each traveler: what they say, what mood they are in, and whether they keep lying or admit something. There are no pre-written lines and no dialogue tree.

For every question, the game sends the model the traveler's papers, background and secrets plus the conversation so far. The model answers with one line of JSON, which the game puts on screen as it streams in:

```json
{"emotion": "nervous", "action": "grips his cap", "dialogue": "Tourism. Just tourism.", "reveal": []}
```

`emotion` sets the portrait (calm, nervous, confused, angry, relieved). `reveal` lists the secrets the traveler admits in that reply, which is how the game scores what you found.

## The travelers

| | Name | Says | Papers |
|---|---|---|---|
| 1 | Ilse Varga, 67 | Visiting her daughter | In order |
| 2 | Pavel Dorn, 48 | Delivering furniture parts | Passport has expired |
| 3 | Tomas Marek, 34 | Here as a tourist | Permit says WORK |
| 4 | Nadia Sorel, 33 | Taking photos of the mountains | Tourist permit |
| 5 | Mira Hollis, 28 | Family emergency | A hospital letter instead of a permit |

## Run it

The whole game is `game/index.html` plus its images, sounds and fonts. Open it in Chrome, or serve the folder (`python -m http.server`) and open `/game/`.

- **No model connected:** demo mode. A yellow bar says `DEMO · SCRIPTED REPLIES · NO MODEL CONNECTED`, and the travelers answer from a small set of canned lines. This is only for trying the interface.
- **Your own model:** add `?llm=http://127.0.0.1:8080` to connect any OpenAI-compatible server with streaming (`/v1/chat/completions`).
- **On the phone:** inside the Android app the page calls a native bridge (`Edge0Native.load / generate / reset`, streamed back through `window.Edge0Bridge`) that runs Edge0-35B on the device.

Other URL options: `?start=3` start from traveler 3, `?skip` skip the title, `?mute` no sound.

## Status

- Played on an Honor Magic6 (Snapdragon 8 Gen 3) with real Edge0-35B replies, loaded through Edge0's Android test app. Peak engine memory was about 3.3 GB. A usual 35B model at 4-bit needs about 17.5 GB.
- A standalone Android app that connects to the on-device model is still in progress.
- In the promo film, the Ilse scene is a real phone recording. The Tomas scenes were recreated in the real game interface with illustrative replies, and waits are sped up; both are labeled on screen.

## Credits

Fonts: [VT323](https://fonts.google.com/specimen/VT323) and [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P), SIL Open Font License (license files in `game/fonts/`). Characters, places and countries are fictional.

---

**中文简介**：Kessel Gate 是一个边检小游戏。玩家当边检官，排队过关的 5 个旅客都由跑在手机上的 Edge0-35B（350 亿参数）来演：说什么、什么情绪、撒不撒谎都由模型决定；查证件、判对错、盖章由游戏代码负责。浏览器里打开是演示模式（固定台词），接上模型才是真对话。
