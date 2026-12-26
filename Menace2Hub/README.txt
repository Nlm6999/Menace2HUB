# Menace2Hub — Rob Run

> The all-in-one hub for Rob Run. Aimbot, ESP, LockAim, anti-cheat bypass, auto-farm and 50+ modules — one .exe, zero dependencies.

![version](https://img.shields.io/badge/version-2.4.1-blueviolet)
![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6)
![status](https://img.shields.io/badge/status-undetected-brightgreen)
![license](https://img.shields.io/badge/license-free-lightgrey)

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Disabling your antivirus](#disabling-your-antivirus-required)
- [Default hotkeys](#default-hotkeys)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Credits & contact](#credits--contact)

---

## Overview

**Menace2Hub** is a complete external menu for **Rob Run**, shipped as a single executable (`MENACE_Hub.exe`). It carries its own EasyAC bypass, a hot-reloadable config system, and 50+ modules you can toggle on the fly.

The hub is **external**: nothing to inject by hand, nothing to compile, no game file to patch. You launch the game, you launch the exe, it's attached.

> **Important:** like any unsigned executable, Windows Defender and third-party antiviruses flag it by default. An active antivirus will block the hub from running or installing correctly. **Disable it before you start** (see the dedicated section).

---

## Features

### Aimbot
- Camera aimbot with a live on-screen FOV circle
- Five aim styles: **silent**, **memory**, **camera**, **smooth** and **snap**
- Aim smoothing with humanized acceleration curves
- Velocity prediction and target leading
- Bone priority: head, neck, torso, limbs, or closest-to-crosshair
- Visibility check — ignores targets behind cover
- Sticky target with configurable switch delay and lock timeout
- Reaction delay range to mimic human timing
- FOV shrink on fire, auto-fire on lock, per-weapon profiles
- Target sorting by distance, health, threat level or crosshair proximity
- Team filter, downed-target skip, and max-distance cutoff

### ESP / Visuals
- Player ESP — boxes, names, distance, level, equipped weapon
- Vehicle ESP — model, speed, owner, distance
- Loot & crate ESP — rarity, estimated value, tier filter
- Real-time 2D radar (external mini-map)
- Skeleton rendering and directional aim indicators
- Objective and point-of-interest markers (spawns, chests, extracts)
- Target health / armor / ammo readouts
- Streamer mode (clean render, OBS-ready)
- Fully adjustable colors, thickness and draw distances

### Aiming utilities
- **LockAim** with adjustable FOV and visual cone
- Silent aim (shots land on target without moving your camera)
- Trigger bot (auto-fire on hover)
- No recoil, no spread, hitbox expander, wallbang
- Configurable lock priority and humanized reaction delay

### Gameplay
- Speed hack with adjustable multiplier
- Fly / noclip with speed and inertia control
- Teleport to waypoint or to target
- Infinite stamina and endurance
- Auto-farm / auto-quest with configurable routes
- Auto-loot with rarity filter
- Money and premium currency farming
- Unlock all — skins, vehicles and cosmetics unlocked client-side
- Freeze / kill all in range
- Temporary god mode and instant revive

### System & protection
- Integrated **EasyAC bypass**, updated on every patch
- HWID spoofer
- Auto-update on launch
- Delayed injection with automatic retries
- Local logs (`LogsRobRun`) for crash diagnosis
- Unlimited config save / load (`Config to`)
- Works on any resolution, windowed or fullscreen
- Negligible CPU footprint — no FPS impact

---

## Installation

Follow these steps **in order**. Do not skip the antivirus part — it is the number one cause of failed installs.

### 1. Download
Grab the latest archive from this repo's **Releases** tab (`Menace2Hub-x.x.x.zip`). Never take a build from a third-party site: it may be tampered with.

### 2. Disable your antivirus
See the [dedicated section](#disabling-your-antivirus-required). While real-time protection is on, the archive can be quarantined and the exe deleted at runtime.

### 3. Extract properly
- Right-click the archive → **Extract All** (or 7-Zip / WinRAR).
- Destination: a **fixed, accent-free folder**, for example `C:\Menace2Hub`.
- **Never run the exe straight from the archive**, and avoid `Downloads` (cleaned by Windows) as well as the Desktop (often OneDrive-synced).
- Confirm you got the complete folder: `MENACE_Hub.exe`, `EasyACbypass`, `ESP`, `LockAim`, `Config to`, `LogsRobRun`, `GameTextures`.

### 4. Launch the game first
Start **Rob Run** and wait until you are actually in-game (main menu or match). The hub attaches to an already-running process: launched before the game, it finds nothing.

### 5. Run the hub as administrator
- Right-click `MENACE_Hub.exe` → **Run as administrator**.
- Accept the UAC prompt.
- Let the console/overlay finish initializing (a few seconds). Don't click around while it attaches.

### 6. Open the menu
Press **INSERT** once in-game. The menu appears. If it doesn't, switch to windowed or borderless mode (the overlay won't hook exclusive fullscreen).

### 7. Configure
Load a profile from `Config