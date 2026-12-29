# Fight Night Round 3 Mods

**An in-game mod menu for the Fight Night Round 3 PC recomp.** Faster heavyweights, new cameras, a first person view, and sliders for gameplay and the CPU. Change everything live, mid-fight.

**Created by BearDad** · Built for [Fight Night Round 3 Recomp](https://github.com/djultra64/Fight-Night-Round-3-Recomp) by [djultra64](https://github.com/djultra64)

> **Version 2.3 (beta).** Unofficial and free. You need your own copy of the game and the recomp. No game files are included.

## Why

In the original game, heavyweights punch as if they are underwater. This mod speeds them up, then lets you tune the rest of the fight to your taste.

## Features

### Gameplay
| Setting | What it does | Starts at |
| --- | --- | --- |
| Punch Speed: Lighter Classes | 160 lb and under | 100% |
| Punch Speed: Light Heavyweight | 161 to 175 lb | 110% |
| Punch Speed: Heavyweight | 176 lb and up | 120% | I prefer 110-120%
| Punch Damage | How much clean punches hurt | 100% |
| Movement Speed | Footwork, circling and lunges | 100% |
| Stamina Cost | Energy spent per punch | 100% |

100% is always the original game.

### CPU opponents
- **Aggression:** how busy they are
- **Blocking:** how often they guard
- **Footwork:** circle more, or stand their ground
- **Reactions:** sharper or slower timing, on top of the game's difficulty
- **Punch Speed:** separate from yours

### Cameras
- **First Person:** see through your boxer's eyes, gloves up, with the view moving as your head does
- **Champion Style:** close, slightly raised and angled
- **UFC 6 Style:** a long lens, straight side-on
- **TV Broadcast:** higher and further back
- **Your own:** adjust distance, height, angle, zoom and more, then save it

Each camera is a small text file, so they are easy to share.

### Rocked moments
- **Rocked Zoom:** moves in while either boxer is hurt, from 0 to 50%
- **Rocked Effect:** turns the original blur and white flash on or off

## Requirements

- Windows
- [Fight Night Round 3 Recomp](https://github.com/djultra64/Fight-Night-Round-3-Recomp), v1.0.9 or v1.0.10, already working
- [ReShade](https://reshade.me) 6.8 or newer, the version **with full add-on support**
- Your own dumped copy of Fight Night Round 3 - Xbox 360

## Install

1. Install ReShade for `fnr3.exe` and choose **Vulkan**.
2. Extract the mod zip.
3. Copy `fnr3-mods.addon64` and the `mods` folder next to `fnr3.exe`.
4. Start the game. A small **MODS** hint appears in the top right corner.

**Updating from any 2.x version:** close the game and replace `fnr3-mods.addon64`. Your settings are kept.

**Removing it:** delete `fnr3-mods.addon64` and the `mods` folder.

## Controls

| Action | Controller | Keyboard |
| --- | --- | --- |
| Open the menu | L3 + R3 | F8 |
| Move and adjust | D-pad | Arrow keys |
| Change page | LB / RB | Q / E |
| Reset a slider | X | R |
| Close | B | Esc |

Pause the fight before opening the menu. The game keeps running behind it.

## Common questions

**The menu does not appear.**
Look for `mods\log.txt`. If it is missing, ReShade did not load the mod. Check that you installed the version with add-on support.

**I can't see my gloves in first person.**
Lower **Eye Forward** or **Look Height**. If they fill the screen, raise **Eye Forward**.

**First person makes me dizzy.**
Lower **Head Turn** or raise **Steadiness**.

**My antivirus flagged it.**
The file is unsigned and changes a running game, which some scanners distrust. It has no online features and only writes its own files in the game folder. If you are unsure, don't run it.

**Does it change my game files?**
No. It works while the game runs, and deleting it puts everything back.

## Known limits

- This is a beta. The camera and control fix for knockdowns still needs more testing in real fights.
- Replays, corner scenes and training keep their original cameras.
- Other versions of the recomp may not work.

## Reporting a problem

Please include:
- your recomp and ReShade versions
- the camera you were using
- what happened just before the problem
- your `mods\log.txt`

## Credits

- **BearDad:** creator of this mod
- **[djultra64](https://github.com/djultra64):** creator of [Fight Night Round 3 Recomp](https://github.com/djultra64/Fight-Night-Round-3-Recomp), the PC version this mod runs on. None of this would be possible without it.
- [ReShade](https://github.com/crosire/reshade), [MinHook](https://github.com/TsudaKageyu/minhook) and [Dear ImGui](https://github.com/ocornut/imgui), whose licences are in the download

## Legal

This is an unofficial fan project. It is not affiliated with or endorsed by Electronic Arts or the recomp's developer. All trademarks belong to their owners. It contains no game code or assets. Please don't ask for copies of the game.
