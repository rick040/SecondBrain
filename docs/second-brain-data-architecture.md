# Second Brain: Data Architecture Specification

Version 1.0 (PM-201). Status: approved, implementable.

## Context

A personal "second brain": an always-on assistant, mentor and Jarvis-style system, delivered as a
lightweight, local-first mobile and desktop app. The data model is the product; every screen is a
view on top of it. This document is the complete specification for the data layer and operating
framework: domains, entities, schemas, the event log, memory and retrieval, inference and
proactivity rules, and per-module data contracts.

Out of scope by design: HOW data is pulled, imported, synced or integrated (no APIs, connectors,
OAuth, scrapers, ETL). Where a data source is needed, this spec names the SIGNAL and its SHAPE,
never the pipeline. Ingestion is a later project (see Parking Lot).

The killer outcome is "it thinks ahead for me," so the inference plus proactivity engine is the
heart of v1, not just a dashboard. The signature behaviour is emergent structure: repeated
patterns (e.g. several vet visits in a short span) promote themselves into new tracked entities (a
Pet medical file) without being told to.

Assistant runtime voice: Nederlands, informal Jarvis, dry and competent. The specification itself
is written in English for implementability; assistant-facing language is a runtime config value,
not a property of the schema.

---

## Profile State (source of truth, confirmed)

| Area | Confirmed |
|---|---|
| v1 domains | Work/Projects, Clients/CRM (freelance), Finance, Health |
| Fast follow (v1.5) | Pet (vet visits promote to a medical file) |
| Parked (v2) | Home/Admin, Learning, Relationships, Mindset |
| Work situation | Employed part-time (monthly base salary) + freelance clients (per-invoice) |
| Money flow | Base salary monthly + per-invoice freelance income; needs personal spend, subs, budgets |
| Pain (all four) | Dropped follow-ups, money slipping, scattered inbox/agenda, weak accountability |
| Proactivity | Genuine proactive assistant, multiple times/day, "whenever needed"; high budget granted |
| Accountability | All modes (streaks, deadlines, reflection, surface-and-decide) with a hard no-guilt rule |
| Confirm loop | Mix by importance: in-the-moment for costly/important, daily digest for the rest |
| Guardrails | Never send on my behalf, never move money, never share data out, never guilt/shame |
| Privacy | Local-first, cloud OK when useful |
| Cold start | Guided setup on day one PLUS learn from historical data |
| Home screen | One composite dashboard: day plan + agenda, unified inbox + follow-ups, finance, CRM |
| North star goals | Full potential, healthy life, financial independence, location independence |
| Signals available | Calendar, Bank/transactions, Messages+email, Health/wearable (+ manual/voice) |
| 30-day success | "It thinks ahead for me" (proactive anticipation earns the trust) |
| Language/voice | Dutch, casual Jarvis |

### Assumptions (awaiting confirmation, not guessed into the design)
- [AANNAME: "live aboard" = living aboard a boat / liveaboard lifestyle, i.e. location
  independence with a marine/travel angle. Treated as a long-horizon Goal, not modelled deeper
  until confirmed.]
- [AANNAME: Pet is v1.5 fast-follow, not v1. If Pet matters day one, promote it; the engine is
  domain-agnostic so this is a config change, not a redesign.]
- [AANNAME: "no guilt/shame" is a hard guardrail even though not explicitly ticked, inferred from
  the accountability answer. Verify.]

### Open questions (deferred / to revisit)
- Exact health goal (the "healthy life" target): weight, training, sleep, energy? Needed only to
  tune Health thresholds, not to build the model.
- Preferred proactivity channel(s): push, in-app, daily digest surface. Assumed push + in-app.
- Whether the freelance business needs multi-entity accounting (BTW/VAT, per-year) in v1.

---

## Phase 1: Domain Map

Domains are the data ontology (where records live). Modules are front-end views on top. Some
"domains" in the interview list (inbox, agenda) are really cross-cutting views fed by signals, not
owned data; they are modelled as modules, not domains.

| Domain | Purpose | Decisions it serves | Status | Core entities |
|---|---|---|---|---|
| Core/Self | The user model: identity, values, goals, habits, energy, preferences | Everything; the profile every other domain reads | v1 | Person, Goal, Habit, Value, Preference, EnergyState |
| Work | Employer job + own projects and tasks | What to do next, what is slipping, protect focus time | v1 | Project, Task, Commitment, WorkBlock |
| Clients | Freelance CRM: people, companies, engagements | Who is waiting on me, who to chase, relationship health | v1 | Contact, Company, Engagement, Interaction, Deliverable |
| Finance | Income (salary + invoices), spend, subs, outstanding | Am I getting paid, where is money going, on track to independence | v1 | Account, Transaction, Invoice, Subscription, Budget |
| Health | Activity, sleep, energy, weight, workouts | Am I recovering, training enough, energy for the week | v1 | HealthMetric, Activity, SleepRecord, WeightRecord |
| Comms (view) | Unified message/email log with reply-owed detection | Who needs a reply, follow-up debts | v1 (as module) | Message (event), FollowUp (derived) |
| Time (view) | Agenda and day planning | What is today, what to move, where the gaps are | v1 (as module) | CalendarEvent (event), PlannedDay (projection) |
| Pet | Dog care, walks, vet, medical file | Vet cadence, medication, care routines | v1.5 fast-follow | Pet, PetEvent, MedicalFile (promoted) |

### Kill list (rejected for v1, with reason)
| Rejected | Reason |
|---|---|
| Home/Admin, Learning, Relationships, Mindset as separate v1 domains | User did not select; no decision they change in v1. Engine is domain-agnostic so each is a <1hr add later (Phase 7). |
| A separate "Mood" domain | Mood is a derived signal on Core/Self (EnergyState), not its own domain. Multiplexed, not modelled twice. |
| Generic "Notes" domain | Notes attach to entities (a note on a Client, a Task); a floating notes bucket becomes a junk drawer. |
| Social/media consumption tracking | No decision it changes for this user. Pure surveillance tax. |

[FOUNDER] Everything that does not change a decision the user makes in the next 30 days is out of
v1. The four selected domains plus Core are the whole game. Pet rides in because the
trust-winning example lives there, and it costs almost nothing once the promotion engine exists.

---

## Phase 2: Canonical Data Model

### 2.1 Universal metadata envelope (every record carries this)

Machine-readable version: [`schema/envelope.schema.json`](../schema/envelope.schema.json).

| Field | Type | Req | Enables (decision/recall) |
|---|---|---|---|
| id | UUID | yes | Stable reference, dedupe, lineage links |
| type | enum (entity/event type) | yes | Routing, rendering, rule matching |
| domains | string[] | yes | Signal multiplexing; one record serves many domains |
| occurred_at | timestamp | yes | When the thing happened (event time) |
| recorded_at | timestamp | yes | When the system learned it (audit, ordering) |
| source | enum: calendar\|bank\|comms\|health\|manual\|inference | yes | Trust weighting, provenance, "how do you know this" |
| confidence | float 0..1 | yes | Whether to act silently, ask, or ignore |
| status | enum: inferred\|confirmed\|rejected\|active\|archived\|superseded | yes | Inference-with-confirmation lifecycle |
| derived_from | {record_ids[], rule_id} | no | Derivation lineage; explain and unwind on rejection |
| tags | string[] | no | Retrieval, cross-cut grouping, ontology |
| sensitivity | enum: public\|personal\|sensitive\|secret | yes | Cloud vs local processing policy, forgetting |
| version | int | yes | Append-only projection; never silent overwrite |
| superseded_by | UUID? | no | Point current state at the latest version |

[ANALYST] Every field above earns its place: drop `confidence` and inference-with-confirmation
collapses; drop `domains[]` and multiplexing dies; drop `derived_from` and you cannot unwind a
rejected guess or answer "why do you think that."

### 2.2 The event log (the spine)

- Append-only. Nothing is updated in place. A correction is a new event that supersedes.
- Every event carries the full envelope. Event types: `calendar_event`, `transaction`,
  `message`, `health_sample`, `manual_note`, `inference_made`, `user_confirmed`,
  `user_rejected`, `entity_promoted`, `nudge_sent`, `nudge_actioned`.
- Current state is a PROJECTION: fold the event stream per entity, latest non-superseded version
  wins. Projections are cached materialised views, rebuildable from the log at any time.
- Storage: local, human-readable where possible. Recommended physical model = SQLite (structured
  tables + projections) with a JSON envelope column, plus a local vector index for embeddings. The
  log is exportable to newline-delimited JSON so it survives any vendor's death.

### 2.3 Core entities (fields; U=unit, R=required)

Only the load-bearing fields are listed. Each entity also carries the full envelope.

**Person (singleton, the user)**: display_name, address_as (config: "Dutch/Jarvis"), timezone,
values[] (ref Value), active_goals[] (ref Goal), quiet_hours, interruption_budget/day.

**Goal**: title, horizon (enum: now\|quarter\|year\|life), domain(s), north_star flag, target
(free text or metric ref), progress (derived 0..1), status. R: title, horizon.
- Enables: "guard the goal" nudges, does this choice move me toward financial independence.

**Habit**: title, cadence (e.g. 3x/week), linked_goal, streak (derived), last_done, mode
(streak\|deadline\|reflection\|surface). Enables: accountability, all four modes.

**Project**: title, context (employer\|freelance\|personal), status, due, client (ref, optional),
next_action (ref Task). Enables: what to do next, what is slipping.

**Task**: title, project (ref), context, due, priority, status, source_commitment (ref). Enables:
to-do split (work/personal), never-miss follow-through.

**Commitment**: text ("I'll send the proposal Tuesday"), to (ref Contact), due, source_message
(ref), status. Enables: the never-miss-follow-up wow move.

**Contact / Company**: name, company (ref), role, channels[] (shape only: has-email, has-phone),
last_interaction (derived), relationship_health (derived), owed_reply (derived).

**Engagement (freelance job)**: client (ref), title, rate, status (lead\|active\|delivered\|paid),
deliverables[] (ref), invoice(s) (ref). Enables: CRM + client status, chase-my-money.

**Interaction**: contact (ref), channel, direction (in\|out), summary, occurred_at, message (ref).
Enables: last contact, relationship health, follow-up debts.

**Transaction**: amount (U: EUR), direction (in\|out), counterparty, category, occurred_at,
matched_invoice (ref, optional), recurring flag. Enables: finance overview, invoice matching.

**Invoice**: client (ref), engagement (ref), amount (U: EUR), issued_at, due_at, status
(draft\|sent\|paid\|overdue), days_overdue (derived), paid_transaction (ref). Enables: chase money.

**Subscription**: merchant, amount (U: EUR), cadence, next_charge (derived), category, active.
Enables: "sneaky subscriptions" surfacing.

**Budget**: name, scope (category/domain), limit (U: EUR), period, spent (derived), linked_goal.
Enables: guard-the-goal on spend, financial-independence tracking.

**HealthMetric / Activity / SleepRecord / WeightRecord**: metric type, value + unit, occurred_at,
source, linked GPS (for multiplexing to Pet/Mood). Enables: protect-my-energy, healthy-life goal.

**Message (event)**: channel (shape: email\|chat), from/to (ref Contact), summary, occurred_at,
direction, needs_reply (derived), thread_id. Enables: unified inbox, reply-owed.

**FollowUp (derived)**: subject (ref Message/Commitment), who, due, reason, status. Projection.

**CalendarEvent (event)**: title, start, end, location, attendees[] (ref Contact), category.
Enables: agenda, and multiplexing (a vet address match becomes a Pet event).

**Pet (v1.5)**: name, species, breed, dob, vet (ref Contact/Company).
**PetEvent**: pet (ref), type (walk\|vet_visit\|meds\|food), occurred_at, source, cost (ref Txn).
**MedicalFile (promoted entity)**: pet (ref), conditions[], visits[] (ref PetEvent), meds[],
created_by_rule (lineage). Enables: the emergent-structure wow move.

### Relationships / cardinality (summary)
- Person 1..* Goal, 1..* Habit. Goal 1..* Habit, Goal 1..* Budget (soft links).
- Company 1..* Contact. Contact 1..* Interaction, 1..* Commitment.
- Engagement *..1 Client(Company/Contact), 1..* Deliverable, 1..* Invoice.
- Invoice 0..1 Transaction (payment match). Transaction *..0..1 Invoice.
- Project 1..* Task; Task 0..1 Commitment. Pet 1..* PetEvent; MedicalFile 1..* PetEvent.

---

## Phase 3: Signal Multiplexing Matrix

One raw signal feeds many domains. This is the `less_is_more` payoff: four signals cover four
domains plus Core and Pet.

| Raw signal (shape) | Work | Clients | Finance | Health | Core/Self | Pet |
|---|---|---|---|---|---|---|
| Calendar event (time, title, location, attendees) | WorkBlock, deadline | Interaction/meeting, last-contact | (invoice due reminders) | Workout block, recovery gap | Routine, energy load | Vet visit via location match |
| Bank transaction (amount, counterparty, time) | (project cost) | Invoice payment match, engagement->paid | Spend, income, subscription, budget | (gym/health spend) | Spending pattern, values signal | Vet/food cost -> PetEvent |
| Message/email (from, summary, direction) | Task/commitment extraction | Interaction, owed-reply, relationship health | Invoice sent/received mention | (n/a) | Tone/sentiment -> EnergyState | Vet appointment confirmation |
| Health/wearable (steps, sleep, HR, GPS) | Focus/energy for planning | (n/a) | (n/a) | Activity, sleep, weight | EnergyState, mood proxy | Long GPS walk -> dog walk |
| Manual/voice note | Task, project update | Contact note, commitment | Cash expense, reminder | Symptom, meal | Reflection, value, goal | Pet observation |

### 3.1 Derivation rules (IF -> THEN, with confidence and confirmation)

Format: trigger, condition, produced record, confidence, confirm behaviour, on-reject.

| # | Trigger | Condition | Produces | Conf | Confirm | On reject |
|---|---|---|---|---|---|---|
| D1 | New bank transaction (in) | amount == open invoice amount, +/- 2 days of due | Invoice.status=paid, link Txn | 0.85 | Auto (high conf), note in digest | Unlink, lower amount-match weight |
| D2 | New transaction (out), recurring merchant/amount | seen >=2 prior at cadence | Subscription entity | 0.8 | Digest ("new subscription found?") | Mark not-subscription, suppress merchant |
| D3 | Outbound message contains commitment phrase | "I'll/ik zal ... [date]" pattern | Commitment + Task | 0.7 | In-the-moment (important) | Delete, downweight phrase pattern |
| D4 | Inbound message, no outbound reply | > user-latency threshold, question detected | FollowUp (owed reply) | 0.75 | Surface in inbox (not push) | Dismiss, learn sender is low-priority |
| D5 | Calendar event location ~= vet address | fuzzy match known vet or "dierenarts" | PetEvent type=vet_visit | 0.8 | In-the-moment ("Was dit de dierenarts?") | Reject, forget location guess |
| D6 | Long GPS activity | duration>20m, walking pace, has dog | Health Activity + Pet walk | 0.6 | Digest | Health only, drop Pet link |
| D7 | Cluster of low sleep + high calendar load | 3+ day window | EnergyState=depleted | 0.65 | Drives nudge, not a stored claim asked | Downweight, no persistent record |
| D8 | Transaction category vs Budget | spend crosses budget or goal-relevant | Budget alert / goal-guard signal | 0.9 | In-the-moment if large, else digest | Adjust budget, not a rejection of fact |

### 3.2 Promotion rules (pattern -> structure, `emergent_structure`)

| # | Pattern | Threshold | Promotes to | Confirm | Notes |
|---|---|---|---|---|---|
| P1 | Repeated PetEvent type=vet_visit | 3 visits in 6 weeks | MedicalFile entity for that pet, start tracking | Ask once: "Zal ik een medisch dossier bijhouden?" | The wow example |
| P2 | Repeated Interaction with a new Contact | 3 interactions in 30 days, has billable context | Promote Contact -> Engagement (potential client) | Digest confirm | Turns a chat thread into a tracked deal |
| P3 | Repeated recurring transaction | 3 charges same merchant/cadence | Subscription (see D2) | Digest | |
| P4 | Repeated Task pattern at cadence | same task type 3x at interval | Suggest a Habit | Digest ("maak hier een gewoonte van?") | Feeds accountability |
| P5 | Repeated manual notes on a theme | 5 notes sharing a tag with no home | Suggest a new tracked entity/mini-domain | Digest | Feeds Phase 7 domain-add |

Promotion always: (a) is itself an `entity_promoted` event with lineage to the triggering records,
(b) asks once before it starts tracking, (c) is reversible (demote = supersede, keep history).

---

## Phase 4: Memory and Retrieval Architecture

### 4.1 Tiers

| Tier | Holds | Store | Lifespan |
|---|---|---|---|
| Working | Current conversation/session context, active task | RAM/session | Ephemeral |
| Episodic | The append-only event log (everything that happened) | SQLite log | Permanent (until forgotten) |
| Semantic | The profile: entities, current-state projections, facts, preferences, values | SQLite projections + entity tables | Living, versioned |
| Archival | Compacted summaries of old episodic detail | Summary records + vector index | Long tail, low resolution |

### 4.2 Tagging ontology (controlled, extensible)

- Axes: `domain:*`, `entity:*`, `goal:*`, `sensitivity:*`, `sentiment:*`, `status:*`, `context:employer|freelance|personal`.
- Tags are additive and multiplexed (a record can be `domain:health` + `domain:pet` + `context:personal`).
- New tags require no migration; a periodic audit (Phase 7) merges near-duplicates.

### 4.3 Structured query vs embedding search (the routing rule)

- Use STRUCTURED query when the question has a shape: dates, amounts, status, entity relations
  ("open invoices", "tasks due today", "clients not contacted in 30 days"). Fast, exact, cheap.
- Use EMBEDDING search when the question is fuzzy/semantic ("what did I say to Jan about the boat",
  "notes about feeling burned out"). Chunk = one message/note/summary + its envelope metadata.
- Default: try structured first, fall back to embeddings, then hybrid re-rank. Most Jarvis
  questions are structured; embeddings are for recall of unstructured text.

### 4.4 Summarisation, decay, compaction

- Rolling summaries: daily -> weekly -> monthly rollups of episodic detail into Archival.
- Decay: raw high-volume samples (per-minute health, chat noise) compact after 30/90 days to
  aggregates; the aggregate keeps lineage to the (now-archived) raw. Facts and confirmed entities
  never decay.
- Confidence decays over time for unconfirmed inferences (an unconfirmed guess loses trust and is
  eventually dropped or re-asked).

### 4.5 Contradiction resolution

- New event conflicts with current projection -> do not overwrite; append and compare.
- Resolution order: higher source trust (manual/confirmed > inference), then more recent, then
  higher confidence. Loser is kept as `superseded`, never deleted (auditability).
- If a confirmed fact and a new confirmed fact disagree, ask the user (this is important, so it is
  in-the-moment per the confirm-by-importance rule).

### 4.6 Context assembly recipe (given a user message)

1. Classify intent and detect entities/domains mentioned.
2. Load Person + active Goals + relevant Preferences (always, cheap).
3. Structured pull: current-state projections for the referenced entities/domains.
4. Embedding pull: top-k unstructured recall for fuzzy references.
5. Recent episodic slice: last N relevant events (e.g. last interactions with named contact).
6. Pending inferences/FollowUps relevant to the topic (so it can act, not just answer).
7. Assemble within a token budget, sensitivity-filtered (secret stays local even if a cloud model
   is used for the turn).

---

## Phase 5: Proactivity Engine

[COACH] The user granted a high interruption budget ("multiple times/day, whenever needed") AND a
hard no-guilt rule. Those are not in tension if every nudge is useful and none is a scold. The
budget is generous but not infinite; usefulness, not permission, is the real limiter.

### 5.1 Trigger catalogue

| Class | Example trigger | Produces nudge |
|---|---|---|
| Time | Morning start | Daily digest: day plan, owed replies, money, top nudge |
| Event | Invoice goes overdue (D1/D8) | "Client X is 12 dagen te laat, zal ik een herinnering opstellen?" |
| Threshold | Spend crosses budget / goal-relevant | Guard-the-goal nudge |
| Pattern | Promotion fires (P1..P5) | "Zal ik dit gaan bijhouden?" |
| Absence | Expected event missing (no invoice after delivered engagement; promised task not done) | Never-miss-follow-up nudge |
| Care | Low sleep + heavy week (D7) | "Zware week, vanavond vrij, blok wat rust?" |

### 5.2 Per-nudge contract

Each nudge = message + channel + timing + importance + snooze/mute + suggested action (never
executed without OK, per guardrails). Importance drives the confirm-by-importance policy:

| Importance | Channel/timing | Confirm style |
|---|---|---|
| Critical (money owed to/from you, missed commitment) | Push, in the moment | In-the-moment, one-tap |
| Normal (subscription found, new client pattern) | In-app + daily digest | Digest batch |
| Ambient (energy, gentle habit) | Digest only | Passive, no push |

### 5.3 Interruption budget and controls

- Default budget: <= 1 push digest/day + push only for Critical events. Everything else batches.
- Per-domain and per-trigger snooze and mute. Muting a trigger is a learning signal (Phase 7).
- Frequency cap: if the user dismisses a nudge class 3x, auto-demote its importance.
- Guardrails enforced at the engine: never send/reply on user's behalf, never move money, never
  share data externally, never phrase as guilt or failure. Nudges suggest; the user acts.

---

## Phase 6: Front-End Data Contracts

Each module lists the 3-second question it answers, the entities/aggregates it needs, and the
actions it exposes. Any gap here loops back to Phase 2 (none found; the model covers all modules).

**Home dashboard** (composite; the daily screen)
- Q: "What matters right now across work, money, people?"
- Needs: PlannedDay projection (today's CalendarEvents + due Tasks), FollowUps (owed replies),
  Finance summary (overdue invoices count/sum, spend-vs-budget), CRM alerts (clients waiting), top
  proactive nudge.
- Actions: open item, confirm/reject inference, snooze nudge, mark task done.

**CRM + client status**
- Q: "Who is waiting on me and which relationships need attention?"
- Needs: Contact/Company list with last_interaction, owed_reply, relationship_health; Engagements
  by status; open Commitments.
- Actions: log interaction, add commitment, open engagement.

**Projects + to-do (work/personal split)**
- Q: "What do I do next, and what is slipping?"
- Needs: Tasks filtered by context (employer\|freelance\|personal), due, priority; Projects with
  next_action; overdue Commitments.
- Actions: complete, reschedule, reprioritise, convert commitment->task.

**Client finance**
- Q: "Who owes me and what is at risk?"
- Needs: Invoices by status, days_overdue, matched payments; Engagement rates and totals.
- Actions: mark sent/paid (manual), request draft reminder (suggestion only, no auto-send).

**Finance overview (personal)**
- Q: "Where is my money going and am I on track?"
- Needs: Transactions by category/time, income (salary + invoices), Subscriptions with
  next_charge, Budgets with spent vs limit, goal-progress toward financial independence.
- Actions: recategorise, flag subscription to cancel (surface, not execute), set budget.

**Unified inbox + follow-ups**
- Q: "Who needs a reply?"
- Needs: Messages across channels (shape-normalised), needs_reply flag, FollowUps, linked Contact.
- Actions: mark replied, snooze, convert to task/commitment.

**Agenda / day planning**
- Q: "What is today and where are the gaps?"
- Needs: CalendarEvents, PlannedDay projection, Tasks with due, energy/recovery blocks.
- Actions: move/plan block, protect focus time.

**Health overview**
- Q: "Am I recovering and on track for a healthy life?"
- Needs: Activity, SleepRecord, WeightRecord aggregates, EnergyState, linked Goal progress.
- Actions: log manual metric, set health goal.

**Pet (v1.5)**
- Q: "Is my dog's care on track?"
- Needs: PetEvents (walks, vet, meds, food), MedicalFile (once promoted), next-care reminders.
- Actions: log event, open medical file, add condition/med.

---

## Phase 7: Evolution and Learning Loop

- Feedback capture: every confirm/reject/mute is an event with lineage to the rule that fired.
- Rule tuning: a `user_rejected` event adjusts the producing rule's weight/threshold (e.g. D3
  phrase downweight, D1 amount-match tolerance). Rules carry a version and a hit/reject counter.
- Schema versioning: entities carry `version`; migrations are additive (new optional fields, new
  tags) so old records still project. Breaking changes ship a projection transform, never a
  destructive rewrite (the log is immutable).
- Add a new domain in < 1 hour: (1) declare domain + entities (fields reuse the envelope), (2) add
  tags, (3) declare any derivation/promotion rules, (4) declare a module contract. No log
  migration needed because the envelope is universal. Home/Admin, Learning, Relationships slot in
  this way.
- Periodic self-audit: report fields always empty (candidate cuts), rules that never fire
  (candidate removal), data never retrieved (candidate archival), near-duplicate tags (merge).
- Forgetting policy: user can forget an entity or a time range. Forgetting = tombstone event +
  purge of raw sensitive detail, keeping a minimal non-sensitive stub for lineage integrity where
  needed, or full purge on hard-delete. `sensitivity:secret` never leaves the device and is first
  to be purgeable.

---

## Phase 8: Build Spec (order, smallest useful first slice)

[FOUNDER] Ship the spine and one visible win, not the whole council's wish list. The model is the
product, so build it once and correctly; build views on top incrementally.

**Slice 1 (the spine + one wow):**
1. Event log + universal envelope + projection engine (SQLite). This is non-negotiable and first.
2. Guided setup (day one): seed Person, Goals, top Contacts/Clients, key facts.
3. Home dashboard, read-only, projecting from the log.
4. One end-to-end inference loop: follow-ups (D3/D4) + never-miss nudge, with confirm-by-importance.
5. Daily digest as the single proactive channel.

**Slice 2 (money trust):** Finance + Client finance entities, invoice matching (D1), subscription
detection (D2/P3), overdue chase nudge (the "chase my money" wow move).

**Slice 3 (emergent structure):** Promotion engine generic (P1..P5), Pet domain rides in on P1
(the vet -> medical file demo). This proves the system "thinks ahead."

**Slice 4:** Health signals + energy/care nudges (D6/D7), CRM depth, embedding recall for fuzzy
questions.

**Deliberately postponed:** ingestion/integrations (entire separate project), v2 domains
(Home/Admin, Learning, Relationships, Mindset), multi-user, and any cloud-model dependency beyond
optional assist. Local-first stands on its own first.

---

## Verification (how to prove the spec is sufficient)

1. Trace-through: for each Phase 6 module, confirm every on-screen element resolves to an entity,
   field, or aggregate defined in Phase 2. (Done in Phase 6; zero gaps found.)
2. Worked example: run the vet-visit promotion (P1) on paper. Three `PetEvent(vet_visit)` events
   in 6 weeks -> `entity_promoted` event -> MedicalFile with lineage -> single confirm nudge.
   Confirm the log, projection, and Pet module all reflect it and it is reversible.
3. Multiplexing check: a single long GPS walk event lands as Health Activity AND Pet walk (D6)
   with correct `domains[]` and lineage, driven by one raw signal.
4. Guardrail check: every suggested action in Phases 5-6 (reminders, cancellations, replies) is a
   suggestion the user must approve; nothing auto-sends, auto-pays, or auto-shares.
5. Cold-start check: guided setup produces a populated Person + Goals + Clients on day one, and
   historical events, once present, project without schema change.

Slice 1 is the acceptance test: guided setup runs, the log accepts events, the Home dashboard
renders purely from projections, and the follow-up inference produces a confirm-by-importance
nudge end to end.

---

## Parking Lot (out of scope: ingestion and later projects)

- HOW to actually read calendar, bank, messages, wearable (APIs, connectors, OAuth, scrapers,
  ETL). Named here only as SIGNAL SHAPES; the pipeline is a separate project.
- Bank/PSD2 access, email/IMAP, WhatsApp, wearable SDKs: all deferred.
- Cloud model selection and sync/backup mechanism.
- Multi-device sync and conflict resolution across devices (the log design supports it later).
- BTW/VAT and formal accounting for the freelance business (revisit if v1 finance proves it).
