# CLAUDE.md — obelisk

Quartz **v5** site that publishes the D&D **Shattered Obelisk** campaign session notes/wiki (Claude Code–maintained) at `strakul.com/obelisk`.

This repo holds **only site config/engine** (a snapshot of `jackyzha0/quartz` v5, set up as a copy of the sibling `ttrpg-terra` repo). Wiki content lives in a separate repo and is pointed at with `-d` at build time — never copied, symlinked, or committed here.

Sister site: `C:\Users\strak\Projects\ttrpg-terra` (same setup for the Terra campaign). Keep the two in sync when changing shared styling/config.

## Repos

| Repo | Local path | Remote | Branch |
| --- | --- | --- | --- |
| Quartz site (this) | `C:\Users\strak\Projects\obelisk` | `origin` = `dr-rodriguez/obelisk`, `upstream` = `jackyzha0/quartz` | `main` |
| Wiki content | `C:\Users\strak\Projects\Shattered Obelisk` | `dr-rodriguez/DnD-Shattered-Obelisk` (public) | `main` |

Only `wiki/` of the content repo is published. `raw/`, `.claude/`, `.obsidian/`, `CLAUDE.md` are never built.

Wiki `wiki/` currently has: `index.md`, `Overview.md`, `log.md`, `Characters/` (`NPC/`, `PC/`), `Factions/`, `Items/`, `Locations/`, `Lore/`, `Quests/`, `Sessions/` (by year).

## Quartz v5, not v4

- Config is the single `quartz.config.yaml` (no `quartz.config.ts` / `quartz.layout.ts`). `quartz.ts` just loads the YAML — don't edit it.
- `quartz.config.default.yaml` is upstream's default — reference only.
- Features are plugins from the `quartz-community` org, listed under `plugins:` in the YAML and pinned in `quartz.lock.json`. Installed into `.quartz/` (gitignored).
- Many online guides describe v4. Check the bundled v5 docs in `docs/` first (`docs/configuration.md`, `docs/cli/*.md`, `docs/advanced/*.md`, `docs/features/*.md`), then https://quartz.jzhao.xyz/.

## Commands

Run from repo root. Environment: Windows, native (not WSL). Node 22+ (`.node-version`), npm 10.9.2+.

```bash
npm ci                                                       # install deps
npx quartz plugin install                                    # install plugins from quartz.lock.json into .quartz/
npx quartz build -d "../Shattered Obelisk/wiki" --serve      # local preview at http://localhost:8080
npx quartz build -d "../Shattered Obelisk/wiki"              # build only -> public/
npm run check                                                # tsc + prettier check
```

- Local preview and CI use the same config; only the `-d` path differs. CI path is `shattered-obelisk/wiki`.
- `content/index.md` is the placeholder from `--strategy new`. Not used for the real site; leave it.
- Don't create junctions/symlinks in `content/` pointing at `C:\...` — breaks CI.

## Current config highlights (`quartz.config.yaml`)

- `pageTitle: Shattered Obelisk`, `baseUrl: strakul.com/obelisk`, `locale: en-US`.
- `ignorePatterns`: `private`, `templates`, `.obsidian`, `**/log.md`.
- Theme: `@quartz-themes/core` with `its-theme` / `ttrpg-dnd` variation, both modes. Fonts Grenze Gotisch / Geist / Geist Mono. Extra styling in `quartz/styles/custom.scss`.
- Enabled extras: `bases-page` (renders `.base` files), `canvas-page`, `note-properties`, `remove-draft` (`draft: true` hides pages), `unlisted-pages`, `alias-redirects`, `github:Requiae/quartz-leaflet-bases-plugin`, `obsidian-plugin-excalidraw`.
- Footer links: GitHub, `strakul.com/blog`.
- `baseUrl` must match the repo name (Pages serves project repos at `strakul.com/<repo>`). Rename repo → update `baseUrl`. RSS/sitemap depend on it.

## Committed vs ignored

- Commit: `quartz.config.yaml`, `quartz.lock.json`, `package.json`, `package-lock.json`, `CLAUDE.md`, `quartz/styles/custom.scss`, workflows.
- Gitignored: `.quartz/`, `public/`, `node_modules/`, `.quartz-cache`, `private/`.
- Never commit wiki content into this repo.

## Publishing

`.github/workflows/deploy.yaml` — GitHub Pages on `dr-rodriguez/obelisk`. `dr-rodriguez.github.io` has `CNAME` → `strakul.com`, so it serves at `strakul.com/obelisk`.

- Triggers: `push` to `main`, `workflow_dispatch`, `repository_dispatch: types: [wiki-updated]`.
- Checks out this repo + sparse-checkout `wiki/` of `dr-rodriguez/DnD-Shattered-Obelisk` (into `shattered-obelisk/`), builds with `-d shattered-obelisk/wiki`, deploys `public/`.
- Fallback if nested `-d` misbehaves: `rm -rf content && cp -r shattered-obelisk/wiki content && npx quartz build`.

Still to do:

1. Repo Settings → Pages → Source: **GitHub Actions**.
2. Rebuild on wiki change: workflow in the content repo on push to `main` with `paths: ["wiki/**"]` running
   `gh api repos/dr-rodriguez/obelisk/dispatches -f event_type=wiki-updated` with `GH_TOKEN: ${{ secrets.QUARTZ_DISPATCH_TOKEN }}`.
   Token = fine-grained PAT scoped only to `obelisk`, **Contents: read and write**, with expiry; stored as secret in the content repo.

### Upstream workflows in `.github/workflows/`

`ci.yaml`, `deploy-v5.yaml`, `build-preview.yaml`, `deploy-preview.yaml`, `docker-build-push.yaml`, `dependabot-automerge.yaml` are upstream Quartz's own, guarded by `if: github.repository == 'jackyzha0/quartz'` so they no-op here. `.github/dependabot.yml` was deliberately removed: its bumps (plugins, TypeScript majors) break the pinned v5 setup. Don't restore it; if an upstream merge brings it back, delete it again.

## Wiki content conventions (for agent maintaining the content repo)

- Obsidian `[[wikilinks]]`, `![[embeds]]`, callouts render natively. Links resolve by `shortest` path.
- Entity frontmatter acts as an infobox (`note-properties` plugin; Bases filter on it):
  ```yaml
  title: Sildar Hallwinter
  type: npc
  campaign: shattered-obelisk
  status: alive
  first_seen: "[[Session 03]]"
  tags: [npc, ally]
  aliases: [Sildar]
  ```
- `draft: true` → excluded from site. Folders in `ignorePatterns` → excluded.
- Don't name a top-level folder `index`; don't use `Index.md` (capital I).

## Gotchas

- Plugins must be installed before build (`npx quartz plugin install`) — CI too.
- Paths with spaces (`Shattered Obelisk`) need quoting.
- Upgrading Quartz: `upstream` remote is `jackyzha0/quartz` (branch `v5`); see `docs/cli/upgrade.md`. History here is a snapshot, not a fork, so merges from upstream need care. Avoid touching `quartz/` engine source (except `custom.scss`) — keeps upgrades clean.
- Windows checkout has `core.filemode=false`: `quartz/bootstrap-cli.mjs` must stay `100755` in git or CI fails with `quartz: Permission denied`. Check with `git ls-files -s quartz/bootstrap-cli.mjs`; fix with `git update-index --chmod=+x`.
