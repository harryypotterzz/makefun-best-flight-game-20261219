# Emberwing Valley — Ring Runner Flight

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/harryypotterzz/makefun-best-flight-game-20261219/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/harryypotterzz/makefun-best-flight-game-20261219/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

An original chase-view flight game in one static HTML file. Pilot a little
ember-orange bush plane down a green river valley: pine ridges on both sides,
a winding river below, clouds and birds overhead. Thread all 12 golden target
rings in order — each one pulses, is numbered, and pays more the closer to
centre you pass — then grease the landing on the home runway beside the red
hangar and windsock before the fuel clock runs out.

## How to play

Open `game/index.html` in a desktop browser (no network, no build step).

- **← → / A D** bank and turn · **↑ ↓ / W S** climb and dive
- **Mouse** also steers when no keys are held
- **Shift** throttle up · **Ctrl** brake · **R** restart
- Space or click to take off from the title screen

## What's in the cockpit

- Chase view with the aircraft in frame: spinning prop disc, lit instrument
  panel with coloured dials, pilot, nav lights, fixed gear
- HUD with altitude (ft), speed (kt), heading compass strip, throttle and
  attitude gauges, fuel bar, ring tracker, next-ring distance and a valley
  minimap showing the river, rings, runway and your plane
- Engine hum and ring chimes synthesised with WebAudio — no audio assets
- Miss a ring and the course crew re-hangs it ahead, so a run is never stuck;
  hit a ridge and the pines win

## Hand-in

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output directory
and writes `dossier.json` with the kit's `buildDossier`. Screenshots are real
renders of the game's own code in headless Chrome (`?shot=1..4` poses).

MIT licensed. Built for the make.fun "Make the best flight game" bounty.
