---
name: add-release
description: Add a new version to the Fohlio release notes page. Use when the user says "add release", "new release", "publish changelog", "release notes for vX.Y", or pastes a list of shipped changes for a version. Creates one Markdown file in _releases/ with correct frontmatter, verifies the Jekyll build, and reports the next version's expected `order` value.
---

# Adding a release to the Fohlio release page

This repo is a Jekyll-based GitHub Pages site. Each release is ONE Markdown file in `_releases/`. The page rebuilds automatically on push to `main` via `.github/workflows/pages.yml`.

## Workflow

### 1. Gather inputs from the user

Ask only what's missing — never invent values. You need:

- **`version`** — semver string, e.g. `3.0.0`
- **`date`** — display-friendly month + year, e.g. `June 2026`
- **`summary`** — one sentence for the left sidebar
- **`items`** — list of shipped changes. For each: `title`, `category`, `description` (1–3 sentences)

If the user pastes a raw list, parse it into items yourself and confirm the parse before writing.

### 2. Pick `order`

`order` is the sort key — higher renders at top. Convention is `version × 100`:
- `2.9.0` → `290`
- `2.10.0` → `2100`
- `3.0.0` → `300`

Check the highest existing `order` in `_releases/` before assigning. If two releases would collide, increment by 1.

### 3. Pick `category` per item

Categories are defined in `_data/categories.yml`. Current keys:

- `procurement` — green tag, ✦ icon. Use for new features, API additions, procurement/PO workflow changes.
- `specifications` — blue tag, ◇ icon. Use for spec sheet, column manager, performance, mobile improvements.
- `management` — orange tag, ◎ icon. Use for bug fixes, admin/management features.

If a change doesn't fit, **ask the user** rather than guessing. To add a new category, edit `_data/categories.yml` and (optionally) add a matching `.tag-<key>` CSS rule in `_layouts/default.html`.

### 4. Create the file

Path: `_releases/YYYY-MM-vX.Y.Z.md` (filename is for human ordering only — Jekyll ignores it for sorting).

Copy `RELEASE_TEMPLATE.md` (repo root) as the starting point. Final file shape:

```yaml
---
version: "3.0.0"
date: "June 2026"
order: 300
summary: "One-line summary."
items:
  - title: "Headline"
    category: procurement
    description: "1–3 sentences."

  - title: "Another change"
    category: specifications
    description: "..."
---
```

No body content — frontmatter only. Quote strings that contain colons, hyphens at start, or `#`.

### 5. Verify the build

```bash
bundle exec jekyll build
```

Check for:
- `done in X seconds` (success)
- The new version appearing in `_site/index.html` (`grep "v3.0.0" _site/index.html`)
- Card count matches items count (`grep -c 'data-tag="' _site/index.html` should increase by the number of new items)

If the build errors with "does not have a valid date" — the file accidentally landed outside `_releases/` or has a malformed `date:` field. Don't add a `date:` in any format other than the display string — Jekyll only treats it as a date for `_posts`, not `_releases`.

### 6. Report back

Tell the user:
- File path created
- The `order` value used
- "Push to `main` and the site rebuilds automatically (~1 min via GitHub Actions)"
- Optional: a `git diff --stat` of the new file

## Common gotchas

- **Don't put templates in `_releases/`.** Jekyll parses everything in there. Keep `RELEASE_TEMPLATE.md` at the repo root and ensure it's listed in `_config.yml` → `exclude:`.
- **Don't edit `index.html` or `_layouts/default.html`** to add a release. Data lives in `_releases/` only.
- **Don't fabricate dates or versions.** If the user says "next release," ask which version number.
- **Don't reformat existing release files** unless asked. Other PMs may have specific phrasing.

## Files you'll touch

- `_releases/<new file>.md` — create
- Nothing else, unless adding a new category (then also `_data/categories.yml`)
