# Development Roadmap

> **Document status:** Directional plan  
> **Project status:** In development  
> **Last reviewed:** 2026-12-27

This roadmap communicates development priorities, not delivery dates. Work may be reordered as prototypes reveal technical or gameplay risks.

## Guiding rule

A feature is not considered complete because it has been described or planned. Completion requires implementation, validation, and testing appropriate to the feature.

## Phase 1 — Foundations

**Objective:** establish a stable project and gameplay foundation.

Focus areas:

- Confirm Unity project configuration and package compatibility.
- Establish code and asset organization.
- Define core gameplay state and match lifecycle.
- Prototype player movement and camera behavior.
- Establish input abstraction for mobile and development devices.
- Add basic diagnostics and repeatable test workflows.

**Exit evidence:** the project opens and builds in the agreed environment; core prototypes can be tested repeatedly; known limitations are documented.

## Phase 2 — Combat prototype

**Objective:** validate the feel and technical behavior of core combat.

Focus areas:

- Weapon handling and firing flow.
- Damage and hit validation.
- Reload and equipment state.
- Combat feedback and interface indicators.
- Basic animation and audio integration.
- Edge-case handling for interrupted actions and invalid states.

**Exit evidence:** a repeatable combat prototype with test coverage for important state transitions and known limitations.

## Phase 3 — Match loop and objective mode

**Objective:** create a complete non-ranked match loop.

Focus areas:

- T and CT team assignment.
- Round lifecycle and win conditions.
- Objective interaction flow.
- Match completion and restart behavior.
- Economy rules, once values are explicitly specified.
- Match result collection and validation.

**Exit evidence:** complete test matches can start, progress, resolve, and reset without stuck states or duplicated state changes.

## Phase 4 — Multiplayer foundations

**Objective:** validate networked play and local-network connectivity.

Focus areas:

- Connection lifecycle and protocol design.
- Match-state synchronization.
- Disconnect and timeout handling.
- Private room flow.
- LAN discovery and connection flow.
- Validation of authority and trust boundaries.

**Exit evidence:** repeatable multi-device tests demonstrate correct state transitions and recoverable failure behavior. Ranked functionality should not be enabled until competitive integrity has been validated.

## Phase 5 — Mobile experience

**Objective:** make the game usable and performant on target mobile devices.

Focus areas:

- Configurable touch controls.
- Sensitivity and interface settings.
- Aspect-ratio and resolution handling.
- Performance profiling.
- Thermal and memory testing.
- Accessibility and readability improvements.

**Exit evidence:** documented tests on representative devices and stable performance targets established from measurement.

## Phase 6 — Content and non-ranked modes

**Objective:** expand the playable experience after core foundations are stable.

Focus areas:

- Original maps and environment art.
- Character and first-person assets.
- Team Deathmatch and other planned modes.
- Practice tools.
- Non-ranked bot behavior, if validated.
- Audio and visual polish.

**Exit evidence:** each mode has documented rules, test scenarios, and a known supported content set.

## Phase 7 — Accounts and competitive systems

**Objective:** add persistent player identity and competitive features on validated foundations.

Focus areas:

- Account and profile flows.
- Match history and statistics.
- Achievements.
- Original rank and rating system.
- Ranked matchmaking rules.
- Server-side validation and abuse prevention.

**Exit evidence:** persistent data changes are authorized, validated, recoverable, and tested against duplicate requests and failure cases.

## Phase 8 — Release readiness

**Objective:** determine whether the project is ready for a public release process.

Focus areas:

- Device compatibility and performance matrix.
- Security and abuse review.
- Network reliability testing.
- Gameplay balance and usability testing.
- Crash and error diagnostics.
- Privacy, store, and platform requirements.
- Release and rollback procedures.

**Exit evidence:** release criteria are documented and passed. No public release date is implied by this roadmap.

## Priority principles

When choosing between tasks, prioritize:

1. Correctness of match and player state.
2. Reliable multiplayer and LAN foundations.
3. Responsive mobile controls.
4. Performance on target devices.
5. Competitive integrity and server-side validation.
6. Content breadth and presentation polish.

## Status tracking

Progress should be recorded with evidence. A task may be described as:

- **Planned** — accepted as a direction, not implemented.
- **In progress** — implementation has started.
- **Prototype** — a limited version exists for evaluation.
- **Implemented** — code or content exists, but may not be fully validated.
- **Verified** — tested against documented acceptance criteria.
- **Blocked** — cannot proceed until a dependency or decision is resolved.

These labels should be used consistently in future public updates.
