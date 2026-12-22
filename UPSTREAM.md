# Upstream relationship

This repo has two upstreams, and "upstream" names a different one depending on where you read it.

| | Fork parent | Content source |
|---|---|---|
| Repo | gvkhosla/compound-engineering-pi | EveryInc/compound-engineering-plugin |
| Gives us | The Pi package this repo was forked from | The skills and plugin snapshot the package ships |
| Arrives by | A merge from the `upstream` git remote, by hand | `bun run sync:upstream`, from a local checkout |
| Called "upstream" in | The fields below and `git remote -v` | `sync:upstream`, AGENTS.md, MAINTENANCE.md, README.md, docs/pi.md |

- **Upstream:** https://github.com/gvkhosla/compound-engineering-pi
- **Content source:** https://github.com/EveryInc/compound-engineering-plugin
- **Divergence (as of 2026-12-21):** +21 ahead / -5 behind upstream default branch
- **Content snapshot (as of 2026-12-21):** Compound Engineering 3.13.1; Every's latest release is 3.41.0
- **Fork type:** Contribution/maintenance fork
- **GitHub state:** Archived (read-only) since 2026-09-15. A push or a pull request needs it unarchived first.
- **Sync cadence:** By hand. Last content sync 2026-06-22, last merge from the fork parent 2026-06-10.

## StartupBros-specific delta

Compound-engineering workflow extension for Pi, loaded live. Repeatable upstream-sync process plus Pi-specific fixes (session-native handoffs, native question tool).

## Fork parent

Read the divergence live. The figure above is a snapshot.

```bash
git fetch upstream
git rev-list --left-right --count upstream/main...origin/main   # behind, then ahead
```

- The five commits behind (2026-09-14 to 2026-10-01) are the parent's 0.3.0 work: per-task subagent model overrides, a peer-dependency and README move to the current Pi repo, and SECURITY.md.
- No script covers this side. The last merge, 77676b4, recorded the parent's main as merged and kept this repo's tree, because the fork already carried the relevant behavior.
- The parent owns the npm name `compound-engineering-pi`. npm has 0.2.3, 0.2.4 and 0.3.0 and lists one maintainer, the parent's; 0.3.0 was built from the parent's main. The versions this fork has set in `package.json` since (0.2.5 to 0.2.9) are not on npm, so `pi install npm:compound-engineering-pi` installs the parent's build, and the publish step in NPM_PUBLISH.md needs rights to that name. The release checklist is in MAINTENANCE.md.
- Side branches with StartupBros commits that are not on main (as of 2026-12-21): `fix/pi-064-compat`, one commit, draft PR #7.

## Content source

MAINTENANCE.md has the sync command and the upstream-first rule. Running a sync safely and finishing it takes more:

- The sync copies whatever commit the local checkout is on and never fetches. Update the checkout to the release you want first. `jq -r .version plugins/compound-engineering/.claude-plugin/plugin.json` prints the version the last sync brought in.
- Run it on a clean tree. It deletes `plugins/compound-engineering/`, `skills/` and `agents/` before it rebuilds them, so uncommitted work there is lost. If Every ships a skill or agent under a Pi-owned name, the script stops after the delete and before the Pi-owned copies are back. Recover by restoring those three directories from git and removing the untracked files the run left in them (`git clean -nd` on the three lists them), settle the name (the Pi-owned lists are in the script and in `tests/package-integrity.test.ts`), and run it again.
- The converter that produces the generated output is this repo's `src/`, a hand-kept port of Every's converter plus Pi-only files. The sync never writes `src/`, so a converter change made at Every reaches the output only once it is ported here, as 41d3d66 and 00123f8 did.
- Past syncs needed these by hand, and the script does none of them:
  - a `package.json` version bump and a new `RELEASE_NOTES_v<version>.md`
  - the Compound Engineering version named in README.md and docs/pi.md
  - retiring commands and prompts in `extensions/workflow-commands.ts` and `prompts/` for skills Every dropped
  - test updates for what the converter now emits
  - the script itself, when Every's layout or the Pi-owned names change (the last three syncs each needed one): check its source-layout detection and snapshot allowlist before a jump of many releases
  - a release tag, and the tag in the `git:` install line of docs/pi.md (still v0.2.8, which carries 3.11.1; 0.2.9 has no tag)
- A content sync commit is titled `chore(sync): update compound engineering to X.Y.Z`.

## Frozen files

Neither upstream path refreshes these. They came with the fork parent's first commits in February 2026 and belong to Every's marketplace repo as it stood then, not to this package: `.claude-plugin/marketplace.json`, `plugins/coding-tutor/`, `docs/index.html`, `docs/css/`, `docs/js/`, `docs/pages/`, `docs/plans/`, `docs/solutions/`, `docs/specs/`, `plans/`, `.claude/commands/triage-prs.md` and `.github/workflows/deploy-docs.yml`.

Four still do something. `plugins/coding-tutor/` ships in the npm tarball, because `package.json` lists `plugins` under `files`. `.claude-plugin/marketplace.json` still offers this repo as a Claude Code marketplace named `every-marketplace`, with compound-engineering labelled 2.31.0. `.claude/commands/triage-prs.md` loads as the `/triage-prs` command in Claude Code sessions here. `deploy-docs.yml` is set to deploy `plugins/compound-engineering/docs/` to GitHub Pages when a push to main changes it, which a content sync can; Pages is off on this repo and the workflow has no recorded run.

## Why this file exists

An org-wide audit on 2026-07-24 found that comparing only the *default* branch made
several forks look like zero-delta mirrors when they actually carried unmerged
StartupBros fixes on side branches. Any future fork-pruning pass must enumerate and
author-check **all** branches, not just default-branch ahead/behind.
