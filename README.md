# instruqt-track-builder-reference

A portable, shareable Claude skill that guides the end-to-end creation of new
Instruqt tracks — from idea through discovery, planning, build, audit, and push —
with explicit approval gates at every consequential step.

The skill is **stateless by design**. All durable knowledge lives in *your* track
repository: repository-wide conventions in a `CLAUDE.md` knowledge base (created
from a bundled template if you don't have one, grown over time through an
approval-gated Knowledge Review), and per-track history in each track's
`MEMORY.md` build log. Where repository guidance is missing, the skill falls back
to the official Instruqt documentation (https://docs.instruqt.com/).

## Repository layout

```
instruqt-track-builder-reference/
├── README.md                              # This file
├── .gitignore
└── skill/
    └── instruqt-track-builder-reference/  # The shippable skill
        ├── SKILL.md                       # Main skill definition
        └── references/
            ├── CLAUDE-TEMPLATE.md         # Seed for a repo CLAUDE.md knowledge base
            ├── README-TEMPLATE.md         # Generic track README template
            ├── REUSE-FINDER.md            # Optional: cross-track reuse scan procedure
            └── BRANDING-EXTRACTOR.md      # Optional: customer branding extraction procedure
```

## Requirements

- A Claude surface that supports skills (Claude Code, or the Claude desktop app's
  Cowork mode).
- An Instruqt track repository (a folder where your tracks live). It does not
  need any special structure — the skill offers to seed a `CLAUDE.md` if none
  exists.
- The [Instruqt CLI](https://docs.instruqt.com/) installed and authenticated, for
  the validate/push/test phases.

## Installation

**Claude Code:** copy `skill/instruqt-track-builder-reference/` into your skills
directory —

```bash
# Per project:
cp -r skill/instruqt-track-builder-reference <your-project>/.claude/skills/
# Or globally:
cp -r skill/instruqt-track-builder-reference ~/.claude/skills/
```

**Claude desktop app (Cowork):** install the packaged `.skill` file
(Settings → Capabilities), or ask Claude to package and install it from this
repository.

## Usage

Work in a session whose folder is (or contains) your track repository, then say
something like:

- "Build a new Instruqt track"
- "Scaffold a new track"
- "Let's design a track"

The skill then drives this flow, pausing for your approval at each gate:

1. **Grounding** — confirms your repository root; reads (or offers to create)
   your repo's `CLAUDE.md`.
2. **Discovery** — user-driven design conversation. Two optional features are
   offered when relevant: a cross-track reuse scan of your existing tracks, and
   customer branding extraction for customer-specific tracks.
3. **Build Plan** — a complete plan including acceptance criteria. Hard stop:
   nothing is generated until you approve.
4. **Build** — scaffolds the track per your repo conventions, with per-write
   validation and continuous logging to the track's `MEMORY.md`.
5. **Audit** — a modular, severity-based pre-push audit. Blocking findings must
   be resolved before push commands are surfaced.
6. **Push & runtime tests** — org/owner confirmation, hygiene sweep, push, and
   opt-in runtime test layers.
7. **Knowledge Review** — proposed additions to your `CLAUDE.md` (learned
   patterns, doc-derived guidance), written only with your approval.

## Packaging a release

The `.skill` package is a zip of the skill directory with a `.skill` extension:

```bash
cd skill
zip -r ../instruqt-track-builder-reference.skill instruqt-track-builder-reference
```

## Version control

This repository ships without git metadata. To initialize:

```bash
git init -b main
git add -A
git commit -m "instruqt-track-builder-reference: initial release"
```
