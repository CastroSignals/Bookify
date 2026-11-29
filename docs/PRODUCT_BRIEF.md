# Bookify product brief

Status: draft · Last updated 2026-11-29 · Owner: Gabriel

Each decision carries the full date (YYYY-MM-DD) it was made, so outdated ones are easy to spot. When a decision changes, update its row and date rather than deleting the history; note the old choice under "Superseded".

## What Bookify is

Reading a good book for an hour feels hard; a mobile puzzle game is easy to keep playing for six. The difference is the mechanics: tiny levels, instant feedback, tuned difficulty, momentum, visible progress, and free second chances. Bookify applies those mechanics to the work that makes reading stick: predicting, retrieving and restructuring what you read.

It works in two phases:

- **Build (AI, once per book).** Split the book into chapters, sections and idea units. Label each paragraph's role, write every challenge and a one-line gist per idea, check it all with a second pass, and package it as a static game pack (JSON).
- **Play (no AI).** A lightweight app reads the pack offline. Difficulty and challenge frequency adapt on the device, and collected ideas come back through spaced repetition.

Origin: the "Book World" concept note (November 2026), renamed Bookify on 2026-11-29.

## Principles

| Principle | Since |
|---|---|
| Feels like play, not a test. Mistakes wobble and hint; no grades or "wrong answer" screens. | 2026-11-29 (adopted from concept note) |
| Pulling meaning out beats answering questions: the reader rebuilds the substance. | 2026-11-29 |
| Keep the original text. Vary how much game each part gets, never simplify the book. | 2026-11-29 |
| Alternate reading and play; constant challenge is as tiring as none. | 2026-11-29 |
| Every challenge is checkable offline. No model grades free text during play. | 2026-11-29 |
| Prompts are about meaning ("why?", "what causes it?"), not trivia. | 2026-11-29 |
| Reward with sound, momentum and visible progress; never punishment or guilt. | 2026-11-29 |

Paragraph roles: **core** (claim or turning point: full challenge, gist becomes a collected idea), **support** (example or evidence: link game), **context** (setup or transition: just read), **aside** (tangent: read or collapse).

## Decisions

| Area | Decision | Why | Decided |
|---|---|---|---|
| Target user | Adults reading self-improvement and ideas nonfiction who want to retain it | The mechanics (claims, evidence, argument maps) fit argument-driven nonfiction best | 2026-11-29 |
| Platform | Mobile-first web app (PWA), installable and offline from a cached pack | The habit Bookify copies happens on phones; no app-store friction | 2026-11-29 |
| MVP game types | Skeleton tap game (core), link (support), order (gists per section), spaced-repetition review | Covers every paragraph role plus the retention loop | 2026-11-29 |
| Deferred game types | Predict next, chapter boss map, whole-book map, spot the distortion, cause-effect chains, fiction scene skeleton | Each adds generation and validation work before anyone plays | 2026-11-29 |
| Pack pipeline | Offline CLI run per book, no server | Keeps build-once, play-offline; repeatable validation | 2026-11-29 |
| Models | Claude Opus generates the pack; Claude Sonnet reviews it | Packs are built once, so quality at generation is cheap overall | 2026-11-29 |
| Validation | Code checks first (accepted answers appear in the text and are unambiguous, schema valid, every core unit has a gist), then a model review pass; failures are regenerated or flagged | The note requires every challenge to be checkable and fair | 2026-11-29 |
| Shipped content | 3 public-domain classics, e.g. Meditations (tr. Long), The Art of War (tr. Giles), On the Origin of Species | Three styles test whether the pipeline generalises; no licensing risk | 2026-11-29 |
| Copyrighted books | Allowed only for Gabriel's personal testing; source text and packs live in `private-books/` (gitignored) and are never committed or distributed. The repo is public. | Avoid publishing copyrighted text | 2026-11-29 |
| Tech stack | TypeScript for player and builder, sharing one typed pack schema | Stops the builder and player drifting apart | 2026-11-29 |
| Frontend framework | **Open.** Gabriel prefers Angular; to be decided before the player is built | Deferred by Gabriel | 2026-11-29 |
| Player storage | Progress and review schedule on the device (IndexedDB); no account in the MVP | Fits offline play | 2026-11-29 (proposed, not yet confirmed) |

## Success metrics

| Metric | Target for the MVP test | Decided |
|---|---|---|
| **Primary:** recall of core ideas 7 days after a chapter, Bookify vs plain reading | Testers recall noticeably more with Bookify (5 to 10 testers, same chapter length) | 2026-11-29 |
| **Secondary:** engagement | Sessions per week, chapters finished, share of testers who return unprompted | 2026-11-29 |
| Pipeline health (supporting) | Share of generated challenges that pass validation without edits | 2026-11-29 |

## Milestones

Approach: a thin slice end to end first, then widen. Decided 2026-11-29.

1. **M1 Thin slice.** One chapter of *RIP the Resume* (Gabriel's own copy, kept in `private-books/`) through the builder and into the player, skeleton game only. Answers: are the packs good, and does it feel fun?
2. **M2 Full MVP game set.** Add link, order and spaced-repetition review on the same chapter.
3. **M3 Public content.** Build packs for the three public-domain classics; tune validation on different styles.
4. **M4 Recall test.** Run the 7-day recall test and engagement tracking with 5 to 10 testers.

## Open questions

| Question | Raised |
|---|---|
| Frontend framework (Angular preferred) | 2026-11-29 |
| How testers get the app and how recall is measured (a short gist-recall quiz outside the game?) | 2026-11-29 |
| Pack schema details beyond the note's skeleton-game shape (link, order, review fields) | 2026-11-29 |

## Superseded

None yet.
