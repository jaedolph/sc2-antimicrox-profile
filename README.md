# SC2 AntiMicroX Controller Profile

Xbox Series Controller profile for StarCraft II using [AntiMicroX](https://github.com/antimicroX/antimicroX). Designed around SC2's **Grid Hotkey** layout, with 5 layers accessed by holding modifier buttons.

The profile is based on bindings from this project https://github.com/erfg12/Blizzard_Controller_Support. I have changed a couple of bindings, mainly to give quicker access to the "Attack" and "Stop" commands.

NOTE: There is no in game overlay for this layout

## Pre-requistites

- AntiMicroX installed
- Hotkeys set to grid layout.
- Edge scroll disabled (optional)

## Loading the profile

Simply download the [sc2.gamecontroller.amgp](sc2.gamecontroller.amgp) file and load it in to AntiMicroX.

## Layer System

| Hold Button | Active Layer | Purpose |
|---|---|---|
| *(none)* | **Set 1** — Default | Mouse cursor + camera + basic actions |
| **RB** | **Set 2** | Top-row abilities: Q W E R T + control group assign |
| **LB** | **Set 3** | Middle-row abilities: A S D F G + selection modifiers |
| **LT** | **Set 4** | Bottom-row abilities: Z X C V B |
| **RS** (Right Stick Click) | **Set 5** | Camera zoom controls |
---

## SC2 Grid Layout Reference

The three hotkey layers cover the full SC2 ability grid:

```
        A     X     Y     B    Menu
       ─────────────────────────────
Set 2:  Q     W     E     R     T
Set 3:  A     S     D     F     G
Set 4:  Z     X     C     V     B
```

## Set 1 — Default


| Input | Action |
|---|---|
| Left Stick | Mouse movement (speed 120, linear acceleration) |
| LS (Left stick click) | `Shift` |
| View (Back)  | `F10` (Open Menu) |
| Menu (Start) | `Escape` + `B` (Cancel action) |
| A | Left Click |
| B | `T` (Attack) |
| X | `W` (Stop) |
| Y | `F2` (Select all army) |
| ↑ | `1` |
| → | `2` |
| ↓ | `3` |
| ← | `4` |
| Right Stick ↑ | Up Arrow (Move camera up) |
| Right Stick ↓ | Down Arrow (Move camera down) |
| Right Stick ← | Left Arrow (Move camera left) |
| Right Stick → | Right Arrow (Move camera right) |

## Set 2 — Top-Row Hotkeys (hold RB)

Face buttons + View map to the Q–T ability row. D-pad assigns control groups.

### Face Buttons

| Button | Key |
|---|---|
| A | `Q` |
| X | `W` |
| Y | `E` |
| B | `R` |
| Menu (Start) | `T` |

### D-Pad — Control Group Assign

| Direction | Action |
|---|---|
| ↑ | `Ctrl + 1` |
| → | `Ctrl + 2` |
| ↓ | `Ctrl + 3` |
| ← | `Ctrl + 4` |

### Other

| Button | Action |
|---|---|
| LT | `Ctrl + F1` (Select all idle workers) |

---

## Set 3 — Middle-Row Hotkeys (hold LB)

Face buttons + View map to the A–G ability row. D-pad triggers selection modifier clicks.

### Face Buttons

| Button | Key |
|---|---|
| A | `A` |
| X | `S` |
| Y | `D` |
| B | `F` |
| Menu (Start) | `G` |

### D-Pad — Selection Modifiers

| Direction | Action |
|---|---|
| ↑ | `Ctrl` + Left Click |
| ← | `Shift + Ctrl` + Left Click |
| → | `Tab` |

### Other

| Button | Action |
|---|---|
| RT | `Ctrl + F1` (Select all idle workers) |

---

## Set 4 — Bottom-Row Hotkeys (hold LT)

Face buttons + View map to the Z–B ability row.

### Face Buttons

| Button | Key |
|---|---|
| A | `Z` |
| X | `X` |
| Y | `C` |
| B | `V` |
| Menu (Start) | `B` |

---

## Set 5 — Camera Zoom Controls (Hold RS)

| Direction | Action |
|---|---|
| Right Stick ↑ | Mouse Scroll Up (Zoom In) |
| Right Stick ↓ | Mouse Scroll Down (Zoom Out) |
| Right Stick → | `Delete` (Rotate Left) |
| Right Stick ← | `Insert` (Rotate Right) |

---

