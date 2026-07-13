# Second Brain

A personal, local-first second brain: an always-on assistant, mentor and Jarvis-style system,
delivered as a lightweight mobile and desktop app.

**The data model is the product.** Every screen is a view on top of an append-only event log.
The system infers, then asks; repeated patterns promote themselves into structure; nothing is
silently overwritten; the data lives on the user's device and survives any vendor.

## What is in this repo (so far)

This is the design phase. No app code yet. The deliverable is a complete, implementable
specification of the data layer and operating framework.

| Path | What it is |
|---|---|
| [`docs/second-brain-data-architecture.md`](docs/second-brain-data-architecture.md) | The full specification: domains, entities, event log, signal multiplexing, memory and retrieval, inference and proactivity rules, per-module data contracts, build order. |
| [`schema/envelope.schema.json`](schema/envelope.schema.json) | The universal metadata envelope every record carries, as JSON Schema. The spine of the whole system. |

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
- [ ] Slice 1 build: event log + projection engine + guided setup + Home dashboard + first inference loop

Next build slice and acceptance test are defined in the spec (Phase 8).
