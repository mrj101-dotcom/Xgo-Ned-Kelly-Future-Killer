# Ned Kelly: Future Killer — Brain Interface (BCI) Readiness (v1.8.1)

## What this is — read this first

This game has a **Brain Interface input mode**. It does **NOT** do any of these:

- **No real brain-signal decoder.** Nothing in this file reads brainwaves, EEG,
  or any neural signal. There is no decoder, no classifier, no mind-reading.
- **No Neuralink connection.** No link to Neuralink, Synchron, Blackrock, or any
  BCI company or implant. The game has never talked to a brain implant.
- **No medical BCI.** This is a game input option, not a medical device, not a
  treatment, not a diagnosis, and not an assistive-medical product.

A **real** brain-computer interface would need an approved medical device,
clinical approval, a trained setup, and the user's informed consent — none of
that is here, and none of it is claimed. If you ever use a real BCI device with
this game, that device, its maker and its clinician are responsible for the
medical side; this game only ever receives plain-text commands like `FIRE`.

## What works TODAY (no device needed)

Everything below runs in the single `fps-game.html` file, right now:

### 1. One clean input API — `bciCommand(cmd)`

The whole game reads input through one function:

```js
bciCommand("fire" | "reload" | "aim" | "pause" | "vehicle" | "jump" | "crouch"
         | "forward" | "back" | "left" | "right")
```

Keyboard and touch already feed this same API. Every other input mode below
is just another way of calling it — so a future device only ever has to send
those words, and the game will do the rest.

### 2. Simulated BCI mode

Menu → Brain Interface → **Simulated BCI**. For testing the idea without any
hardware:

- **Focus meter:** the HUD shows Focus %. Aiming at a robot builds focus.
- **Dwell to fire:** keep the crosshair on a robot for **1.2 seconds** and the
  game fires by itself — staring is the trigger, the way a gaze / focus BCI
  would work in principle.
- **Hold to charge:** holding FIRE builds a shot the same way.

This *simulates* the experience. It does not read your brain — it reads where
your crosshair is pointing.

### 3. Voice commands

Menu → Brain Interface → **Voice commands** (or the "Start voice commands"
button). Uses the browser's Web Speech API where the browser allows it
(Chrome works best; it needs microphone permission, which you grant or refuse
yourself). Say:

> "fire" · "reload" · "aim" · "jump" · "crouch" · "forward" · "back" · "left" · "right" ·
> "vehicle" · "pause"

If the browser has no speech recognition, the game says so and falls back to
Simulated BCI / single-switch — it never pretends voice is working when it is not.

### 4. Dwell aim mode

Menu → Brain Interface → **Dwell aim**. Same 1.2-second crosshair dwell-to-fire
as Simulated BCI, without the focus meter. Made for eye-gaze / head-movement
style play: point, hold, fire.

### 5. Single-switch mode

Menu → Brain Interface → **Single-switch**. For players who can only press one
button:

- A gold outline cycles through FIRE → AIM → RELOAD → VEHICLE → PAUSE →
  D-pad (up / left / down / right) every 1.2 seconds.
- Press **Space**, **Enter**, or tap the screen to use whichever control is
  highlighted. Movement keys fire for 0.6 seconds per press.

## Hooks for a FUTURE device (placeholders only)

Two functions exist in code so a future device *could* plug in later. They are
**hooks, not connections**:

- `bciConnectBluetooth()` — asks the browser (Web Bluetooth) to pick a device
  *you* choose. It does not connect by itself, reads no brain signals, and only
  understands plain-text commands (`FIRE`, `LEFT`, `RIGHT`, `RELOAD`) sent by
  the device. If the browser has no Bluetooth, it says so.
- `bciConnectSerial()` — asks the browser (Web Serial) to pick a serial port
  *you* choose, opens it at 9600 baud, and reads plain-text lines, one command
  per line, into the same `bciCommand()` API. If the browser has no Serial, it
  says so.

Neither hook claims a device is connected, paired, or working. A real BCI
device maker would need to send those plain-text commands from their own
approved hardware and software — this game cannot do that part for them.

## How to try it (today, no device)

1. Open `fps-game.html`, go to the Menu page, find the **Brain Interface** card.
2. Pick **Simulated BCI**, press **Start game**, aim at a robot and hold your
   aim for 1.2 seconds — it fires.
3. Or pick **Voice commands**, allow the microphone, and say "fire".
4. Or pick **Single-switch** and press Space when the gold outline is on FIRE.

## Honest limits (kept in the game too)

- Simulated BCI is a simulation: it watches the crosshair, not your brain.
- Voice depends on the browser and microphone permission; it can mis-hear.
- Dwell firing is slower than tapping FIRE — that is the trade-off for
  hands-free play, and it is by design.
- Bluetooth / Serial hooks are untested against any real BCI hardware, because
  no such hardware was available or claimed. Do not buy a device expecting this
  game to drive it out of the box.
- This game is not a medical device and must not be used as one. If you have a
  medical condition, talk to your clinician — not to this game.
