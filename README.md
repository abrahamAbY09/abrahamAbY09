# Hi, I'm Abraham 👋

Product manager who builds. By day I work on **GyanX.AI**, GyanSys's enterprise agentic AI platform (RAG-based, with integrations into SAP, Salesforce, Workday and ServiceNow). Outside work I take my own product ideas all the way: spec, build, ship, and instrument them to see what people actually use.

PGDM, XLRI Jamshedpur · B.Tech, IIT Palakkad · Bengaluru, India

---

## ♟️ Chess Lab · [chesslab.site](https://chesslab.site)

A home for chess experiments: one hub, three live labs and two in the workshop. Each lab is its own app on its own subdomain, the whole thing runs on Cloudflare's free tier, and a small analytics service I wrote counts landings, games started and games finished for every game, so I can see which ideas hold people and which don't.

| Lab | What it is | Built with |
| --- | --- | --- |
| **Chessverse** · [chessverse.chesslab.site](https://chessverse.chesslab.site) | Chess in places never meant for a chessboard. Play by hand on a howdah atop a temple elephant walking through an Indian town, against a giant octopus that moves its pieces with its arms, on a lilo in a swimming pool, or in a full chessboxing bout: eleven alternating rounds of chess and boxing, against the engine or a friend online. Scenes, characters, textures and sound are all generated in code. | three.js, TypeScript, Web Audio, Stockfish (WASM), Cloudflare Durable Objects |
| **Fusion Chess** · [fusion.chesslab.site](https://fusion.chesslab.site) | Chess crossed with other games: Auction, Golf, Imposter, Rubik's, Football, PUBG, Minefield, Carrom and Sumo. Each is a complete ruleset with its own bot. Play a friend with a six-character join code or pick up a challenge from the live public lobby; the server replays and validates every move. | React, TypeScript, Cloudflare Workers + Durable Objects, Stockfish 18, Vitest |
| **Chesstival** · [chesstival.chesslab.site](https://chesstival.chesslab.site) | Chess dressed for festivals: Onam, Diwali, Holi, Halloween and Christmas, each with its own pieces, board, music and story. In Onam the rooks become temple elephants, the clocks are snake-boat races and the evaluation bar is a tug of war. | React, TypeScript, chess.js, Stockfish (WASM) |

**Next up:** *Commentate My Game* (your moves called live in the style of your favourite chess streamer) and *Fun Chess Challenges*.

---

## 🛠️ In progress

### 🥊 IRONCLAD · 2D boxing game
A side-on boxing game about timing, distance and stamina rather than button mashing: every action has a counter, and every punch costs stamina. Hand-written engine on an HTML5 canvas with no game framework and no art or audio files. Fighters are skeletal rigs posed from the simulation every frame, all sound is synthesised live, and the player and the AI run on exactly the same rules. The balance was tuned by running headless simulated fights, not by guesswork.

`TypeScript` `Canvas` `Web Audio` `Vite` `Playwright`

### 🔤 Vaakku (വാക്ക്) · Malayalam Wordle
Wordle rebuilt for Malayalam script, where each box holds a whole akshara (conjuncts and chillus included) instead of a single letter. It has an on-screen aksharamaala keyboard, an easy and a hard mode with a colour for "right letter, wrong vowel form", a new daily word at midnight IST, and a dictionary of about 326,000 Malayalam words built from SMC mlmorph and Malayalam Wikipedia.

`JavaScript` `Unicode text processing` `Node test suite`

---

## Other things I've built

- A Python/Pygame chess app with Stockfish and a Hand-and-Brain mode
- A Google Photos cleaner browser extension for Edge
- The PRD for *WhatsApp Anthology*, an offline Android app that turns WhatsApp chat exports into chapter-based memory books

---

## Toolbox

TypeScript · React · three.js · Web Audio · Cloudflare Workers, Durable Objects and D1 · Stockfish · Python · Playwright · Vitest · AI coding agents

Most of my code lives in private repositories. Everything above is live or playable, and I'm happy to walk through any of it.

📫 [LinkedIn](https://www.linkedin.com/in/abraham-aby-b76700188/)
