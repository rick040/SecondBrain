# Second Brain

A personal, local-first second brain: an always-on assistant, mentor and Jarvis-style system,
delivered as a lightweight mobile and desktop app.

**The data model is the product.** Every screen is a view on top of an append-only event log.
The system infers, then asks; repeated patterns promote themselves into structure; nothing is
silently overwritten; the data lives on the user's device and survives any vendor.

## What is in this repo

The design spec **and** a runnable Slice 1 demo of the app.

| Path | What it is |
|---|---|
| [`app/index.html`](app/index.html) | **The demo app.** A self-contained, zero-install Slice 1 build: event log + projection engine, guided setup, Home dashboard, the follow-up inference loop, confirm-by-importance proactivity, and the emergent-structure promotion. Just open it in a browser. |
| [`docs/second-brain-data-architecture.md`](docs/second-brain-data-architecture.md) | The full specification: domains, entities, event log, signal multiplexing, memory and retrieval, inference and proactivity rules, per-module data contracts, build order. |
| [`schema/envelope.schema.json`](schema/envelope.schema.json) | The universal metadata envelope every record carries, as JSON Schema. The spine of the whole system. |

## Demo the app

No build step, no dependencies, no server. **Open [`app/index.html`](app/index.html) in any modern browser** (double-click the file, or drag it into a tab).

1. **Guided setup** runs on first launch (cold start). Fill it in, or hit *"Sla over — laad demo"* to jump straight into a populated profile.
2. The **Home dashboard** is the daily digest: today's agenda, who's owed a reply, money at risk, CRM alerts, and the top proactive nudge — all projected from the event log.
3. Open **Signals · Demo** in the sidebar to drive the engine live and watch the rules fire:
   - *Uitgaand bericht met een belofte* → rule **D3** detects a commitment and asks (in-the-moment) to log a task.
   - *Inkomende vraag zonder antwoord* → rule **D4** puts a follow-up in your inbox.
   - *Lange GPS-wandeling* → rule **D6** multiplexes one signal into Health **and** Pet.
   - *Drie dierenarts-bezoeken* → rule **P1** proposes a Pet medical file on its own — the emergent-structure "it thinks ahead" moment.
4. Open **Event Log** to see the append-only spine: every record with its envelope, confidence, status, domains, and derivation lineage. *Rebuild projections* proves current state is recomputed from the log, never stored separately.

> The demo persists to your browser's `localStorage` (standing in for the spec's SQLite log for a zero-install demo). *Reset demo* clears it. Assistant-facing copy is in Dutch/Jarvis per the spec; structural labels are in English.

## Core principles

- **Less is more.** The smallest signal set that yields the most accurate profile.
- **Signal multiplexing.** One raw signal feeds many domains (a GPS walk is Health AND a dog walk).
- **Inference with confirmation.** The system guesses with a confidence score, then confirms.
- **Everything is an event.** An append-only log is the spine; current state is a projection.
- **Emergent structure.** Repeated patterns (e.g. several vet visits) auto-promote into tracked
  entities (a pet medical file).
- **Local-first.** Portable, human-readable where possible, no vendor lock-in.

## Scope boundary

This project designs WHAT the data is and HOW it is used. It deliberately does NOT cover HOW data
is ingested (APIs, connectors, OAuth, scrapers, ETL). Data sources are named by SIGNAL and SHAPE
only. Ingestion is a separate, later project (see the Parking Lot in the spec).

## Status

- [x] Discovery interview and profile
- [x] Domain map, canonical data model, signal multiplexing matrix
- [x] Memory/retrieval, proactivity engine, front-end data contracts, evolution loop, build order
- [x] **Slice 1 build** (`app/index.html`): event log + projection engine + guided setup + Home dashboard + first inference loop + daily digest, plus the P1 promotion wow
- [ ] Slice 2: Finance + invoice matching (D1), subscription detection (D2/P3), overdue chase nudge
- [ ] Slice 3: generic promotion engine + full Pet domain

The Slice 1 acceptance test (Phase 8) passes: guided setup runs, the log accepts events, the Home
dashboard renders purely from projections, and the follow-up inference produces a
confirm-by-importance nudge end to end.
