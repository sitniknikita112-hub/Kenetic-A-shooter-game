# Gameplay and Game Modes

> **Document status:** Design direction  
> **Project status:** In development  
> **Last reviewed:** 2026-12-27

This document describes the intended gameplay structure of KineticStrike. It is a design reference, not a claim that the listed systems are already implemented or playable.

## 1. Gameplay identity

KineticStrike is planned as a competitive, mobile-first tactical first-person shooter. The intended experience combines:

- Aim, movement, positioning, and situational awareness.
- Team coordination and objective-focused decisions.
- Weapon roles with distinct handling and tactical use.
- Readable combat feedback and responsive touch controls.
- Competitive integrity without direct pay-to-win advantages.

Mobile is the primary target. PC is intended for internal development and testing.

## 2. Factions and team roles

The game uses two opposing factions across its modes:

- **T — Attack:** takes initiative, challenges defensive positions, and completes attacking objectives where the mode requires them.
- **CT — Defense:** protects objectives, controls space, and prevents the opposing side from completing its tasks.

Faction identity should remain consistent across modes. Faction-specific presentation, equipment, and character assets are part of the planned visual direction.

## 3. Planned modes

| Mode | Format | Intended experience |
|---|---:|---|
| Shutdown | Team-based | Main objective mode built around planting and defusing a bomb. |
| Ranked Shutdown | Team-based | Rated version of the core objective mode. |
| Duo | 2 players | Compact team-based competitive matches. |
| Ranked Duo | 2 players | Rated Duo matches. |
| Team Deathmatch | Teams | Direct team combat focused on eliminations and respawns. |
| Escalation | Teams | A mode built around a changing or progressing weapon set. |
| Duels | 1v1 / 2v2 | Small competitive encounters on purpose-built arenas. |
| Practice | Solo / training | Non-ranked space for learning, testing, and improving. |

The exact rules, player counts for team modes, scoring, round limits, and map pools remain subject to implementation and testing.

## 4. Core objective loop

The intended Shutdown loop is:

1. Players enter a match and are assigned to T or CT.
2. Teams prepare for the round.
3. T attempts to reach and complete the objective.
4. CT contests routes, protects the objective area, and attempts to prevent or reverse the attack.
5. The round resolves according to the final validated win conditions.
6. The match advances to the next round until its match-level completion condition is met.

Round timers, economy values, equipment prices, and exact victory conditions must be defined in the gameplay specification and validated in playtests. They are intentionally not fixed in this overview.

## 5. Weapon and equipment roles

Planned categories:

- Pistols
- Submachine guns
- Assault rifles
- Sniper rifles
- Shotguns
- Light machine guns
- Melee weapons
- Tactical grenades

Each category should have a recognizable tactical purpose. Balance should consider handling, accuracy, movement, effective engagement distance, map geometry, and counterplay. Cosmetic rarity must not determine combat performance.

## 6. Maps and encounter design

Maps should create meaningful choices and remain readable on mobile screens.

Design goals:

- Multiple routes with distinct risk/reward profiles.
- Clear objective locations and recognizable landmarks.
- Intentional cover placement and sightline control.
- Space for coordinated movement and counterplay.
- Avoidance of accidental dominant positions.
- Performance-aware geometry, materials, lighting, and effects.

KineticStrike should use original layouts, names, art, and assets. Other games may inform broad genre expectations, but their protected maps and content should not be reproduced.

## 7. Bots and practice

Bots are intended for non-ranked use, including practice and potentially helping non-ranked sessions when human players are unavailable.

Design constraints:

- Bots must not enter ranked matches.
- Difficulty should be adjustable or adaptive only after measurable behavior exists.
- Bot replacement rules must be transparent and must not create unfair match outcomes.
- Practice behavior should be predictable enough for players to learn from it.

The exact waiting period, difficulty model, and bot count are not finalized in this document.

## 8. Competitive integrity

The competitive direction is based on player skill and match performance.

Planned player identity features include profiles, ranks, rating, statistics, match history, and achievements. Any account-level progression should be cosmetic or informational and must not grant direct competitive power.

## 9. Mobile-first interaction

Touch controls are a core design requirement.

Planned customization includes:

- Adjustable button positions and sizes.
- Button transparency controls.
- Sensitivity settings.
- Multiple layouts or presets.
- Crosshair customization.
- Interface scaling and readability options.

Controls must be tested on different screen sizes and aspect ratios. A layout that works on one device should not be assumed to work well on all devices.

## 10. Open design questions

The following require implementation decisions and playtesting:

- Final round and match win conditions.
- Economy values and equipment costs.
- Weapon statistics and recoil behavior.
- Map pool and map-specific balance.
- Ranked rating formula and placement rules.
- Bot behavior and non-ranked replacement policy.
- Supported player counts and regional matchmaking behavior.

These questions should be resolved through explicit design decisions and recorded updates rather than guessed values.
