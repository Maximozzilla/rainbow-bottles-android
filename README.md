# NoPop Rainbow Bottles (Android)

A calm, family-friendly water-sort puzzle for Android: tap a bottle, tap
another to pour, and sort every colour into its own bottle. **40 levels
across 5 zones.** Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no lives, no energy timers, and no network needed.
They work fully **offline** and never interrupt play to sell you something.
Rainbow Bottles is part of the NoPop family; every NoPop title keeps this
promise.

## Features

- **40 levels in 5 zones** (8 levels each): Rainbow Falls, Sunset Lagoon,
  Berry Garden, Neon Nights and Crystal Caves. Colours rise from 3 to 10
  (bottles = colours + 2 spare empties, so up to 12 bottles). Finish a level
  to unlock the next; locked levels are greyed out with a lock. Each level
  earns up to ★★★ based on how few pours you use compared with the level's
  par, and progress, stars and best move counts are saved on-device. Any
  unlocked level can be replayed at any time — there is no way to lose.
- **Guaranteed solvable**: every level can be solved, and each level shows a
  **par** pour count in the corner HUD to aim for.
- **Colour-blind friendly**: every colour also carries its own symbol
  (★ ● ▲ ◆ ♥ ♠ ☀ ☾ ✚ ■), so colours can be told apart by shape as well as
  hue.
- **Forgiving help, always free**: unlimited **Undo**, **Restart** (itself
  undoable), a **Hint** button that highlights a good next pour, and a
  one-per-level **＋ Bottle** spare (using it caps that level at ★★).
- **Look & feel**: glossy glass bottles with cork-and-sparkle completion
  cues, a pour animation with a coloured stream, themed zone backgrounds, a
  menu and level select with stars and locks, and a small dimmed corner HUD
  (level, moves, par, sorted count) — no popups in the middle of the screen
  during play. The pause screen only appears when you tap pause; the
  complete screen appears only after the level is finished.
- **Touch-first**: big tap targets, selected bottle lifts, haptic feedback,
  and synthesized sounds with a mute toggle. No zoom, no scrolling, no
  network.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```


## Install

[Download RainbowBottles-v1.0.apk](https://github.com/minhasar/rainbow-bottles-android/releases/download/v1.0/RainbowBottles-v1.0.apk) on your phone and open it. Android may ask you
to allow installs from your file manager/browser once.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, or pick any
   unlocked level from **Levels**.
2. Tap a bottle to pick it up, then tap another bottle to pour. You can only
   pour onto the same colour or into an empty bottle, and as much pours as
   will fit.
3. Sort every colour into its own bottle to finish. Beat par for ★★★.
4. Stuck? **Undo**, **Hint**, **＋ Bottle** and **Restart** are always free.
