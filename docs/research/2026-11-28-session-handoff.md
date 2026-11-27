# Session handoff: real platform connectors (28 November 2026)

Read this first in the next conversation. It supersedes `2026-11-26-session-handoff.md`.

## 1. Where things stand

- Spec: `docs/research/2026-11-23-real-data-connectors-feasibility.md`. Plan: `docs/superpowers/plans/2026-11-23-real-platform-connectors.md` (phases 0–9, gates G0–G9, runbooks R1–R8).
- Engineer A is Ibrahim (platform core). Engineer B is Affan, the owner (connectors, UI, runbooks, live runs).
- Gates: G1 approved and pushed on 26 Nov. Nothing else is approved.
- Tasks done: 16 of 42 (0.A, 0.1, 0.2, 1.1–1.7, 2.1–2.6). Remaining in phases 0–2: 0.3 (run phase 0) and 2.7 (identity queue).
- Owner-facing progress doc (CEO audience, progress only): https://claude.ai/artifact/L8U4k73GxUGMXVQ197Q3jm

## 2. Git

`origin/mvp/v1-continuity` is at `48104ea9`. On 28 Nov the owner had these four pushed without Ibrahim's review, overriding plan C.5:

| Commit | What |
| --- | --- |
| `a3c45b93` | Task 2.4: people keyed `person:entra:<id>`, `person:google:<id>`, `person:csv:<email>`; `emails` ref |
| `7ae3945f` | Fix: a directory clears a person's stale description (owner-approved `base.ts` change) |
| `67824134` | Task 0.1: platform probe (`backend/scripts/platformProbe.ts`) |
| `48104ea9` | Task 0.2: email overlap report (`backend/scripts/emailOverlap.ts`) |

Ibrahim can still review them after the fact. The push may have redeployed the demo backend on Render, if it auto-deploys this branch. The handoff commit itself is local. `docs/clients/` stays untracked on purpose.

Checks at the last run: backend unit 501, Postgres 61, frontend 286, Playwright 6/6, both type checks clean.

## 3. Credentials (verified 26 Nov, kinds only, no values)

The sheet (`horquva-on-horquva-credentials.xlsx`) holds:
- Entra Global Admin login.
- 30 Entra user rows.
- 5 test-data app registrations. Not for our connector.
- GitHub classic token for org `horquva-test`.
- GitHub App with ID and client ID. The private key is pasted across rows 59–84 without its BEGIN line; adding `-----BEGIN RSA PRIVATE KEY-----` back gives a valid 2048-bit key.
- Jira API token (`horquva-test.atlassian.net`).
- Supabase key (interns' project).

It has no n8n, Slack token, Groq, Ollama, Make or Zapier rows. Slack has only an #ops-alerts webhook.

Owner decisions:
- The exposed keys are not rotated for now ("private link, rotate later"). Do not raise this as a blocker.
- Slack workspace ownership is being transferred to the owner, who then does runbook R3 directly.
- The original n8n is gone; we run our own (section 4).
- Still waiting: Sumavia's `/shared/` archive (`master.csv`, `spof-list.md`, ground-truth CSVs, `workflow-inventory.md`, failure scripts). The n8n workflows can only be rebuilt from `workflow-inventory.md`.

Nobody has tested whether any credential still works after the 31 Oct shutdown. Only the probe can, once `backend/.env.connectors` is filled. The scripts read credentials from that file only, never from `process.env`.

## 4. n8n

- Render free plan failed. Both n8n 2.x and 1.123.102 crash with "JavaScript heap out of memory" on the 512 MB free instance, even with a heap cap and the default pool. Blueprint `infra/n8n/render.yaml` is pushed but unused. The owner should suspend Render service `horquva-n8n`.
- Decision: run n8n locally. The connector only needs a URL and an API key; a client's n8n looks the same from our side. A hosted n8n is needed only at G9, on a host with about 1–2 GB, and the workflows can be exported and imported then.
- Local install: `E:\n8n` (nothing on C:, which is low on space; there is no D: drive). n8n 1.123.102, because 2.x needs Node 24+ and this machine has 22.18. Data is in `E:\n8n\data\.n8n`. Start it with `E:\n8n\start-n8n.cmd`; see `E:\n8n\README.txt`. It was verified serving at http://localhost:5678, then stopped at the end of the session.
- Not done yet: owner account, API key, `N8N_BASE_URL` / `N8N_API_KEY` in `backend/.env.connectors`.

## 5. Supabase `horquva-live-test` (runbook R7)

- Created by the owner on 27 Nov, free plan. It holds leftover schemas `n8n` (from n8n 2.x) and `n8n_v1` (from 1.x) from the Render attempts. Both can be dropped now that n8n runs locally on SQLite: `drop schema n8n cascade; drop schema n8n_v1 cascade;`.
- Our migrations have not run. To run them, the owner adds `LIVE_DATABASE_URL=<session pooler string>` to `backend/.env.connectors`, and Claude runs `npm run migrate` from that file without reading the value.

## 6. Open items in code (no task yet)

- The Anthropic model list in `backend/src/connectors/ai_admin` is hard-coded (fabricated data).
- The n8n connector defaults model nodes to `unknown-model` / vendor `unknown`.
- n8n `model:*` entities have no ref key, so the provenance check will flag them on live data.
- The Google and CSV stated-grade rules added beyond the plan's Task 3.4 table need the owner's sign-off.
- `WEBHOOK_URL` is deprecated in n8n 2.x in favour of `N8N_WEBHOOK_URL`. This matters only if a hosted 2.x is used at G9.

## 7. Next, in order

1. Owner: start local n8n (`E:\n8n\start-n8n.cmd`), create the owner account and an API key, and put them in `backend/.env.connectors`.
2. Owner: create the Entra connector app with the Global Admin login (runbook R2), then put the Entra, GitHub and Jira values in `backend/.env.connectors`.
3. Claude: check which variable names are set (never values), run `npx tsx scripts/platformProbe.ts` and `npx tsx scripts/emailOverlap.ts`, and write `docs/test-org/phase0-results.md` (Task 0.3).
4. Owner: add the facts only they can confirm (Jira backup convention, Jira and Slack plans, Entra licence and tenant expiry), then G0.
5. Owner: suspend Render `horquva-n8n`, drop the two leftover schemas, add `LIVE_DATABASE_URL`, then Claude runs the migrations (R7).
6. Ibrahim: review the 4 pushed commits after the fact, then build Task 2.7's backend. Claude: the 2.7 queue UI mockup, then G2.
7. Claude, in parallel, needing no credentials: the two fabricated-data fixes in section 6, then Phase 3 code (3.2 schemas, 3.4 grade tests, Entra and Google on `postTokenRequest`).
8. When they arrive: Slack ownership → R3. `/shared/` → rebuild the 15 n8n workflows from `workflow-inventory.md`.

## 8. Prompt to start the next conversation

> Read docs/research/2026-11-28-session-handoff.md and continue from section 7.
