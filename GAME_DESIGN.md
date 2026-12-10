# Ned Kelly: Future Killer — Game Design (v1.8.4, open-world real game — whole new AI brain + one-screen controls + Season 1 menu + Brain Interface readiness)

## Concept

A friendly futuristic game, not a war game. The year is 2077. The player is Ned Kelly, reimagined as a futuristic outlaw hero in neon iron armour, in Neo-Outback City — a neon-lit outback city of the future. Red robot outlaws roam the city and shoot harmless light bolts back; the player tags them with a Neon Blaster (a harmless light-tag tool). Energy cores are bonus targets. There is no enemy person, no blood, and no gore.

## About Ned Kelly — a fictional futuristic reimagining

This is a fictional futuristic reimagining of Ned Kelly in 2077, not history. The real Ned Kelly (1855-1880) was an Australian bushranger in the 1870s, famous for his iron helmet and armour. This game imagines him in 2077 — neon iron armour, a Neon Blaster, and a neon outback city full of robot outlaws. No real person is shown, it does not glorify crime, and nothing here is a true account of Ned Kelly's life.


## v1.6.0 — Outback theme, 1080p, visible gun and hands, realistic sound

**Outback theme (default ambience):** the Neo-Outback — red-dust ground, gum trees in the world and on the horizon, a low neon sun, distant red mesas, and outback buildings in red rock / corrugated iron, with dusty orange distance fog. Night / Sunset / Dawn ambience are still available on the Menu page.

**1080p:** the game canvas is 1920×1080 internally and scales to fit the screen or phone (CSS `aspect-ratio: 16/9`), so the picture stays sharp on big screens.

**Visible gun and hands (first-person viewmodel):** a realistic Neon Blaster held in two hands at the bottom of the screen, drawn in 3D perspective — dark iron body, neon gold trim, neon sight, barrel, grip and foregrip, with two skin-tone hands and iron-armour cuffs. It kicks up when you fire, flashes at the muzzle, and drops and tilts while you reload.

**Realistic sound effects:** all synthesised in Web Audio, no copyrighted sounds and no audio files — gun fire (noise burst + low thump), reload clicks, footsteps on red dust, vehicle engine hum, robot bolt (descending tone), hit, wave-clear and win jingles, game-over tones.

## v1.8.3 — smaller console-style controls (v1.8.2 Jump & Kneel kept)

- **v1.8.4 square Reload (Joel: "put reload as square"):** Reload is a 50px x 50px SQUARE button (□, pink, labelled RELOAD) above the face-button diamond, centred on the diamond's middle column (right:58px, bottom:212px, 8px gap above the diamond) — square corners (6px radius), tap / R / voice "reload" / bciCommand("reload") all work; Pause stays a 44px pill. Thumbstick and 50px diamond unchanged.
- **v1.8.3 shrink (Joel: "Small"):** thumbstick 126px → 100px outer circle, nub 56px → 48px, nub travel re-scaled to 26px; face buttons 68px → 50px each (Joel's 0.05 size — 5% of a 1000px reference; still tappable, just above the 48px minimum); Reload/Pause pills 52px → 44px tall; diamond container 204px → 150px. Same Xbox/PlayStation-style layout, colours, letters and labels; all fixed on-screen, no scroll.

## v1.8.2 — console-style controls, Jump & Kneel

- **Left: virtual thumbstick** (100px outer circle, 48px nub, v1.8.3 — was 126px/56px in v1.8.2): drag the nub to move, like a console left stick. Release to stop. Keyboard WASD still works.
- **Right: 4 face buttons in a diamond, 50px each** (v1.8.3, 0.05 scale — was 68px in v1.8.2; still tappable, clear gaps): top Y/AIM yellow, left X/SHOOT blue, right B/KNEEL red, bottom A/JUMP green. Each button shows its letter and its action (JUMP / KNEEL / SHOOT / AIM).
- **Jump** (Space / A): short 0.6s hop with a sound and a visual hop of the gun; you can still shoot while jumping.
- **Kneel/Crouch** (C / B, toggle): slower movement (0.06), steadier aim, robot bolts do half damage, HUD shows Stance: Kneeling/Standing.
- **Reload/Pause** are shoulder-style pills in the bottom bar (44px tall in v1.8.3 — was 52px).
- Original Garland buttons only — no Xbox/PlayStation logos, trademarks, or exact controller artwork. All controls fixed on-screen, no scroll, play page 100dvh.

## v1.8.1 — whole new AI, one-screen play, realistic look, Season 1 menu, Brain Interface

- **AI rebuilt from scratch** (see `AI_ENGINE.md`): utility brain — memory, goals, utility scoring, squads, civilian trust/fear, traffic/world on the same brain. Old state machine gone. Plays differently: robots lose you when you break contact, flank in a pincer, retreat as a squad, civilians remember you.
- **One-screen play:** fixed 100dvh play page, HUD top, D-pad bottom-left, FIRE/AIM bottom-right, Reload/Vehicle/Pause in a bottom bar, mini-map top-right, mission tracker top-left — no scrolling on phone (390×844) or desktop (1920×1080).
- **Realistic look:** textured walls, dust floor, clouds, light levels by time of day, armour highlights, iron sights, shaded trees/rocks/buildings, dust motes. Canvas raycaster — as realistic as this engine allows, no external images.
- **Season 1 menu:** dark + gold, banner carousel (3 original banners), gold arrows + dots, gold UPDATE NOW button, version 1.8.1 shown. Original art only.
- **Brain Interface** (see `BRAIN_INTERFACE.md`): `bciCommand()` API, Simulated BCI, voice, dwell, single-switch, Bluetooth/Serial hooks. No real BCI/Neuralink/mind-reading, not a medical device.
- **Fixes:** Mission 4 soft-lock fixed, 2px raycast columns (~2x faster), civilians no longer block shots.

## v1.8.0 — bigger world, GTA 6-style AI, multiplayer, gun feel

**Bigger world:** 28×28 map (was 20×20), 28 gum trees, 18 rocks, 10 outback buildings, ring roads. Day/night cycle (time passes as you play, or pick Day / Sunset / Night / Dawn) and a dust-storm toggle (orange dust, low visibility, thicker fog).

**GTA 6-style AI:** see `AI_ENGINE.md` — routines, traffic that stops/honks/avoids, GTA wanted (hide to lose stars, civilians report you), robot states patrol / investigate / chase / flank / cover / retreat / surrender, world reactions and ambient events, AI director scaled by heat, time of day and mission.

**Multiplayer:** see `MULTIPLAYER.md` — WebRTC peer-to-peer co-op, 2–4 players, room code, shared score, revive a downed teammate, lobby chat. No server, no matchmaking.

**Gun feel:** iron sights / aim mode (F / right-click / AIM), reload progress bar, recoil, muzzle flash. **Mobile:** 76px D-pad, 96px round FIRE and AIM buttons (superseded in v1.8.2 — 100px thumbstick + 50px face-button diamond in v1.8.3, Jump & Kneel). **Performance:** 1920×1080, 60fps target, 0 external requests in single-player.

## AI engine (v1.7.0) — GTA-style AI in code

See `AI_ENGINE.md` for the full design. Robot outlaws now have a 4-state AI (patrol / chase / flee / cover); 3 AI traffic buggies drive a loop around the city; 4 AI civilian robots wander and flee when your wanted level rises; an AI director spawns more robots as wanted level rises. Tagging a civilian costs 10 points and raises your wanted level. Simple AI in code — not a real AAA AI, no real people, single-player local only.

## Open world (v1.5.0) — like another shooter game crossed with GTA, original only

**Price:** web / source files **US$19** one-off (was US$29 in v1.7.0, US$49 in v1.5.0); proposed Google Play price US$4.99 → **US$2.99** one-off (Joel keeps about US$2.54 after Google's 15% fee on the first US$1M per year).

The city is now a larger **28×28 open-world map** (v1.8.0; was 20×20) — Neon Outback City, with streets, building blocks, a hideout, a vehicle and an escape zone, plus a mini-map (green = hideout, gold = vehicle, blue = escape zone, red = robot outlaws, white = you).

**Three game modes:**
- **Story (default):** 5 missions — Mission 1, reach the green hideout (+100); Mission 2, tag 10 robot outlaws (+100); Mission 3, rescue the trapped civilian robot (+150); Mission 4, defend the hideout — tag the 5 attacking robots (+150); Mission 5, get in the gold vehicle (press E) and drive to the blue escape zone (+200). Story timer: 420 seconds.
- **Free Roam:** explore the city with no timer and no fail — tag robot outlaws, drive the vehicle, watch your wanted level.
- **Wave Arena:** the original 5-wave game, unchanged.

**Driveable vehicle:** press E near the gold vehicle to get in. W drives, A / D steer, E gets out. Driving is faster (0.22 per tick vs 0.12 on foot). You cannot fire while driving.

**Wanted / alert level (0–5):** robot outlaws that spot you (within 6.5 cells) raise your alert; it decays when you break away. Wanted = alert / 20, capped at 5. At wanted 3+, extra robot outlaws arrive (up to 8 on the map).

**Mission complete / fail screens:** finishing Mission 3 shows "Mission complete — you escaped Neon Outback City in the vehicle!"; running out of time in Story shows the mission failed; losing all lives is game over in every mode.

## Why original, not another shooter game and not GTA

- No COD name, logo, character, map, weapon name, sound or art is used.
- The weapon is called a **Neon Blaster** and only tags robot outlaws / energy cores.
- Enemies are robot outlaws with a single eye, not soldiers.
- The map is a simple original 20×20 grid made for this game — a neon outback city in 2077, in neon red, gold and purple. No another shooter game or GTA map, street, building or car is copied; the vehicle is an original made-up city buggy with no real car brand.
- The art is plain canvas shapes, not copied assets.

## Core loop (real game)

1. Choose a game mode (Story / Free Roam / Wave Arena) and a difficulty (Easy / Normal / Hard) and start.
2. Story: follow the mission text and the mini-map. Wave Arena: Wave 1 begins — robot outlaws drift toward you, energy cores wander.
3. Move (WASD / arrows), look (mouse drag / touch drag).
4. Shoot robot outlaws: +20 points each. Shoot energy cores: +10.
5. Robot outlaws shoot back: a bolt in view at close range costs
   8 (Easy), 10 (Normal) or 14 (Hard) health.
6. Ammo: 12 shots, then reload (R, about 1 second).
7. Health 0 costs a life and the wave restarts with full health.
   Out of lives = game over.
8. Clear all robot outlaws in a wave: +50 bonus, next wave starts.
9. Clear Wave 5: you win. Timer runs out on a wave: game over.

## Health, lives and ammo

| Difficulty | Robot damage | Robot speed | Lives | Shot gap |
|---|---|---|---|---|
| Easy | 8 | slow | 5 | 2.6s |
| Normal | 10 | medium | 3 | 2.0s |
| Hard | 14 | fast | 2 | 1.5s |

- Player health: 100, restored on a new wave / after losing a life.
- Magazine: 12 shots. Reload: ~1 second, no shooting while reloading.

## Waves

| Wave | Robots (Normal) | Note |
|---|---|---|
| 1 | 4 | slow start |
| 2 | 5 | faster |
| 3 | 6 | faster |
| 4 | 7 | faster |
| 5 | 8 | fastest — win if cleared |

Robot count = difficulty base + wave − 1; speed also rises each wave.

## Sound

Richer Web Audio oscillator tones in v1.5.0, all generated in code — no
sound files, no copyrighted sounds. Fire (880 Hz + 440 Hz sawtooth),
hit (1046 Hz + 1318 Hz), robot bolt (180 Hz + 120 Hz low zap),
reload (330 / 523 / 660 Hz clicks), wave clear (523 / 659 / 784 Hz
arpeggio), engine hum (90 Hz), win arpeggio. Sound on/off on the Menu page.

## Rendering

A more realistic raycaster in v1.5.0: for each screen column, a ray is cast from the
player until it hits a wall; wall height is drawn from the distance.
Walls are textured and shaded — per-wall neon colours (red / purple / cyan, cycling by
wall position), vertical texture stripes, brightness falling with distance, and
distance fog blending far walls into the night. The ceiling is a neon sky
gradient with stars and a distant city skyline silhouette; the floor is a
shaded gradient with perspective lines. Night / sunset / dawn ambience
(chosen on the Menu page) changes the sky, ground, fog and wall palette.
Robot outlaws are drawn far-to-near, sized by distance, as detailed figures —
armoured torso with chest light, helmet dome with glowing visor, arms, legs,
antenna with a blinking light, ground shadow and a walking bob — not discs.
Energy cores are glowing pulsing orbs. Markers are beacon pillars of light;
the vehicle is a detailed buggy (body, cabin, windscreen, wheels, headlights).
A red flash shows when a robot bolt hits you, a red vignette appears at low
health, and the Neon Blaster has a muzzle flash. This keeps the file small,
fast and offline, and easy to read and change.

## Controls

- W / Up: forward · S / Down: back · A / D: strafe
- Mouse drag / touch drag: look
- Click / Space / FIRE button: shoot
- R / Reload button: reload
- P / Pause button: pause / resume
- Restart button: restart the game

## What a buyer can change

- `MAP` — the 28×28 grid (`#` = wall, `.` = open); `HIDEOUT`, `ESCAPE` and `VEHICLE_SPOT` set the mission markers
- `MISSIONS` — the 3 story mission texts; mission bonuses (+100 / +100 / +200) and the 300s story timer
- `DIFF` — difficulty: robot speed, damage, lives, shot gap, count
- `MAX_WAVE`, `MAG` (magazine size), point values, timers
- Target colours/speeds, player speed, raycast field of view, neon city colours

## What it is not

Not a hosted multiplayer game, not a full AAA game, and not a full AAA open world — one 28×28 starter city, 5 missions, one vehicle and one mini-map, not a GTA-sized world with real traffic jams, pedestrians or hundreds of missions. The v1.8.0 AI is a set of simple in-code state machines, not a AAA AI. Multiplayer is peer-to-peer only (see MULTIPLAYER.md). Not military training, not a real-weapon simulator. Single-player, local only. A buyer who wants
those things needs a real game team, real art/sound, networking, and
store review.
