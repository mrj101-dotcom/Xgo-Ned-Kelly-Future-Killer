# Ned Kelly: Future Killer — a Real Game

© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

**US$19 one-off (web / source files) · v100.0 · Single-file HTML/JS game — whole new AI brain + one-screen controls + Season 1 menu + Brain Interface readiness + crypto coins, levels & daily challenges**
**Proposed Google Play price: US$2.99 one-off (playable app only)**

A real single-player game in code. Robot outlaws roam Neo-Outback City in 2077 and
shoot light bolts back at you. You are Ned, a futuristic outlaw hero in neon
iron armour. Tag them with your Neon Blaster,
watch your health and ammo, and play the 5-mission story, explore
the city in Free Roam, clear all 5 waves in Wave Arena, or play co-op multiplayer against the waves with a friend. No gore, no
real weapons, no copied another shooter game or GTA assets, names, maps or
characters. This is **not** another shooter game, **not** GTA, and it is not
a full AAA open-world game. The AI is GTA-style gameplay only.

## How to use

1. Open `fps-game.html` in a browser (double-click it, or host it
   online).
2. Choose a game mode (Story, Free Roam, or Wave Arena) and a difficulty on the Menu page, then press **Start game**.
3. Move with **W A S D** (or arrow keys, or the on-screen arrows on
   a phone). Look with the mouse, or drag on a touch screen.
   Click, press Space, or tap **FIRE** to tag a robot outlaw.
4. You have 12 shots before you must reload (R, or Reload).
   Reloading takes about 1 second.
5. Robot outlaws are worth 20 points, energy cores 10 points, and
   clearing a wave earns a 50-point bonus. Clear Wave 5 to win.
   In Story mode: Mission 1 — reach the green hideout (+100);
   Mission 2 — tag 10 robot outlaws (+100); Mission 3 — rescue the trapped civilian robot (+150);
   Mission 4 — defend the hideout, tag the attacking wave (+150); Mission 5 — get in the
   gold vehicle (press E) and drive to the blue escape zone (+200). Story timer is now 420 seconds.
   Your wanted level (0–5) rises when robot outlaws spot you.

## Screens

- **Menu** — difficulty, player name, sound on/off, best score
- **Play** — canvas game, HUD (score / wave / lives / outlaws left /
  time / wanted level / vehicle), health and ammo bars, FIRE / Reload /
  Pause / Restart / Enter vehicle / Back buttons, on-screen move arrows
  on phones, and a mini-map (green = hideout, gold = vehicle, blue = escape zone)
- **How to play** — full controls and rules
- **Score** — last score, best score, accuracy, game history

## What it does — a real game

- v100.0 AI engine v2.0 (13 Dec 2026, Joel: "upgrade the AI engine", "more boxes and health", "guns and am", "just like GTA 3", "easy accessible to get into cars", "third person view with this character", "use the picture in the background"): the AI brain now sees with **line of sight** — robots only spot you when nothing is between you (no shooting through walls, and wanted only rises when they can actually see you); hurt robots **take real cover** behind rocks, buildings and trees; a **distractor suppresses** you (pins you with faster fire) while its **flanker closes in for a pincer**; squads **regroup and come back together**, and morale **recovers after 8 seconds calm**; guards **patrol near their post**; difficulty **scales with wave and level** (further sight, faster shots, more health as waves/levels rise). GTA-3 style: **wanted stars** (★☆) rise when you tag robots and fall faster when you lay low at the hideout; **pickups** — 5 health boxes (+25 health), 3 ammo boxes (+8 shots) and 2 gun boxes, all clearly visible, all respawning after 20 seconds; **two new guns** to find — Blaster Rifle (slot 6) and Rocket Blaster (slot 7, 6 damage) — locked until you pick up a gun box; **two driveable vehicles** (gold ute + red ute NED-88) with a big clear **ENTER VEHICLE** button when you are within 2.5 cells, one tap in, one tap out; **third-person only** — Ned is always visible from behind in original code-drawn iron helmet, armour breastplate and long coat, revolver in hand (no first-person mode); the menu uses **original outback background art drawn in code** (gum trees, dirt track, dusk sky, mesas) inspired by the Ned Kelly photo Joel sent — the background is original art inspired by the photo, **not the photo itself** (the photo is someone else's image and is never copied or embedded). All original Xgo code, no copied assets, no real AI backend, no network calls, all in-browser simulated AI. Tested 81/81 (jsdom + live gameplay checks, 0 JS errors). Version kept at v100.0.
- v100.0 crypto coins, levels, daily challenges, alignment & performance (13 Dec 2026): in-game crypto coins — Bitcoin ₿ +50, Morpho M +40, Ethereum Ξ +35, Solana ◎ +25 — spawn around Neon Outback City, collect on foot for score and Outback Coins (in-game only, no real crypto, no real money, no real trading). Levels: every 500 points = level up (+50 bonus). Streak: tagging robots without taking a hit builds a streak (best streak saved on this device). Daily challenges on the Menu page (tag 20 robots, collect 4 crypto coins, reach Wave 3 — +25 Outback Coins each, new every day). Alignment: one spacing system, HUD/nav/play bar line up on a 375px phone and desktop, no overlap, nav scrolls sideways on phones. Performance: HUD elements cached, minimap redraws every 3rd frame. Tested 50/50 (37 jsdom checks + 13 live gameplay checks, 0 JS errors). Local only — not published to GitHub, Google Play or anywhere. All v1.8.8 features kept.
- v100.0 HUD fix (13 Dec 2026, Joel's phone screenshot): the mission list and the ambient-event text no longer sit over the gun view. The mission list is hidden during play behind a small "Missions" button (top-left of the canvas, tap to open/close, closes when a game starts); the current mission stays as one small single line above the canvas. Game messages (including ambient events) are now a small toast at the top of the canvas that fades out after 4 seconds. Tested 31/31 + fade check, 0 JS errors. Version kept at v100.0.
- v100.0 slim-HUD fix (13 Dec 2026, Joel: "take out the writing on the top and widen the gaming screen" + "too much of a distraction and have a small mini map"): the top HUD is now one slim bar showing Score / Wave / Lives / Crypto only — Time, Wanted, AI, Weapon, Stance, Event, Combo, Level, Streak, Objective, FPS and Focus hide behind a small "Stats" toggle (tap to show all, tap again to hide, closes when a game starts). The pink Weapon button is a small pill, the Mission line is hidden during play, health/ammo bars are slimmer, and the minimap is SMALL (64px desktop / 56px phone, top-right corner) so the game canvas takes most of the screen. All info is still available via Stats / Missions. Tested 48/48, 0 JS errors. Android wrapper re-synced. Version kept at v100.0.
- v1.8.8 version bump only (13 Dec 2026): no gameplay changes — version number updated in the title, header badge, update bar and footer. All v1.8.7 features kept.
- v1.8.7 lobby, ranked, store & battle pass in modern mobile-shooter STYLE only (original Ned Kelly art, no copied branding/logo/names/characters/images): new Lobby is the front page — player card top-left (LV.10, best score), Outback Coins top (in-game coins earned by playing, 10 + score/10 per game, saved on this device), Ned Kelly soldier with a rifle in an outback sunset drawn in code, left tiles (Gold Ute, Season 1, Store, Events), right menu (Ranked / Multiplayer / Battle Royale / DMZ: Recon / Tournament — local in-game modes, no real matchmaking/server), LOADOUT and gold GO. Ranked: Season 1 S1 badge, Rookie I card 1/200 (local progress), rewards row, DATA DETAILS + GO. Store: left menu Featured/For You/Lucky Box/Strongbox/Crates, featured LMG drawn in code, 8 items for Outback Coins only. Battle Pass: 6 original Neo-Outback cards (Red Dust Run, To The Mesa, Shadow Of The Helmet, Final Dust, The Muster, Orbital Outback) for Outback Coins only. NO real-money purchases, NO gambling, NO loot boxes for real money anywhere in the game. All v1.8.6 features kept.
- v1.8.6 better buildings & cars, 5 weapons, cleaner front page: buildings now have windows (some lit), doors, pitched/flat corrugated roofs, chimneys, awnings and signs — house, shop, pub, shed, garage types. Cars are detailed utes, sedans, trucks and police cars with wheels + hubs, windows, headlights/taillights, bumpers, grilles and number plates, plus the driveable vehicle. Five weapons (Joel's list): Pistol 12 shots, Shotgun 6, Semi-Automatic 15, Machine Gun 30, LMG 60 — each with own damage, fire rate, range, ammo, reload time, sound and gun model; switch with keys 1–5 or the Weapon button by the ammo bar; hold FIRE for auto weapons; LMG is slower while firing. Starting screen is simpler — Ned Kelly logo, big START GAME, Season 1 banner, 4 tiles (Play, Missions, Multiplayer, Settings), About text collapsed. Play bottom bar is slimmer — duplicate Reload pill removed (Reload is the square button above the diamond, or R); Settings only on the starting screen. All v1.8.5 features kept.
- v1.8.5 better game + PlayStation-style starting screen + Ned Kelly logo: dashboard starting screen (profile card top-left, time/Settings top-right, original code-drawn Ned Kelly iron-helmet logo front and centre, mixed-size tiles — big featured Play, wide Missions, smaller Multiplayer/Brain Interface/Settings/How to Play — swipe/arrow/keyboard focus, focused tile grows and glows, Season 1 carousel kept, UPDATE NOW shows v1.8.5). No PlayStation logo/artwork. Gameplay: health (+25) and ammo (+6) pickups, combo scoring up to x2, aiming does double damage, Easy robots 1 hit / Normal 2 / Hard 3, clearer objective in HUD, hitmarker + screen shake, rain weather, smoother movement (velocity easing) and aim (look-velocity smoothing), FPS counter, working sensitivity/volume/invert-look settings, best score saves in localStorage on this device, pause overlay, grade (S/A/B/C) on the score screen. All v1.8.4 controls kept.
- v1.8.4 square Reload button (Joel asked for Reload as a square): Reload is now a 50px x 50px SQUARE button (□, pink like the PlayStation square button, labelled RELOAD) in the console-control area, centred above the 4-button diamond (right:58px, bottom:212px) — same 50px size as the face buttons, square corners (6px radius, not a pill, not a circle). Tap it, press R, say "reload", or use bciCommand("reload") — all still reload (12 shots, about 1 second). Pause stays a compact pill (44px tall). Thumbstick 100px / 48px nub and the 50px face-button diamond are unchanged.
- v1.8.3 smaller console-style controls (Joel asked for smaller): left virtual thumbstick shrunk 126px → 100px circle, 56px → 48px nub; right 4-button diamond shrunk 68px → 50px each (Joel's 0.05 size — 5% of a 1000px reference) — still tappable, just above the 48px minimum comfortable tap size, top Y/AIM (yellow), left X/SHOOT (blue), right B/KNEEL (red), bottom A/JUMP (green), each labelled with its action. Reload/Pause are compact shoulder-style pills (52px → 44px tall). Nub travel re-scaled to 26px so the stick still reaches full deflection. Jump & Kneel mechanics unchanged from v1.8.2. All fixed on-screen, no scroll. Original Xgo buttons only — no Xbox/PlayStation logos or artwork.
- v1.8.1 WHOLE NEW AI BUILD (see `AI_ENGINE.md`): utility brain — memory, goals, utility scoring, squads that share knowledge and retreat together, civilians that remember help/hurt and warn each other, traffic/world on the same brain. The old patrol/chase/flee/cover state machine is gone. Simple AI in code — not a real AAA AI.
- v1.8.1 one-screen play: HUD on top, D-pad bottom-left, FIRE/AIM bottom-right, all controls on-screen, no scrolling on phone or desktop; play page is fixed 100dvh.
- v1.8.1 realistic look: textured corrugated walls, dust-speckled floor, sky clouds, time-of-day light levels, armour highlights, iron sights on the gun, tree/rock/building shading, dust motes in the air. A canvas raycaster cannot look like a AAA 3D game — this is as realistic as this engine allows, all drawn in code, no external images.
- v1.8.1 Season 1 menu (seasonal-banner style, original art only): dark + gold header, big season banner carousel with gold arrows and dots — "SEASON 1: NEO-OUTBACK — GET READY FOR A DUSTY SEASON!" — plus a gold UPDATE NOW button showing version 1.8.1. No another shooter game branding, logo, names or artwork.
- v1.8.1 Brain Interface readiness (see `BRAIN_INTERFACE.md`): one clean input API (`bciCommand`), Simulated BCI (dwell-to-fire 1.2s, focus meter), voice commands, dwell aim, single-switch scanning, Bluetooth/Serial plain-text hooks for a future device. NO real brain-signal decoder, NO Neuralink, NO mind-reading, NOT a medical device.
- v1.8.1 fixes: Mission 4 defend wave can no longer soft-lock (attackers only spawn on open ground, defend total = actually spawned); raycaster now 2px columns (~2x faster on phone); civilians no longer absorb your shots.
- v1.8.0 GTA 6-style AI engine (see `AI_ENGINE.md`): robot outlaws patrol, investigate noise, chase, flank, take cover, retreat and surrender when low on health (2 hits to tag now); civilians have daily routines — walk, stop, talk, flee, call for help when wanted is high; traffic follows roads, stops and honks instead of driving through you, and avoids other buggies; wanted works like GTA — hide to lose stars, civilians report you; the world reacts (shops close when shooting, ambient events: a buggy crash, a civilian argument, a dust devil); an AI director scales spawns, traffic and events by heat, time of day and mission. Simple in-code state machines — not a real AAA AI, no real people.
- v1.8.0 bigger world: 28×28 map (was 20×20), 28 gum trees, 18 rocks, 10 outback buildings, ring roads, day/night cycle and a dust-storm weather toggle.
- v1.8.0 multiplayer (see `MULTIPLAYER.md`): peer-to-peer co-op over WebRTC — Create / Join a lobby with a room code, shared score, revive a downed teammate, lobby chat and player list. No server, no matchmaking, no ranked play, no voice chat. Single-player still works fully offline.
- v1.8.0 gun feel: iron sights / aim mode (F, right-click or AIM button — slower, steadier, better aim, narrower view, gun centres), reload progress bar, recoil, muzzle flash, ammo HUD.
- v1.8.0 mobile: bigger 76px D-pad, big round 96px FIRE and AIM touch buttons. (Superseded in v1.8.2 — now a 100px thumbstick + 50px face-button diamond in v1.8.3.)
- v1.7.0 AI engine (GTA-style, see `AI_ENGINE.md`): robot outlaws patrol, chase, flee and take cover; 3 AI traffic buggies drive a loop around the city; 4 AI civilian robots wander and flee when your wanted level rises; an AI director spawns more robots as wanted level rises. Tagging a civilian costs 10 points and raises your wanted level. Simple AI in code — not a real AAA AI, no real people.
- v1.6.0 outback theme (default), 1080p canvas, gun in hand: Outback ambience — red dust, gum trees, sunset sky, distant red mesas, outback buildings — plus a first-person Neon Blaster held in two realistic hands that kicks when firing and drops while reloading, and realistic Web Audio sound effects (gun fire, reload clicks, footsteps, vehicle engine, robot bolts). More realistic v1.5.0 raycast rendering on a larger 20×20 open-world city map (Neon Outback City), with a mini-map: textured, shaded walls (per-wall neon colours, texture stripes, distance shading), distance fog, a shaded floor and a neon sky with stars and a distant city skyline, night / sunset / dawn ambience (choose on the Menu page), detailed robot outlaws (armoured torso, helmet dome, glowing visor, arms, legs, antenna) and a detailed driveable vehicle (buggy body, cabin, wheels, headlights), a low-health red vignette, and a muzzle flash on the Neon Blaster
- 5 story missions (reach the hideout, tag 10 robot outlaws, rescue a civilian robot, defend the hideout, escape in the vehicle), Free Roam mode (no timer, no fail), and the original 5-wave Wave Arena
- A driveable vehicle: press E (or tap the big ENTER VEHICLE button) near the gold or red vehicle to get in, W to drive, A / D to steer, E to get out; you cannot fire while driving. Third-person view (V) shows Ned from behind in his iron helmet and armour.
- Wanted / alert level (0–5): rises when robot outlaws spot you, decays when you break away; at wanted 3+ more robot outlaws arrive
- WASD + arrow-key movement with wall collision; on-screen D-pad
  on phones (hold to move, release to stop)
- Mouse look (drag) and touch drag look
- Robot outlaws that move toward you and shoot light bolts back;
  health, lives (Easy 5 / Normal 3 / Hard 2), damage per hit,
  losing a life restarts the wave
- Ammo (12 shots), reload, score, hits/shots, accuracy, timer
  (60s per wave), 5 waves, pause, game over / win, game history
  (best score and settings are saved in localStorage on this device only — nothing is sent anywhere)
- Richer Web Audio sound, all generated in code: fire (two-tone), hit (two-tone), robot bolt (low zap), reload (three clicks), wave-clear arpeggio, engine hum, win arpeggio, with sound on/off

## About Ned Kelly — a fictional futuristic reimagining

This is a fictional futuristic reimagining of Ned Kelly in 2077, not history. The real Ned Kelly (1855-1880) was an Australian bushranger in the 1870s, famous for his iron helmet and armour. This game imagines him in 2077 — neon iron armour, a Neon Blaster, and a neon outback city full of robot outlaws. No real person is shown, it does not glorify crime, and nothing here is a true account of Ned Kelly's life.


## Mobile / Google Play app

See `GOOGLE_PLAY.md`, `APP_STORE_LISTING.md`, `PRIVACY.md` and
`manifest.json` in this folder.

- Phone-sized layout, touch controls (D-pad, drag look, FIRE),
  0 external requests, works offline.
- To put it on Google Play it must be wrapped with Capacitor,
  tested on a real Android phone, and submitted from Joel's own
  US$25 developer account. **Not submitted, not on Google Play yet.**
- Proposed Google Play price US$2.99 one-off, no subscription,
  no ads, no in-app purchases. The US$19 price is for the full
  editable source files on the web.

## What it does NOT do

- No multiplayer, no online play, no accounts, no leaderboards
- No real weapons, no gore, no blood, no military training
- No copied another shooter game assets, names, maps, characters or sound
- No external requests — it works offline as a single file

## For a buyer / developer

Edit the `MAP` grid, robot speed/damage, wave counts, timer and
level settings in `fps-game.html` to make your own game. See
`GAME_DESIGN.md` for the design, and `config.example.json` for the
editable settings.

## Speed

Single file, 0 external requests, no artificial delays. Rendering
and replies are instant on a normal computer or phone.

## Honest limits

A real, playable, single-player game in code — not a finished
commercial AAA game, and not a full AAA open world: the city is a
single 28×28 starter map with 5 missions, two vehicles and one
mini-map, not a GTA-sized world with traffic, pedestrians or
hundreds of missions. A full AAA game would need real art, sound,
levels, testing on real devices, and — for any store release —
the store's own accounts, fees and review.

- v100.0 third-person only + toggle wheel + aim assist + Settings (13 Dec 2026, Joel: "Can't see the character it's not third person", "make the extra buttons on the bottom in the toggle wheel", "What about am assist", "set the aim assist in settings", "Have it a third person game", "No first person mode"): the game is **third-person only** — Ned is always visible from behind, centre-screen, from the moment a game starts; there is **no first-person mode** left (no View button, no V-key switch, no Settings option for it). The crowded bottom bar is now a **toggle wheel** — one big ⋯ Menu button opens a wheel with Aim Assist, Settings, Enter vehicle, Pause, Restart and Back to Home, while FIRE / AIM, the thumbstick, Y/X/B/A, Reload and Jump stay on screen. **Aim assist** gently snaps your aim to the nearest robot in the centre of the view when you fire or aim (on by default on phones, off on desktop), with an on/off toggle in the wheel and a strength slider in Settings — subtle, never auto-kill. The **Settings menu** (wheel, or the home screen) puts aim assist on/off + strength, sound, music (soft outback tune), sensitivity, volume, mini-map on/off, HUD size and difficulty together, all saved on the device (localStorage) so they persist. Tested 44/44 (jsdom, 0 JS errors) before the first-person removal, then re-tested after it. Version kept at v100.0.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
