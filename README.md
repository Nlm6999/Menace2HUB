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
Load a profile from `Config to` or tune your modules by hand, then save under your own name. The hub remembers your last config between sessions.

### 8. Close cleanly
Close the menu (**INSERT**), then exit the game **before** closing the hub. Killing the hub mid-match can leave residual client-side state.

---

## Disabling your antivirus (required)

### Windows Defender
1. `Settings` → `Privacy & security` → `Windows Security` → `Virus & threat protection`.
2. `Manage settings` → turn off **Real-time protection**, **Cloud-delivered protection** and **App & browser control**.
3. On the same screen: `Exclusions` → `Add or remove exclusions` → **Folder** → select `C:\Menace2Hub`.
4. If Windows already deleted the exe: `Virus & threat protection` → `Protection history` → `Restore` on `MENACE_Hub.exe`.

### Third-party antivirus (Avast, Kaspersky, Bitdefender, Malwarebytes…)
Add an exclusion on the install folder **and** disable real-time protection during launch. Most suites also have an "unsigned program blocking" feature to switch off.

### After installing
You can re-enable your antivirus: once exclusions are in place, the hub keeps running untouched. Just remember to redo the exclusion if you move folders.

> This is a textbook false positive. The hub is packed and unsigned, which trips the "dropper" heuristics of most engines.

---

## Default hotkeys

| Key | Action |
|---|---|
| `INSERT` | Open / close the menu |
| `END` | Unload the hub |
| `F1` | Toggle main ESP |
| `F2` | Toggle aimbot |
| `F3` | Toggle LockAim |
| `F4` | Toggle trigger bot |
| `F7` | Cycle aim bone |
| `MOUSE5` | Lock / release target |
| `F5` | Save current config |
| `F6` | Reload last config |

All hotkeys are remappable in the `Settings` tab.

---

## Configuration

- Profiles are stored in `Config to/` as JSON.
- `config` and `config` (text) hold the hub's global settings — edit them outside the game, with the hub closed.
- Three sample profiles ship with it: **Legit** (subtle), **Balanced** (default), **Rage** (everything maxed).
- `GameTextures` drives ESP element rendering; `CharacterBuild` and `Vehicle` carry per-character and per-vehicle targeting presets.

---

## Troubleshooting

| Issue | Fix |
|---|---|
| Exe vanishes on launch | Antivirus not disabled or exclusion missing → redo the dedicated section |
| "Access denied" / write error | Hub not run as admin, or folder is protected → move it out of `Program Files` |
| Menu invisible | Switch to borderless windowed, disable Discord / GeForce Experience / Xbox Game Bar overlays |
| Cannot attach | The game must be launched **before** the hub and already in-game |
| Crash on injection | Delete `Config to` and relaunch with a blank config, then check `LogsRobRun` |
| Aim wobble / overshoot | Raise smoothing and lower FOV |
| Empty ESP | Check distance and rarity filters, then reset the profile |
| Instant close | Add an exclusion on `MENACE_Hub.exe` itself, on top of the folder |

---

## FAQ

**Is it detectable?**
The EasyAC bypass is updated on every game patch. A build can stay at risk for a few days after a major update: keep an eye on Releases.

**Do I need an account?**
No account, no key, no license. Download and play.

**Does it work in exclusive fullscreen?**
The overlay prefers borderless windowed. Aimbot and ESP still work in exclusive, but the menu may not show.

**Multiple accounts at once?**
One instance per machine.

**Does the hub modify game files?**
No. Everything is external and reloads each session.

---

## Credits & contact

Built and maintained by **[@primodvm](https://discord.com/users/primodvm)**.

- **Discord: `@primodvm`** — support, updates, other cheats, private builds, module requests.
- Before reporting a bug: attach your logs (`LogsRobRun`) and the hub version.
- Rebuilds for new patches ship on Discord first.

### Disclaimer
Use at your own risk. A cheat is still a cheat: bans happen, even on clean hardware.
