# Contributing to refhub-ascii

This repo contains RefHub ASCII logo assets.

## Brand, style, and identity

Keep ASCII logo assets aligned with RefHub identity: terminal-friendly, readable at common terminal widths, free of unrelated marks or slogans, and reusable without generated noise. Use `refhub-style-guide/refhub-identity.md` as the brand reference.

Core rules:

- Prefer concise, practical wording over marketing copy.
- Preserve lowercase, `//` comment-style headings, snake_case labels, and monospace conventions where the repo surface already uses them.
- Keep examples concrete and operational: vaults, papers, tags, relations, PDFs, exports, agents, and API keys.
- Do not introduce a one-off visual, copy, naming, or interaction style for a single feature.

## Existing conventions

Before editing, read `README.md` and inspect the existing asset files.

Keep assets aligned with RefHub identity:

- terminal-friendly output;
- readable at common terminal widths;
- no unrelated brand marks or slogans;
- no generated noise that makes the logo hard to reuse.

Use `refhub-style-guide/refhub-identity.md` as the brand reference.

## Scope and branch discipline

Do the work that was asked for. Keep unrelated asset variants, README rewrites, and formatting churn out of focused PRs unless required.

## Pull requests

Never commit directly to `main`.

Use a fresh branch from current `origin/main`:

- `fix/...` for corrections.
- `feature/...` for new asset variants.
- `docs/...` for documentation-only changes.
- `chore/...` for maintenance.

Open a PR for every change.

## Verification

Preview changed ASCII assets in a terminal with a normal monospace font. Check narrow and wide widths when wrapping could matter.

## Changelog and semver

This repo currently has no package release surface. If one is added, introduce `CHANGELOG.md` using Keep a Changelog and Semantic Versioning before the first release.

## Security and credentials

Never commit API keys, bearer tokens, local env files, private user data, or user-specific credentials. Examples must use placeholders only.
