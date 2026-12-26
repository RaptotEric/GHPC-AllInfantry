# All Infantry Transports (GHPC)

A MelonLoader mod for **Gunner, HEAT, PC!** that puts an infantry squad inside every IFV and armored personnel carrier, and adds a switchable **mounted fire** option so the squad can fight from the vehicle's firing ports.

## Features

- **Every IFV / APC carries a squad.** All vehicles of class IFV and APC that have no squad of their own (any mission, any place they appear) are automatically filled to full seats with the correct faction's vanilla infantry (USA / USSR / NVA / FRG). Vehicles that already have a vanilla squad keep it untouched.
- **Squads stay vanilla.** The vehicles get a normal `SquadData` through the game's own infantry manager, so they lock on, shoot, take casualties and can be ordered with the game's own infantry commands. Nothing in the original infantry, seat or AI code is modified.
- **Mounted fire toggle.** In the infantry menu (Q) there is a `Mounted Fire` / `乘车射击` entry that can be switched on and off at runtime (off by default on every start). While it is on, the squad fires from the vehicle's own firing ports.
- **Vanilla ammunition and audio.** Each burst uses the vehicle's own 7.62 mm coaxial ammunition type as a vanilla `LiveRound` projectile (M2 `7.62x51mm Tracer M62` at 853 m/s, BMP-1/2 `7.62x54mm Tracer` at 700 m/s) with vanilla tracer, gravity, penetration, impact effects and the vehicle's own machine-gun sound. No custom tracer drawing and no fake hitscan damage.
- **Player faction only.** Only IFVs of the player's faction are armed, so enemy AI vehicles never fire from their ports.
- **Fire conditions.** Firing needs: same faction, toggle on, mission playing, not paused, squad fully seated, and the vehicle not neutralized / destroyed / abandoned. Opening a door, dismounting, pausing or switching the toggle off stops fire immediately.
- **400 m limit** with irregular 3–5 round bursts at randomized intervals, each port firing on its own phase.
- **Per-vehicle port layout** taken from each model's own port nodes: M2 Bradley 4, Marder 2, BMP-1 family 9, BMP-2 family 7. Puma and pure APCs do not use mounted fire.

## Requirements

- Gunner, HEAT, PC! `0.1.0-alpha+20261222` (Unity 2022.3.62f2)
- MelonLoader **0.7.3** (net472)

## Install

1. Quit the game completely.
2. Put `GHPCAllInfantry.dll` into `...\Gunner HEAT PC\Bin\Mods\`.
3. Start the game. `Bin\MelonLoader\Latest.log` should contain `All Infantry Transports v1.5.0 loaded`.

The release ZIP already follows the mod-manager layout (`Mods/GHPCAllInfantry.dll`), so manual installation and the mod manager both work.

## Notes

- The mod only lives in `Bin\Mods`; it does not overwrite any game asset or save file.
- The toggle is runtime-only and starts off on every launch, so nothing changes until you turn it on.

## Changelog

### v1.5.0

- Removed all extra port marker meshes entirely — no black port plates or glowing bars are drawn on any vehicle.
- Fixed v1.4's regression where the toggle was on but the ports stayed silent: the extra `IsSeated` target filter added in v1.4 is gone, target selection is back to the game's own `Targetable` eligibility.
- Shooting still uses the game's own flying tracer rounds, muzzle flash and machine-gun sound from each vehicle's real port positions.
- Kept: player-faction-only arming, 400 m range, Q toggle, irregular 3–5 round bursts, vanilla infantry logic untouched.

### v1.4.0

- Port position and line-of-sight fixes, armor-owner resolution through `UniformArmor` / `VariableArmor`.

### v1.0.0 – v1.3.0

- Automatic squad fill for all IFVs and APCs, Q-menu mounted fire toggle, vanilla ammunition and audio, player-faction restriction.
