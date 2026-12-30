<div align="center">

# 🎯 RIVAL **DUEL**

**A fast-paced, single-file 3D arena shooter inspired by *Roblox Rivals*.**

![HTML5](https://img.shields.io/badge/HTML5-Single_File-0ea5e9?style=for-the-badge&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-r128-38bdf8?style=for-the-badge&logo=three.js&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-CSS-0284c7?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Weapons](https://img.shields.io/badge/Arsenal-44_Weapons-f59e0b?style=for-the-badge)

*First to 5 rounds wins. Out-aim, slide-jump, and eliminate your rivals in a crisp, stud-textured 3D arena.*

</div>

---

## ✨ Features

- **Authentic Roblox Aesthetic**
  - Procedurally generated **classic stud textures** across the arena floor, perimeter walls, and cover blocks.
  - Blocky **R6-style** AI bots sporting classic yellow smiley faces and team-colored torsos.
  - Bright daylight skybox with clean distance fog and crisp arcade lighting.
- **Full-Body Hitboxes & Crisp Feedback**
  - Head, torso, arms, and legs all register hits—backed by a forgiving outer hitbox shell and ray-to-body fallback so close shots never feel robbed.
  - Dynamic crosshair, hitmarker **X** (red on crits/headshots), floating damage numbers, colored tracers, damage/heal screen vignettes, and synthesized **Web Audio API** sound effects.
- **Real Multi-Stage Reload Animations**
  - First-person viewmodels bob, tilt on slide, zoom in on ADS, and animate per weapon:
    - **Rifles:** Magazine drop, re-insert, and bolt rack.
    - **Revolvers:** Spinning cylinder.
    - **Shotguns:** Pump rack.
    - **SMGs:** Rapid mag swap.
    - **Miniguns:** Barrel spin-up.
- **In-Duel Loadout Intermission**
  - Load into the arena first, then pick your **4-weapon loadout** (1 Primary, 1 Secondary, 1 Melee, 1 Utility) from a visual SVG card grid with a 12-second countdown timer and unlocked cursor.
- **Roblox Rivals Skins**
  - Swap skins live from the menu with matching tracer colors:
    - **AR:** `Default`, `AKEY-47`, `AUG`, `AK-47`, `Boneclaw`
    - **Revolver:** `Default`, `Keyvolver`
    - **Katana:** `Default`, `Saber`, `Keytana`, `Swordfish`

---

## 🎮 Game Modes

| Mode | Description |
| :--- | :--- |
| **1v1** | Classic head-to-head duel. First to 5 rounds. |
| **2v2** | You + 1 Blue Ally bot vs. 2 Red Rival bots. |
| **3v3** | You + 2 Blue Ally bots vs. 3 Red Rival bots. |
| **8v8 TDM** | All-out Team Deathmatch with 7 allies and 8 enemies. |
| **FFA** | Free For All against 7 purple-torso bots—every rival fights everyone else. |

---

## 🕹️ Controls

| Key / Input | Action |
| :--- | :--- |
| **`W` `A` `S` `D`** | Move |
| **`SPACE`** | Jump / **Double Jump** |
| **`SHIFT` / `C`** | **Slide** (speed boost + lower camera height) |
| **`LMB`** | Shoot / Slash / Use Utility |
| **`RMB`** | ADS Zoom / **Fan-Fire** (Secondary slot) |
| **`1` – `4`** | Switch between equipped Primary, Secondary, Melee, Utility |
| **`R`** | Reload current weapon |

> **Tip:** Holding your **Melee** (`3`) grants a **+24% movement speed boost** for faster rotations and slide-jumps.

---

## 🔫 Weapon Arsenal (44 Weapons)

Choose one from each category during the in-duel intermission:

- **Primary (16):** Assault Rifle, Burst Rifle, Shotgun, Sniper, Crossbow, Bow, SMG, Minigun, RPG, Flamethrower, Energy Rifle, Paintball Gun, Gunblade, Wildcat, Distortion, Permafrost.
- **Secondary (9):** Revolver, Handgun, Uzi, Shorty, Flare Gun, Exogun, Spray, Glass Cannon, Warper.
- **Melee (10):** Katana, Battle Axe, Scythe, Riot Shield, Fists, Chainsaw, Knife, Trowel, Maul, Trident.
- **Utility (9):** Medkit, Grenade, Flashbang, Smoke, Molotov, War Horn, Freeze Ray, Jump Pad, Tripmine.

---

## 🚀 Quick Start

1. Save `rival-duel.html` anywhere on your computer.
2. Double-click to open it in any modern browser (**Chrome**, **Edge**, **Firefox**, or **Safari**).
3. Select a **Game Mode** and optional **Skins**, then click **LOAD INTO DUEL**.
4. Pick your 4 weapons during the intermission and hit **DEPLOY NOW** (pointer lock engages automatically).

*No build tools, no server, and no local assets required—everything runs in a single self-contained HTML file.*

---

<div align="center">

<sub>Built with Three.js, Tailwind CSS, and pure JavaScript.</sub>

</div>
