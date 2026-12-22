# Agent Instructions

This repo is the Pi package for Compound Engineering (`compound-engineering-pi`): Pi runtime extensions and prompts, a converter CLI, skills and a plugin snapshot generated from Every's Compound Engineering plugin, and a few Pi-owned skills and agents. It is a fork with two upstreams. Read UPSTREAM.md before a sync, a merge from the fork parent, a release, or an edit to a file that looks out of date.

## Generated and owned paths

`bun run sync:upstream` deletes and rebuilds `plugins/compound-engineering/`, `skills/` and `agents/`, and writes or removes `pi-resources/compound-engineering/mcporter.json`. A hand edit there lasts until the next sync. The exception is the Pi-owned skills and agents named by `piOwnedSkillNames` and `piOwnedAgentNames` in `scripts/sync-upstream-pi.ts`, which the sync puts back.

- To change generated content, change it at Every, update the local checkout, then sync. A change to how content is converted is also ported to `src/`, the converter the sync runs. MAINTENANCE.md's upstream-first rule says which changes start at Every.
- Everything else is edited here.

## Upstream's instruction files

`plugins/compound-engineering/AGENTS.md` is Every's guide to developing their own plugin repo: their release commands, commit scopes and changelog rules. It loads through the `CLAUDE.md` beside it when you read files in that directory. Treat it as a description of upstream. Work in this repo follows this file.

## Checks

Run `bun test` before you push. Report the command you ran and what it printed. If you could not run it, say so.

## Conventions

- Work on a branch. `main` takes changes only through a pull request.
- Commit subjects use conventional prefixes (`feat`, `fix`, `chore`, `docs`). A content sync is `chore(sync): update compound engineering to X.Y.Z`.
- ASCII unless the file already contains Unicode.
