# AGENTS.md

Start here if you are a fresh Codex thread or any engineer opening this repo with no prior context.

## Project purpose

This repository contains the static Bernhardt Lab website, published via GitHub Pages.

- Canonical working directory:
  `/Users/james/Developer/GitHub/Bernhardt-Lab`
- Current public site URL:
  `https://bernhardtlab.com/`

## Source of truth

Edit canonical sources first.

- `data/` is the canonical hand-edited content source.
- `assets/data/` is runtime/generated data for the live site.
- `github-flat/` is generated output only. Do not hand-edit it.
- Canonical branded URLs use `/team/`, `/team/{slug}/`, `/alumni/`, `/alumni/{slug}/`, `/research/`, and `/accessibility/`.
- Legacy URLs such as `/people/`, `/research-library/`, root-level profile slugs, and `alumni-profiles/*.html` should remain redirect-only compatibility pages.

Important canonical files:

- `data/people.json`
- `data/gallery.json`
- `data/featured-alumni.json`
- `data/curated-publications.json`
- `data/scientific-media.json`
- `data/site-copy.json`
- `data/runtime-config.json`

Generated outputs you should usually not edit directly:

- `assets/styles.css`
- `assets/profile.css`
- `assets/alumni.css`
- `assets/envelope-escape-config.js`
- `github-flat/**`

## Primary commands

Build the site:

```bash
python3 scripts/build_site.py
```

Run Tom feedback compliance only:

```bash
python3 scripts/validate_tom_compliance.py
```

`build_site.py` and `publish_site.py` both enforce this gate. It prevents future updates from reintroducing Tom-removed alumni, incorrect homepage publication links, removed gallery items, placeholder alumni text, or escaped raw formatting markup.

Publish website updates:

```bash
python3 scripts/publish_site.py --dry-run --include data/people.json
python3 scripts/publish_site.py --include data/people.json
```

Refresh machine-generated site data:

```bash
python3 scripts/refresh_youtube_video_stats.py
python3 scripts/refresh_research_in_motion.py
python3 scripts/refresh_recent_publications.py
```

YouTube view stats are scheduled monthly. Do not increase the cadence unless
there is a specific reason to publish more frequent view-count churn.

Schedule future people transitions:

```bash
python3 scripts/apply_scheduled_updates.py --dry-run
```

Add future departures to `data/scheduled-updates.json`; the daily GitHub Action
applies due transitions, rebuilds, and commits only when a real diff exists.
Featured alumni is still manually curated.

Homepage publications are generated from `assets/data/recent-publications.json`:
the six latest PubMed-indexed journal papers coauthored by Bernhardt TG, ordered
by online publication date (issue date when online date is unavailable).
The validated refresher and `update-latest-publications.yml` maintain this feed.
Do not edit publication HTML or handwrite scientific summaries. Preprints,
corrections, and retracted papers are excluded. Failed refreshes must preserve
the last good snapshot, and unchanged results must not create date-only commits.
James authorized this change in September 2026. Preserve Tom's original
`data/curated-publications.json` collection and all other compliance rules.

Featured alumni selection uses `profileSlug` in `data/featured-alumni.json`.
Names, external URLs, and default current roles derive from `data/people.json`.
`currentRoleOverride` preserves an explicitly approved short role label where
it differs from the directory. Do not reintroduce duplicate names or URLs.

Before publishing, install the browser-check prerequisites described in
`docs/site-maintenance.md`. The publisher requires both static and browser
regressions in its isolated snapshot; missing prerequisites or failed tests
block staging and publishing. `python3 scripts/check_site.py --browser` runs
the same gate locally. GitHub runs it on pull requests and main pushes.

CSS/entrypoint versions and the per-page shared-module import map are generated
from file contents. Do not manually bump site script/style versions or add
query strings to source imports. V1 game and favicon versions remain separate.

Check the live leaderboard worker:

```bash
python3 scripts/check_leaderboard_worker.py
```

After redeploying board-aware worker changes, verify board routing explicitly:

```bash
python3 scripts/check_leaderboard_worker.py --require-board-routing
```

## Editing rules

- Edit canonical sources first, then rebuild.
- Do not hand-edit `github-flat/`.
- Do not hand-edit generated runtime config or generated CSS bundles.
- Stage narrowly and avoid bundling unrelated local churn.
- `.DS_Store` should generally be discarded, not committed.
- `github-flat` is regenerated from nested `assets/` and `data/` paths. Root-level non-HTML files there are legacy baggage and should not be reintroduced.
- Never place private archives, import scratch files, raw TIFFs, or superseded personnel metadata inside this public repository.
- Prefer `python3 scripts/publish_site.py --include <exact-source-files>` for the normal build/commit/push flow; review with `--dry-run` first. Use `--manifest` for a JSON array of exact source paths in a larger release.
- Do not bypass the Tom feedback compliance gate; if it fails, fix the canonical source rather than patching generated HTML.
- Do not reintroduce `index.html` links on canonical pages; use `/team/`, `/alumni/`, `/research/`, and root-relative section links.

## Common tasks

Update people or alumni:

1. Edit `data/people.json`
2. Update the record fields
3. Run `python3 scripts/build_site.py`

Update homepage/site copy:

1. Edit `data/site-copy.json`
2. Run `python3 scripts/build_site.py`

Update gallery or featured alumni:

1. Edit `data/gallery.json` or `data/featured-alumni.json`
2. Run `python3 scripts/build_site.py`

Update archive scientific media:

1. Import stills/poster frames into `assets/images/research/`
2. Import browser-safe local videos into `assets/media/research/`
3. Edit `data/scientific-media.json`
4. Run `python3 scripts/build_site.py`

## Game and leaderboard notes

- The Envelope Escape frontend runtime URL comes from `data/runtime-config.json`.
- The generated frontend config file is `assets/envelope-escape-config.js`.
- V1 production game code lives in `assets/envelope-escape.js`.
- V1 is the active gameplay baseline.
- The removed Phaser V2 source and static output must not be restored.
- Do not make any replacement game public without real browser screenshot/playtest QA.
- `?envelopeLegacy=1` keeps the legacy path.
- The Cloudflare Worker + D1 backend lives in `leaderboard-worker/`.
- Repo-side changes do not redeploy the worker automatically.
- If leaderboard API or schema behavior changes, the live worker may need a separate redeploy.

## Git / push expectations

- Push using SSH.
- Start publishing from `main`. The publisher pushes a release branch first,
  waits for the exact commit's GitHub quality check, and only then updates main.
  Do not bypass this gate or force push.
- Before committing, make sure you are in the repo root, not inside `github-flat/`.
- Default workflow for this repo: after completing a scoped change, run the relevant verification, commit it, and push it to `main` unless the user explicitly asks not to or there is a concrete blocker such as unrelated dirty changes, merge conflicts, or a failed check.
- The preferred command-driven path is `python3 scripts/publish_site.py --include <exact-source-files>`.
- The publisher builds selected source changes in isolation, refuses unrelated modifications, and stages only the exact reproducible output. It never deletes numbered siblings or sweeps directories into a commit. Run `--dry-run` before publishing; keep the manifest outside the public project when it contains private operator context.
- Confirm the resulting Pages deployment and changed live URLs after pushing.
- Preserve the main-only scheduled publishers and their deploy-key release push,
  which starts the push-triggered quality check that main requires. Do not give
  publishing bots a branch-protection bypass.
- If a push is blocked, report the blocker clearly instead of leaving the repo half-finished without explanation.

## Related docs

- `README.md` is the main repo overview.
- `docs/site-maintenance.md` is the deeper operator workflow.
- `docs/editorial-style-guide.md` is the visual source of truth for editorial style, card cohesion, and pre-publish UI QA.
- `leaderboard-worker/README.md` explains the global leaderboard backend and deployment.
