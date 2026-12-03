# Product direction feasibility: where OBA Core stands against the CFO, COO and CISO strategies

Date: 3 December 2026
Author: Affan Ahmed (Engineer B)
Status: draft for discussion with the CTO and CEO

## 1. Purpose and sources

This document places the current `mvp/v1-continuity` codebase against the product direction set out in early December 2026. It also checks the PM's feasibility audit against the code. The point is a single picture: what leadership is asking for, what exists, what is missing, and what has to be decided before engineering commits to a direction.

Sources read in full:

1. *Horquva Executive Problem Map* (7 pp.): 12 CFO problems, 10 COO categories, 10 CISO domains.
2. *What Natasha Wants Us to Build* (10 pp.): OBA's five pillars, the assistant as entry point, one complete loop first.
3. *CFO Problem-Solving Strategy* (20 pp.): AR disputes first.
4. *COO Strategy and Engineering Roadmap* (38 pp.): one critical process first.
5. *CISO Strategy and Engineering Roadmap* (58 pp.): vulnerability remediation accountability first.
6. *Discovery & Feasibility Audit* (PM, 2 Dec 2026).
7. The tech-team note proposing a deterministic ledger with the LLM as an interface only.

The code was checked on `mvp/v1-continuity` at `dc12c9e3`. The audit inspected a different checkout (`D:\OBA-Core-Horqu`), and where the two differ this document says so.

## 2. What leadership is asking for

The five documents are more consistent than they first look.

- The Problem Map is the long-term addressable surface, not a build list. The CFO deck says so directly (p. 12): the priority order is "the proposed commercial sequence, not a requirement to build every capability immediately".
- All three role strategies prescribe the same shape: one shared organizational model, one closed loop (detect, connect, establish owner, act, follow up, verify outcome, update), customer-approved CSV exports first, no SOC 2 claims, human confirmation for consequential steps, and existing systems staying authoritative.
- Each role has exactly one first capability:

| Role | First capability | Verified outcome it must prove |
|---|---|---|
| CFO | AR disputes and working-capital blockers | Cash actually received, not "dispute resolved" |
| COO | Continuity of one critical process | Backup tested and gap reduced, not "backup listed" |
| CISO | Vulnerability remediation ownership (security ownership foundation underneath) | Remediation verified with evidence, not "ticket closed" |

- Each deck has an expansion gate: no next wave until one external customer has paid, one finding has led to a real corrective action, and that action has been verified. The COO and CISO decks also require 15–20 qualified buyer interviews, and the CISO deck adds kill criteria.
- The assistant is an interface onto the same records. It is not a separate chatbot, and voice capture is part of the vision, not the first deliverable.

The open question is which of the three first capabilities to build. All three can't be done at once, and the decks don't rank the roles against each other.

## 3. What exists today (verified in code)

### 3.1 Built and working

| Area | What exists | Where |
|---|---|---|
| Connectors | Entra, Google Workspace, n8n, AI admin (OpenAI/Anthropic), CSV, a GET-only probe; read-only HTTP guard | `backend/src/connectors/*`, `connectors/sdk/guard.ts` |
| Shared model | `entity` / `edge` / SCD2 `fact` with validity windows; 11 entity kinds; 8 edge types; `owner_kind` on owns edges | `001`, `008`, `packages/types/src/index.ts` |
| Evidence | Four grades (`stated`, `inferred`, `confirmed`, `unknown`); unknown is never read as "no"; per-connection provenance | `packages/types`, `security/provenance.ts` |
| Raw evidence | `raw_payload` keeps the source JSON per sync run | `001_initial_schema.sql:48` |
| Identity | Identity queue, `identity_link` with grade and method, people keyed on directory id | `009`, `backend/src/identity` |
| Human confirmation | Attestation campaigns and tasks, hashed and encrypted magic links, reminders | `005`, `backend/src/attestation` |
| Continuity loop | Departures, handover packs, succession, post-departure verifier, orphan scan, change feed, daily snapshot | `backend/src/handover`, `services/orphanScan` |
| Simulation | Deterministic departure and what-if scenarios | `backend/src/domain/simulation` |
| Actions | `action_record` per check and entity: open, in progress, resolved, accepted risk (with expiry) | `002`, `actions/actionService.ts` |
| Assistant | Gemini answers grounded in the graph, with a deterministic `graphAnswers` fallback that computes every sentence; persisted conversations | `backend/src/ai`, `assistant`, `007` |
| Governance | Audit log, AES-GCM secrets at rest, invite-only users, last-admin guard | `security/encryption.ts`, `001` |

### 3.2 In flight

The real-connectors initiative (handoff of 28 Nov) is moving the MVP onto live platforms for the internal test org: Entra, n8n, Slack, Jira and GitHub. Phase 0 (probe, email-overlap report) is pushed. Slack, Jira and GitHub connectors don't exist yet. The live Supabase database has not been migrated, and n8n runs locally on E:.

### 3.3 Not built

- There is no finance model of any kind: invoice, customer, dispute, payment.
- There is no security finding model: finding, asset-to-application mapping, business service, risk exception records beyond `accepted_risk` on an action.
- `process` is an entity kind, but there are no process activities, no knowledge-holder relationship and no backup-capability test.
- Actions have no owner, deadline, escalation or verification evidence. `resolved` is a status anyone can set. That is exactly the "marked complete is not verified" gap all three decks warn about.
- There are no decision or commitment records.
- The assistant has no query tools: it receives a serialized summary of the whole graph.

### 3.4 The non-engineering position

There is no design partner and no paying pilot (recorded decision of 28 Oct: nothing may depend on one). Every deck makes the next wave conditional on a paid, verified pilot. That makes customer access the binding constraint, not engineering capacity.

## 4. Check of the PM audit

The audit is useful and its overall conclusion is right: pick one wedge, use CSV first, say no to chat scraping, voice capture, DSPM, ransomware assurance, post-merger integration and margin leakage. Several specifics need correcting before it goes to leadership.

| Audit claim | Verdict | Notes |
|---|---|---|
| CSV-first, human-confirmed, no broad OAuth before SOC 2 | Holds | Matches all three decks word for word. |
| A "hidden contradiction" between the Problem Map and the strategy decks | Overstated | The decks present the Map as the sequence's horizon and say so explicitly. There is no contradiction to raise with the CTO. |
| Evidence states are missing (`disputed`, `stale`, `customer_reported`, `source_observed`) | Holds, with a nuance | The CISO deck requires seven states (§13). The CFO deck says to use the existing four (p. 10). The decks disagree with each other, and leadership should settle it once for the shared model. |
| Entity kinds are only the original eight | Out of date | This branch also has `account`, `repository` and `project`. The real gap is finance and security kinds plus decision, action and outcome records. |
| Whole-graph prompt serialization breaks at 200–500 entities | Holds for the new wedges | Fine at continuity scale. A finding or invoice population in the thousands needs SQL or graph query tools. The deterministic fallback already exists and shows the pattern. |
| Single-tenant schema is a blocker before a second pilot | Wrong for our deployment model | Each org gets its own instance and its own database (decided 29 Sep). That satisfies the decks' "customer data separation". No `tenant_id` is needed. |
| In-memory graph needs partitioning | Not needed now | Per-org instances; the 20k-entity Postgres benchmark (12 Oct) is well above any one-process or one-finding-population pilot. |
| 1–25 feasibility scores | Use as an ordering only | The rubric is a judgment call. Totals like 18/25 against 19/25 imply precision that isn't there. |
| arXiv citations | Partly checked | arXiv:2604.07778 exists and says what the audit claims. The others were not checked. |

What the audit leaves out:

1. It doesn't say that no customer exists. That matters more than any technical score.
2. It doesn't note that `action_record` and attestation tasks already give about half of the "establish owner, act, follow up" loop. The missing half (owner, deadline, verification evidence) is shared by all three wedges.
3. It doesn't separate work that is shared across wedges from work that is specific to one. Section 6 does.

## 5. The deterministic-ledger note

The principle is right, and it describes what the system already mostly is.

| Principle in the note | Current state |
|---|---|
| The ledger is the source of truth; the LLM only queries it | The graph plus SCD2 facts is the ledger. `graphAnswers` already answers deterministically with citations, and the prompt tells the model the ground truth wins. |
| Raw evidence stays immutable with stable IDs | `raw_payload` holds the source JSON per sync run. It is not formally append-only, and an evidence ID is not carried onto each fact. |
| Summaries are pointers | Answers cite entities as `[[id]]`. They do not yet cite the fact or evidence row. |
| Missing evidence shows as "unverified", not invented | `unknown` is a first-class grade and is never read as "no". |
| Retrieval injects only the minimum evidence, so cost stays flat as data grows | Not true today. The prompt carries the whole summary. This is the one real change, the same one as the prompt-serialization row in §4. |

One correction before this goes further. TierMem (arXiv:2602.17913, ICLR 2026) exists and its design fits: summaries first, escalation to immutable raw logs, verified write-back. Its reported result is a 54.1% cut in input tokens at 0.851 accuracy against 0.873 for full raw grounding, measured on LoCoMo, a long-conversation memory benchmark. I could not find the 86.5% figure or any "zero stale-fact hallucinations" claim. TierMem supports the direction, but it should not be quoted as proof, especially to investors.

## 6. Feasibility of each first capability on this codebase

### 6.1 Work shared by all three wedges

Whichever wedge is chosen, these come first:

1. A generic issue, action and outcome record: owner (confirmed or suggested), deadline, escalation, status history, verification evidence, and a rule that only evidence moves an action to `verified`. This extends `action_record`.
2. One evidence-state decision across the decks. If leadership picks seven states, migrate the grade enum once.
3. A CSV import path with a column-mapping step and a pre-import preview that the customer reviews. This extends the current CSV connector.
4. Query tools for the assistant (function calls over the ledger) in place of whole-graph serialization, with answers citing fact or evidence rows.

Rough estimate: 3–4 engineer-weeks. The work is reused by every later wedge.

### 6.2 Specific to each wedge

| | COO: one critical process | CISO: vulnerability ownership | CFO: AR blockers |
|---|---|---|---|
| Reuse of today's code | Highest. People, apps, owners, backups, simulation and attestation are the core of the current product. | High. Directory, apps, ownership confirmation and the orphan finding pattern. NHI (Entra service principals) is a natural second step. | Lowest. Customers, invoices and orders are not in any connected source. The model is new. |
| New model | Activities, knowledge-holder edge, backup-capability test (an attestation variant), process-level scenario | Finding, asset-to-app mapping, business service, exceptions, closure verification by re-import | Customer, invoice, dispute, cause classification, payment verification by re-import |
| Main technical risk | Process data lives in people's heads; capture is mostly interviews plus attestation | Scanner hostnames rarely match app names; needs a customer-supplied asset-to-app CSV | Cause and blame live in email and WMS, not exports; cause has to be stated by people and confirmed |
| Data the customer must give | People and system CSV, documents, owner time | Scanner export, asset list, owner time | AR aging and dispute export, owner time across Sales, Ops and Logistics |
| Effort after §6.1 | 3–4 weeks | 4–5 weeks | 5–7 weeks |
| Strength of the outcome story | Moderate: "risk reduced" is harder to put a number on | Strong for audit and board: unowned criticals before and after | Strongest: cash collected |
| Pricing hypothesis in its deck | $2.5k–10k diagnostic | $2.5k–5k diagnostic; $7.5k–15k pilot | Not stated |

Estimates assume one engineer with the current codebase, and they come from my reading of the code, not from a task breakdown.

### 6.3 What not to build (agreed across the decks and the audit)

- Scraping WhatsApp, Slack DMs or email.
- Voice-to-commitment capture.
- ERP, bank or CRM integrations before a paid pilot.
- DSPM or content scanning.
- Ransomware recovery assurance.
- Post-merger integration.
- SKU-level margin analysis.
- Fourth-party discovery.
- Autonomous remediation or payment actions.

## 7. Where we stand

1. The foundation the decks keep saying to reuse (connectors, shared model, evidence grades, identity, confirmation, simulation, audit) is real and tested. That part of the SRS is implemented, not just specified.
2. The continuity loop is the only complete loop today. It is the COO first capability at roughly 60–70%, the CISO capability at roughly 40%, and the CFO capability at roughly 20%. These figures are judgments of how much of each loop exists.
3. The gap common to all three is the end of the loop: owned, deadlined actions with verified outcomes, plus an assistant that queries rather than reads everything. That is the work to start regardless of wedge.
4. The real-connectors initiative is still worth finishing for the internal demo org. It is not the wedge any deck asks for, though, and Slack, Jira and GitHub don't feed any of the three first capabilities. It should be paused or narrowed once a wedge is chosen.
5. The deciding factor is a buyer, not code. Every deck makes progress conditional on a paid, verified pilot, and none exists yet.

## 8. Recommendation

1. Build the shared loop end (§6.1) now. It is needed by every option and by Natasha's "one complete working loop".
2. Run a demo of that loop on the COO single-process scenario with synthetic data. It is closest to existing data and screens, so it shows a complete loop soonest.
3. Let the 15–20 buyer interviews the decks prescribe choose the first paid wedge. If interviews are even, take CISO vulnerability ownership: it reuses the identity graph, has a clean CSV path, and leads into NHI and AI-agent ownership, which is where our existing AI-key and n8n work already sits. Take CFO AR only if a finance buyer with a real blocked-invoice backlog is in reach. Its outcome story is the strongest, but it is mostly a new model.
4. Correct the audit (§4) and the ledger note's TierMem figure (§5) before either goes to the CEO or investors.

## 9. Decisions needed

1. Which first wedge, or confirmation that interviews decide.
2. Four evidence states or seven, settled once for the shared model.
3. Whether the real-connectors initiative continues at full scope, narrows to Entra plus n8n for the demo org, or pauses.
4. Who owns the buyer interviews and the design-partner search, since engineering progress after §6.1 depends on it.

## Sources

- TierMem: [arXiv:2602.17913](https://arxiv.org/abs/2602.17913), [ICLR 2026 page](https://iclr.cc/virtual/2026/10021250)
- Accountability Horizon: [arXiv:2604.07778](https://arxiv.org/abs/2604.07778)
