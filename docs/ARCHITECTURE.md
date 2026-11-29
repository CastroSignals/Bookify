# Bookify architecture

Status: draft · Last updated 2026-11-29 · Owner: Gabriel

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
 tools/builder  ── CLI ──►  split → generate (Opus) → code validate → review (Sonnet) → pack.json
        │                                     ▲
        │                         packages/schema (Zod)
        ▼                                     ▼
 pack.json  ──────────────────────────►  apps/player (PWA)
                                          load + validate pack → play → progress in IndexedDB
```

`packages/schema` is the contract. The builder must emit packs that parse with it, and the player refuses packs that don't.

## Decisions

### ADR-001 Frontend framework: Angular

- **Status:** Accepted · 2026-11-29
- **Decision:** Build the player in Angular (standalone components, signals), using `@angular/service-worker` for offline caching and the install manifest.
- **Why:** Gabriel knows Angular; the player is a small app, so bundle size is not a deciding risk; Angular ships first-party PWA support.
- **Alternatives:** Svelte/SvelteKit static (smallest bundle, new to Gabriel); React + Vite (biggest ecosystem, PWA via plugin).
- **Consequences:** Game animations use Angular animations or CSS; avoid heavy UI kits to keep first load fast on phones.

### ADR-002 Repo layout: npm workspaces monorepo with Nx on top

- **Status:** Proposed · 2026-11-29
- **Decision:** One repo using npm workspaces, with Nx on top for task running (Nx infers tasks from each project's own config; no Nx Cloud for now):

  ```
  apps/player        Angular PWA
  tools/builder      Node CLI that builds packs
  packages/schema    Zod pack schema, types, JSON Schema export
  packs/             public-domain packs and the hand-written fixture pack
  private-books/     gitignored: copyrighted text and its packs
  docs/
  ```
- **Why:** The schema is shared with no publishing step. Gabriel wants to learn Nx, and it fits Angular well (`@nx/angular`, `nx migrate` for Angular upgrades). Its module boundary rules enforce the architecture: the player never imports builder code, and only `packages/schema` is shared. Build speed is a minor gain at this size; caching and `nx affected` pay off as the repo and CI grow.
- **Alternatives:** Fully integrated Nx (Nx executors own all build config; harder to back out of); plain npm workspaces (least tooling, no Nx learning); separate repos (schema becomes a published package, slower to change).
- **Consequences:** Folders and package.json files stay standard, so Nx can be removed without restructuring. CI runs `nx affected` for lint, typecheck and tests. Nx upgrades become part of maintenance.

### ADR-003 Pack schema: Zod as the single source

- **Status:** Proposed · 2026-11-29
- **Decision:** Define the pack in Zod in `packages/schema`. TypeScript types are inferred from it, a JSON Schema is exported from it for the model's structured output, and the player parses every pack with it on load. Packs carry a `schemaVersion`.
- **Why:** One definition feeds types, runtime validation and the generation format, so builder and player cannot drift.
- **Alternatives:** JSON Schema first with generated types and Ajv (language-neutral, verbose); TS interfaces only (no runtime check).
- **Consequences:** Semantic checks that Zod can't express (accepted answers appear in the paragraph text, every core unit has a gist, ids are unique) live as plain functions in `packages/schema/validate`, shared by builder and tests.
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

### ADR-004 Builder pipeline: local CLI, direct model calls, cached

- **Status:** Proposed · 2026-11-29
- **Decision:** `tools/builder` is a Node CLI run on Gabriel's machine: `bookify build <source> --out <pack.json>`. Stages: split text → generate per chapter with Claude Opus using structured output from the ADR-003 JSON Schema → code validation → review with Claude Sonnet → write pack. Failed items are regenerated up to a limit, then flagged in a build report. Every model request and response is cached on disk by a hash of prompt, model and input, so reruns cost nothing.
- **Why:** Fast feedback while tuning prompts on one chapter; cost is small at this scale.
- **Alternatives:** Message Batches API (about half the cost, results arrive later; worth adding for M3's three books); GitHub Action (can't see `private-books/`).
- **Consequences:** The API key is read from `.env` (gitignored). Model ids live in one config file. The cache for copyrighted books stays inside `private-books/`.

### ADR-005 On-device storage and spaced repetition: IndexedDB + Leitner

- **Status:** Proposed · 2026-11-29 (confirms the brief's proposed storage)
- **Decision:** Progress and the review schedule are stored on the device in IndexedDB through Dexie; no account. Review uses Leitner boxes: a collected idea moves up a box when recalled and back to box 1 when missed, with fixed intervals (e.g. 1, 3, 7, 16, 35 days).
- **Why:** Leitner needs only "recalled or missed", which the game already knows, so there are no self-grading buttons ("play, not a test"). Full review history is stored, so FSRS can replace the scheduler later without losing data.
- **Alternatives:** FSRS via ts-fsrs (better intervals, asks the reader to rate each recall); localStorage (small, easier for the browser to wipe).
- **Consequences:** The player asks for persistent storage (`navigator.storage.persist()`). Thin slice has no saved progress, so this lands with M2.

### ADR-006 Testing and CI: Vitest, Playwright smoke, GitHub Actions

- **Status:** Proposed · 2026-11-29
- **Decision:** Vitest for unit tests in all workspaces; one Playwright smoke test that plays the fixture pack in the player; GitHub Actions on every PR running lint, typecheck, unit tests, validation of every committed pack, and the smoke test. CI never calls a model.
- **Why:** Catches schema drift and a broken player cheaply; pack quality is judged by the validator, the build report and playtests.
- **Alternatives:** Vitest only (player checked by hand); model evals in CI (spends API credit every run).
- **Consequences:** The builder's model client is behind an interface so tests use recorded responses.

## Superseded

None yet.
