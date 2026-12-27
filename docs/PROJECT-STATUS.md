# Project Status

> **Last reviewed:** 2026-12-27  
> **Overall status:** In development

This page separates the project's accepted direction from verified implementation. It is intentionally conservative: a planned feature is not represented as a completed feature.

## Project summary

KineticStrike is an independent, mobile-first tactical FPS project. Its primary targets are iOS and Android. PC is intended for internal development and testing.

The public repository is a presentation and documentation space. It is not the private game source repository.

## Current public status

| Area | Publicly documented status |
|---|---|
| Project concept and design direction | Documented |
| Planned game modes | Documented |
| Weapon categories and design goals | Documented |
| Mobile control direction | Documented |
| Technical stack direction | Documented |
| Backend architecture direction | Documented |
| Gameplay implementation | Not verified by this documentation repository |
| Online multiplayer and LAN | Planned; operation not verified here |
| Public release | No release date announced |

This table describes what can be verified from the public documentation repository. It is not a complete audit of private development work.

## Confirmed project direction

- Mobile-first tactical FPS.
- T and CT factions.
- Round-based objective mode as the core competitive direction.
- Additional small-team and team-based modes.
- Skill-based competitive design.
- Cosmetic customization without direct pay-to-win advantages.
- Configurable touch controls.
- LAN and multiplayer as major technical priorities.
- Unity 6 and C# client direction.
- Cloudflare Workers, D1, and TypeScript as planned backend technologies.

## Not claimed as complete

This repository does not currently provide evidence that the following are production-ready or publicly playable:

- Full combat loop.
- Complete weapon behavior and balancing.
- Functional online matchmaking.
- Functional LAN multiplayer.
- Ranked matchmaking and rating.
- Bot AI.
- Marketplace or economy.
- Full account and persistence backend.
- Release-ready mobile optimization.

These areas must only be marked as implemented or verified when there is supporting evidence.

## How status should change

A status update should include:

1. The feature or system affected.
2. What changed.
3. The implementation scope.
4. How it was tested.
5. Known limitations or unresolved risks.

For example, a network feature should not be marked verified merely because two clients connect once. It should also be tested for disconnects, timeouts, invalid messages, duplicate requests, and match-state consistency.

## Public update policy

This repository should favor accurate, useful updates over promotional claims.

- Do not publish invented user counts, downloads, contributors, or performance numbers.
- Do not describe a prototype as a finished feature.
- Do not publish private credentials, secrets, or sensitive internal information.
- Distinguish design decisions from implementation facts.
- Update this page when meaningful, verifiable milestones are reached.

## Release information

No public release date is announced. Platform availability, device requirements, and release plans will be published when they are sufficiently defined and verified.
