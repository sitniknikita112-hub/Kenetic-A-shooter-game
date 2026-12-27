<p align="center">
  <img src="assets/kineticstrike-banner.svg" alt="KineticStrike — Tactical FPS for Mobile" width="100%">
</p>

<div align="center">

# KINETICSTRIKE

### COMPETITIVE MOBILE FPS · TACTICAL COMBAT · BUILT FOR SKILL

**Precision. Teamwork. Momentum.**

[![Status](https://img.shields.io/badge/status-in%20development-red?style=flat-square)](#development-status)
[![Platforms](https://img.shields.io/badge/platforms-iOS%20%7C%20Android%20%7C%20PC-222222?style=flat-square)](#platforms)
[![Engine](https://img.shields.io/badge/engine-Unity%206-black?style=flat-square&logo=unity)](#technology-direction)
[![Project](https://img.shields.io/badge/type-independent%20game%20project-333333?style=flat-square)](#about-the-project)

</div>

---

## About the project

**KineticStrike** is an independent, mobile-first first-person shooter in development. It is being designed around competitive tactical gameplay, responsive controls, team coordination, and a distinct visual identity.

The project combines round-based objective combat with smaller competitive formats, a broad weapon roster, cosmetic customization, and long-term player identity systems. The primary design target is mobile, with PC intended for internal development and testing.

> **Important:** KineticStrike is not a released game. This page describes the current project vision and planned direction. Features listed as planned are not claims of completed or playable functionality. Design details may change as systems are prototyped and tested.

## Design pillars

| Pillar | Direction |
|---|---|
| Skill first | Aim, positioning, timing, awareness, and decision-making should matter. |
| Tactical teamwork | Players should coordinate roles, routes, and objective play. |
| Mobile-native | Controls and interface must be designed for touchscreens, not simply copied from PC. |
| Competitive integrity | No direct pay-to-win advantages. |
| Clear feedback | Combat, sound, interface, and match state should communicate useful information. |
| Original identity | Distinctive art direction, maps, names, and progression systems. |

## Core gameplay

Matches are built around two opposing factions:

- **T — Attack:** take control of objectives and complete attacking tasks.
- **CT — Defense:** protect objectives and stop the opposing team.

The intended combat experience emphasizes accuracy, positioning, timing, communication, utility usage, and tactical decision-making.

### Match structure

The main competitive direction is a round-based objective mode:

1. Teams are assigned attacking and defending roles.
2. The attacking side attempts to complete the objective.
3. The defending side tries to prevent the objective or stop its completion.
4. The round resolves according to the mode's win conditions.
5. The match continues through a series of rounds.

The exact round count, economy values, timers, and win conditions require in-game balancing and are not declared final here.

## Planned game modes

| Mode | Format | Concept |
|---|---:|---|
| Shutdown | Team-based | Core plant-and-defuse objective mode. |
| Ranked Shutdown | Team-based | Rated version of the objective mode. |
| Duo | 2 players | Small-team competitive format. |
| Ranked Duo | 2 players | Rated Duo matches. |
| Team Deathmatch | Teams | Direct team-versus-team combat. |
| Escalation | Teams | Combat built around weapon progression. |
| Duels | 1v1 / 2v2 | Compact competitive encounters on purpose-built arenas. |
| Practice | Solo / training | A non-ranked environment for learning and testing. |

Mode rules, map pools, and availability may change during development.

## Weapons and equipment

The planned weapon categories include:

- Pistols
- Submachine guns
- Assault rifles
- Sniper rifles
- Shotguns
- Light machine guns
- Melee weapons
- Tactical grenades

Weapon design is intended to give each category a clear gameplay role. Balance should be based on practical performance, handling, map context, and competitive testing rather than cosmetic rarity.

### Cosmetic customization

Cosmetic items are planned to support player expression without changing competitive power. The intended direction includes weapon finishes and other visual items.

**Competitive principle:** paid content must not provide direct gameplay advantages.

## Maps and level design

Maps are intended to support readable tactical decisions rather than purely visual complexity.

Key design goals:

- Distinct routes and meaningful choices between them.
- Clear objective areas and recognizable landmarks.
- Useful cover and carefully considered sightlines.
- Space for coordinated team movement and counterplay.
- Layouts adapted to the scale and readability of mobile play.
- Performance-conscious environment construction.

The project may explore different map themes and layouts. References to other FPS titles are used only as broad genre inspiration; KineticStrike aims to use original layouts, names, art, and assets.

## Player identity and competitive systems

The planned account and player systems include:

- Player profiles.
- Original rank and rating structure.
- Match statistics and match history.
- Achievements.
- Matchmaking-oriented competitive data.

The design direction separates competitive identity from gameplay power. Any account level or experience system should be cosmetic or informational and must not create pay-to-win advantages.

## Multiplayer direction

Reliable multiplayer is a major engineering priority.

Planned areas of work include:

- Online matchmaking foundations.
- Private player-hosted rooms.
- Local network (LAN) play using local network connectivity.
- Match-state synchronization and validation.
- Connection failure handling and recovery.
- Clear separation between ranked and non-ranked match rules.

LAN is an important project priority. The intended direction is to let players on a compatible local network connect through local network information, without relying on dedicated LAN servers.

Networking architecture, supported player counts, host migration, and platform-specific restrictions still require implementation and validation. This page does not claim that multiplayer is already operational.

## Bots and practice

Bots are planned primarily as a non-ranked feature to support practice and help fill non-ranked sessions when human players are unavailable.

The intended approach is to provide adjustable or adaptive challenge while keeping ranked competition focused on human players. Bot behavior, difficulty scaling, and replacement rules will need testing to avoid unfair or unpredictable matches.

## Mobile controls and accessibility

Mobile input is a core part of the design, not an afterthought.

Planned control options include:

- Configurable button positions and sizes.
- Adjustable button transparency.
- Customizable sensitivity.
- Multiple control layouts or presets.
- Crosshair customization.
- Interface scaling and readability options.
- Clear audio and visual feedback for important combat events.

The objective is to support different play styles and device sizes while keeping controls responsive and consistent.

## Audio and visual direction

KineticStrike targets a grounded, realistic tactical FPS presentation.

The visual direction prioritizes:

- Believable character proportions.
- Modern tactical equipment.
- Detailed but performance-aware environments.
- Readable weapon and combat feedback.
- Consistent first-person weapon presentation.
- A coherent interface and visual language.

Audio is intended to support both atmosphere and gameplay awareness, including weapon feedback, environmental sound, interface cues, and spatial information.

The project aims to establish its own identity rather than reproduce another game's protected assets, maps, characters, interface, or branding.

## Platforms

| Platform | Intended role |
|---|---|
| iOS | Primary target |
| Android | Primary target |
| PC | Internal development and testing |

Mobile performance, thermal behavior, input flexibility, aspect-ratio support, and interface readability are important engineering considerations. Final device requirements have not yet been announced.

## Technology direction

The current technical direction includes:

| Technology | Intended use |
|---|---|
| Unity 6 | Game engine |
| C# | Gameplay and application logic |
| Universal Render Pipeline | Rendering |
| Input System | Input handling |
| uGUI | User interface |
| Cloudflare Workers | Planned backend services |
| Cloudflare D1 | Planned relational data storage |
| TypeScript | Planned backend implementation |

Technology choices, package versions, and service boundaries may evolve as the project develops. Backend services are intended to remain separate from client-side game authority for sensitive account and economy operations.

## Development priorities

The current high-level priorities are:

1. Establish reliable gameplay and match-state foundations.
2. Prototype core movement, combat, and weapon handling.
3. Build responsive, configurable mobile controls.
4. Develop networking and local-network multiplayer foundations.
5. Implement and validate the core objective mode.
6. Establish bot and practice workflows for non-ranked play.
7. Optimize performance for supported mobile devices.
8. Develop maps, character assets, animation, interface, and audio.
9. Add account, statistics, and competitive systems after their foundations are stable.

This is a directional priority list, not a release schedule.

## Engineering principles

KineticStrike is intended to be developed with an emphasis on maintainability and predictable behavior:

- Preserve existing functionality when refactoring.
- Validate match-state transitions and important gameplay rules.
- Handle disconnects, invalid state, and failed requests explicitly.
- Keep authoritative account and economy operations on trusted backend services.
- Profile performance on target mobile hardware.
- Test edge cases before treating a system as production-ready.
- Document important architectural decisions and known limitations.

## Development status

**In development.**

KineticStrike is an ongoing independent project. Gameplay systems, content, and technical implementation are subject to prototyping, iteration, testing, and revision.

No public release date has been announced. Feature descriptions on this page should be read as project direction unless explicitly marked otherwise in future development updates.

## Repository purpose

This repository is the **public presentation and documentation space** for KineticStrike. It is separate from the private game-development repository and does not contain the complete game source code.

Its purpose is to explain the concept, design pillars, planned features, technical direction, and development status. It may grow to include public development notes, selected screenshots, concept art, and technical documentation when those materials are ready to share.

## Documentation

The public documentation is organized by topic:

| Document | Contents |
|---|---|
| [Gameplay and Game Modes](docs/GAMEPLAY-AND-MODES.md) | Factions, match flow, planned modes, weapons, maps, bots, and mobile controls. |
| [Technical Overview](docs/TECHNICAL-OVERVIEW.md) | Client and backend direction, multiplayer, LAN, data integrity, reliability, and security principles. |
| [Development Roadmap](docs/DEVELOPMENT-ROADMAP.md) | Directional development phases, priorities, and evidence-based completion criteria. |
| [Project Status](docs/PROJECT-STATUS.md) | Transparent distinction between documented plans and implementation verified by public materials. |
| [Visual Gallery](docs/VISUAL-GALLERY.md) | Project banner and index for faction, weapon, UI, and map visuals. |

These documents describe the intended direction and known public status. They should not be interpreted as proof that planned systems are already implemented.

## Project updates

Public updates can be added here as the project reaches verifiable milestones. Planned documentation topics include:

- Development logs and milestone notes.
- Gameplay and interface previews.
- Original character and environment concepts.
- Technical architecture summaries.
- Confirmed changes to modes and systems.

Only verified project progress should be presented as completed work.

---

<div align="center">

**KINETICSTRIKE**

*Precision. Teamwork. Momentum.*

Independent project · Mobile-first FPS · In development

</div>
