Booking Wars: The Battle for the Booking Centre

An original, strategic, turn-based digital collectible trading card game set in an exaggerated fictional Humber College Booking Centre.

🎮 Play Online: https://mstevenscam.github.io/booking-wars/

About the Game

Take command of a Shift Roster at the Booking Centre and outlast opposing crews before their Supervisor breaks your morale. Build custom 30-card decks around your Supervisor, balance Shift Hours across immediate deployments and queued tickets, equip your staff with tactical gear, trigger department Policies, and disrupt your opponent's board with well-timed Incidents.

Core Gameplay
30-Card Shift Rosters: Build decks of exactly 30 cards with up to 2 copies per card and 1 Supervisor leading your squad.
Tactical Tabletop Combat: Deploy Characters, equip them with Equipment, trigger one-shot Incidents, and set persistent Policies across a 5-lane battlefield.
Shift Hours & Booking Queue: Spend Shift Hours on your turn or queue higher-cost plays into the Booking Queue to deploy automatically on later shifts.
2D & 3D Views: Play in crisp 2D tabletop presentation or toggle into the 3D arena view.
Game Modes & Features
Online Multiplayer & Global Lobby
Jump into Quick Matchmaking or send Direct Challenges to other players in the Global Lobby.
Chat live in the lobby, send in-match quick emotes, run instant post-match rematches, and reconnect cleanly if your connection blips.
Powered by authoritative Cloudflare Workers & Durable Objects with server-enforced deck rules and fog-of-war card privacy.
Player Accounts & Cloud Saves
Check in with a unique gamer tag and a 4-digit PIN (with recovery code support).
Story Mode progress, discovered/unlocked cards, and saved rosters sync to Cloudflare D1 so your progress stays safe across game updates and browsers.
Global Leaderboards & Top 5 Titles
Track Elo rating, wins/losses, win streaks, and Slot Machine high scores.
Top 5 ranked players earn official Booking Centre badges:
#1 — Top Trick Vic
#2 — MattPat
#3 — Susan Boom'n
#4 — Hams Legend
#5 — #1 work study
Waiting Mini-Games & Prize Slot Machine
Pass time while waiting for matches with Card Flip or Booking Centre Slots.
Spin Free Play anytime with cards from your active deck, or spend Shift Tokens (earned via daily check-ins, Story wins, and Online matches) when the marquee lights flash to unlock new server-side prize cards.
Story Mode — Fall of the Booking Centre
Progress through an interactive campus journey map, comic-style encounter briefings, escalating opponents, and campaign card unlocks.
Deck Builder & Collection
Filter cards by department, rarity, type, and keywords, inspect full card art and abilities, monitor your Shift Length Curve, and save multiple named rosters.
Recent Updates
Online Multiplayer & Launch Update
Global Online Arena: Added real-time PvP matchmaking, direct player challenges, open lobby chat, in-match emotes, turn timers, reconnect grace windows, and rematch flow via Cloudflare Workers + Durable Objects.
Persistent Accounts & Cloud Sync: Added unique tag registration with 4-digit PIN authentication, recovery codes, conflict-safe cloud saves, Elo leaderboards, and Top 5 player badges in Cloudflare D1.
Live Card Drops & First Drop Pack: Added backend live card delivery and the First Drop Pack Slot Machine prize pool (WIRED SCANNER, SPICY REGRET AIDAN, and FIVE NIGHTS AT HAMS).
New Ability — Spicy Wing Night: Added ABILITY_SPICY_WING_NIGHT (Deal 2 damage to all Work Study characters on the battlefield.), available in solo, AI, and online matches.
UX Marathon & Graphics Polish:
Upgraded menu spotlights, active-side board highlights, punch-card turn handover banners, 3D card-flip animations, and compact laptop (1280×720) viewport fit.
Hardened matchmaking/rematch race guards, WebSocket lifecycle cleanup, auth/sync state handling, Story map layout, and Deck Builder selected-roster scrolling.
Tech Stack
Frontend: React 19, TypeScript, Vite, Tailwind CSS, Three.js / React Three Fiber
Game Engine: Pure, deterministic TypeScript card engine (src/engine/) shared cleanly across Solo AI, Story Mode, and Online PvP
Multiplayer & Persistence: Cloudflare Workers, Durable Objects (GlobalLobbyDO, MatchRoomDO), and Cloudflare D1
Local Development

Prerequisites: Node.js (v22 recommended)

bash
# 1. Install dependencies
npm install
# 2. Start the local Vite dev server (http://localhost:3000)
npm run dev
# 3. TypeScript check
npm run lint
# 4. Run automated test suites
npm test
# 5. Build for production
npm run build
Cloudflare Worker Commands
bash
# Typecheck Worker
npx tsc -p worker/tsconfig.json --noEmit
# Build Worker bundle
node worker/build.mjs
# Run Worker server, D1 account, and live-card tests
node --import tsx --test worker/tests/*.test.ts
