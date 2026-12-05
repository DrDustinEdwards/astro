# CLAUDE.md - astro

Dustin's Astro and EmDash packages (`enarratio-astro`, `enarratio-emdash`), an npm workspace under `packages/`. Public MIT repo.

## Rules for this repo

- The EmDash block's field names (`action_id`s in `packages/enarratio-emdash/src/block.ts`) are stored in sites' content: a rename needs a fallback for the old name.
- **Production.** Never deploy, tag, release or run production DDL from a session, except a table drop Dustin approved on a card with row counts; a merge deploys. Back up and restore D1 only with d1-dump.

## Commands

- `npm run check`.
