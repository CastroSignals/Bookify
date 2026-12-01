# Bookify thin slice plan (M1)

Status: draft · Last updated 2026-12-01 · Owner: Gabriel

This is the organized backlog for milestone **M1 Thin slice** from [PRODUCT_BRIEF.md](PRODUCT_BRIEF.md): one chapter of *RIP the Resume* through the builder and into the player, skeleton game only. Technical decisions live as ADRs in `docs/ARCHITECTURE.md` (PR #2); this plan links to them rather than repeating them.

Same rule as the brief: every decision carries its full date (YYYY-MM-DD). **Accepted** means Gabriel decided; **Proposed** means recommended and waiting for Gabriel. When a decision changes, update it and move the old version to "Superseded".

## Goal and exit criteria

M1 answers two questions: **are the generated packs good**, and **does reading plus the skeleton game feel fun**. M1 is done when:

1. The builder turns the chapter text in `private-books/` into a pack that passes `libs/schema` validation and the Sonnet review, with a build report.
2. The player, installed as a PWA on Gabriel's phone, plays that pack start to finish offline.
3. Gabriel has played the chapter and filled in the playtest notes (below), including the share of challenges he'd keep unedited.
4. Nothing from *RIP the Resume* (text, pack, model cache) is in git.

## Product decisions

| Topic | Decision | Why | Status |
|---|---|---|---|
| Player scope | Whole chapter in reading order. Context and aside paragraphs are just read; core paragraphs play the skeleton game; support paragraphs are read (the link game is M2). At chapter end, a recap shows the collected gists. No saved progress in M1. | Tests both M1 questions, including the read/play rhythm; the recap feeds the later recall test; storage waits for M2 (ADR-005) | Proposed · 2026-11-29 |
| Build order | Repo setup → schema + hand-written fixture pack → builder and player in parallel → run on the real chapter → playtest | The fixture pack is the contract both sides code against, so neither waits for the other | Proposed · 2026-12-01 |
| Chapter input | Gabriel copies the chapter from his own copy into `private-books/rip-the-resume/chapter.txt` as plain UTF-8 text, one paragraph per block separated by a blank line, headings on their own line starting with `#`. No EPUB/PDF parsing in M1. | Removes extraction work from the slice; paragraph boundaries are what the builder needs | Proposed · 2026-12-01 |
| Recall measurement in M1 | No formal recall test in M1. Gabriel does a self-check: 7 days after playing, write down the chapter's core ideas from memory and compare with the pack's gists. The full tester protocol is written in M1 (workstream 4) and run in M4. | One tester can't show Bookify vs plain reading, but the protocol needs the gists format settled early | Proposed · 2026-12-01 |
| Backlog home | This file is the backlog. Each item becomes a GitHub issue only when work on it starts, linking back here. | One place to read the plan; issues track active work and PRs | Proposed · 2026-12-01 |

Technical decisions this plan relies on (see `docs/ARCHITECTURE.md`): Angular player (ADR-001, accepted 2026-11-29), Nx integrated monorepo with `apps/player`, `apps/builder`, `libs/schema`, `packs/`, `private-books/` (ADR-002, accepted 2026-11-30), Zod schema as single source with shared semantic validators (ADR-003, accepted 2026-12-01). On-device storage as an IndexedDB event log with Leitner review, landing in M2 (ADR-005, accepted 2026-12-01). Builder as a local CLI calling Claude Code headless through a `ModelClient`, with a resumable disk cache (ADR-004, accepted 2026-12-01). Vitest, a Playwright smoke test and GitHub Actions with no model calls (ADR-006, accepted 2026-12-01).

## Workstreams and backlog

Items are numbered in the order they should start. "Depends on" lists what must be merged first.

### 0. Repo setup

| # | Item | Acceptance criteria | Depends on |
|---|---|---|---|
| 0.1 | Nx workspace | `npx nx graph` shows `player`, `builder`, `schema`; lint and typecheck pass on empty projects; module boundary tags stop `player` importing `builder` | ADR-002 |
| 0.2 | CI | GitHub Actions on every PR runs `nx affected` lint, typecheck and test; no model calls; green on main | 0.1, ADR-006 |
| 0.3 | Private books guard | `private-books/` stays gitignored; CI fails if any file under it is committed | 0.2 |

### 1. Pack schema and validator (`libs/schema`)

| # | Item | Acceptance criteria | Depends on |
|---|---|---|---|
| 1.1 | Zod schema for M1 | Covers book, chapter, section, paragraph (all four roles), idea unit with gist, skeleton challenge with ordered steps (role, prompt, accepted answers as paragraph id + character span, required; display words derived from the span; `need`), `schemaVersion`; exports TS types and JSON Schema | 0.1, ADR-003 |
| 1.2 | Semantic validators | Functions that report, per item: every answer span lies inside its paragraph and matches the text; answers are unambiguous (no other span in the paragraph matches the same word for that step); every core paragraph has a unit with a gist and at least one challenge; ids are unique | 1.1 |
| 1.3 | Fixture pack | `packs/fixture/` with about 8 paragraphs of public-domain text covering all four roles and at least 3 skeleton challenges (the concept note's three passages are a good start); passes 1.1 and 1.2; CI validates every committed pack | 1.2 |

### 2. Pack builder (`apps/builder`)

| # | Item | Acceptance criteria | Depends on |
|---|---|---|---|
| 2.1 | Split | `bookify split chapter.txt` produces chapter, sections and paragraphs with stable ids; text is byte-identical to the input | 1.1 |
| 2.2 | Generate | Opus, via Claude Code headless (`claude -p`, tools off, JSON out) behind a `ModelClient` interface, labels roles, writes gists and skeleton challenges using a generation schema derived from `libs/schema` (it may be simplified to fit the model's structured-output limits; the full Zod schema and 1.2 validators run afterwards); responses cached on disk inside the source's folder so an interrupted run resumes | 2.1, ADR-004 |
| 2.3 | Validate and review | Runs 1.2, then Sonnet review through the same `ModelClient`; failures regenerated up to a limit, then flagged; writes `build-report.md` with counts per role and pass rates | 2.2, 1.2 |
| 2.4 | Real chapter run | Pack for the *RIP the Resume* chapter written to `private-books/`, passes validation; share of challenges passing without edits recorded in the report | 2.3, chapter text in place, Claude Code installed and signed in on Gabriel's machine (never built in the cloud; usage limits may spread a run over sessions) |

### 3. Player (`apps/player`)

| # | Item | Acceptance criteria | Depends on |
|---|---|---|---|
| 3.1 | Pack loading | Loads a pack file (bundled fixture, or one picked from the device for private packs), parses it with `libs/schema`, shows a friendly error if invalid. Only `packs/` is bundled into the build; private packs are opened from the device at runtime and never bundled, so a deployed player can't leak copyrighted content | 1.3 |
| 3.2 | Reading flow | Paragraphs in order on a phone-width layout; context/aside/support are read and advanced with a tap; aside can be collapsed | 3.1 |
| 3.3 | Skeleton game | On core paragraphs: prompts step through, tapping accepted words builds the chain, wrong taps wobble with no penalty, hint after 2 misses, extra words fade at the end and the gist appears, sound with a mute toggle; matches the concept note demo's feel | 3.2 |
| 3.4 | Chapter recap | At chapter end, list of collected gists | 3.3 |
| 3.5 | PWA and offline | Installable on Android and iOS; after first load, plays a loaded pack in airplane mode; Playwright smoke test plays the fixture pack to the recap in Chromium and WebKit on a phone profile, including an offline run | 3.4, ADR-006 |

### 4. Recall test plan (document, run in M4)

| # | Item | Acceptance criteria | Depends on |
|---|---|---|---|
| 4.1 | Test protocol | `docs/RECALL_TEST.md`: tester profile, how testers get the app, chapter assignment (Bookify vs plain reading), 7-day free-recall prompt, scoring rubric against the pack's gists, engagement measures from the brief | none |
| 4.2 | Gabriel's self-check | After the M1 playtest, 7-day self-recall written down and scored with the 4.1 rubric; findings added to this file | 4.1, 3.5, 2.4 |

### 5. Playtest and wrap-up

| # | Item | Acceptance criteria | Depends on |
|---|---|---|---|
| 5.1 | Playtest | Gabriel plays the real chapter on his phone and notes: challenges he'd edit or drop, moments that felt like a test instead of play, pacing between reading and play, time taken | 2.4, 3.5 |
| 5.2 | M1 retro | Short notes here on both M1 questions and what changes before M2 | 5.1 |

## What can start now

- **Now:** 0.1 to 0.3 (repo setup) and 4.1 (recall protocol, no code).
- **After 0.1:** 1.1 to 1.3 (schema and fixture pack).
- **After 1.3:** builder (2.x) and player (3.x) in parallel.
- **Gabriel, anytime:** put the chapter text in `private-books/rip-the-resume/chapter.txt` on his machine (needed by 2.4).

## Out of scope for M1

Link, order and review games; saved progress and spaced repetition; public-domain book packs; testers; accounts or sync; EPUB/PDF import.

## Open questions

| Question | Owner | Raised |
|---|---|---|
| Which chapter of *RIP the Resume*? | Gabriel | 2026-12-01 |

## Superseded

None yet.
