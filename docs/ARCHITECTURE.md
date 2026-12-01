# Bookify architecture

Status: accepted · Last updated 2026-12-01 · Owner: Gabriel

This doc records the technical decisions for Bookify as short ADRs (architecture decision records). Product scope lives in [PRODUCT_BRIEF.md](PRODUCT_BRIEF.md). Same rule as the brief: every decision carries its full date (YYYY-MM-DD); when one changes, update it and move the old version to "Superseded" rather than deleting it.

Status values: **Accepted** (Gabriel decided), **Proposed** (recommended, waiting for Gabriel).

## Settled by the product brief

These are already decided in the brief and constrain everything below.

| Constraint | Decided |
|---|---|
| TypeScript for player and builder, one shared typed pack schema | 2026-11-29 |
| Player is a mobile-first PWA that plays offline from a cached pack, no AI at runtime | 2026-11-29 |
| Builder is an offline CLI run once per book; Claude Opus generates, Claude Sonnet reviews; code validation runs before the model review | 2026-11-29 |
| Copyrighted source text and its packs live only in `private-books/` (gitignored); the repo is public | 2026-11-29 |

## System overview

```
 book text (private-books/ or public-domain/)
        │
        ▼
 apps/builder   ── CLI ──►  split → generate (Opus) → code validate → review (Sonnet) → pack.json
        │                                     ▲
        │                           libs/schema (Zod)
        ▼                                     ▼
 pack.json  ──────────────────────────►  apps/player (PWA)
                                          load + validate pack → play → progress in IndexedDB
```

`libs/schema` is the contract. The builder must emit packs that parse with it, and the player refuses packs that don't.

## Decisions

### ADR-001 Frontend framework: Angular

- **Status:** Accepted · 2026-11-29
- **Decision:** Build the player in Angular (standalone components, signals), using `@angular/service-worker` for offline caching and the install manifest.
- **Why:** Gabriel knows Angular; the player is a small app, so bundle size is not a deciding risk; Angular ships first-party PWA support.
- **Alternatives:** Svelte/SvelteKit static (smallest bundle, new to Gabriel); React + Vite (biggest ecosystem, PWA via plugin).
- **Consequences:** Game animations use Angular animations or CSS; avoid heavy UI kits to keep first load fast on phones.

### ADR-002 Repo layout: fully integrated Nx monorepo

- **Status:** Accepted · 2026-11-30
- **Decision:** One repo managed as an integrated Nx workspace: a single root `package.json`, a `project.json` per project using Nx executors (`@nx/angular`, `@nx/node`, `@nx/vite`), projects created with Nx generators, and imports through path aliases in `tsconfig.base.json` (e.g. `@bookify/schema`). No Nx Cloud for now; the free local cache is enough.

  ```
  apps/player        Angular PWA
  apps/builder       Node CLI that builds packs
  libs/schema        Zod pack schema, types, JSON Schema export, semantic validators
  libs/player/...    player libraries as it grows (one per game type, ui, storage, review)
  packs/             public-domain packs and the hand-written fixture pack
  private-books/     gitignored: copyrighted text and its packs
  docs/
  ```
- **Why:** Gabriel wants to learn Nx the way companies use it. Bookify is expected to grow through many internal libraries, mostly inside the Angular player, which is the pattern integrated Nx is built for: one generator command per library, and one dependency version for the whole repo so libraries can't drift. `nx migrate` handles Angular upgrades. Tagged module boundary rules enforce the architecture: the player never imports builder code, and `libs/schema` is the only shared contract.
- **Alternatives:** npm workspaces with Nx on top (easier to drop Nx later, but each library needs its own package.json and versions can drift); plain npm workspaces (least tooling, no Nx learning); separate repos (schema becomes a published package, slower to change).
- **Consequences:** The build config is Nx-shaped, so leaving Nx later means rewriting each project's config; accepted, since dropping Nx or publishing libraries separately is not expected. Commands run through Nx (`nx build player`, `nx test schema`). CI runs `nx affected` for lint, typecheck, tests and builds. Nx and Angular upgrades go through `nx migrate`. Build speed is a minor gain at this size.

### ADR-003 Pack schema: Zod as the single source

- **Status:** Accepted · 2026-12-01
- **Decision:** Define the pack in Zod in `libs/schema`. TypeScript types are inferred from it, a JSON Schema is exported from it for the model's structured output, and the player parses every pack with it on load. Packs carry a `schemaVersion`.
- **Why:** One definition feeds types, runtime validation and the generation format, so builder and player cannot drift.
- **Alternatives:** JSON Schema first with generated types and Ajv (language-neutral, verbose); TS interfaces only (no runtime check).
- **Consequences:** Semantic checks that Zod can't express (accepted answers appear in the paragraph text, every core unit has a gist, ids are unique) live as plain functions in `libs/schema`, shared by builder and tests.
- **Sketch** (to be firmed up with the fixture pack):

  ```
  Pack { schemaVersion, book { id, title, author, source }, chapters[] }
  Chapter { id, title, sections[] }
  Section { id, title, gist, paragraphs[] }
  Paragraph { id, text, role: core|support|context|aside, unitId? }
  IdeaUnit { id, gist, challenges[] }
  Challenge = Skeleton | Link | Order   (discriminated union on `type`)
  ```
  The original text is stored verbatim; challenges reference it by paragraph id and character span, never by rewritten text.

### ADR-004 Builder pipeline: local CLI calling Claude Code headless

- **Status:** Accepted · 2026-12-01
- **Decision:** `apps/builder` is a Node CLI run on Gabriel's machine (`nx run builder:build --book <id>`). Code drives every step: split text → generate per chapter with Claude Opus → code validation (ADR-003) → review with Claude Sonnet → write pack and build report. Each model step runs Claude Code in headless mode (`claude -p`) with the prompt passed in, tools disabled and JSON output, and the result is parsed with Zod; Claude never explores files or chooses steps (not agentic). Calls use Gabriel's Claude subscription, not API billing. Model access sits behind a `ModelClient` interface so an Anthropic API client (including the Batch API) can be added later without touching the pipeline. Every request and response is cached on disk by a hash of prompt, model and input, so reruns are free and an interrupted run resumes where it stopped. Failed items are regenerated up to a limit, then flagged in the report.
- **Triggers:** manual (run the command), or a scheduled task on Gabriel's own machine (cron or a local Claude Code scheduled task) that works through a queue of chapters. Copyrighted books are only built locally; cloud CI or cloud scheduled runs may only build public-domain books.
- **Why:** No per-token API bill; code stays in control and validates every step, which keeps builds repeatable; the private book never leaves Gabriel's machine.
- **Alternatives:** Anthropic API direct calls (per-token billing, no subscription limits, simplest to automate); a Claude Code slash command that runs the pipeline itself (quick to start, but agentic and less repeatable); GitHub Action (can't see `private-books/`).
- **Consequences:** Builds are subject to the subscription's usage limits, so a whole book may span several sessions; the queue and cache make that safe. Exact `claude -p` flags for structured JSON output are confirmed when the builder is built; the model may get a simplified generation schema, with full Zod and semantic validation afterwards. The cache for copyrighted books stays inside `private-books/`. CI tests the pipeline with recorded responses through `ModelClient`.

### ADR-005 On-device storage and spaced repetition: IndexedDB + Leitner

- **Status:** Accepted · 2026-12-01 (confirms the brief's proposed storage)
- **Decision:** Progress and the review schedule are stored on the device in IndexedDB through Dexie; no account. Review uses Leitner boxes: a collected idea moves up a box when recalled and back to box 1 when missed, with fixed intervals (e.g. 1, 3, 7, 16, 35 days).
- **Why:** Leitner needs only "recalled or missed", which the game already knows, so there are no self-grading buttons ("play, not a test"). Full review history is stored, so FSRS can replace the scheduler later without losing data.
- **Alternatives:** FSRS via ts-fsrs (better intervals, asks the reader to rate each recall); localStorage (small, easier for the browser to wipe).
- **Consequences:** The player asks for persistent storage (`navigator.storage.persist()`). Thin slice has no saved progress, so this lands with M2.
- **Ready for server sync later** (added 2026-11-30): progress is local-first, so a future API syncs it rather than replacing it. Rules from day one so that needs no rewrite:
  - The UI talks to a `ProgressStore` service, never to Dexie directly; a sync layer can be added behind it.
  - Every record has a stable id (pack, chapter and idea ids come from the pack; local records use UUIDs) and an `updatedAt`.
  - Progress is stored as an append-only log of events ("idea collected", "review recalled/missed", "chapter finished"); boxes and due dates are derived from it. Syncing means uploading events the server hasn't seen, and merging two devices is a union of their logs.
  - Stored data carries a `storageVersion` so it can be migrated.
  - Sync would run automatically in the background when online, not through a save button.

### ADR-006 Testing and CI: Vitest, Playwright smoke, GitHub Actions

- **Status:** Accepted · 2026-12-01
- **Decision:** Vitest for unit tests in all projects; one Playwright smoke test (via `@nx/playwright`) that plays the fixture pack in the player through to the recap, in Chromium and WebKit with a phone device profile, including an offline run; GitHub Actions on every PR running `nx affected` lint, typecheck, unit tests, validation of every committed pack, and the smoke test. CI never calls a model.
- **Why:** Catches schema drift and a broken player cheaply; pack quality is judged by the validator, the build report and playtests. Playwright over Cypress because it tests Safari's engine (WebKit), can switch the browser offline and inspect the service worker (M1's airplane-mode criterion), emulates phones, and runs in parallel for free.
- **Alternatives:** Vitest only (player checked by hand); Cypress (friendly interactive runner, but experimental WebKit, awkward offline/service worker testing, paid parallelisation); WebdriverIO + Appium on real phones (overkill now); model evals in CI (spend usage on every run).
- **Consequences:** The builder's `ModelClient` is mocked with recorded responses in tests. A manual check on Gabriel's phone complements the emulated run.

## Superseded

None yet.
