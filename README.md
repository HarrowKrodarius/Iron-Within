# GrimWorld 40,000 - Iron Within [Unofficial]

The Iron Warriors as a hostile Chaos Space Marine faction for RimWorld 1.7, part of
GrimWorld Unofficial.

![RimWorld](https://img.shields.io/badge/RimWorld-1.7-orange)
![Status](https://img.shields.io/badge/Status-In_Development-yellow)
![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey)

> **In development.** The armour, weapons, workbenches, research and the hostile faction are
> defined but not tested in game yet.

## Planned first version

- Armour sets: Mark IV Maximus, Mark VI Corvus, Mark VII Aquila and Terminator, with
  helmets, shoulder pads and backpacks, plus the neural harness and the assault jump pack.
- 17 weapons, some with black casings and hazard stripes.
- Two workbenches and four research projects, in a research tab of their own.
- Combat Extended support, in `1.7/Mods/CombatExtended`.
- A hostile Iron Warriors faction that raids the colony, and an orbital arms dealer.

## Requirements

| Dependency | Requirement |
| --- | --- |
| RimWorld 1.7 | Required |
| Vanilla Expanded Framework | Required |
| GrimWorld Framework | Required |
| Core Imperialis | Required |
| Angels of Death | Optional |
| Combat Extended | Optional |
| Ideology | Optional |
| Biotech | Optional |
| Mankind's Finest | Optional |
| Odyssey | Optional |
| Save Our Ship 2 | Optional |

Angels of Death is not required, and every definition here has its own name, starting with
`GW_IW_`. When Angels of Death is active, each armour piece is made from the matching loyalist
piece. Without it, the armour costs the same materials as in Angels of Death, such as ceramite from
Core Imperialis.

Package ID: `Grimworld.IronWithin`

## Artwork

Textures are in `Common/Textures/Things/IronWithin`. Each armour piece has grey pictures and
colour masks for GrimWorld Framework's three-colour shader. Red in a mask takes the first
colour, green the second and blue the third; black stays as painted.

| Pieces | Colour 1 | Colour 2 | Colour 3 |
| --- | --- | --- | --- |
| Armour, helmets, jump pack | Iron (118, 123, 130) | Gold (205, 155, 60) | Red (200, 30, 30) |
| Shoulder pads | Iron (118, 123, 130) | Black (44, 44, 48) | Hazard yellow (228, 172, 44) |

For shoulder pads, `mask1` has one hazard pad and `mask2` has two black pads.
The hazard pad is on the right shoulder of power armour and the left shoulder of Terminators.
The weapon pictures have fixed colours and no masks.

## Credits and license

The artwork and the armour, weapon and workbench definitions are adapted from Angels of Death by the Original GrimWorld Team
and are used under CC BY-NC-SA 4.0. The Combat Extended values follow Combat Extended's own
patch for Angels of Death. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE).

AI-assisted tools are used during development. The maintainer reviews all changes.

This is a non-commercial, unofficial community project. It is not affiliated with or endorsed
by the Original GrimWorld Team, Ludeon Studios or Games Workshop.

- [Development Board](https://github.com/users/HarrowKrodarius/projects/2)
- [Discord](https://discord.gg/us55kPb4YE)
