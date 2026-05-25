---
# ─────────────────────────────────────────────────────────────
# RELEASE TEMPLATE — copy this file to add a new release.
#
# 1. Copy this file to _releases/YYYY-MM-vX.Y.Z.md
#    (the filename is just for your own organization)
# 2. Fill in the fields below.
# 3. Commit & push. The page rebuilds automatically.
#
# NOTE: This file lives at the repo root (NOT in _releases/) so Jekyll skips it.
# Your real release files go in _releases/ and end in `.md`.
# ─────────────────────────────────────────────────────────────

version: "X.Y.Z"          # e.g. "3.0.0" — shown as "vX.Y.Z" on the page
date: "Month YYYY"         # e.g. "June 2026" — display-friendly date
order: 300                 # SORT KEY — higher = newer. Increment from the latest release.
summary: "One-line summary of this release shown in the sidebar."

# Each item below becomes one card.
# `category` must match a key in _data/categories.yml
# (currently: procurement | specifications | management).
items:
  - title: "First feature title"
    category: procurement
    description: "What changed, who benefits, and any noteworthy detail. Keep it 1–3 sentences."

  - title: "Second improvement"
    category: specifications
    description: "..."

  - title: "Bug fix description"
    category: management
    description: "..."
---
