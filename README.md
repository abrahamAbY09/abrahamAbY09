# Hi, I'm Abraham 👋

Product manager who builds. By day I work on **GyanX.AI**, GyanSys's enterprise agentic AI platform (RAG-based, with integrations into SAP, Salesforce, Workday and ServiceNow). Outside work I take my own product ideas all the way: spec, build, ship, and instrument them to see what people actually use.

PGDM, XLRI Jamshedpur · B.Tech, IIT Palakkad · Bengaluru, India

---

## What I've shipped

| Product | What it is | Traction |
| --- | --- | --- |
| ♟️ **[Chess Lab](https://chesslab.site)** | Chess reinvented: 19 ways to play across three labs | **1 lakh+ (100,000+) visitors** |
| 🌴 **[Play Keralam](https://playkeralam.com)** | Malayalam games site, with new puzzles every day | **3,000 daily visitors** |
| 📮 **[Postlytics](https://abroriginals.com)** | Instagram scheduling and auto-DMs, run from Claude | **3 production users**, private beta |

<sub>Figures as of December 2026.</sub>

---

## ♟️ Chess Lab · [chesslab.site](https://chesslab.site)

**1 lakh+ (100,000+) visitors.** A home for chess experiments: one hub, three live labs and two in the workshop. Each lab is its own app on its own subdomain, the whole thing runs on Cloudflare's free tier, and a small analytics service I wrote counts landings, games started and games finished for every game, so I can see which ideas hold people and which don't.

| Lab | What it is | Built with |
| --- | --- | --- |
| **Chessverse** · [chessverse.chesslab.site](https://chessverse.chesslab.site) | Chess in places never meant for a chessboard. Play by hand on a howdah atop a temple elephant walking through an Indian town, against a giant octopus that moves its pieces with its arms, on a lilo in a swimming pool, or in a full chessboxing bout: eleven alternating rounds of chess and boxing, against the engine or a friend online. Scenes, characters, textures and sound are all generated in code. | three.js, TypeScript, Web Audio, Stockfish (WASM), Cloudflare Durable Objects |
| **Fusion Chess** · [fusion.chesslab.site](https://fusion.chesslab.site) | Chess crossed with other games: Auction, Golf, Imposter, Rubik's, Football, PUBG, Minefield, Carrom and Sumo. Each is a complete ruleset with its own bot. Play a friend with a six-character join code or pick up a challenge from the live public lobby; the server replays and validates every move. | React, TypeScript, Cloudflare Workers + Durable Objects, Stockfish 18, Vitest |
| **Chesstival** · [chesstival.chesslab.site](https://chesstival.chesslab.site) | Chess dressed for festivals: Onam, Diwali, Holi, Halloween and Christmas, each with its own pieces, board, music and story. In Onam the rooks become temple elephants, the clocks are snake-boat races and the evaluation bar is a tug of war. | React, TypeScript, chess.js, Stockfish (WASM) |

**Next up:** *Commentate My Game* (your moves called live in the style of your favourite chess streamer) and *Fun Chess Challenges*.

---

## 🌴 Play Keralam · [playkeralam.com](https://playkeralam.com)

**3,000 daily visitors.** A free home for Malayalam games: words, films, maps, cards and 3D games set in Kerala. It started as *Keralam Times*, a seven-game puzzle page, and has since doubled in size. Daily games refresh at midnight IST, the whole site works in Malayalam or English, and there is no sign-up: progress and streaks stay in the player's browser. Also on Google Play.

| Section | Games |
| --- | --- |
| **Daily** | **Vaakku** (വാക്ക്), a Malayalam Wordle where each box holds a whole akshara · **Paryayam**, find five synonyms · **PSC Quiz**, ten Kerala PSC questions a day with explanations |
| **Mollywood Mela** | **Thaaranira**, name the film from its cast · **Katha**, name it from the plot · **Aadyam**, which film came first · **Ashwamedham**, the game guesses your film · **First Look**, name it before the poster clears · **Antakshari helper** |
| **Playhouse (3D)** | **CID Moosa**, a car chase from Thiruvananthapuram to Kasaragod · **SAT!**, hide-and-seek in a tharavad for 4 to 10 players · **Hide & Seek**, hide an object, then find your opponent's |
| **Maps and cards** | **Kerala Guesser**, place districts, constituencies and local bodies on a blank map · **Thurupp**, the 28 card game, online or against bots |

`JavaScript` `3D web games` `Online multiplayer` `Malayalam Unicode` `Python data pipelines` `Cloudflare Pages, Workers and D1`

---

## 📮 Postlytics · [abroriginals.com](https://abroriginals.com)

**3 production users, in private beta.** A creator tool that lets you run Instagram by talking to Claude. Say "schedule this reel for 9 pm" and it goes out on time; when someone comments "link", they get the link by DM.

- **Publish and schedule** Instagram posts and Reels, and YouTube videos
- **Comment → DM automation**: keyword rules, optional public replies, and triggers for story replies and mentions
- **Inbox and insights**: comments and DMs in one place, post performance, and best times to post
- **Built as an MCP server** on Meta's official Instagram API, with OAuth sign-in and access tokens encrypted at rest

`TypeScript` `Model Context Protocol` `Instagram Graph API` `OAuth` `Cloudflare Workers, D1 and Cron` `Vitest`

---

## 🛠️ In progress

### 🥊 IRONCLAD · 2D boxing game
A side-on boxing game about timing, distance and stamina rather than button mashing: every action has a counter, and every punch costs stamina. Hand-written engine on an HTML5 canvas with no game framework and no art or audio files. Fighters are skeletal rigs posed from the simulation every frame, all sound is synthesised live, and the player and the AI run on exactly the same rules. The balance was tuned by running headless simulated fights, not by guesswork.

`TypeScript` `Canvas` `Web Audio` `Vite` `Playwright`

---

## Other things I've built

- A Python/Pygame chess app with Stockfish and a Hand-and-Brain mode
- A Google Photos cleaner browser extension for Edge
- The PRD for *WhatsApp Anthology*, an offline Android app that turns WhatsApp chat exports into chapter-based memory books

---

## Toolbox

TypeScript · React · three.js · Web Audio · Cloudflare Workers, Durable Objects and D1 · Stockfish · MCP · Instagram Graph API · Python · Playwright · Vitest · AI coding agents

Most of my code lives in private repositories. Everything above is live or playable, and I'm happy to walk through any of it.

📫 [LinkedIn](https://www.linkedin.com/in/abraham-aby-b76700188/)
