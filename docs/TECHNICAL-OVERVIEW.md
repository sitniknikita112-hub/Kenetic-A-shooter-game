# Technical Overview

> **Document status:** Architecture direction  
> **Project status:** In development  
> **Last reviewed:** 2026-12-27

This document records the current technical direction for KineticStrike. It is not a deployment guide and does not imply that every listed service or subsystem is implemented.

## 1. Platform strategy

| Platform | Role |
|---|---|
| iOS | Primary target |
| Android | Primary target |
| PC | Internal development and testing |

The project must account for mobile CPU/GPU budgets, memory, thermal behavior, battery use, input latency, aspect ratios, and network variability.

## 2. Client technology direction

| Technology | Intended responsibility |
|---|---|
| Unity 6 | Game client and runtime |
| C# | Gameplay and application logic |
| Universal Render Pipeline | Rendering pipeline |
| Input System | Input abstraction and device handling |
| uGUI | In-game and menu interface |

Package versions must be verified against the actual Unity project before upgrades or implementation changes. This public document intentionally avoids asserting exact package versions.

## 3. Backend direction

The planned backend stack is:

- **Cloudflare Workers** for server-side API and service execution.
- **Cloudflare D1** for relational application data.
- **TypeScript** for backend implementation.

The backend is intended to be separate from the Unity client. Sensitive operations—especially account state, competitive records, and any future economy operations—must be validated by trusted server-side code rather than accepted from client claims.

## 4. Responsibility boundaries

A useful high-level separation is:

### Unity client

Expected responsibilities:

- Rendering, animation, audio, and interface.
- Local input collection and presentation.
- Local prediction or responsiveness features where appropriate.
- Displaying server-confirmed account and match information.
- Reporting player actions through defined network interfaces.

The client must not be treated as a trusted authority for valuable account state or competitive results.

### Backend services

Planned responsibilities may include:

- Account-related API operations.
- Authentication and session validation.
- Persistent player profile data.
- Competitive records and match history.
- Server-side validation of sensitive state changes.
- Future marketplace or economy operations, if implemented.

The exact service boundaries and API contracts remain to be designed and tested.

## 5. Multiplayer and LAN

Multiplayer is a major engineering priority. The intended direction includes online matchmaking, private player-hosted rooms, and local-network play.

Important engineering concerns:

- Explicit match and connection state machines.
- Validation of incoming messages.
- Disconnect and reconnect behavior.
- Timeouts and failure recovery.
- Version compatibility between clients.
- Host authority and trust boundaries.
- Protection against duplicate or out-of-order state changes.
- Clear separation between ranked and non-ranked rules.

LAN is intended to work over local network connectivity without requiring dedicated LAN servers. The exact discovery, connection, host lifecycle, and platform permission flows must be validated on supported devices.

No claim is made here that online multiplayer, LAN, host migration, or matchmaking is already operational.

## 6. Data integrity

Persistent data should have clear ownership and validation rules.

Examples of data that require trusted validation:

- Player identity and account ownership.
- Match results and rating changes.
- Statistics and achievements.
- Currency balances and item ownership, if those systems are implemented.
- Marketplace listings and transactions, if introduced.

Operations that change valuable state should be designed to handle retries safely. Idempotency, transaction boundaries, authorization checks, and auditability should be considered before implementation.

## 7. Reliability and error handling

Systems should define expected behavior for:

- Invalid or malformed input.
- Missing or expired sessions.
- Network timeouts.
- Duplicate requests.
- Partial failures.
- Player disconnects during state transitions.
- Unsupported client or protocol versions.
- Storage failures and conflicting updates.

Errors should be observable during development and communicated to players without exposing sensitive implementation details.

## 8. Performance and profiling

Performance work should be based on measurements from representative target devices.

Areas to profile:

- CPU and GPU frame time.
- Memory usage and allocation spikes.
- Rendering cost and overdraw.
- Asset loading and scene transitions.
- Network traffic and serialization overhead.
- Thermal throttling during longer sessions.
- Battery consumption.

Optimization should preserve gameplay correctness and visual readability.

## 9. Security principles

- Treat client input and client-reported state as untrusted.
- Validate authorization on the server for protected operations.
- Do not embed private server secrets in the client.
- Use explicit request validation and bounded payload sizes.
- Avoid logging credentials, tokens, or sensitive personal data.
- Apply rate limits to exposed service operations.
- Keep dependencies and runtime versions under review.

## 10. Architecture decisions still required

Before production implementation, the project needs explicit decisions for:

- Authentication provider and session lifecycle.
- Match authority model and authoritative simulation boundaries.
- Online transport and protocol.
- LAN discovery and connection establishment.
- Persistence schema and migration policy.
- API versioning and compatibility.
- Observability, diagnostics, and operational limits.
- Deployment environments and rollback procedure.

These decisions should be documented when validated, including trade-offs and known limitations.
