# Changelog

This file is published with a public repository.

It must never contain IP addresses, hostnames, MAC addresses, internal paths, usernames, email addresses, vault IDs, credentials, or pane IDs.

Detailed private notes may go into `CHANGELOG.private.md`. That file is gitignored in a public repository. Do not commit it.

Newest first.

The format is inspired by [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Dates are Europe/Berlin, `YYYY-MM-DD`. This repository does not use Semantic Versioning.
Group bullets under the categories that apply: Added, Changed, Deprecated, Removed, Fixed, Security. Omit empty categories.


Use one heading per change: `## YYYY-MM-DD — title`. Under it, keep only the subsections that have items. End with a Why line.

## 2026-12-29 — Round 2: generated Role block, global hook migration, and agent-task form

### Added

- [`.github/ISSUE_TEMPLATE/agent-task.yml`](.github/ISSUE_TEMPLATE/agent-task.yml): structured `exec:` queue issue form.

### Changed

- [`AGENTS.md`](AGENTS.md): switched `## Role` + `### Routing` to generated markers sourced from `grok-bot-stack/docs/herdr-space-map.md`.

### Removed

- `.grok/config.toml`: superseded by the verified global `PreToolUse` hook (`~/.grok/hooks/pre-tool-guard.json` -> `grok-bot-stack/hooks/pre-tool-guard.sh`).

**Why:** Axel approved Round 2 of the agent setup unification on 2026-12-29.

## 2026-12-29 — Shared agent rulebook and permission guard

### Added

- [`.grok/config.toml`](.grok/config.toml): `[permission] deny` rules mirroring the shared hard limits (power actions, smart plugs, force-push, and reading `.env`).

### Changed

- [`AGENTS.md`](AGENTS.md): added `### Routing` under `## Role` with the network-reach split and link to [`grok-bot-stack/docs/agent-rules.md`](https://github.com/axelquack/grok-bot-stack/blob/master/docs/agent-rules.md).

**Why:** Axel approved unifying Grok Build, Grok Bot, and Herdr rules on 2026-12-29.

## 2026-12-21 — Patch slides semver

### Security

- `slides/`: the npm override for `@nuxt/kit`'s `semver` is 7.8.6. `@nuxt/kit` still requests `^7.8.5`, which the lockfile had resolved to 7.8.5, so the override is what the lockfile installs. The 7.x copy is 7.8.6. The hoisted copy, used by Babel, is 6.3.2. `npm audit` in `slides/` reports 0 vulnerabilities.

**Why:** Dependabot alert #58 (GHSA-rfgr-cjwv-66j6 / CVE-2026-137201) flags `semver` `>= 7.0.0, < 7.8.6`. 7.8.6 is the fixed release. 6.3.2 is outside that range.

## 2026-12-07 — Patch slides DOMPurify

### Security

- `slides/`: the npm override for `dompurify` moves from 3.4.18 to 3.5.1. Mermaid still requests `^3.4.17` and Monaco still requests `3.4.15`, and neither current parent release depends on 3.5.x, so the override is what the lockfile installs. The slides lockfile resolves a single copy, 3.5.1.

**Why:** Dependabot alert #57 (GHSA-hrxw-jjj6-2g2j) flags DOMPurify below 3.5.0. 3.5.1 is the current release that includes that fix.

## 2026-11-24 - Changelog house style

### Changed

- Tightened the changelog header to the date-based Keep a Changelog 1.1.0 profile: Europe/Berlin dates, standard categories, and no Semantic Versioning.

**Why:** Axel approved this house style for the public, non-fork project repositories on 2026-11-24.

## 2026-11-16 — Pin GitHub Actions and add workflow permissions

### Security

- Every action in `deploy.yml`, `deploy-gallery.yml`, `deploy-ventures.yml`, `deploy-garden.yml`, and `gitleaks.yml` is pinned to a full commit SHA with a version comment, resolved from the tag already in use.
- `deploy-gallery.yml`, `deploy-ventures.yml`, and `deploy-garden.yml` now declare top-level `permissions: contents: read`. They publish with a deploy key to a separate repository, so they do not need `pages: write` or `id-token: write`.
- `deploy.yml` already had `contents: read`, `pages: write`, and `id-token: write` for the official GitHub Pages deploy. Those scopes are unchanged. `gitleaks.yml` already had `contents: read` and `pull-requests: write`.

**Why:** Pin Actions so a moved tag cannot change what CI runs, and give the deploy workflows least-privilege token permissions.

## 2026-11-14 — Upgrade Slidev to 53.x

### Changed

- `slides/`: `@slidev/cli` moved to the 53.x line (53.1.0). `@slidev/theme-default` stays at 0.25.0, the current latest. Slidev 53 needs a current Node 22 release. Custom layouts and components did not need changes.
- `slides/package.json` adds npm overrides for `dompurify` and `image-size` so the slides audit stays clean after the major bump. A regular `npm audit fix` also moved the 14.x `markdown-it` copy to a patched release, without downgrading the 15.x copy used by shiki.

### Security

- The remaining slides npm advisories are cleared. `npm audit` in `slides/` reports 0 vulnerabilities.

**Why:** Keep the decks on a current Slidev major and close the slides audit.

## 2026-11-14 — Patch npm lockfile advisories

### Security

- Updated the root npm lockfile so the available advisory fixes apply. Direct dependencies are unchanged. The site build and garden tests succeed on this lockfile.
- The slides lockfile is unchanged here. Some slides advisories already have open Dependabot pull requests. The rest need a major Slidev update, which is out of scope for this change.

**Why:** Apply the smallest lockfile-only fix for the open root advisories.

## 2026-11-14 — Documentation rule

### Changed

- AGENTS.md: the Documentation, commit & push section now says changes are documented in this repo's own files (not memory notes or chat), staged by explicit path, and that force-pushes need Axel.

**Why:** standing rule from Axel (2026-11-14) for every Grok Bot and Herdr agent.

## 2026-11-13 — Work tracking rule

### Changed

- AGENTS.md has a Work tracking section: open work goes on the owner's GitHub Project board, not into new TODO.md items.

**Why:** one board for all open work (Axel, 2026-11-13).

## 2026-11-12 — Public repo standard

### Added

- The repo-standard file set: `AGENTS.md` skeleton, `CLAUDE.md` symlink, `ROADMAP.md`, `TODO.md`, `BUGFIXES.md`, `SECURITY.md`, `justfile`, `just/website.just`, `.githooks/pre-commit`, `scripts/check-secrets.sh`, `scripts/lint.sh`, `scripts/docs-index.sh`, `scripts/repo-audit.sh`, `.gitleaks.toml`, `.github/workflows/gitleaks.yml`, and `.env.example` (names only).
- `docs/README.md` indexes the existing topic pages. No docs were moved.

### Changed

- `AGENTS.md` follows the skeleton and keeps the site rules. The Herdr agent line is Julian (Web) · personal websites.
- `README.md` follows the repo-standard layout and keeps the host map and the field architecture.
- `LICENSE` has two parts. Site content (text, images, slides) is CC BY-NC-SA 4.0. Site code (HTML, CSS, JS, build scripts) is PolyForm Noncommercial 1.0.0. Before this commit the package metadata said UNLICENSED and there was no `LICENSE` file.
- This changelog uses the public layout. Older notes below keep their dates and drop a pane ID.
- Garden docs and `garden/SECURITY.md` no longer name a local vault path. `garden/scripts/export-published.mjs` requires `GARDEN_VAULT` and prints only the note count.
- `package.json` points at `LICENSE`.

### Security

- Branch protection on main (set by Shepherd on GitHub): pull request required (0 approvals, administrators included), force-push and deletion blocked. From now on changes reach the default branch through a pull request.
- `pre-commit` runs `scripts/check-secrets.sh --staged` after `just setup`.
- GitHub Actions runs gitleaks on push and pull_request.

**Why:** This public repository needs an explicit license, a secret check, and a file map before further edits.

## 2026-11-12 — Name the agent

### Added

- A Role section in `AGENTS.md`.
- The Herdr agent line: Julian (Web) · personal websites.

**Why:** Name the agent that owns these sites.

## 2026-11-12 — Documentation, commit, and push

### Added

- The standing rule for documenting a change, secret-checking the staged diff, and pushing the existing remote only after that check.

**Why:** Agents were committing without a shared secret check.

## 2026-09-12 — Garden screening room

### Changed

- The garden landing is an abstract screening room: dark walls, a mirror floor, a hairline square, and a gyroid lattice as a sculpture in the opening. The camera moves from a far room into the square.
- Gallery and notes zoom into the square. Particles sit behind the cinema wall. The field does not follow the pointer. Hover washes the article frame.
- Wikilinks and nav links for a note slug navigate in JS, including when the fragment does not change.
- Callouts keep inline markdown instead of leaking slot tokens.

**Why:** The garden should read as a screening room, and a note link should always render its target.

## 2026-09-11 — Digital garden

### Added

- Password-gated garden of markdown notes with `published: true`. Wikilinks, backlinks, graph, search, outline, hover preview, callouts, embeds, and Dataview TABLE/LIST over published frontmatter.
- Tests for the publish pipeline, plus a Vite build and an encrypted-artifact scan.
- The public artifact is ciphertext. The passphrase is not in this repo. HTTPS is required.

**Why:** Publish selected notes without putting plaintext bodies on the public host.

## 2026-09-01 — Gallery motion modal

### Changed

- The gallery does not probe WebXR and does not show the immersive-website motion modal.
- Gyro is requested on the first tap where the browser allows it. Otherwise look is the stick and drag.

**Why:** Some mobile browsers cannot accept that modal, so the room never started.

## 2026-08-27 — Slides, quieter fields, gallery walk

### Added

- Slides spike using the shared tokens. Layouts from cover through end, field and chart components, and a local poster. Demo copy is placeholder text. Not deployed.
- Design notes and the portable token files.
- A local script for social banners. The rendered images stay gitignored.
- Gallery walk stick on touch screens. Gyro still looks.
- Gallery doorways overlap so a walk can leave the lobby.
- Nearby gallery loops play after a gesture. On iOS the hanging animates from a filmstrip, because video cannot be a texture there.

### Changed

- Presence fields, the ventures field, and the slides cover field are quieter so type still reads.
- Gallery walk is about 2.5 m/s. Fullscreen is desktop-only.
- Gallery soundtrack loops from a trimmed, crossfaded file.
- NFT and Other pin a stills strip over the room. All is the 3D room.

**Why:** The fields were competing with the type, and the gallery had to be walkable on a phone.

## 2026-08-24 — Ventures thesis

### Changed

- The ventures page is a business angel for solopreneurs who build and scale with AI agents.
- The mast title is AQ Ventures. The decorative index and the personal name are gone.

**Why:** The page is the cheque, not a second presence site.

## 2026-08-21 — Ventures page

### Added

- Ventures app. Same tokens as the presence site, with a gyroid field instead of the chapter scroll.

**Why:** Give the angel work its own page.

## 2026-08-20 — Art gallery

### Added

- Art gallery app. Point-field stills and live rotating frames.
- Shared paper and ink mark as the favicon on the presence site and the gallery.

### Changed

- Contact-stage links sit above the canvas so they can be clicked.

**Why:** The work needed a room, and the contact links were under the field.

## 2026-08-18 — Presence site

### Added

- Static presence site with five scroll sections.
- Density-grid letterform, auto-rotating helicoid, and torus knot.
- Editorial type and a hairline skills list.
- Pages deploy for the presence site.

### Changed

- The presence site is public. An earlier client-side password gate on that site was removed.

### Removed

- The client-side password gate and its markup.
- External design-reference mentions from docs and source comments.

**Why:** Publish a restrained presence site with the field behind the type.
