# CollabBoard (LitCanvas)

A litigation team needs to see which evidence supports a claim and where sources disagree. CollabBoard puts those relationships, contradictions, and timelines on a shared whiteboard. Case intake can generate a starting board. For canvas commands, users can preview a proposed AI edit, apply it, and undo it.

[Open the hosted demo](https://collab-board-iota.vercel.app/). The frontend loaded during a December 3, 2026 check. The documented Render Socket.IO handshake returned HTTP 404, so live multiplayer sync is unverified on the hosted demo.

## Key metrics

**664 Vitest tests** reported in the [original submission](https://github.com/thisisyoussef/collab-board/blob/d1fb77f9a9b44bc294790831214b8be6752c2c46/README.md#key-metrics). The current suite has 698 tests across 72 files. [GitHub Actions](https://github.com/thisisyoussef/collab-board/actions/workflows/ci.yml)

**Sub-100 ms object sync** is a performance target. The cursor target is sub-50 ms. The [test plan](docs/user-stories/phase3/US3-05-performance-target-validation-and-scale-checks.md) describes how to check both.

## Architecture

```mermaid
flowchart LR
    User["Case team"] --> Board["Browser · React and Konva"]
    Board -->|"Google sign-in"| Auth["Firebase Auth"]
    Board <-->|"Load and save board state"| Store["Firestore"]
    Board <-->|"Cursors, presence, object events"| Socket["Socket.IO server · Render"]
    Board -->|"Prompt and board ID"| API["AI endpoints · Vercel"]
    API -->|"Read board and check edit access"| Store
    API <-->|"Generate tool calls"| Models["Anthropic or OpenAI"]
    API -->|"Return tool plan for preview and apply"| Board
```

- **Fast updates and durable saves.** Socket.IO sends disposable cursor events and broadcasts committed object changes separately. Firestore stores the board. The editor batches ordinary saves and reloads persisted state on reconnect. Clients use object timestamps to reject stale updates. The latest update wins when two people change the same object. [Socket server](server/index.js) · [Board editor](src/pages/Board.tsx) · [Timestamp check](src/lib/board-object.ts)
- **Canvas work stays close to Konva.** The editor uses refs and batched draws for frequent canvas updates. Viewport culling limits the objects it needs to render. This reduces render work at the cost of keeping the canvas objects and React controls in sync. [Board editor](src/pages/Board.tsx) · [Viewport culling](src/lib/viewport-culling.ts)
- **AI edits require an explicit apply.** The API uses prompt complexity to choose a model tier and validates typed tool calls. The editor previews the plan and executes it as a transaction after the user applies it. Invalid actions leave the source state intact. The editor keeps inverse actions for the most recent AI apply, and a later manual edit can clear that undo. [Planner](api/ai/generate.ts) · [Executor](src/lib/ai-executor.ts) · [Undo](src/hooks/useAIExecutor.ts)

## Evals and results

The February 19, 2026 report summarizes three runs against the deployed AI API and points to raw captures in temporary files. The repo contains the [prompt suite](scripts/ab-prompt-suite.json) and [scoring code](api/ai/benchmark.ts).

| Eval | Reported result |
| --- | --- |
| Broad API run | All 240 requests succeeded at the HTTP level across eight prompts and five model configurations. [Run summary](docs/submission/full-progress-report-2026-02-19.md#31-high-volume-production-run-broad-coverage) |
| One sticky-note prompt, 30 rounds | GPT-4o mini returned in under 2 seconds in 96.7% of rounds, with a p95 of 1,786 ms. [Latency results](docs/submission/full-progress-report-2026-02-19.md#32-single-step-prd-latency-focus-command-create-sticky-note) |
| SWOT and retrospective prompts | GPT-4.1 mini and Claude 3.5 Haiku each averaged 0.70 on the rule-based tool-call rubric in the 64-request snapshot. The rubric scores returned tool names, inputs, and counts. [Complex-prompt results](docs/submission/full-progress-report-2026-02-19.md#33-complex-prompt-accuracy-snapshot) |

The Vitest suite also checks model routing and malformed plans, rollback and inverse undo, and how clients handle duplicate or stale events. These tests run without live provider calls. [API tests](src/api/ai-generate.test.ts) · [Execution tests](src/lib/ai-executor.test.ts) · [Sync tests](src/pages/Board.ai-realtime.test.tsx)

## Run locally

Use Node.js 24 and your own Firebase project with Firestore and Google sign-in enabled. Add `localhost` to the Firebase Auth authorized domains.

```bash
git clone https://github.com/thisisyoussef/collab-board.git
cd collab-board
npm ci
npm ci --prefix server
cp .env.example .env
```

1. Fill in the Firebase web app settings in `.env`. Set `VITE_SOCKET_SERVER_URL=http://localhost:3001` and `SOCKET_CORS_ORIGIN=http://localhost:5173`. Deploy the repository's [Firestore rules and indexes](firebase.json) to your project using `npx firebase-tools deploy --only firestore:rules,firestore:indexes --project your-project-id`.
2. For authenticated sync, set `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, and `FIREBASE_PRIVATE_KEY` from your own Firebase service account. Start Socket.IO with `node --env-file=.env server/index.js`.
3. In a second terminal, run `npm run dev` and open `http://localhost:5173`. For the AI endpoints, add the server-side Firebase settings and your chosen provider key to the Vercel development environment, and use `npx vercel dev --listen 5173` in place of the Vite command. [Environment template](.env.example)

## Tests and CI

[![CI](https://github.com/thisisyoussef/collab-board/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thisisyoussef/collab-board/actions/workflows/ci.yml)

```bash
npm run lint
npm test
npm run build
```

The [CI workflow](.github/workflows/ci.yml) runs lint and the full Vitest suite on pull requests and pushes to `main`. The [deployment benchmark](.github/workflows/ai-benchmark-on-deploy.yml) is manual and non-blocking. The last automatic benchmark on `main` exited before producing a report. Its logs have expired. The generated deployment URL used by that run now redirects to Vercel sign-in. Manual runs default to the public alias and require benchmark credentials. [Failed Actions run](https://github.com/thisisyoussef/collab-board/actions/runs/23520024973) · [Benchmark setup](docs/testing-playbook.md)

## What's next

1. Restore the hosted Socket.IO service and test two-browser edits and reconnects. Record p50 and p95 sync latency against the stated targets.
2. Add checks for the final board state in the multi-step AI evals and retain the raw benchmark reports from reruns.

[MIT License](LICENSE)
